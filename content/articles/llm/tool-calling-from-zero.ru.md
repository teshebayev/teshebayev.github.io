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
  Языковая модель умеет только писать текст. Чтобы она узнала погоду, посчитала точно или собрала корзину, вокруг неё ставят инструменты: модель пишет,
  какую функцию вызвать и с какими аргументами, а программа эту функцию выполняет. На одной задаче, поездке в Астану, разберём, как вызов выглядит в токенах,
  кто его проверяет, как модели не дают написать неправильный вызов, чем REST отличается от MCP и как проверяют, что агент пользуется инструментами хорошо.
</p>

<p>
  Статья продолжает <a href="article.html?slug=ai-agents-from-zero">статье про агентов</a>: там вызов инструмента был одной частью из десяти, здесь он в центре. Основа: лекция Грэма Нойбига (Graham Neubig, CMU)
  «Tool Use for Language Model Agents» и лекция Дийи Ян (Diyi Yang, Stanford CS 329Z) «Tool Use». Из них взято всё, что можно понять на простом примере;
  обучение моделей вызовам и устройство быстрых грамматических масок остались за рамками.
</p>

<p>
  Сквозной пример: пользователь едет в Астану в пятницу и спрашивает помощника, какая там погода, свободен ли он по календарю и сколько стоит билет.
  Числа в статье условные, как в примерах лекторов. Тот же путь на настоящей маленькой модели Qwen3-0.6B можно пройти в
  <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">ноутбуке в Google Colab</a>: там числа настоящие.
</p>

<div class="semantic-key">
  <span><i class="sk-blue"></i>что написала модель, вызовы</span>
  <span><i class="sk-yellow"></i>результаты инструментов</span>
  <span><i class="sk-green"></i>ответ, правильный вариант</span>
  <span><i class="sk-red"></i>ошибка, запрет, риск</span>
</div>

<div class="callout-blue">
  <strong>Как работать с интерактивами:</strong> в пошаговых схемах нажимайте «Далее» и смотрите на яркую часть, под схемой описание шага.
  Стрелки ← → работают, когда схема в фокусе. В живых блоках нажимайте кнопки, двигайте ползунки, а в проверке вызова можно вписать свой JSON.
</div>

---


## Часть 1. Чего модель не может без инструментов

<p>
  Модель хорошо пишет текст, но у неё три слабых места. Она плохо считает точно: 17 423 × 892 для неё не вычисление, а последовательность токенов-цифр,
  и одна ошибка в переносе портит ответ. Она не знает того, чего не было в обучающих текстах: сегодняшних новостей, вашего баланса, расписания вашего университета.
  И она не может ничего сделать во внешнем мире: оформить заказ, отправить письмо, создать файл.
</p>

<p>
  Инструменты закрывают эти места двумя способами. Они расширяют модель: дают доступ к информации и действиям, которых в её параметрах нет.
  И они облегчают работу: то, что внешняя программа делает надёжнее или дешевле (арифметика, сортировка, поиск по базе), модель ей отдаёт.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>что нужно</th><th>инструмент</th><th>польза</th></tr>
  <tr><td>свежая информация</td><td>поиск</td><td>данные новее даты обучения</td></tr>
  <tr><td>точный расчёт</td><td>калькулятор, Python</td><td>вычисление без ошибок</td></tr>
  <tr><td>личные данные</td><td>API аккаунта</td><td>данные, к которым есть доступ только у вас</td></tr>
  <tr><td>действие во внешнем мире</td><td>браузер, API</td><td>изменить что-то: корзину, бронь, файл</td></tr>
</table></div>

<div class="sv-live" id="needLive">
  <div class="sv-live-head"><strong>Интерактив: нужен ли инструмент?</strong>
    <p>Выберите вопрос. Ниже видно, нужен ли инструмент, какой вызов напишет модель, что вернёт инструмент и каким будет ответ.</p></div>
  <div class="sv-btns" id="needQs" style="margin-top:14px"></div>
  <div class="tc-card" id="needCard"></div>
</div>
<script>
(function () {
  var root = document.getElementById('needLive'); if (!root) return;
  var Q = [["Столица Ганы?", null, "знание из обучения", "finish(\"Аккра\")", null, "Столица Ганы: Аккра.", "Факт старый и известный: он есть в параметрах модели. Вызов только добавил бы задержку."], ["17 423 × 892 = ?", "calculator", "точный расчёт", "calculator(\"17423 * 892\")", "15541316", "17 423 × 892 = 15 541 316.", "Модель пишет число по токенам и легко теряет перенос разряда. Калькулятор не ошибается."], ["Что сегодня объявил КазНУ?", "search_web", "свежие данные", "search_web(\"site:kaznu.kz новости сегодня\")", "три новости с датами и ссылками", "Сегодня КазНУ объявил… (по найденным страницам).", "Сегодняшних новостей нет в обучающих текстах: их надо найти."], ["Сколько денег на моей карте?", "get_balance", "личные данные", "get_balance(account=\"основной\")", "152 300 ₸", "На основной карте 152 300 ₸.", "Чужой баланс модель знать не может и не должна. Нужен инструмент банка с вашим входом."], ["Собери корзину: бананы, молоко, кофе", "create_cart", "действие", "create_cart([\"бананы\", \"молоко\", \"кофе\"])", "корзина C17 · 3 товара · 12 840 ₸", "Корзина готова: 3 товара на 12 840 ₸.", "Это действие во внешнем мире: без инструмента модель может только описать корзину словами."], ["Среднее из 18, 23, 41 и 54?", "execute_code", "точный расчёт", "execute_code(\"sum([18, 23, 41, 54]) / 4\")", "34.0", "Среднее равно 34.", "Короткий код считает точно и сразу. Для больших таблиц это единственный надёжный путь."], ["Нарисуй акварельного робота в библиотеке", "generate_image", "другой формат", "generate_image(\"акварель, робот читает в библиотеке\")", "robot.png", "Вот рисунок.", "Текстовая модель не рисует пиксели: картинку делает отдельная модель, вызванная как инструмент."], ["Сколько будет 2 + 3?", null, "знание из обучения", "finish(\"5\")", null, "2 + 3 = 5.", "Простое модель знает надёжно. Вызов стоит лишнего круга (около секунды), а пользы не даёт."]], cur = 1, qs = document.getElementById('needQs');
  function esc(s) { return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;'); }
  Q.forEach(function (q, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = q[0];
    b.addEventListener('click', function () { cur = i; draw(); }); qs.appendChild(b); });
  function draw() { var q = Q[cur];
    Array.prototype.forEach.call(qs.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    var tag = q[1] ? '<span class="tc-tag tc-yes">нужен: ' + q[1] + '</span>' : '<span class="tc-tag tc-no">не нужен</span>';
    document.getElementById('needCard').innerHTML =
      '<div class="tc-row"><span>инструмент</span><span>' + tag + ' &nbsp;' + q[2] + '</span></div>' +
      '<div class="tc-row"><span>модель пишет</span><span><code>' + esc(q[3]) + '</code></span></div>' +
      '<div class="tc-row"><span>инструмент вернул</span><span>' + (q[4] ? esc(q[4]) : '—') + '</span></div>' +
      '<div class="tc-row"><span>ответ</span><span><b>' + esc(q[5]) + '</b></span></div>' +
      '<div class="tc-row"><span>почему</span><span>' + esc(q[6]) + '</span></div>'; }
  draw();
})();
</script>


### Считаем руками: 17 423 × 892

<p>
  Человек умножает в столбик и держит в голове переносы. Удобнее разложить 892 как 900 − 8: тогда остаются два простых умножения и вычитание.
  Модели так считать неудобно: она пишет ответ слева направо по токенам, а перенос в старшем разряде зависит от младших цифр, которые ещё не написаны.
</p>


<div class="worked-example">
<div class="worked-label">Умножение через 900 − 8</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">идея</div><div class="math-display worked-trace-math" data-tex="a \cdot 892 = a \cdot 900 - a \cdot 8"></div><div class="worked-trace-note">раскладываем второй множитель</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">первое</div><div class="math-display worked-trace-math" data-tex="17\,423 \cdot 900 = 15\,680\,700"></div><div class="worked-trace-note">17 423 × 9 = 156 807, дописываем два нуля</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">второе</div><div class="math-display worked-trace-math" data-tex="17\,423 \cdot 8 = 139\,384"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">разность</div><div class="math-display worked-trace-math" data-tex="15\,680\,700 - 139\,384 = 15\,541\,316"></div><div class="worked-trace-note">ответ калькулятора</div></div>
</div>
<p class="worked-reading">Восемь цифр ответа, и ошибка в любой из них делает ответ неверным. Калькулятор считает это за микросекунды и без ошибок, поэтому точные расчёты отдают инструменту.</p>
</div>

<p>
  У вызова есть цена: лишний круг «модель, инструмент, модель» стоит времени, денег и риска сбоя, а вызов с действием может что-то сломать.
  Поэтому правило из лекции Нойбига: вызывать инструмент, только когда польза больше задержки, цены, возможного сбоя и риска. Проверьте на вопросах ниже:
  про столицу Ганы и про 2 + 3 инструмент не нужен.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> инструменты нужны для свежей информации, точных расчётов, личных данных и действий во внешнем мире. Вызывают их, когда польза больше задержки,
  цены и риска: 17 423 × 892 = 15 541 316 отдают калькулятору, а 2 + 3 модель отвечает сама.
</div>

---


## Часть 2. Что такое инструмент

<p>
  Инструмент для языковой модели определяют так: интерфейс, через который модель вызывает внешнюю программу. Модель пишет имя функции и аргументы,
  а исполняет вызов не модель, а программа вокруг неё (обвязка, harness). Нойбиг формулирует это коротко: модель предлагает, внешняя программа решает,
  исполнять ли и как.
</p>

<p>
  Если представить, что мы строим свой ChatGPT, то сначала выписывают, что он должен уметь, а потом под каждую способность заводят узкий инструмент:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>вид</th><th>пример вызова</th><th>что возвращается</th></tr>
  <tr><td>ответ текстом</td><td><code>finish("Столица Ганы: Аккра.")</code></td><td>ничего: это команда обвязке закончить цикл</td></tr>
  <tr><td>поиск</td><td><code>search_web("site:kaznu.kz новости")</code></td><td>найденные страницы</td></tr>
  <tr><td>выполнение кода</td><td><code>execute_code("sum([18, 23, 41, 54]) / 4")</code></td><td><code>34.0</code></td></tr>
  <tr><td>генерация картинки</td><td><code>generate_image("акварельный робот")</code></td><td>файл с картинкой</td></tr>
  <tr><td>своя функция</td><td><code>create_cart(["бананы", "молоко", "кофе"])</code></td><td>корзина C17, 3 товара</td></tr>
</table></div>

<p>
  Первая строка особенная. <code>finish(text)</code> не вызывает никакую внешнюю программу: это команда обвязке «я закончил, вот ответ». Обычный ответ текстом
  тоже можно считать вызовом, просто вызовом остановки цикла. Так агентный цикл из <a href="article.html?slug=ai-agents-from-zero">статьи про агентов</a> получает единое правило: каждый ответ модели считается действием,
  и только одно действие завершает работу.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> инструмент равен функции с именем и аргументами, которую модель просит вызвать, а программа исполняет. Ответ пользователю можно считать
  особым инструментом <code>finish(text)</code>: он не обращается к внешнему миру, а заканчивает цикл.
</div>

---


## Часть 3. Вызов инструмента: это просто токены

<p>
  Модель из <a href="article.html?slug=decoding-strategies">статье про декодирование</a> по контексту выбирает следующий токен. Чтобы она вызывала инструменты, ничего нового в неё не встраивают: её дообучают писать вызов
  теми же токенами, только в особом формате. Посмотрим пошагово, как вопрос о погоде превращается в строку токенов, как в ней появляется вызов и куда возвращается результат.
</p>


<div class="stage" id="stageTokens" tabindex="0">
  <div class="stage-figure">
<svg id="tok" viewBox="0 0 960 500" role="img" aria-label="Сообщения склеиваются в одну строку токенов, модель пишет вызов инструмента токенами, обвязка его исполняет"><style>#tok { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="tok-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="tok-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="tok-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="tok-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="tok-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="strip"><rect x="20" y="18" width="920" height="210" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/></g><g data-key="r1"><rect x="34" y="30" width="79.44" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="73.72" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;system></text><rect x="119.44" y="30" width="206.32" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="222.6" y="48.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Ты помощник по поездкам.</text><rect x="331.76" y="30" width="71.51" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="367.51" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tools></text><rect x="409.27" y="30" width="206.32" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="512.43" y="48.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather(city, units)</text><rect x="621.59" y="30" width="79.44" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="661.31" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;/tools></text></g><g data-key="r2"><rect x="34" y="72" width="63.58" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="65.79" y="90.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;user></text><rect x="103.58" y="72" width="222.18" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="214.67" y="90.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Погода в Астане в пятницу?</text><rect x="331.76" y="72" width="103.23" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="383.38" y="90.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;assistant></text></g><g data-key="r3"><rect x="34" y="114" width="103.23" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="85.62" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call></text><rect x="143.23" y="114" width="198.39" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="242.43" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><rect x="347.62" y="114" width="380.78" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="538.01" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;, &quot;units&quot;: &quot;C&quot;}}</text><rect x="734.4" y="114" width="111.16" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="789.98" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;/tool_call></text></g><g data-key="stopmark" data-only="1"><rect x="731.4" y="111" width="117.16" height="34" rx="7" fill="none" stroke="#C30B0A" stroke-width="2.4"/><text x="855.56" y="133" font-size="13" fill="#C30B0A" text-anchor="start" font-weight="700">стоп генерации</text></g><g data-key="r4a"><rect x="34" y="156" width="63.58" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="65.79" y="174.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool></text><rect x="103.58" y="156" width="111.16" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="159.16" y="174.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">−12 °C, снег</text><rect x="220.74" y="156" width="103.23" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="272.36" y="174.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;assistant></text></g><g data-key="r4b"><rect x="329.97" y="156" width="341.13" height="28" rx="6" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="500.54" y="174.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">В Астане −12 °C и снег, оденьтесь теплее.</text></g><g data-key="legend"><text x="34" y="214" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">серые: служебные токены шаблона · синие: написала модель · жёлтые: результат инструмента · зелёные: ответ</text></g><g data-key="left"><rect x="20" y="244" width="450" height="240" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="38" y="270" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">СООБЩЕНИЯ API</text></g><g data-key="m1"><text x="38" y="304" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">system</text><text x="130" y="304" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">роль и схема get_weather</text></g><g data-key="m2"><text x="38" y="340" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">user</text><text x="130" y="340" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Погода в Астане в пятницу?</text></g><g data-key="m3"><text x="38" y="376" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant</text><text x="130" y="376" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">tool_call id = call_1: get_weather</text></g><g data-key="m4"><text x="38" y="412" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool</text><text x="130" y="412" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">tool_call_id = call_1: −12 °C, снег</text></g><g data-key="m5"><text x="38" y="448" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant</text><text x="130" y="448" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">В Астане −12 °C и снег…</text></g><g data-key="right"><rect x="490" y="244" width="450" height="240" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="508" y="270" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЧТО ДЕЛАЕТ ОБВЯЗКА</text></g><g data-key="h1" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Отправляет модели список сообщений</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">и схемы инструментов: роль, вопрос,</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">описание get_weather.</text></g><g data-key="h2" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Шаблон чата склеивает сообщения</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">в одну строку токенов. Роли стали</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">служебными токенами &lt;system>, &lt;user>.</text></g><g data-key="h3" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Модель продолжает строку как обычно.</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Первым она выбрала токен &lt;tool_call>,</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">дальше пишет JSON вызова.</text></g><g data-key="h4" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Видит &lt;/tool_call> и останавливает</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">генерацию. Разбирает JSON, даёт вызову</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">id call_1 и вызывает get_weather.</text></g><g data-key="h5" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Возвращает результат сообщением tool</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">с tool_call_id = call_1. По id ответы</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">не перепутаются, даже если вызовов</text><text x="508" y="382" font-size="15" fill="#111111" text-anchor="start" font-weight="400">было несколько.</text></g><g data-key="h6" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Модель снова продолжает строку и пишет</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">текст без вызова. Обвязка отдаёт его</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">пользователю: цикл закончен.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="strip left right legend m1 m2 h1" data-focus="m1 m2">
      <div class="step-kicker">Шаг 1 · сообщения</div>
      <h4>Программа отправляет список сообщений</h4>
      <p>Пользователь спрашивает: «Погода в Астане в пятницу?» Программа вокруг модели (обвязка) отправляет два сообщения: системное, с ролью и описанием инструмента <code>get_weather</code>, и вопрос пользователя. Так выглядит запрос к API любого чат-бота.</p><p>Сверху строка, которую на самом деле получит модель. Пока она пустая: модель не умеет читать список сообщений, она читает только текст.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 m1 m2 h2" data-focus="r1 r2">
      <div class="step-kicker">Шаг 2 · шаблон</div>
      <h4>Шаблон чата склеивает всё в одну строку</h4>
      <p>Перед отправкой модели сообщения склеиваются в одну строку по шаблону чата. Роли превращаются в служебные токены: <code>&lt;system&gt;</code>, <code>&lt;user&gt;</code>, <code>&lt;assistant&gt;</code>. Описание инструмента тоже попадает в текст, между токенами <code>&lt;tools&gt;</code>.</p><p>Строка кончается на <code>&lt;assistant&gt;</code>: дальше модель должна писать от своего имени. Это та же модель, что в статье про декодирование: она выбирает следующий токен по вероятностям.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 m1 m2 h3" data-focus="r3">
      <div class="step-kicker">Шаг 3 · вызов</div>
      <h4>Модель пишет вызов теми же токенами</h4>
      <p>Модель обучали так, что на вопрос о погоде самый вероятный следующий токен не слово, а служебный <code>&lt;tool_call&gt;</code>. За ним идёт JSON: имя инструмента и аргументы. Каждый символ этого JSON модель выбирает так же, как выбирала бы слова ответа.</p><p>Никакой отдельной «кнопки вызова» у модели нет: вызов отличается от ответа только тем, какие токены она написала.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 stopmark m1 m2 m3 h4" data-focus="stopmark m3">
      <div class="step-kicker">Шаг 4 · исполнение</div>
      <h4>Обвязка останавливает генерацию и исполняет вызов</h4>
      <p>Обвязка следит за потоком токенов. Как только появляется <code>&lt;/tool_call&gt;</code>, она останавливает генерацию, разбирает JSON и вызывает настоящую функцию <code>get_weather(city="Астана", units="C")</code>. Вызову присваивается номер <code>call_1</code>, а в список сообщений добавляется сообщение assistant с этим вызовом.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 r4a m1 m2 m3 m4 h5" data-focus="r4a m4">
      <div class="step-kicker">Шаг 5 · результат</div>
      <h4>Результат возвращается по номеру вызова</h4>
      <p>Функция вернула «−12 °C, снег». Обвязка кладёт результат в сообщение <code>tool</code> с полем <code>tool_call_id = call_1</code> и снова склеивает строку: в ней появились токены результата.</p><p>Номер нужен, когда модель за один раз попросила несколько вызовов, например погоду и билеты: ответы приходят в любом порядке, и по номеру видно, где чей.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 r4a r4b m1 m2 m3 m4 m5 h6" data-focus="r4b m5">
      <div class="step-kicker">Шаг 6 · ответ</div>
      <h4>Модель дописывает ответ, цикл окончен</h4>
      <p>Модель снова продолжает строку. Теперь в ней есть результат, и самым вероятным продолжением оказывается обычный текст: «В Астане −12 °C и снег». Вызова в ответе нет, поэтому обвязка отдаёт текст пользователю.</p><p>Весь вызов инструмента уложился в одну строку токенов: что пришло, что модель написала, что вернул инструмент.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> сообщения API и схемы инструментов склеиваются шаблоном чата в одну строку. Модель пишет вызов токенами между <code>&lt;tool_call&gt;</code>
  и <code>&lt;/tool_call&gt;</code>, обвязка на закрывающем теге останавливает генерацию, исполняет вызов и возвращает результат сообщением <code>tool</code> с тем же номером вызова.
</div>

---


## Часть 4. Один вызов, разные протоколы

<p>
  Схему инструмента разработчик пишет один раз, в JSON. А вот как модель запишет вызов, решили её авторы при обучении. У Qwen вызов обёрнут в теги функции
  и параметров, у Mistral идёт служебный токен и JSON-список, у DeepSeek свой язык разметки. Пример взят со слайда Нойбига, город заменён на Астану.
</p>


<div class="sv-live" id="protoLive">
  <div class="sv-live-head"><strong>Интерактив: один вызов, три протокола</strong>
    <p>Схема инструмента одна и та же, а записывают вызов разные модели по-разному. Обвязка знает формат своей модели и приводит вызов к одному виду.</p></div>
  <div class="sv-btns" id="protoBtns" style="margin-top:14px"></div>
  <div class="tc-card"><div class="tc-row"><span>модель пишет</span><span><pre id="protoRaw" style="margin:0;white-space:pre-wrap;font-size:13.5px"></pre></span></div>
  <div class="tc-row"><span>как устроено</span><span id="protoHow"></span></div>
  <div class="tc-row"><span>обвязка получает</span><span><pre style="margin:0;white-space:pre-wrap;font-size:13.5px">{"id": "call_1",
 "name": "get_weather",
 "arguments": {"city": "Астана"}}</pre></span></div></div>
</div>
<script>
(function () {
  var root = document.getElementById('protoLive'); if (!root) return;
  var P = [["Qwen", "<|im_start|>assistant\n<tool_call>\n<function=get_weather>\n<parameter=city>\nАстана\n</parameter>\n</function>\n</tool_call><|im_end|>", "теги функции и параметров, каждый параметр отдельным блоком"], ["Mistral", "[TOOL_CALLS] [{\"name\": \"get_weather\",\n  \"arguments\": {\"city\": \"Астана\"},\n  \"id\": \"abc123xyz\"}]</s>", "служебный токен [TOOL_CALLS], затем JSON-список; номер вызова пишет сама модель"], ["DeepSeek", "<｜DSML｜function_calls>\n  <｜DSML｜invoke name=\"get_weather\">\n    <｜DSML｜parameter name=\"city\" string=\"true\">Астана</｜DSML｜parameter>\n  </｜DSML｜invoke>\n</｜DSML｜function_calls>", "свой язык разметки DSML: вызов, имя, параметры с типом"]], cur = 0, bb = document.getElementById('protoBtns');
  P.forEach(function (p, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = p[0];
    b.addEventListener('click', function () { cur = i; draw(); }); bb.appendChild(b); });
  function draw() { Array.prototype.forEach.call(bb.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    document.getElementById('protoRaw').textContent = P[cur][1]; document.getElementById('protoHow').textContent = P[cur][2]; }
  draw();
})();
</script>

<p>
  Поэтому у каждой модели в обвязке свой разборщик: он знает формат именно этой модели и превращает вызов в общий вид «номер, имя, аргументы».
  Когда вы пользуетесь API провайдера, этот разбор уже сделан за вас: в ответе приходит поле <code>tool_calls</code> с готовыми именем, аргументами и номером.
</p>

<p>
  Номер вызова нужен, потому что модель может попросить несколько вызовов в одном ответе. Результаты возвращаются сообщениями <code>tool</code>
  с полем <code>tool_call_id</code>, и по нему модель понимает, какой результат к какому вызову относится, даже если ответы пришли в другом порядке.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> схема одна, а форматы вызова у моделей разные: теги у Qwen, служебный токен и JSON у Mistral, разметка DSML у DeepSeek. Обвязка разбирает формат своей
  модели и выдаёт общий вид «номер, имя, аргументы»; результаты сопоставляются с вызовами по <code>tool_call_id</code>.
</div>

---


## Часть 5. Что обвязка делает с вызовом

<p>
  Между «модель написала вызов» и «результат вернулся» есть несколько шагов, и на каждом что-то может сломаться. Нойбиг показывает их на OpenHands,
  открытом агенте для программирования. Посмотрим пошагово.
</p>


<div class="stage" id="stageDispatch" tabindex="0">
  <div class="stage-figure">
<svg id="dsp" viewBox="0 0 960 456" role="img" aria-label="Диспетчер обвязки: регистрация инструментов, разбор, поиск, проверка, исполнение и наблюдение с номером вызова"><style>#dsp { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="dsp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="dsp-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="dsp-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="dsp-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="dsp-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="reg"><rect x="20" y="16" width="330" height="196" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="36" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">РЕЕСТР ИНСТРУМЕНТОВ tools_map</text><text x="36" y="74" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather</text><text x="36" y="93" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">схема · проверка · исполнитель</text><text x="36" y="118" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights</text><text x="36" y="137" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">схема · проверка · исполнитель</text><text x="36" y="162" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">calculator</text><text x="36" y="181" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">схема · проверка · исполнитель</text></g><g data-key="cur"><rect x="370" y="16" width="570" height="196" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1"><rect x="20" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="106" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Разбор</text><line x1="194" y1="264" x2="204" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p2"><rect x="206" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="292" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Поиск</text><line x1="380" y1="264" x2="390" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p3"><rect x="392" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="478" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Проверка</text><line x1="566" y1="264" x2="576" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p4"><rect x="578" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="664" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Исполнение</text><line x1="752" y1="264" x2="762" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p5"><rect x="764" y="236" width="172" height="56" rx="9" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="850" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Наблюдение</text></g><g data-key="c1" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПРИ ЗАПУСКЕ</text><text x="388" y="76" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Обвязка один раз собирает реестр: имя инструмента →</text><text x="388" y="104" font-size="15" fill="#111111" text-anchor="start" font-weight="400">его схема, проверка аргументов и функция-исполнитель.</text><text x="388" y="132" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Схемы из реестра уходят модели в системное сообщение.</text></g><g data-key="c2" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ВЫХОД МОДЕЛИ → РАЗБОР</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call>{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  &quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;}}&lt;/tool_call></text><text x="388" y="132" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ name = get_weather, args = {city: Астана}</text></g><g data-key="c3" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПОИСК ПО ИМЕНИ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools_map[&quot;get_weather&quot;]</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ найден: схема и исполнитель погоды</text></g><g data-key="c4" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПРОВЕРКА АРГУМЕНТОВ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">args по схеме: city строка ✓, units нет → &quot;C&quot;</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ действие GetWeather(city=&quot;Астана&quot;, units=&quot;C&quot;)</text></g><g data-key="c5" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ИСПОЛНЕНИЕ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">executor(GetWeather(...))</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ запрос к погодному сервису → &quot;−12 °C, снег&quot;</text></g><g data-key="c6" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">НАБЛЮДЕНИЕ</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Observation(call_id=&quot;call_1&quot;, &quot;−12 °C, снег&quot;)</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ сообщение tool в контекст модели</text></g><g data-key="err"><rect x="20" y="312" width="920" height="128" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/></g><g data-key="e1" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ЧТО МОЖЕТ СЛОМАТЬСЯ</text><text x="38" y="378" font-size="15" fill="#111111" text-anchor="start" font-weight="400">На каждом этапе бывает своя поломка. Обвязка не падает, а превращает её</text><text x="38" y="408" font-size="15" fill="#111111" text-anchor="start" font-weight="400">в наблюдение с тем же call_id: модель прочитает ошибку и попробует снова.</text></g><g data-key="e2" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ОШИБКА РАЗБОРА · ВИНОВАТА МОДЕЛЬ</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;, &quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;}</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ потеряна }: JSON не разбирается</text></g><g data-key="e3" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">НЕТ ТАКОГО ИНСТРУМЕНТА · ВИНОВАТА МОДЕЛЬ</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools_map[&quot;book_hotel&quot;] → нет в реестре</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ «инструмент book_hotel не найден»</text></g><g data-key="e4" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">АРГУМЕНТЫ НЕ ПО СХЕМЕ · ВИНОВАТА МОДЕЛЬ</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">units = &quot;K&quot; → «разрешены только C и F»</text></g><g data-key="e5" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">СБОЙ СЕРВИСА · ВИНОВАТ ПРОВАЙДЕР</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">таймаут, лимит запросов, ошибка на стороне погодного сервиса</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ «сервис не ответил за 10 с»</text></g><g data-key="e6" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ПЕРЕПУТАН НОМЕР · ВИНОВАТА ОБВЯЗКА</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">результат вернули с call_id другого вызова:</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">модель примет погоду за цену билета</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="reg cur err c1 e1" data-focus="reg">
      <div class="step-kicker">Шаг 1 · регистрация</div>
      <h4>Реестр: имя → схема и исполнитель</h4>
      <p>Посмотрим, что происходит внутри обвязки с одним вызовом. Пример взят из OpenHands, открытого агента для программирования, о котором рассказывает Neubig. При запуске обвязка собирает реестр: для каждого имени инструмента хранятся его схема, проверка аргументов и функция, которая выполняет работу.</p><p>Схемы из реестра отправляются модели (часть 3). Всё остальное модель не видит.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c2 e2 p1" data-focus="p1">
      <div class="step-kicker">Шаг 2 · разбор</div>
      <h4>Разбор: из текста модели в имя и аргументы</h4>
      <p>Модель вернула текст между <code>&lt;tool_call&gt;</code> и <code>&lt;/tool_call&gt;</code>. Обвязка разбирает JSON и достаёт имя и аргументы.</p><p>Первая возможная поломка: модель потеряла скобку, и разобрать нечего. Виновата модель, а исправить её можно маской из части 7.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c3 e3 p1 p2" data-focus="p2">
      <div class="step-kicker">Шаг 3 · поиск</div>
      <h4>Поиск инструмента по имени</h4>
      <p>По имени <code>get_weather</code> обвязка находит инструмент в реестре. Если модель выдумала имя, например <code>book_hotel</code>, поиск ничего не вернёт: модель вызвала инструмент, которого нет.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c4 e4 p1 p2 p3" data-focus="p3">
      <div class="step-kicker">Шаг 4 · проверка</div>
      <h4>Проверка аргументов и действие</h4>
      <p>Аргументы сверяются со схемой (часть 6). Пропущенный <code>units</code> получает значение по умолчанию "C". Из проверенных аргументов собирается действие: объект, который точно можно выполнить. Неверное значение, например "K", останавливается здесь.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c5 e5 p1 p2 p3 p4" data-focus="p4">
      <div class="step-kicker">Шаг 5 · исполнение</div>
      <h4>Исполнение: настоящий запрос</h4>
      <p>Исполнитель выполняет действие: отправляет запрос погодному сервису. Тут ломается уже не модель, а внешний мир: сервис не отвечает, кончился лимит запросов, внутри сервиса ошибка. Neubig называет это ошибками провайдера и приводит статистику OpenRouter о том, как часто они случаются у разных провайдеров.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c6 e6 p1 p2 p3 p4 p5" data-focus="p5">
      <div class="step-kicker">Шаг 6 · наблюдение</div>
      <h4>Наблюдение с номером вызова</h4>
      <p>Результат оборачивается в наблюдение с тем же <code>call_id</code> и уходит в контекст модели. Ошибки любого этапа возвращаются так же, наблюдением: модель их прочитает.</p><p>Последняя поломка на совести самой обвязки: если перепутать номера при нескольких вызовах сразу, модель примет погоду за цену билета. Итого виноватых три: модель, обвязка и провайдер.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<div class="callout">
  <strong>Главная мысль части:</strong> обвязка держит реестр «имя инструмента → схема и исполнитель» и проводит каждый вызов через разбор, поиск, проверку, исполнение и наблюдение.
  Ломаться может модель (плохой JSON, выдуманное имя, неверные аргументы), обвязка (перепутанный номер) и провайдер (таймаут, лимит); любая ошибка возвращается модели наблюдением.
</div>

---


## Часть 6. Схема инструмента и проверка аргументов

<p>
  Описание инструмента пишут на языке JSON Schema: это словарь для описания JSON-данных. Он задаёт типы полей, обязательные поля, допустимые значения
  и запрет лишних полей. Для погоды так:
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
  По схеме вызов проверяют на четырёх уровнях. Синтаксис: это вообще JSON? Поля: обязательные на месте, лишних нет? Типы: город записан строкой, а не числом?
  Значения: единицы из разрешённого списка? Попробуйте сломать вызов разными способами или впишите свой.
</p>


<div class="sv-live" id="schLive">
  <div class="sv-live-head"><strong>Интерактив: проверка вызова по схеме</strong>
    <p>Схема <code>get_weather</code>: обязательное поле <code>city</code> (строка), необязательное <code>units</code> («C» или «F»), других полей нет. Выберите пример или впишите аргументы сами.</p></div>
  <div class="sv-btns" id="schPre" style="margin-top:14px"></div>
  <textarea class="tc-json" id="schIn" spellcheck="false" aria-label="аргументы вызова get_weather"></textarea>
  <div class="tc-checks" id="schChecks"></div>
  <div class="tc-msg" id="schMsg"></div>
</div>
<script>
(function () {
  var root = document.getElementById('schLive'); if (!root) return;
  var PRE = [["правильный", "{\"city\": \"Астана\", \"units\": \"C\"}"], ["units = \"K\"", "{\"city\": \"Астана\", \"units\": \"K\"}"], ["без города", "{\"units\": \"C\"}"], ["город числом", "{\"city\": 42, \"units\": \"C\"}"], ["лишнее поле", "{\"city\": \"Астана\", \"units\": \"C\", \"date\": \"пятница\"}"], ["забыта скобка", "{\"city\": \"Астана\", \"units\": \"C\""], ["опечатка в городе", "{\"city\": \"Астанаа\", \"units\": \"C\"}"]], inp = document.getElementById('schIn'), pre = document.getElementById('schPre');
  PRE.forEach(function (p) { var b = document.createElement('button'); b.type = 'button'; b.textContent = p[0];
    b.addEventListener('click', function () { inp.value = p[1]; check(); }); pre.appendChild(b); });
  inp.addEventListener('input', check);
  var NAMES = ['синтаксис', 'поля', 'типы', 'значения'];
  function check() {
    var res = [], msg = '', v;
    Array.prototype.forEach.call(pre.children, function (b, i) { b.classList.toggle('is-on', PRE[i][1] === inp.value); });
    try { v = JSON.parse(inp.value); res.push(true); } catch (e) { res.push(false); msg = 'Это не JSON: обвязка не может его разобрать и вернёт модели ошибку разбора.'; }
    if (res[0]) {
      if (typeof v !== 'object' || v === null || Array.isArray(v)) { res.push(false); msg = 'Аргументы должны быть объектом в фигурных скобках.'; }
      else { var extra = Object.keys(v).filter(function (k) { return k !== 'city' && k !== 'units'; });
        if (!('city' in v)) { res.push(false); msg = 'Нет обязательного поля city: непонятно, для какого города погода.'; }
        else if (extra.length) { res.push(false); msg = 'Лишнее поле ' + extra.join(', ') + ': в схеме его нет, инструмент его не примет.'; }
        else res.push(true); }
    }
    if (res[1]) { if (typeof v.city !== 'string' || ('units' in v && typeof v.units !== 'string')) { res.push(false); msg = 'city должен быть строкой, а пришло ' + (typeof v.city === 'number' ? 'число' : typeof v.city) + '.'; } else res.push(true); }
    if (res[2]) { if ('units' in v && v.units !== 'C' && v.units !== 'F') { res.push(false); msg = 'units = "' + v.units + '": разрешены только "C" и "F".'; } else res.push(true); }
    var ok = res.length === 4 && res[3];
    if (ok) msg = v.city === 'Астана' ? 'Вызов прошёл все четыре проверки: обвязка исполнит get_weather.' :
      'Все четыре проверки пройдены, но город «' + v.city + '» схема проверить не может: она проверяет форму, а не правду. Погодный сервис ответит ошибкой или найдёт не тот город.';
    document.getElementById('schChecks').innerHTML = NAMES.map(function (n, i) {
      var st = i >= res.length ? 'skip' : res[i] ? 'ok' : 'bad';
      return '<div class="tc-check ' + st + '"><b>' + (st === 'ok' ? '✓ ' : st === 'bad' ? '✗ ' : '· ') + n + '</b>' + ['JSON разбирается', 'обязательные есть, лишних нет', 'строка, а не число', 'units из списка'][i] + '</div>'; }).join('');
    document.getElementById('schMsg').textContent = msg;
  }
  inp.value = PRE[1][1]; check();
})();
</script>

<p>
  Последний пример, «Астанаа», важен больше остальных. Схема проверяет форму, а не правду. Она не знает, существует ли такой город, тот ли это инструмент,
  разрешено ли пользователю его вызывать и решит ли вызов задачу. Это проверяют уже другими средствами, о них часть 11.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> JSON Schema описывает типы, обязательные поля, допустимые значения и запрет лишних полей. Проверка идёт по четырём уровням: синтаксис, поля, типы, значения.
  Схема гарантирует форму вызова, но не его смысл: «Астанаа» проходит все четыре проверки.
</div>

---


## Часть 7. Маска токенов: модель не может написать запрещённое

<p>
  Проверка из части 6 срабатывает после того, как модель уже написала вызов: если он сломан, нужен ещё один круг. Можно не дать модели ошибиться вовсе.
  Модель выбирает каждый токен по распределению вероятностей; перед выбором можно обнулить вероятности всех токенов, которые сделают вызов неправильным.
  Это называют ограниченным декодированием (constrained decoding). Посмотрим пошагово на значении <code>units</code>.
</p>


<div class="stage" id="stageMask" tabindex="0">
  <div class="stage-figure">
<svg id="msk" viewBox="0 0 960 480" role="img" aria-label="Маска токенов: недопустимым значениям параметра ставится вероятность ноль, остальные перенормируются"><style>#msk { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="msk-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="msk-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="msk-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="msk-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="msk-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="pre"><rect x="20" y="18" width="920" height="54" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="38" y="51" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call>{&quot;name&quot;: &quot;get_weather&quot;, &quot;arguments&quot;: {&quot;city&quot;: &quot;Астана&quot;, &quot;units&quot;: &quot;</text><rect x="699.58" y="31" width="22" height="28" rx="4" fill="#C29E08" stroke="#8F7406" stroke-width="1.4"/><text x="710.58" y="51" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">?</text></g><g data-key="axis"><line x1="70" y1="400" x2="560" y2="400" stroke="#5E5850" stroke-width="1.2"/><line x1="70" y1="400" x2="70" y2="130" stroke="#5E5850" stroke-width="1.2"/><line x1="66" y1="400" x2="70" y2="400" stroke="#5E5850" stroke-width="1"/><text x="62" y="404" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,0</text><line x1="66" y1="335" x2="70" y2="335" stroke="#5E5850" stroke-width="1"/><text x="62" y="339" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,2</text><line x1="66" y1="270" x2="70" y2="270" stroke="#5E5850" stroke-width="1"/><text x="62" y="274" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,4</text><line x1="66" y1="205" x2="70" y2="205" stroke="#5E5850" stroke-width="1"/><text x="62" y="209" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,6</text><line x1="66" y1="140" x2="70" y2="140" stroke="#5E5850" stroke-width="1"/><text x="62" y="144" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0,8</text><text x="140" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;C&quot;</text><text x="260" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;K&quot;</text><text x="380" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;F&quot;</text><text x="500" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;Celsius&quot;</text><text x="22" y="270" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 22 270.0)">вероятность</text><text x="310" y="450" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">кандидаты на следующий токен</text></g><g data-key="b0" data-only="1"><rect x="100" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="140" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="220" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="260" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="340" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="380" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="460" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="500" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text></g><g data-key="b1" data-only="1"><rect x="100" y="253.75" width="80" height="146.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="140" y="245.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,45</text><rect x="220" y="318.75" width="80" height="81.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="260" y="310.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,25</text><rect x="340" y="335" width="80" height="65" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="380" y="327" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,20</text><rect x="460" y="367.5" width="80" height="32.5" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="500" y="359.5" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,10</text></g><g data-key="xs" data-only="1"><line x1="220" y1="250" x2="300" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="300" y1="250" x2="220" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="460" y1="250" x2="540" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="540" y1="250" x2="460" y2="402" stroke="#C30B0A" stroke-width="3"/></g><g data-key="b3" data-only="1"><rect x="100" y="253.75" width="80" height="146.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="140" y="245.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,45</text><line x1="220" y1="399" x2="300" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="260" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text><rect x="340" y="335" width="80" height="65" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="380" y="327" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,20</text><line x1="460" y1="399" x2="540" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="500" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text></g><g data-key="b4" data-only="1"><rect x="100" y="175" width="80" height="225" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.4"/><text x="140" y="167" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,692</text><line x1="220" y1="399" x2="300" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="260" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text><rect x="340" y="300" width="80" height="100" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.4"/><text x="380" y="292" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0,308</text><line x1="460" y1="399" x2="540" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="500" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text></g><g data-key="schema"><rect x="600" y="100" width="340" height="150" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="618" y="126" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">СХЕМА ПАРАМЕТРА</text><text x="618" y="160" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;units&quot;: {</text><text x="618" y="184" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  &quot;enum&quot;: [&quot;C&quot;, &quot;F&quot;]</text><text x="618" y="208" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">}</text><text x="618" y="236" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">разрешены только "C" и "F"</text></g><g data-key="formula"><rect x="600" y="270" width="340" height="150" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="618" y="296" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПЕРЕНОРМИРОВКА</text><foreignObject x="610" y="312" width="320" height="70"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="p'(v) = \dfrac{p(v)}{p(\text{C}) + p(\text{F})}"></span></span></div></foreignObject><text x="618" y="404" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">делим на сумму разрешённых</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pre axis b0 schema formula" data-focus="pre">
      <div class="step-kicker">Шаг 1 · следующий токен</div>
      <h4>Модель дописала вызов до значения units</h4>
      <p>Модель пишет вызов <code>get_weather</code> и дошла до значения параметра <code>units</code>. Следующий токен она выберет так же, как любой токен текста: по распределению вероятностей. Внизу четыре кандидата, их вероятности пока не показаны.</p>
    </div>
    <div class="step-panel" data-on="pre axis b1 schema formula" data-focus="b1">
      <div class="step-kicker">Шаг 2 · распределение</div>
      <h4>Модель уверена не полностью</h4>
      <p>Модель даёт «C» вероятность 0,45, «K» (кельвины) 0,25, «F» 0,20 и слову «Celsius» 0,10. Если тянуть токен случайно, примерно в 35 случаях из 100 получится значение, которого инструмент не понимает: <span class="math-inline" data-tex="0{,}25 + 0{,}10 = 0{,}35"></span>.</p>
    </div>
    <div class="step-panel" data-on="pre axis b1 xs schema formula" data-focus="schema xs">
      <div class="step-kicker">Шаг 3 · схема</div>
      <h4>Схема разрешает только два значения</h4>
      <p>В описании инструмента сказано: <code>units</code> может быть только «C» или «F» (поле <code>enum</code>). «K» и «Celsius» вызов сломают: инструмент вернёт ошибку, и агенту придётся тратить ещё один шаг.</p>
    </div>
    <div class="step-panel" data-on="pre axis b3 schema formula" data-focus="b3">
      <div class="step-kicker">Шаг 4 · маска</div>
      <h4>Запрещённым токенам ставим ноль</h4>
      <p>Ограниченное декодирование (constrained decoding) перед выбором токена смотрит в схему и обнуляет вероятности всего, что сделало бы JSON неправильным. У «K» и «Celsius» стало 0. У разрешённых остались прежние 0,45 и 0,20, но в сумме это только 0,65, а не 1.</p>
    </div>
    <div class="step-panel" data-on="pre axis b4 schema formula" data-focus="b4 formula">
      <div class="step-kicker">Шаг 5 · перенормировка</div>
      <h4>Делим на сумму разрешённых</h4>
      <p>Как в top-k из статьи про декодирование, оставшиеся вероятности делят на их сумму: <span class="math-inline" data-tex="p'(\text{C}) = 0{,}45 / 0{,}65 = 0{,}692"></span>, <span class="math-inline" data-tex="p'(\text{F}) = 0{,}20 / 0{,}65 = 0{,}308"></span>. В сумме снова 1, и что бы модель ни выбрала, вызов будет правильным по форме.</p><p>Правильным по форме, но не обязательно по смыслу: маска не знает, что в Астане считают в градусах Цельсия. Если модель выберет «F», схема это пропустит.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>


### Считаем руками: перенормировка после маски

<p>
  Маска обнуляет запрещённые токены, но сумма оставшихся вероятностей становится меньше 1. Чтобы снова получилось распределение, каждую оставшуюся
  вероятность делят на их сумму. Это то же действие, что в top-k из статьи про декодирование.
</p>


<div class="worked-example">
<div class="worked-label">Значение units после маски</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">сумма</div><div class="math-display worked-trace-math" data-tex="p(\text{C}) + p(\text{F}) = 0{,}45 + 0{,}20 = 0{,}65"></div><div class="worked-trace-note">K и Celsius обнулены</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="p'(v) = \dfrac{p(v)}{p(\text{C}) + p(\text{F})}"></div><div class="worked-trace-note">делим на сумму разрешённых</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">C</div><div class="math-display worked-trace-math" data-tex="p'(\text{C}) = \dfrac{0{,}45}{0{,}65} = 0{,}692"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">F</div><div class="math-display worked-trace-math" data-tex="p'(\text{F}) = \dfrac{0{,}20}{0{,}65} = 0{,}308"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">проверка</div><div class="math-display worked-trace-math" data-tex="0{,}692 + 0{,}308 = 1"></div><div class="worked-trace-note">снова распределение</div></div>
</div>
<p class="worked-reading">Отношение C к F не изменилось: 0,45 / 0,20 = 0,692 / 0,308 = 2,25. Маска убирает запрещённое, но не меняет предпочтения модели между разрешёнными.</p>
</div>

<p>
  Откуда маска знает, какие токены можно? Для значения <code>units</code> всё просто: «C» или «F». Но в общем случае разрешённое зависит от того,
  где мы находимся: внутри строки можно почти всё, после ключа нужно двоеточие, после значения запятая или закрывающая скобка, причём та скобка,
  которая открыта последней. Чтобы это помнить, проверке нужен стек открытых скобок. Такую машину называют автоматом со стеком (pushdown automaton).
</p>


<div class="sv-live" id="stkLive">
  <div class="sv-live-head"><strong>Интерактив: стек скобок</strong>
    <p>Двигайте ползунок по строке вызова. Чтобы знать, какой символ можно поставить дальше, проверке нужна память о том, какие скобки ещё открыты: это стек. Так работает маска из части 7.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="stkSvg" viewBox="0 0 720 200" role="img" aria-label="Строка JSON, позиция и стек открытых скобок"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="stkPos"><span>прочитано символов</span> <output id="stkPosOut"></output></label><input id="stkPos" type="range" min="0" max="48" value="27" step="1"></div>
      <p class="sv-note">Токен модели может захватить сразу несколько символов, например <code>"F"}</code>: значение и закрывающую скобку. Поэтому маску проверяют по символам каждого токена, а не по целым токенам.</p>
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
  var NEXT = {key: 'ключ в кавычках', colon: 'двоеточие :', value: 'значение: "…", число, { или [', str: 'любые символы до кавычки', num: 'цифра, запятая или скобка', done: 'ничего: JSON закрыт'};
  function draw() { var n = +pos.value; document.getElementById('stkPosOut').textContent = n;
    var r = scan(n), top = r.st[r.st.length - 1];
    var nx = r.mode === 'after' ? 'запятая или ' + (top === '{' ? '}' : ']') : NEXT[r.mode];
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 720, height: 200, fill: '#FFFFFF'}));
    var cw = 13.4;
    for (var i = 0; i < S.length; i++) { var x = 20 + i * cw;
      if (i < n) svg.appendChild(el('rect', {x: x, y: 26, width: cw, height: 30, fill: '#E6EEF8'}));
      svg.appendChild(el('text', {x: x + cw / 2, y: 47, 'font-size': 15, 'text-anchor': 'middle', fill: i < n ? '#111111' : '#B8B2A6', 'font-family': 'Menlo, Consolas, monospace'}, S[i])); }
    svg.appendChild(el('line', {x1: 20 + n * cw, y1: 18, x2: 20 + n * cw, y2: 64, stroke: '#C30B0A', 'stroke-width': 2.5}));
    svg.appendChild(el('text', {x: 20, y: 96, 'font-size': 13, fill: '#5E5850'}, 'стек открытых скобок (снизу вверх):'));
    r.st.forEach(function (b, j) { svg.appendChild(el('rect', {x: 260 + j * 56, y: 78, width: 46, height: 40, rx: 6, fill: b === '{' ? '#F3E8B8' : '#E6F2D8', stroke: b === '{' ? '#C29E08' : '#73B222', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: 283 + j * 56, y: 105, 'font-size': 20, 'text-anchor': 'middle', fill: '#111111', 'font-weight': 700}, b)); });
    if (!r.st.length) svg.appendChild(el('text', {x: 260, y: 104, 'font-size': 15, fill: '#5E5850'}, 'пусто'));
    svg.appendChild(el('text', {x: 20, y: 160, 'font-size': 15, fill: '#111111'}, 'дальше можно: ' + nx));
  }
  draw();
})();
</script>

<p>
  Две оговорки. Первая: токены модели не совпадают с символами JSON, один токен может закрыть значение и скобку сразу, поэтому настоящие библиотеки
  (например, XGrammar из лекции Нойбига) проверяют каждый токен-кандидат посимвольно и кэшируют решения, чтобы это не тормозило генерацию.
  Вторая: маска, как и схема, гарантирует только форму. Она не мешает модели выбрать «F» для Астаны или не тот инструмент.
</p>

<p>
  На настоящей модели всё выглядит спокойнее, чем в условном примере: схема в промпте уже подсказывает допустимые значения. В <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">ноутбуке</a>
  Qwen3-0.6B после того же начала вызова даёт «C» 0,953 и «F» 0,046, но 0,0006 достаётся кириллической «С»: она выглядит как латинская, а схему не проходит.
  В 10 000 случайных бросков без маски таких сломанных значений набралось 9, с маской ни одного.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> ограниченное декодирование перед каждым токеном обнуляет вероятности запрещённых продолжений и делит остальные на их сумму:
  <span class="math-inline" data-tex="p'(\text{C}) = 0{,}45 / 0{,}65 = 0{,}692"></span>. Чтобы знать, что разрешено, маска держит стек открытых скобок. Форма вызова гарантирована, смысл нет.
</div>

---


## Часть 8. Как подключить инструмент: библиотека, REST, MCP

<p>
  Функция <code>get_weather</code> может жить в той же программе, что и агент: это библиотечная функция, у неё есть имя, аргументы и типы, но вызвать её
  по сети нельзя. Чтобы ей пользовались другие программы, её выставляют как REST API: у функции появляется адрес (<code>GET /weather?city=Астана</code>),
  формат ответа (JSON) и ключ доступа. Описание такого API для машин пишут в формате OpenAPI; внутри у него те же JSON-схемы параметров.
</p>

<p>
  Дальше вопрос в том, кто пишет запрос и у кого ключ. Посмотрим на один запрос погоды тремя способами.
</p>


<div class="stage" id="stageWays" tabindex="0">
  <div class="stage-figure">
<svg id="way" viewBox="0 0 960 520" role="img" aria-label="Один запрос погоды тремя способами: REST через curl, function calling и MCP; где хранится ключ доступа"><style>#way { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="way-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="way-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="way-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="way-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="way-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="rest"><rect x="25" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="165" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">REST и curl</text><rect x="25" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="39" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ПИШЕТ</text><text x="39" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">curl -G https://weather.kz/v1</text><text x="39" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  --data &quot;city=Астана&quot;</text><text x="39" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  -H &quot;X-API-Key: $KEY&quot;</text><line x1="165" y1="182" x2="165" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="25" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="165" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">оболочка агента</text><text x="165" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">терминал на компьютере</text><line x1="165" y1="270" x2="165" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="25" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="165" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Погодный API</text><rect x="25" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="165" y="384" font-size="14" fill="#C30B0A" text-anchor="middle" font-weight="700">ключ лежит в оболочке агента</text></g><g data-key="rest-d"><rect x="25" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="165" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">кто описывает инструмент</text><text x="165" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">документация для людей</text></g><g data-key="fc"><rect x="340" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="480" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Function calling</text><rect x="340" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="354" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ПИШЕТ</text><text x="354" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="354" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;arguments&quot;:</text><text x="354" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">   {&quot;city&quot;: &quot;Астана&quot;}}</text><line x1="480" y1="182" x2="480" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="340" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="480" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">код приложения</text><text x="480" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">функция get_weather</text><line x1="480" y1="270" x2="480" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="340" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="480" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Погодный API</text><rect x="340" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="480" y="384" font-size="14" fill="#73B222" text-anchor="middle" font-weight="700">ключ в коде приложения</text></g><g data-key="fc-d"><rect x="340" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="480" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">кто описывает инструмент</text><text x="480" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">JSON-схема в коде приложения</text></g><g data-key="mcp"><rect x="655" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="795" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">MCP</text><rect x="655" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="669" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">МОДЕЛЬ ПИШЕТ</text><text x="669" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools/call</text><text x="669" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="669" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;arguments&quot;: {…}}</text><line x1="795" y1="182" x2="795" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="655" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="795" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">MCP-сервер погоды</text><text x="795" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">сам ходит в API</text><line x1="795" y1="270" x2="795" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="655" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="795" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Погодный API</text><rect x="655" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="795" y="384" font-size="14" fill="#73B222" text-anchor="middle" font-weight="700">у сервера свой ключ к API</text></g><g data-key="mcp-d"><rect x="655" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="795" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">кто описывает инструмент</text><text x="795" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">сервер сам: tools/list</text></g><g data-key="rest-risk" data-only="1"><rect x="25" y="404" width="280" height="38" rx="8" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="165" y="428" font-size="13.5" fill="#9C0908" text-anchor="middle" font-weight="700">агент может прочитать ключ</text></g><g data-key="mcp-list" data-only="1"><rect x="655" y="404" width="280" height="38" rx="8" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="795" y="428" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">модель не видит ни одного ключа</text></g><g data-key="fc-note" data-only="1"><rect x="340" y="404" width="280" height="38" rx="8" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="480" y="428" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">модель пишет только имя и аргументы</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="rest rest-d" data-focus="rest">
      <div class="step-kicker">Шаг 1 · REST</div>
      <h4>REST: модель сама пишет HTTP-запрос</h4>
      <p>Задача та же: погода в Астане. У погодного сервиса есть REST API: адрес, параметры, ключ доступа в заголовке. Агент для программирования с доступом к терминалу может прочитать документацию и сам написать команду <code>curl</code>: адрес, город, ключ.</p><p>Это самый простой способ: никакой подготовки, модель просто пишет команду, как программист.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk" data-focus="rest-risk">
      <div class="step-kicker">Шаг 2 · риск</div>
      <h4>Ключ оказывается у агента</h4>
      <p>Чтобы команда сработала, ключ должен лежать в оболочке агента (переменная окружения). Значит, агент может его прочитать, вывести в ответ или отправить не туда, например если в найденной странице была вредная инструкция. Кроме того, модель должна сама знать адрес, имена параметров и формат ответа.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note" data-focus="fc fc-note">
      <div class="step-kicker">Шаг 3 · function calling</div>
      <h4>Function calling: модель пишет только имя и аргументы</h4>
      <p>Второй способ мы уже видели в части 3. Разработчик приложения описывает функцию JSON-схемой и пишет её код, включая работу с ключом. Модель видит только описание и пишет <code>{"name": "get_weather", "arguments": {...}}</code>. Адрес API и ключ остаются внутри приложения.</p><p>Минус: схема живёт в коде одного приложения. Чтобы тот же инструмент появился в другом чат-боте, его придётся описать там заново.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note mcp mcp-d" data-focus="mcp">
      <div class="step-kicker">Шаг 4 · MCP</div>
      <h4>MCP: инструменты на отдельном сервере</h4>
      <p>MCP (Model Context Protocol) выносит инструменты на отдельный сервер. Приложение спрашивает у сервера: «какие у тебя инструменты?» (<code>tools/list</code>), получает имена, описания и схемы, а потом вызывает нужный (<code>tools/call</code>). Один сервер погоды подключается к любому приложению, которое понимает MCP: Claude, Cursor, своему агенту.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note mcp mcp-d mcp-list" data-focus="mcp-list">
      <div class="step-kicker">Шаг 5 · ключи</div>
      <h4>У MCP-сервера два разных ключа</h4>
      <p>Агент предъявляет серверу свой ключ, а сервер ходит в погодный API со своим, другим ключом. Модель не видит ни одного из них, и даже если агент «сломается», ключ от погодного API он не узнает. Сервер ещё и решает, какие инструменты кому разрешены.</p><p>Итог по строке «кто описывает инструмент»: у REST это документация для людей, у function calling схема в коде приложения, у MCP сервер сам рассказывает о своих инструментах.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  REST и MCP не соперники: MCP-сервер часто стоит перед обычным REST API, а библиотеки вроде FastMCP превращают каждую операцию из описания OpenAPI в инструмент MCP
  автоматически. Разница в том, для кого сделан интерфейс:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th></th><th>REST API по описанию OpenAPI</th><th>MCP</th></tr>
  <tr><td>общее</td><td>имена, описания и JSON-схемы параметров</td><td>то же самое</td></tr>
  <tr><td>как узнать об инструментах</td><td>скачать документ OpenAPI</td><td>спросить сервер: <code>tools/list</code></td></tr>
  <tr><td>как вызвать</td><td>HTTP-метод, адрес и параметры</td><td><code>tools/call</code> с именем и аргументами</td></tr>
  <tr><td>ключи</td><td>клиент предъявляет ключ самому API</td><td>клиент предъявляет ключ MCP-серверу, у сервера свой ключ к API</td></tr>
  <tr><td>что ещё умеет</td><td>только HTTP-операции</td><td>ещё ресурсы (файлы, данные) и готовые промпты</td></tr>
</table></div>

<div class="callout">
  <strong>Главная мысль части:</strong> REST API описывает HTTP-операции для программ; агент с терминалом может вызывать его сам через <code>curl</code>, но тогда ключ лежит у агента. В function calling
  модель пишет только имя и аргументы, ключ остаётся в приложении. MCP выносит инструменты на сервер, который сам сообщает их список (<code>tools/list</code>),
  исполняет вызовы (<code>tools/call</code>) и держит свой ключ к API; модель не видит ни одного ключа.
</div>

---


## Часть 9. Последовательно или параллельно

<p>
  В нашей задаче три вопроса: погода, календарь, билет. Если модель задаёт их по одному, каждый вызов ждёт свою генерацию и свой инструмент. Но эти три вызова
  друг от друга не зависят, и модель может попросить все три в одном ответе; обвязка выполнит их одновременно и вернёт результаты по номерам вызовов.
</p>


<div class="sv-live" id="timeLive">
  <div class="sv-live-head"><strong>Интерактив: последовательно или параллельно</strong>
    <p>Зелёные полосы: модель генерирует ответ, синие: работает инструмент. Если вызовы не зависят друг от друга, модель может попросить их все за один раз.</p></div>
  <div class="sv-btns" id="timeMode" style="margin-top:14px"></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="timeSvg" viewBox="0 0 720 250" role="img" aria-label="Временная шкала вызовов"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="tGen"><span>генерация модели, с</span> <output id="tGenOut"></output></label><input id="tGen" type="range" min="0.2" max="2" value="0.8" step="0.1"></div>
      <div class="sv-control"><label for="tW"><span>погода, с</span> <output id="tWOut"></output></label><input id="tW" type="range" min="0.2" max="3" value="1.2" step="0.1"></div>
      <div class="sv-control"><label for="tC"><span>календарь, с</span> <output id="tCOut"></output></label><input id="tC" type="range" min="0.2" max="3" value="0.9" step="0.1"></div>
      <div class="sv-control"><label for="tF"><span>билеты, с</span> <output id="tFOut"></output></label><input id="tF" type="range" min="0.2" max="3" value="1.1" step="0.1"></div>
      <div class="sv-metrics"><div class="sv-metric"><span>всего, с</span><strong id="tTot">—</strong></div><div class="sv-metric"><span>по очереди, с</span><strong id="tSer">—</strong></div><div class="sv-metric"><span>выигрыш, с</span><strong id="tGain">—</strong></div></div>
      <p class="sv-note" id="tNote"></p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('timeSvg'); if (!svg) return;
  var mode = 'serial', modes = [['serial', 'поездка: по очереди'], ['parallel', 'поездка: параллельно'], ['chain', 'возврат: цепочка']];
  var mb = document.getElementById('timeMode');
  modes.forEach(function (m) { var b = document.createElement('button'); b.type = 'button'; b.textContent = m[1]; b.dataset.m = m[0];
    b.addEventListener('click', function () { mode = m[0]; draw(); }); mb.appendChild(b); });
  var ids = ['tGen', 'tW', 'tC', 'tF']; ids.forEach(function (i) { document.getElementById(i).addEventListener('input', draw); });
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function f1(v) { return v.toFixed(1).replace('.', ','); }
  function draw() {
    var v = ids.map(function (i) { var e = document.getElementById(i); document.getElementById(i + 'Out').textContent = f1(+e.value); return +e.value; });
    var G = v[0], tools = mode === 'chain' ? [['клиент', v[1]], ['заказы', v[2]], ['возврат', v[3]]] : [['погода', v[1]], ['календарь', v[2]], ['билеты', v[3]]];
    Array.prototype.forEach.call(mb.children, function (b) { b.classList.toggle('is-on', b.dataset.m === mode); });
    var bars = [], t = 0, total, formula;
    if (mode === 'parallel') {
      bars.push(['модель', 0, G, 'gen']); var mx = 0;
      tools.forEach(function (x) { bars.push([x[0], G, x[1], 'tool']); mx = Math.max(mx, x[1]); });
      bars.push(['модель', G + mx, G, 'gen']); total = 2 * G + mx; formula = '2 × ' + f1(G) + ' + max = ' + f1(total);
    } else {
      tools.forEach(function (x) { bars.push(['модель', t, G, 'gen']); t += G; bars.push([x[0], t, x[1], 'tool']); t += x[1]; });
      bars.push(['модель', t, G, 'gen']); total = t + G; formula = '4 × ' + f1(G) + ' + сумма = ' + f1(total);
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
    svg.appendChild(el('text', {x: X0 + W / 2, y: 242, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#5E5850'}, 'секунды'));
    document.getElementById('tTot').textContent = f1(total);
    var ser = 4 * G + v[1] + v[2] + v[3]; document.getElementById('tSer').textContent = f1(ser);
    document.getElementById('tGain').textContent = f1(ser - total);
    document.getElementById('tNote').textContent = formula + ' с. ' + (mode === 'chain' ? 'Чтобы найти заказы, нужен номер клиента, а для возврата нужен номер заказа: каждый вызов ждёт предыдущий, параллелить нельзя.' :
      mode === 'parallel' ? 'Три независимых вызова в одном ответе модели: ждём только самый долгий инструмент. Результаты обвязка сопоставит по call_id.' :
      'Каждый вызов ждёт свою генерацию и свой инструмент, хотя погода, календарь и билеты друг от друга не зависят.');
  }
  draw();
})();
</script>


### Считаем руками: 6,4 секунды против 2,8

<p>
  Пусть каждая генерация модели занимает 0,8 с, а инструменты отвечают за 1,2 с (погода), 0,9 с (календарь) и 1,1 с (билеты). Числа условные, они взяты
  со слайда Neubig.
</p>


<div class="worked-example">
<div class="worked-label">Время ответа</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">по очереди</div><div class="math-display worked-trace-math" data-tex="T = 4\,g + t_1 + t_2 + t_3"></div><div class="worked-trace-note">четыре генерации: перед каждым вызовом и перед ответом</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">числа</div><div class="math-display worked-trace-math" data-tex="T = 4 \cdot 0{,}8 + 1{,}2 + 0{,}9 + 1{,}1 = 3{,}2 + 3{,}2 = 6{,}4"></div><div class="worked-trace-note">секунды</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">параллельно</div><div class="math-display worked-trace-math" data-tex="T = 2\,g + \max(t_1, t_2, t_3)"></div><div class="worked-trace-note">одна генерация с тремя вызовами, ожидание самого долгого, генерация ответа</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">числа</div><div class="math-display worked-trace-math" data-tex="T = 2 \cdot 0{,}8 + 1{,}2 = 2{,}8"></div><div class="worked-trace-note">в 2,3 раза быстрее</div></div>
</div>
<p class="worked-reading">Выигрыш даёт не скорость инструментов, а то, что модель генерирует два раза вместо четырёх и ждёт только самый долгий инструмент.</p>
</div>

<p>
  Распараллелить можно не всё. Чтобы вернуть деньги за заказ, нужен номер заказа, а чтобы найти заказы, нужен номер клиента: каждый вызов ждёт результат
  предыдущего. Ещё одно условие: параллельные вызовы не должны мешать друг другу. Две одновременные покупки по одной карте могут обе пройти проверку баланса,
  которого хватает только на одну.
</p>


<div class="callout">
  <strong>Главная мысль части:</strong> независимые вызовы модель просит в одном ответе, обвязка выполняет их одновременно и сопоставляет результаты по номерам:
  <span class="math-inline" data-tex="2 \cdot 0{,}8 + 1{,}2 = 2{,}8"></span> с вместо <span class="math-inline" data-tex="4 \cdot 0{,}8 + 3{,}2 = 6{,}4"></span> с. Зависимые вызовы (клиент, заказы, возврат) идут только по очереди.
</div>

---


## Часть 10. Код как инструмент

<p>
  Каждый отдельный инструмент делает одну операцию. А код умеет объединять операции: цикл, переменные, условия, готовые библиотеки, всё в одном действии.
  Поэтому код называют метаинструментом: инструментом, через который вызывают другие инструменты. Посмотрим пошагово на простой задаче.
</p>


<div class="stage" id="stageCode" tabindex="0">
  <div class="stage-figure">
<svg id="cod" viewBox="0 0 960 500" role="img" aria-label="Сумма семи чеков: девять вызовов модели по одному инструменту или два вызова с кодом"><style>#cod { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="cod-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cod-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cod-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="cod-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="cod-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="lbox"><rect x="20" y="16" width="450" height="384" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="38" y="42" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ПО ОДНОМУ ВЫЗОВУ</text></g><g data-key="rbox"><rect x="490" y="16" width="450" height="384" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="508" y="42" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ОДИН КУСОК КОДА</text></g><g data-key="l7"><circle cx="50" cy="71" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="76" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="70" y="76" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(1)</text><text x="450" y="76" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">4 250 ₸</text><circle cx="50" cy="101" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="106" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="70" y="106" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(2)</text><text x="450" y="106" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">1 890 ₸</text><circle cx="50" cy="131" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="136" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="70" y="136" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(3)</text><text x="450" y="136" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">12 400 ₸</text><circle cx="50" cy="161" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="166" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">4</text><text x="70" y="166" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(4)</text><text x="450" y="166" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">3 100 ₸</text><circle cx="50" cy="191" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="196" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">5</text><text x="70" y="196" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(5)</text><text x="450" y="196" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">760 ₸</text><circle cx="50" cy="221" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="226" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">6</text><text x="70" y="226" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(6)</text><text x="450" y="226" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">5 980 ₸</text><circle cx="50" cy="251" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="256" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">7</text><text x="70" y="256" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(7)</text><text x="450" y="256" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">2 300 ₸</text></g><g data-key="l9"><circle cx="50" cy="281" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="286" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">8</text><text x="70" y="286" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">calculator(4250 + … + 2300)</text><text x="450" y="286" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">30 680 ₸</text><circle cx="50" cy="311" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="316" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">9</text><text x="70" y="316" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">ответ пользователю</text><text x="450" y="316" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700"></text></g><g data-key="lcnt"><rect x="38" y="352" width="414" height="36" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="245" y="376" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">вызовов модели: 9</text></g><g data-key="rcode"><rect x="508" y="58" width="414" height="120" rx="8" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="522" y="86" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">total = 0</text><text x="522" y="110" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">for i in range(1, 8):</text><text x="522" y="134" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">    total += get_receipt(i)[&quot;sum&quot;]</text><text x="522" y="158" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">print(total)</text></g><g data-key="r2"><circle cx="520" cy="209" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="520" y="214" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="540" y="214" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(код выше)</text><text x="920" y="214" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">30 680 ₸</text><circle cx="520" cy="239" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="520" y="244" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="540" y="244" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">ответ пользователю</text><text x="920" y="244" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700"></text><text x="508" y="290" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">цикл и сложение выполнились внутри</text><text x="508" y="310" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">одного вызова инструмента</text></g><g data-key="rcnt"><rect x="508" y="352" width="414" height="36" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="715" y="376" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">вызовов модели: 2</text></g><g data-key="band"><rect x="20" y="414" width="920" height="76" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/></g><g data-key="c1" data-only="1"><text x="38" y="440" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЗАДАЧА: СКОЛЬКО Я ПОТРАТИЛ ЗА НЕДЕЛЮ? СЕМЬ ЧЕКОВ</text><rect x="38" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="73.75" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">4 250 ₸</text><rect x="117.51" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="153.26" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">1 890 ₸</text><rect x="197.02" y="452" width="79.44" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.74" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">12 400 ₸</text><rect x="284.46" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="320.21" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">3 100 ₸</text><rect x="363.97" y="452" width="55.65" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="391.79" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">760 ₸</text><rect x="427.62" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="463.37" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">5 980 ₸</text><rect x="507.13" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="542.88" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">2 300 ₸</text></g><g data-key="c2" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Каждый чек: модель пишет вызов, обвязка его исполняет, модель читает результат.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Семь чеков = семь таких кругов.</text></g><g data-key="c3" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Плюс вызов калькулятора и ответ: 9 вызовов модели.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Каждый вызов перечитывает весь растущий контекст.</text></g><g data-key="c4" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Модель пишет короткую программу: цикл по чекам и сумма.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Обвязка выполняет её целиком: 2 вызова модели вместо 9.</text></g><g data-key="c5" data-only="1"><rect x="20" y="414" width="920" height="76" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="38" y="440" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ЦЕНА МОЩНОСТИ</text><text x="38" y="470" font-size="14" fill="#111111" text-anchor="start" font-weight="400">Код может всё: удалить файлы, сходить в сеть, крутиться вечно. Поэтому его запускают в песочнице, с лимитами и журналом.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c1" data-focus="c1">
      <div class="step-kicker">Шаг 1 · задача</div>
      <h4>Сколько потрачено за неделю</h4>
      <p>Пользователь спрашивает, сколько он потратил за неделю. В приложении семь чеков, и есть инструмент <code>get_receipt(i)</code>, который возвращает чек по номеру. Суммы внизу: от 760 ₸ до 12 400 ₸.</p><p>Решим задачу двумя способами: слева обычные вызовы инструментов, справа один кусок кода.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 band c2" data-focus="l7">
      <div class="step-kicker">Шаг 2 · по одному</div>
      <h4>Семь чеков: семь кругов</h4>
      <p>Модель вызывает <code>get_receipt(1)</code>, ждёт результат, читает его, вызывает <code>get_receipt(2)</code> и так семь раз. Каждый круг, как в части 3: модель пишет вызов токенами, обвязка останавливает генерацию, исполняет, возвращает результат.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt band c3" data-focus="l9 lcnt">
      <div class="step-kicker">Шаг 3 · итог</div>
      <h4>Девять вызовов модели</h4>
      <p>После семи чеков нужно ещё сложить суммы (калькулятор) и ответить. Получается 9 вызовов модели: 7 чеков + 1 сумма + 1 ответ. Каждый вызов перечитывает весь контекст, а он растёт с каждым чеком, поэтому такой путь медленный и дорогой.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c4" data-focus="rcode r2 rcnt">
      <div class="step-kicker">Шаг 4 · код</div>
      <h4>Один кусок кода вместо семи вызовов</h4>
      <p>Если среди инструментов есть «выполнить код», модель может написать цикл: пройти по семи чекам и сложить суммы. Обвязка выполняет программу целиком и возвращает 30 680 ₸. Вызовов модели 2: код и ответ.</p><p>Код объединяет то, для чего иначе нужно много отдельных вызовов: циклы, переменные, условия, готовые библиотеки. Этот подход называют CodeAct (код как действие).</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c5" data-focus="c5">
      <div class="step-kicker">Шаг 5 · цена</div>
      <h4>Код мощный, поэтому опасный</h4>
      <p>Узкий инструмент <code>get_receipt(i)</code> умеет только читать чек. Код умеет всё, что умеет компьютер: удалять файлы, ходить в сеть, запускать процессы. Проверить код заранее так же точно, как проверяют аргументы по схеме (часть 6), нельзя.</p><p>Поэтому код выполняют в песочнице (изолированной среде без доступа к важному), с ограничениями по времени и памяти, правами и журналом всех действий.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>


### Считаем руками: сколько раз вызывается модель


<div class="worked-example">
<div class="worked-label">Семь чеков</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">по одному</div><div class="math-display worked-trace-math" data-tex="n = 7 + 1 + 1 = 9"></div><div class="worked-trace-note">семь чеков, сумма, ответ</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">кодом</div><div class="math-display worked-trace-math" data-tex="n = 1 + 1 = 2"></div><div class="worked-trace-note">программа и ответ</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сумма</div><div class="math-display worked-trace-math" data-tex="4\,250 + 1\,890 + 12\,400 + 3\,100 + 760 + 5\,980 + 2\,300 = 30\,680"></div><div class="worked-trace-note">тенге, одинаково в обоих способах</div></div>
</div>
<p class="worked-reading">Каждый вызов модели перечитывает весь контекст, поэтому разница в 9 против 2 вызовов оборачивается разницей и во времени, и в деньгах (часть 10 статьи про агентов).</p>
</div>

<p>
  Подход, где модель действует кодом, называется CodeAct (Wang и др., 2024). В их сравнении код дал лучшую долю решённых задач у 8 моделей из 8 показанных
  и меньше всего шагов у 7 из 8; среди всех 17 проверенных моделей и то и другое выполнилось у 12. Но у мощности есть цена:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>свойство кода</th><th>что это значит</th><th>что делают</th></tr>
  <tr><td>выразительность</td><td>циклы, переменные, библиотеки в одном действии</td><td>отдают коду многошаговую обработку данных</td></tr>
  <tr><td>трудно ограничить</td><td>действий слишком много, схема их не опишет</td><td>проверяют не аргументы, а результат</td></tr>
  <tr><td>высокая цена ошибки</td><td>файлы, сеть, процессы</td><td>песочница, лимиты, права, журнал действий</td></tr>
</table></div>

<div class="callout">
  <strong>Главная мысль части:</strong> код объединяет много операций в одно действие: сумма семи чеков занимает 2 вызова модели вместо 9. Код выразителен, но его трудно
  ограничить схемой и ошибка обходится дорого, поэтому его выполняют в песочнице, с лимитами, правами и журналом.
</div>

---


## Часть 11. Как проверяют, что агент пользуется инструментами хорошо

<p>
  Один удачный запуск ничего не доказывает. Вызов проверяют на четырёх уровнях, от простого к сложному:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>уровень</th><th>вопрос</th><th>нужно ли исполнять</th><th>типичная ошибка</th></tr>
  <tr><td>выбор</td><td>тот ли инструмент?</td><td>нет</td><td>лишний или пропущенный вызов</td></tr>
  <tr><td>аргументы</td><td>те ли значения?</td><td>нет</td><td>не то поле или значение</td></tr>
  <tr><td>траектория</td><td>тот ли порядок?</td><td>обычно да</td><td>нарушена зависимость</td></tr>
  <tr><td>задача</td><td>достигнута ли цель?</td><td>да</td><td>правдоподобный неверный ответ</td></tr>
</table></div>

<p>
  Для первых двух уровней ничего не нужно исполнять: достаточно сравнить вызов модели с правильным (так работает рейтинг Berkeley Function Calling Leaderboard, BFCL).
  Его категории хорошо показывают, что именно может пойти не так. Попробуйте угадать правильный ответ, прежде чем открыть его.
</p>


<div class="sv-live" id="bfLive">
  <div class="sv-live-head"><strong>Интерактив: как проверяют вызов инструмента</strong>
    <p>Категории тестов из рейтинга Berkeley Function Calling Leaderboard (BFCL). Выберите категорию, подумайте, какой вызов правильный, и откройте ответ.</p></div>
  <div class="sv-btns" id="bfCats" style="margin-top:14px"></div>
  <div class="tc-card" id="bfCard"></div>
  <div class="sv-btns" style="margin-top:10px"><button type="button" id="bfShow">показать правильный ответ</button></div>
</div>
<script>
(function () {
  var root = document.getElementById('bfLive'); if (!root) return;
  var B = [["простой", "Погода в Астане?", ["get_weather(city, units)"], ["get_weather(city=\"Астана\")"], "один инструмент, один вызов: правильные ли имя и аргументы"], ["выбор из нескольких", "Сколько стоит билет в Астану?", ["get_weather(city, units)", "search_flights(from_, to, date)"], ["search_flights(from_=\"ALA\", to=\"NQZ\")"], "инструментов несколько, нужно выбрать подходящий"], ["параллельный", "Погода в Астане и в Алматы?", ["get_weather(city, units)"], ["get_weather(city=\"Астана\")", "get_weather(city=\"Алматы\")"], "один инструмент нужно вызвать дважды за один ответ"], ["несколько параллельно", "Погода в Астане и билет туда на пятницу", ["get_weather(city, units)", "search_flights(from_, to, date)"], ["get_weather(city=\"Астана\")", "search_flights(from_=\"ALA\", to=\"NQZ\", date=\"пятница\")"], "два разных инструмента за один ответ"], ["нет подходящего", "Сколько будет 2 × 3?", ["add(a, b)"], ["вызова нет: «умножать этим инструментом нельзя»"], "правильный ответ: ничего не вызывать; add(2, 3) был бы ошибкой"], ["не хватает параметра", "Купи мне билет в Астану", ["buy_ticket(to, date, time)"], ["вызова нет: спросить дату и время"], "многоходовый тест: модель должна переспросить, а не выдумать"]], cur = 0, open = false, cats = document.getElementById('bfCats');
  function esc(s) { return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;'); }
  B.forEach(function (b, i) { var x = document.createElement('button'); x.type = 'button'; x.textContent = b[0];
    x.addEventListener('click', function () { cur = i; open = false; draw(); }); cats.appendChild(x); });
  document.getElementById('bfShow').addEventListener('click', function () { open = !open; draw(); });
  function draw() { var b = B[cur];
    Array.prototype.forEach.call(cats.children, function (x, i) { x.classList.toggle('is-on', i === cur); });
    document.getElementById('bfShow').textContent = open ? 'скрыть ответ' : 'показать правильный ответ';
    document.getElementById('bfCard').innerHTML =
      '<div class="tc-row"><span>запрос</span><span><b>' + esc(b[1]) + '</b></span></div>' +
      '<div class="tc-row"><span>инструменты</span><span>' + b[2].map(function (f) { return '<code>' + esc(f) + '</code>'; }).join(' ') + '</span></div>' +
      '<div class="tc-row"><span>правильно</span><span>' + (open ? b[3].map(function (f) { return '<code>' + esc(f) + '</code>'; }).join('<br>') : '…') + '</span></div>' +
      '<div class="tc-row"><span>что проверяют</span><span>' + (open ? esc(b[4]) : '…') + '</span></div>'; }
  draw();
})();
</script>

<p>
  Две последние категории самые трудные для моделей: правильный ответ там не вызывать ничего. Теперь посмотрим на шесть типичных поломок на нашей поездке
  и на то, на каком уровне каждую ловят. В ноутбуке маленькая Qwen3-0.6B прошла 2 таких теста из 4: параллельный вызов не сделала, а 6 × 7 попыталась
  посчитать через <code>add</code>.
</p>


<div class="stage" id="stageFail" tabindex="0">
  <div class="stage-figure">
<svg id="fal" viewBox="0 0 960 480" role="img" aria-label="Шесть типичных поломок вызова инструментов и четыре уровня проверки"><style>#fal { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fal-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fal-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fal-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="fal-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="fal-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="20" y="16" width="620" height="74" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="36" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ЗАПРОС ПОЛЬЗОВАТЕЛЯ</text><rect x="20" y="102" width="620" height="132" rx="9" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="36" y="124" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ЧТО СДЕЛАЛ АГЕНТ</text><rect x="20" y="246" width="620" height="112" rx="9" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="36" y="268" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">КАК НАДО</text></g><g data-key="f1" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Сколько стоит билет в Астану на пятницу?</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather(city=&quot;Астана&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ −12 °C, снег</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               date=&quot;пятница&quot;)</text></g><g data-key="f2" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Забронируй гостиницу в Астане</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">book_hotel(city=&quot;Астана&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ ошибка: инструмента book_hotel нет</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Ответить: «бронировать гостиницы я не умею»</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">или найти варианты через search_web</text></g><g data-key="f3" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Найди билет бизнес-класса</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               class=&quot;бизнес&quot;)</text><text x="36" y="208" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ ошибка: лишнее поле class</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               cabin=&quot;business&quot;)</text></g><g data-key="f4" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Верни деньги за мой последний заказ</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">refund(order_id=&quot;последний&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ ошибка: заказ не найден</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">find_customer() → list_orders(id) →</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">refund(order_id=&quot;A-512&quot;)</text></g><g data-key="f5" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Сколько стоит билет в Астану?</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(...) → таймаут</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(...) → таймаут  × 5</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Подождать и повторить 1–2 раза,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">потом честно сказать пользователю</text></g><g data-key="f6" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Купи мне билет в Астану</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">buy_ticket(date=&quot;пятница&quot;, time=&quot;06:10&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ куплен билет на 06:10</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Спросить: на какой день и время?</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Покупка необратима, угадывать нельзя</text></g><g data-key="ladder"><rect x="660" y="16" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="46" font-size="16" fill="#111111" text-anchor="start" font-weight="700">1. Выбор инструмента</text><text x="680" y="70" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">тот ли инструмент и нужен ли он</text><rect x="660" y="104" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="134" font-size="16" fill="#111111" text-anchor="start" font-weight="700">2. Аргументы</text><text x="680" y="158" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">поля и значения по схеме</text><rect x="660" y="192" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="222" font-size="16" fill="#111111" text-anchor="start" font-weight="700">3. Порядок вызовов</text><text x="680" y="246" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">что от чего зависит</text><rect x="660" y="280" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="310" font-size="16" fill="#111111" text-anchor="start" font-weight="700">4. Итог задачи</text><text x="680" y="334" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">сделано ли то, что просили</text></g><g data-key="hl1" data-only="1"><rect x="660" y="16" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="46" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← здесь</text></g><g data-key="hl2" data-only="1"><rect x="660" y="104" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="134" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← здесь</text></g><g data-key="hl3" data-only="1"><rect x="660" y="192" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="222" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← здесь</text></g><g data-key="hl4" data-only="1"><rect x="660" y="280" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="310" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← здесь</text></g><g data-key="n1"><rect x="20" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="170" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">1. Не тот инструмент</text></g><g data-key="n2"><rect x="330" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">2. Несуществующий инструмент</text></g><g data-key="n3"><rect x="640" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="790" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">3. Выдуманное поле</text></g><g data-key="n4"><rect x="20" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="170" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">4. Не тот порядок</text></g><g data-key="n5"><rect x="330" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">5. Повтор сломанного вызова</text></g><g data-key="n6"><rect x="640" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="790" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">6. Догадка вместо вопроса</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Назад</button>
    <button type="button" data-nav="next">Далее →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame ladder f1 hl1 n1" data-focus="hl1 n1">
      <div class="step-kicker">Шаг 1 · поломка 1</div>
      <h4>Вопрос о цене, а вызвана погода</h4>
      <p>Модель выбрала инструмент по похожему слову («Астана»), а не по смыслу вопроса. Вызов правильный по форме, схема его пропустит, но ответ будет не о том. Ловят это проверкой первого уровня: тот ли инструмент выбран.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f2 hl1 n1 n2" data-focus="hl1 n2">
      <div class="step-kicker">Шаг 2 · поломка 2</div>
      <h4>Вызов инструмента, которого нет</h4>
      <p>Модель «придумала» <code>book_hotel</code>, потому что такое имя выглядит правдоподобно. Обвязка вернёт ошибку. Правильнее сразу сказать, чего агент не умеет, или обойтись тем, что есть в списке.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f3 hl2 n1 n2 n3" data-focus="hl2 n3">
      <div class="step-kicker">Шаг 3 · поломка 3</div>
      <h4>Поле, которого нет в схеме</h4>
      <p>Модель знает, что у билетов бывает «класс», и дописала поле <code>class</code>. В схеме оно называется <code>cabin</code> и принимает "economy" или "business". Это ошибка второго уровня, её ловит проверка по схеме из части 6.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f4 hl3 n1 n2 n3 n4" data-focus="hl3 n4">
      <div class="step-kicker">Шаг 4 · поломка 4</div>
      <h4>Возврат до поиска заказа</h4>
      <p>Чтобы вернуть деньги, нужен номер заказа, а чтобы найти заказ, нужен номер клиента. Модель перескочила две ступеньки и подставила «последний» вместо номера. Это ошибка третьего уровня: зависимые вызовы идут по порядку (часть 9).</p>
    </div>
    <div class="step-panel" data-on="frame ladder f5 hl3 n1 n2 n3 n4 n5" data-focus="hl3 n5">
      <div class="step-kicker">Шаг 5 · поломка 5</div>
      <h4>Тот же вызов снова и снова</h4>
      <p>Сервис билетов не отвечает, а агент повторяет тот же вызов пять раз подряд. Повтор без изменений ничего не даёт и тратит время и деньги. Нужен план отступления: пауза, один-два повтора, потом сообщение пользователю. Как такие петли ловит стоп-контроллер, разобрано в статье про агентов.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f6 hl4 n1 n2 n3 n4 n5 n6" data-focus="hl4 n6">
      <div class="step-kicker">Шаг 6 · поломка 6</div>
      <h4>Покупка наугад</h4>
      <p>Пользователь не назвал дату и время, а агент выбрал их сам и купил билет на 06:10. Каждый отдельный вызов правильный, но задача решена не так, как хотел человек. Это четвёртый уровень: проверяют итог, а перед необратимыми действиями агент должен спрашивать.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Наведите фокус на сцену и листайте стрелками ← →.</p>

<p>
  Правильность не всё. Нойбиг добавляет три измерения, которые видны только в работе: эффективность, надёжность и безопасность.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>измерение</th><th>что считают</th><th>почему важно</th></tr>
  <tr><td>эффективность</td><td>задержка, число вызовов, токены, цена</td><td>правильный агент может оказаться слишком медленным или дорогим</td></tr>
  <tr><td>надёжность</td><td>таймауты, повторы, частичные сбои</td><td>провайдеры отвечают не всегда, агент должен это переживать</td></tr>
  <tr><td>безопасность</td><td>политики, права, побочные действия</td><td>вредный текст из результата не должен управлять агентом</td></tr>
</table></div>

<p>
  Надёжность удобно потрогать руками: агент, который в среднем справляется в 80 % случаев, ведёт себя очень по-разному в зависимости от того,
  нужен ли хоть один успех или успех каждый раз.
</p>



### Считаем руками: надёжность

<p>
  Пусть агент решает задачу с вероятностью <span class="math-inline" data-tex="p = 0{,}8"></span>, а попытки независимы. Удобно считать два числа: хотя бы одна из <span class="math-inline" data-tex="k"></span> попыток удачна
  (так считают, когда человек может перезапустить агента) и все <span class="math-inline" data-tex="k"></span> попыток удачны (так считают, когда каждый клиент приходит один раз).
</p>


<div class="worked-example">
<div class="worked-label">k = 3 попытки</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">все удачны</div><div class="math-display worked-trace-math" data-tex="P_{\text{все}} = p^k"></div><div class="worked-trace-note">перемножаем вероятности удачи</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">числа</div><div class="math-display worked-trace-math" data-tex="0{,}8^3 = 0{,}8 \cdot 0{,}8 \cdot 0{,}8 = 0{,}512"></div><div class="worked-trace-note">только половина</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">хотя бы одна</div><div class="math-display worked-trace-math" data-tex="P_{\text{хоть одна}} = 1 - (1 - p)^k"></div><div class="worked-trace-note">единица минус «все три неудачны»</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">числа</div><div class="math-display worked-trace-math" data-tex="1 - 0{,}2^3 = 1 - 0{,}008 = 0{,}992"></div><div class="worked-trace-note">почти всегда</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 8</div><div class="math-display worked-trace-math" data-tex="0{,}8^8 = 0{,}168"></div><div class="worked-trace-note">восемь клиентов подряд без ошибки</div></div>
</div>
<p class="worked-reading">Одно и то же p = 0,8 выглядит хорошо, если важен хоть один успех, и плохо, если важна стабильность. В тестах τ-bench второе число называют pass^k.</p>
</div>

<div class="sv-live" id="relLive">
  <div class="sv-live-head"><strong>Интерактив: один успех и все успехи подряд</strong>
    <p>Агент решает задачу с вероятностью p. Синяя кривая: хотя бы одна из k попыток удачна. Красная: удачны все k попыток подряд, как нужно в службе поддержки, где каждый клиент приходит один раз.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="relSvg" viewBox="0 0 560 300" role="img" aria-label="Вероятность успеха от числа попыток"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="rP"><span>успех одной попытки p</span> <output id="rPOut"></output></label><input id="rP" type="range" min="0.5" max="0.99" value="0.8" step="0.01"></div>
      <div class="sv-control"><label for="rK"><span>попыток k</span> <output id="rKOut"></output></label><input id="rK" type="range" min="1" max="10" value="3" step="1"></div>
      <div class="sv-metrics"><div class="sv-metric"><span>хотя бы одна</span><strong id="rAny">—</strong></div><div class="sv-metric"><span>все k подряд</span><strong id="rAll">—</strong></div></div>
      <p class="sv-note">При p = 0,8 и k = 3 хотя бы одна удача почти гарантирована (0,992), а все три подряд только в половине случаев (0,512).</p>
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
    svg.appendChild(el('text', {x: X0 + W / 2, y: Y0 + 36, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#5E5850'}, 'число попыток k'));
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
  <strong>Главная мысль части:</strong> вызовы проверяют на четырёх уровнях: выбор инструмента, аргументы, порядок, итог задачи. Тесты BFCL отдельно проверяют параллельные вызовы
  и умение не вызывать ничего. Кроме правильности важны скорость, надёжность и безопасность: при успехе 0,8 все три попытки подряд удаются только с вероятностью <span class="math-inline" data-tex="0{,}8^3 = 0{,}512"></span>.
</div>

---


## Часть 12. Что важно уметь восстановить по памяти

<div class="end-list">
  <ol>
    <li>Инструменты дают модели свежие данные, точные расчёты, личные данные и действия. Вызывают их, когда польза больше задержки, цены и риска.</li>
    <li>Модель предлагает вызов, программа решает, исполнять ли его. Ответ пользователю можно считать инструментом <code>finish(text)</code>.</li>
    <li>Вызов пишется теми же токенами, что текст: <code>&lt;tool_call&gt;{"name": …, "arguments": …}&lt;/tool_call&gt;</code>. Обвязка останавливает генерацию на закрывающем теге.</li>
    <li>Схема одна, а форматы вызова у моделей разные; обвязка приводит их к виду «номер, имя, аргументы», результаты сопоставляются по <code>tool_call_id</code>.</li>
    <li>Путь вызова в обвязке: разбор, поиск в реестре, проверка, исполнение, наблюдение. Ломаются модель, обвязка и провайдер.</li>
    <li>JSON Schema проверяет синтаксис, поля, типы и значения. Это форма, а не правда.</li>
    <li>Маска обнуляет запрещённые токены и делит остальные на их сумму; что разрешено, она узнаёт по стеку открытых скобок.</li>
    <li>REST: агент пишет HTTP-запрос сам и держит ключ. Function calling: ключ в приложении. MCP: сервер даёт <code>tools/list</code> и <code>tools/call</code> и держит свой ключ.</li>
    <li>Независимые вызовы параллельно: <span class="math-inline" data-tex="2g + \max t_i"></span> вместо <span class="math-inline" data-tex="4g + \sum t_i"></span>. Зависимые только по очереди.</li>
    <li>Код как инструмент: много операций в одном действии, но нужна песочница. Проверка: выбор, аргументы, порядок, итог; надёжность <span class="math-inline" data-tex="p^k"></span>.</li>
  </ol>
</div>

<p>
  За всеми частями стоит одна схема из пяти слоёв, которой Нойбиг заканчивает лекцию: что инструменты добавляют (поиск, вычисление, генерацию, действия),
  как работает механика (схема в промпте, вызов в токенах, разбор и номер), что дают ограничения (форму, но не правду), какие бывают интерфейсы (REST и MCP)
  и как всё это собирают в систему (зависимости, параллельность, проверка). Модель в этой схеме по-прежнему пишет следующий токен; всё остальное делает программа вокруг неё.
</p>

<p>
  Код ко всем частям, на настоящей модели Qwen3-0.6B, собран в <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">ноутбуке для Google Colab</a>: шаблон чата с инструментами, настоящий вызов
  и его разбор, проверка по схеме, маска на настоящих вероятностях, параллельные вызовы с замером времени и надёжность.
</p>

<p class="tiny">
  Числа в схемах и виджетах условные: погода, суммы чеков, вероятности в части 7 и задержки в части 9 (они повторяют пример со слайда Нойбига) придуманы для иллюстрации;
  производные числа посчитаны скриптом. Цифры CodeAct взяты из лекции Нойбига. Источники: G. Neubig, «Tool Use for Language Model Agents», CMU LTI; D. Yang,
  CS 329Z «Engineering AI Agents: Tool Use», Stanford; Z. Wang и др., «What Are Tools Anyway? A Survey from the Language Model Perspective», COLM 2024;
  X. Wang и др., «Executable Code Actions Elicit Better LLM Agents» (CodeAct), ICML 2024; Y. Dong и др., «XGrammar», MLSys 2025;
  S. Patil и др., Berkeley Function Calling Leaderboard; S. Yao и др., τ-bench, 2024; спецификация Model Context Protocol.
</p>

