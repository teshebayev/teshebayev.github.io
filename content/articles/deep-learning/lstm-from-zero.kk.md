<style>
  .slider-stage { padding-bottom: 20px; }
  .slider-grid { display: grid; grid-template-columns: minmax(0, 1fr) 252px; gap: 20px; align-items: stretch; }
  .slider-panel { border-left: 1px solid #ECE9E0; padding: 10px 2px 10px 20px; display: flex; flex-direction: column; justify-content: center; }
  .range-label { font-size: 13px; color: #5E5850; text-transform: uppercase; letter-spacing: .06em; font-weight: 800; }
  .slider-panel input[type="range"] { width: 100%; accent-color: #3576C0; min-height: 44px; cursor: pointer; }
  .live-number { font-size: 30px; line-height: 1; font-weight: 800; margin: 8px 0 4px; color: #3576C0; }
  .live-number.small { font-size: 22px; }
  .live-caption { color: #5E5850; font-size: 14px; line-height: 1.45; margin-bottom: 6px; }
  .toggle-row { display: flex; gap: 8px; margin: 4px 0 12px; flex-wrap: wrap; }
  .toggle-row button { min-height: 40px; padding: 7px 13px; border-radius: 9px; border: 1px solid #C9C2B8; background: #fff; color: #111; font: inherit; font-size: 14px; font-weight: 750; cursor: pointer; }
  .toggle-row button[aria-pressed="true"] { color: #fff; background: #1b1d26; border-color: #1b1d26; }
  .ls-axis { stroke: #C9C2B8; stroke-width: 1.5; }
  .ls-grid { stroke: #ECE9E0; stroke-width: 1.4; }
  .ls-tick { font-size: 13px; fill: #5E5850; font-family: Helvetica, Arial, sans-serif; }
  .ls-cap { font-size: 12.5px; fill: #5E5850; letter-spacing: .04em; text-transform: uppercase; font-family: Helvetica, Arial, sans-serif; }
  .prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .lstm-table { overflow-x: auto; width: 0; min-width: 100%; margin: 1.5em 0; position: relative; }
  .prose .lstm-table table { margin: 0; }
  .prose .lstm-table td:not(:first-child) { white-space: nowrap; }
  .prose .worked-trace-note:empty { display: none; }
  @media (min-width: 761px) and (max-width: 820px) { .prose .worked-trace-row:has(.worked-trace-note:empty) { grid-template-columns: max-content minmax(0, 1fr); } }
  .prose .math-display { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .stage, .prose .slider-stage, .prose .worked-example, .prose .lstm-chart { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .prose .lstm-chart { margin: 22px 0; }
  .prose .lstm-chart svg { width: 100%; max-width: 680px; display: block; margin: 0 auto; }
  .prose .stage-figure .svg-math { white-space: nowrap; }
  @media (max-width: 760px) {
    .slider-grid { grid-template-columns: 1fr; }
    .slider-panel { border-left: 0; border-top: 1px solid #ECE9E0; padding: 16px 4px 2px; }
    .prose .worked-trace-row { grid-template-columns: minmax(0, 1fr); gap: 4px; }
    .prose .worked-trace-math { overflow-x: auto; overflow-y: hidden; }
  }
</style>

<p class="lead">
  LSTM (long short-term memory) RNN ұяшығынан шығады: оған күйдің екінші векторы, яғни <span class="math-inline" data-tex="c_t"></span> жады, және қақпа деп аталатын үш сигмоидалы қабат қосылады. Жад тек элемент бойынша өзгереді: ескі мазмұнның бір бөлігі өшіріледі, жаңасының бір бөлігі жазылады. Сондықтан уақыт бойынша бір қадам артқа жүргенде жад бойынша градиент салмақ матрицасына емес, ұмыту қақпасының мәндеріне көбейтіледі, ал желі ақпаратты ондаған такт бойы тасымалдауды үйрене алады.
</p>

<p>
  Бұл мақала <a href="article.html?slug=rnn-from-zero">нөлден жазылған RNN талдауын</a> жалғастырады және құрылымы да сондай: ұяшық бөлшектеп жиналады, тура және кері өту сол ⟨BOS⟩ you will pass сөйлемінде қолмен есептеледі, тензор пішіндері мен кодтың үш нұсқасы беріледі. Салмақтар LSTM ішінде дәл сол RNN тұратындай етіп таңдалған: <span class="math-inline" data-tex="g_t"></span> үміткері сол мақаладағы <span class="math-inline" data-tex="W_{xh}, W_{hh}, b_h"></span> матрицаларын қолданады, шығыс қабаты да ортақ. Екінші мысалда жауап 50 такт бұрын келген токенге тәуелді, онда RNN мен LSTM шынымен оқытылған.
</p>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>c жады және элемент бойынша амалдар</span> <span><i style="background:#C29E08"></i>қақпалар мен үміткер: оқытылатын қабаттар</span> <span><i style="background:#73B222"></i>h шығысы және тура өтудің нәтижесі</span> <span><i style="background:#C30B0A"></i>қате мен градиент</span>
</div>

<div class="callout-blue">
  <strong>Интерактивтерді қалай қолдану керек.</strong> Қадамдық көріністер «Келесі» және «Артқа» батырмаларымен, ал көрініс фокуста тұрғанда пернетақтадағы ← → пернелерімен ауысады: схеманың сөз болып отырған бөлігі жарық күйінде қалады. Қадамның формулалары мен сандары батырмалардың астындағы сипаттамада тұр: алдымен әріптермен жазылған формула, содан кейін сол формула сандармен. Жүгірткілер бір санды өзгертіп, графикті бірден қайта есептейді.
</div>

## 1-бөлім. RNN қай жерде үйренуін тоқтатады

<p>
  <a href="article.html?slug=rnn-from-zero">RNN туралы мақалада</a> біз кері өтудің <span class="math-inline" data-tex="dh_{t-1} = \left(dh_t\odot(1-h_t^2)\right)W_{hh}^{\top}"></span> рекурсиясын шығардық. <span class="math-inline" data-tex="k"></span> такт артқа кеткен градиент <span class="math-inline" data-tex="k"></span> рет <span class="math-inline" data-tex="W_{hh}^{\top}"></span> матрицасына және <span class="math-inline" data-tex="k"></span> рет <span class="math-inline" data-tex="\tanh"></span> туындысына көбейтілген. Бір тактідегі осындай көбейткіш бірден кіші болса, алыстағы токеннен келген сигнал геометриялық прогрессия сияқты өшеді, ал жауапты сол токенмен байланыстыра алатын салмақтар өзгермейді дерлік.
</p>

### Қолмен есептейік: екі тактіден кейін градиенттен не қалады

<p>
  RNN туралы мақаладағы сөйлемді алып, градиенттің үшінші тактіден біріншіге қалай баратынын қарайық. <span class="math-inline" data-tex="h_3"></span> күйіне <span class="math-inline" data-tex="(1;\,0)"></span> градиенті келсін: бірінші координатада бір тұр. RNN-де бір қадам артқа былай жасалады: <span class="math-inline" data-tex="\tanh"></span> туындысына, яғни <span class="math-inline" data-tex="1-h_t^2"></span> мәніне элемент бойынша көбейту, содан кейін <span class="math-inline" data-tex="W_{hh}^{\top}"></span> матрицасына көбейту. Күйлерді сол мақаладан аламыз: <span class="math-inline" data-tex="h_2 = (0{,}4371;\,0{,}4313)"></span>, <span class="math-inline" data-tex="h_3 = (-0{,}2748;\,0{,}3169)"></span>.
</p>

<div class="worked-example">
<div class="worked-label">RNN: h₃-тен h₁-ге</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="dh_{t-1}=\left(dh_t\odot\left(1-h_t^2\right)\right)W_{hh}^{\top},\qquad W_{hh}^{\top}=\begin{bmatrix}0{,}4&amp;0{,}1\\-0{,}2&amp;0{,}5\end{bmatrix}"></div><div class="worked-trace-note">уақыт бойынша бір қадам артқа</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">3-такт</div><div class="math-display worked-trace-math" data-tex="1-h_3^2=\left(0{,}9245;\ 0{,}8995\right),\qquad (1;\,0)\odot\left(0{,}9245;\ 0{,}8995\right)=\left(0{,}9245;\ 0{,}0000\right)"></div><div class="worked-trace-note">үшінші тактідегі tanh туындысы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₂-ге</div><div class="math-display worked-trace-math" data-tex="dh_2=\left(0{,}9245;\ 0{,}0000\right)\,W_{hh}^{\top}=\left(0{,}3698;\ 0{,}0924\right)"></div><div class="worked-trace-note">жолды матрицаға көбейту: <span class="math-inline" data-tex="0{,}9245\cdot0{,}4 = 0{,}3698"></span> және <span class="math-inline" data-tex="0{,}9245\cdot0{,}1 = 0{,}0924"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">2-такт</div><div class="math-display worked-trace-math" data-tex="1-h_2^2=\left(0{,}8090;\ 0{,}8140\right),\qquad dh_2\odot(1-h_2^2)=\left(0{,}2992;\ 0{,}0752\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁-ге</div><div class="math-display worked-trace-math" data-tex="dh_1=\left(0{,}2992;\ 0{,}0752\right)\,W_{hh}^{\top}=\left(0{,}1046;\ 0{,}0675\right)"></div><div class="worked-trace-note">бір санынан <span class="math-inline" data-tex="0{,}1046"></span> қалды, 9,6 есе аз</div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">LSTM: жад сызығы бойымен c₃-тен c₁-ге</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="dc_{t-1}=dc_t\odot f_t+\ldots"></div><div class="worked-trace-note">тура жол: тек ұмыту қақпалары</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сандар</div><div class="math-display worked-trace-math" data-tex="(1;\,0)\odot f_3\odot f_2=(1;\,0)\odot\left(0{,}8401;\ 0{,}7543\right)\odot\left(0{,}6650;\ 0{,}8155\right)=\left(0{,}5587;\ 0{,}0000\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="0{,}8401\cdot0{,}6650 = 0{,}5587"></span></div></div>
</div>
<p class="worked-reading">Екі тактіде RNN градиенттің 10 %-ын, ал LSTM-нің жад сызығы 56 %-ын сақтады. Айырмашылық әзірге үлкен емес. Бірақ RNN-де әр такт матрицаға және <span class="math-inline" data-tex="1-h^2"></span> мәніне көбейтеді, ал LSTM-де әр такт <span class="math-inline" data-tex="f"></span> санына көбейтеді, оны желі 0,99-ға және одан жоғары мәнге дейін үйрете алады. 50 тактіден кейін бұл <span class="math-inline" data-tex="10^{-14}"></span> мен ондаған пайыз арасындағы айырмаға айналады (6-бөлім).</p>
</div>

### Тәжірибе: бірінші токенді есте сақтау

<p>
  Мұның оқытуға қалай кедергі болатынын көру үшін жауабы тек алыстағы токенге тәуелді есеп керек. Сөздікте төрт токен бар: A, B, x, y. Ұзындығы <span class="math-inline" data-tex="T"></span> болатын тізбек A немесе B-ден басталады, одан кейін <span class="math-inline" data-tex="T-1"></span> кездейсоқ x және y келеді. Соңғы тактіде желі бірінші токенді атауы керек. Кездейсоқ болжаса, ол жағдайлардың жартысында дұрыс айтады, ондағы қате <span class="math-inline" data-tex="\ln 2 = 0{,}693"></span>.
</p>

<p>
  Желілердің өлшемі бірдей, <span class="math-inline" data-tex="H = 8"></span>: бір RNN және үш LSTM. LSTM-дердің айырмасы тек ұмыту қақпасының бастапқы ығысуында: <span class="math-inline" data-tex="b_f = 1"></span>, <span class="math-inline" data-tex="3"></span> және <span class="math-inline" data-tex="5"></span> (мұның не үшін керегін 6-бөлім түсіндіреді). Оқыту бірдей: қадамы 0,01 Adam, батч 64, 3000 қадам, градиентке 1 нормасы бойынша клиппинг. Әр ұзындыққа бастапқы салмақтары әртүрлі бес іске қосу жасалды. 2000 жаңа тізбектегі дәлдік 95 %-дан жоғары болса, іске қосуды сәтті деп санаймыз; іс жүзінде ол әрдайым дерлік не 100 %, не 50 % шамасында.
</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>сәтті іске қосулар</th><th><span class="math-inline" data-tex="T = 10"></span></th><th><span class="math-inline" data-tex="T = 20"></span></th><th><span class="math-inline" data-tex="T = 30"></span></th><th><span class="math-inline" data-tex="T = 50"></span></th><th><span class="math-inline" data-tex="T = 100"></span></th></tr>
  <tr><td>RNN</td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 0</td><td>5-тен 1</td></tr>
  <tr><td>LSTM, <span class="math-inline" data-tex="b_f = 1"></span></td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 1</td><td>5-тен 0</td><td>5-тен 0</td></tr>
  <tr><td>LSTM, <span class="math-inline" data-tex="b_f = 3"></span></td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 1</td></tr>
  <tr><td>LSTM, <span class="math-inline" data-tex="b_f = 5"></span></td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 5</td><td>5-тен 2</td></tr>
</table></div>

<p>
  20 тактіге дейін есепті бәрі шешеді. 30 тактіде RNN әлі шеше алады, ал ығысуы 1 болатын LSTM 5 іске қосудың 1-інде ғана шешеді: баптаусыз қақпалардың еш көмегі жоқ. 50 тактіде RNN бірде-бір іске қосуда үйренбейді, ығысуы 3 және 5 болатын LSTM бесеуінде де үйренеді. 100 тактіде ешқайсысы сенімді үйренбейді: 3000 қадамда RNN есепті 5 іске қосудың 1-інде, ығысуы 1, 3 және 5 болатын LSTM 0, 1 және 2 іске қосуда шешеді; 8000 қадамда RNN оны 2 іске қосуда, ығысуы 3 болатын LSTM да 2 іске қосуда шешеді. Жад сызығы инициализация кезіндегі градиенттің өшуін жояды, бірақ мұндай қашықтықта бұл жеткіліксіз. Әрі қарай не жетпейтінін (көбірек қадам ба, үлкенірек <span class="math-inline" data-tex="H"></span> ме, басқа гиперпараметрлер ме) бұл тәжірибе көрсетпейді.
</p>

<p>
  Төменде ұзындық 50 болғандағы бірінші іске қосудың оқыту қисықтары берілген. RNN бүкіл тәжірибе бойы <span class="math-inline" data-tex="\ln 2"></span> сызығында тұрады: ол жауап пен бірінші токеннің байланысын таппаған. Ығысуы 3 болатын LSTM 1150-қадамның маңында күрт төмендеп, нөлге жақындайды.
</p>

<figure class="lstm-chart"><svg viewBox="0 0 680 420" role="img" aria-label="Ұзындығы 50 жад есебіндегі RNN мен LSTM-нің оқыту қисықтары"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><text x="62" y="364" text-anchor="end" class="ls-tick">0,0</text><line x1="70" y1="280" x2="650" y2="280" class="ls-grid"/><text x="62" y="284" text-anchor="end" class="ls-tick">0,2</text><line x1="70" y1="200" x2="650" y2="200" class="ls-grid"/><text x="62" y="204" text-anchor="end" class="ls-tick">0,4</text><line x1="70" y1="120" x2="650" y2="120" class="ls-grid"/><text x="62" y="124" text-anchor="end" class="ls-tick">0,6</text><line x1="70" y1="40" x2="650" y2="40" class="ls-grid"/><text x="62" y="44" text-anchor="end" class="ls-tick">0,8</text><text x="70" y="380" text-anchor="middle" class="ls-tick">0</text><text x="166.67" y="380" text-anchor="middle" class="ls-tick">500</text><text x="263.33" y="380" text-anchor="middle" class="ls-tick">1000</text><text x="360" y="380" text-anchor="middle" class="ls-tick">1500</text><text x="456.67" y="380" text-anchor="middle" class="ls-tick">2000</text><text x="553.33" y="380" text-anchor="middle" class="ls-tick">2500</text><text x="650" y="380" text-anchor="middle" class="ls-tick">3000</text><line x1="70" y1="82.74" x2="650" y2="82.74" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="6 5"/><text x="646" y="74.74" text-anchor="end" class="ls-tick">ln 2 = 0,693: кездейсоқ болжау</text><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="70" y1="40" x2="70" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">оқыту қадамы</text><text x="70" y="26" class="ls-cap">батчтағы қате, T = 50</text><path d="M70 84.78 L74.83 84.89 L79.67 83.89 L84.5 83.18 L89.33 83.08 L94.17 83.43 L99 83.19 L103.83 83.7 L108.67 83.51 L113.5 83.02 L118.33 83.35 L123.17 83.58 L128 83.92 L132.83 83.33 L137.67 83.25 L142.5 83.03 L147.33 83.23 L152.17 83.33 L157 83.51 L161.83 83.55 L166.67 82.66 L171.5 82.48 L176.33 82.59 L181.17 82.95 L186 83.12 L190.83 83.94 L195.67 84.17 L200.5 83.48 L205.33 82.46 L210.17 81.93 L215 81.44 L219.83 81.27 L224.67 81.71 L229.5 81.67 L234.33 81.55 L239.17 81.94 L244 82.48 L248.83 82.42 L253.67 81.98 L258.5 81.66 L263.33 82.08 L268.17 82.18 L273 83.26 L277.83 83.56 L282.67 83.19 L287.5 83.08 L292.33 82.65 L297.17 82.94 L302 82.2 L306.83 82.34 L311.67 82.23 L316.5 81.88 L321.33 82.55 L326.17 82.71 L331 82.8 L335.83 82.86 L340.67 82.73 L345.5 81.95 L350.33 82.17 L355.17 81.94 L360 82.28 L364.83 82.7 L369.67 82.71 L374.5 82.88 L379.33 82.73 L384.17 82.96 L389 82.53 L393.83 82.27 L398.67 81.89 L403.5 81.84 L408.33 82.18 L413.17 82.97 L418 83.58 L422.83 83.47 L427.67 83.16 L432.5 82.65 L437.33 82.23 L442.17 82.76 L447 83.06 L451.83 82.88 L456.67 83.47 L461.5 83.08 L466.33 83.77 L471.17 83.76 L476 83.11 L480.83 82.47 L485.67 81.83 L490.5 81.94 L495.33 82.57 L500.17 83.17 L505 83.21 L509.83 83.18 L514.67 82.56 L519.5 81.85 L524.33 81.8 L529.17 81.74 L534 81.95 L538.83 82.52 L543.67 82.47 L548.5 82.72 L553.33 83.37 L558.17 83.09 L563 83 L567.83 82.9 L572.67 82.09 L577.5 82.68 L582.33 82.65 L587.17 82.65 L592 82.69 L596.83 82.33 L601.67 82.21 L606.5 82.22 L611.33 82.4 L616.17 82.05 L621 82.85 L625.83 83.2 L630.67 82.96 L635.5 83.2 L640.33 82.05 L645.17 81.8" fill="none" stroke="#C30B0A" stroke-width="3" stroke-linejoin="round"/><path d="M70 67.23 L74.83 76.44 L79.67 78.96 L84.5 79.67 L89.33 84.45 L94.17 84.53 L99 84.14 L103.83 84.56 L108.67 83.78 L113.5 83.41 L118.33 83.62 L123.17 83.74 L128 84.17 L132.83 83.72 L137.67 83.27 L142.5 82.98 L147.33 83.13 L152.17 83.19 L157 83.62 L161.83 83.81 L166.67 82.9 L171.5 82.65 L176.33 82.46 L181.17 82.38 L186 82.67 L190.83 83.2 L195.67 83.25 L200.5 83.07 L205.33 82.25 L210.17 81.96 L215 81.77 L219.83 81.61 L224.67 82.06 L229.5 82.07 L234.33 82.07 L239.17 82.25 L244 82.61 L248.83 82.55 L253.67 82.41 L258.5 82.42 L263.33 82.66 L268.17 82.97 L273 83.68 L277.83 83.73 L282.67 83.48 L287.5 83.08 L292.33 82.63 L297.17 82.79 L302 82.26 L306.83 82.15 L311.67 82.16 L316.5 81.9 L321.33 82.35 L326.17 82.59 L331 82.7 L335.83 82.78 L340.67 82.68 L345.5 82.52 L350.33 82.64 L355.17 82.68 L360 82.98 L364.83 83.09 L369.67 83.1 L374.5 83.03 L379.33 82.87 L384.17 82.95 L389 82.48 L393.83 82.24 L398.67 81.81 L403.5 81.74 L408.33 82.1 L413.17 82.82 L418 83.5 L422.83 83.06 L427.67 83.03 L432.5 82.52 L437.33 82.22 L442.17 83.16 L447 83.17 L451.83 83.19 L456.67 83.55 L461.5 83.18 L466.33 83.79 L471.17 83.67 L476 83.23 L480.83 82.82 L485.67 81.99 L490.5 82.04 L495.33 82.6 L500.17 82.91 L505 83.11 L509.83 83.23 L514.67 82.78 L519.5 82.43 L524.33 82.46 L529.17 82.23 L534 82.19 L538.83 82.41 L543.67 82.35 L548.5 82.58 L553.33 83.23 L558.17 83.47 L563 83.49 L567.83 83.39 L572.67 82.66 L577.5 82.71 L582.33 82.63 L587.17 82.69 L592 82.72 L596.83 82.39 L601.67 82.31 L606.5 82.37 L611.33 82.5 L616.17 82.3 L621 82.62 L625.83 82.52 L630.67 82.17 L635.5 82.47 L640.33 82.28 L645.17 82.4" fill="none" stroke="#8FB3DC" stroke-width="3" stroke-linejoin="round"/><path d="M70 71.15 L74.83 78.3 L79.67 80.03 L84.5 80.16 L89.33 83.71 L94.17 83.43 L99 81.84 L103.83 82.51 L108.67 82.51 L113.5 82.37 L118.33 83.51 L123.17 83.78 L128 83.67 L132.83 83.25 L137.67 83.01 L142.5 82.65 L147.33 82.56 L152.17 82.64 L157 82.99 L161.83 82.96 L166.67 82.38 L171.5 81.62 L176.33 82.04 L181.17 82.63 L186 82.61 L190.83 84.03 L195.67 84.05 L200.5 83.27 L205.33 82.07 L210.17 81.55 L215 81.05 L219.83 80.76 L224.67 81.52 L229.5 81.39 L234.33 81.12 L239.17 81.64 L244 82.4 L248.83 82.41 L253.67 81.57 L258.5 81.1 L263.33 81.51 L268.17 81.44 L273 83.31 L277.83 83.71 L282.67 83.15 L287.5 109.58 L292.33 177.82 L297.17 246.98 L302 316.17 L306.83 359.06 L311.67 359.51 L316.5 359.61 L321.33 359.64 L326.17 359.68 L331 359.72 L335.83 359.75 L340.67 359.77 L345.5 359.79 L350.33 359.81 L355.17 359.83 L360 359.85 L364.83 359.86 L369.67 359.87 L374.5 359.87 L379.33 359.88 L384.17 359.88 L389 359.9 L393.83 359.9 L398.67 359.91 L403.5 359.91 L408.33 359.91 L413.17 359.92 L418 359.92 L422.83 359.92 L427.67 359.93 L432.5 359.93 L437.33 359.94 L442.17 359.94 L447 359.94 L451.83 359.94 L456.67 359.94 L461.5 359.95 L466.33 359.95 L471.17 359.95 L476 359.95 L480.83 359.95 L485.67 359.96 L490.5 359.96 L495.33 359.96 L500.17 359.96 L505 359.96 L509.83 359.96 L514.67 359.96 L519.5 359.97 L524.33 359.97 L529.17 359.97 L534 359.97 L538.83 359.97 L543.67 359.97 L548.5 359.97 L553.33 359.97 L558.17 359.97 L563 359.97 L567.83 359.97 L572.67 359.97 L577.5 359.97 L582.33 359.98 L587.17 359.98 L592 359.98 L596.83 359.98 L601.67 359.98 L606.5 359.98 L611.33 359.98 L616.17 359.98 L621 359.98 L625.83 359.98 L630.67 359.98 L635.5 359.98 L640.33 359.98 L645.17 359.98" fill="none" stroke="#3576C0" stroke-width="3" stroke-linejoin="round"/><rect x="430" y="220" width="22" height="5" fill="#C30B0A"/><foreignObject x="460" y="212" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>RNN</span></div></foreignObject><rect x="430" y="246" width="22" height="5" fill="#8FB3DC"/><foreignObject x="460" y="238" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=1"></span></span></div></foreignObject><rect x="430" y="272" width="22" height="5" fill="#3576C0"/><foreignObject x="460" y="264" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=3"></span></span></div></foreignObject></svg></figure>

<p>
  Мұның себебін градиент көбейткіші көрсетеді. RNN-де бір тактідегі көбейткіш шамамен <span class="math-inline" data-tex="\gamma"></span>, яғни якобиан нормасына тең, ал LSTM жадында ол ұмыту қақпасының <span class="math-inline" data-tex="f"></span> мәніне тең. Екеуін де жылжытып көріңіз. <span class="math-inline" data-tex="\gamma = 0{,}9"></span> болғанда сигналдың 1 %-ы 44 тактіден кейін қалады, <span class="math-inline" data-tex="f = 0{,}95"></span> болғанда 90, <span class="math-inline" data-tex="f = 0{,}99"></span> болғанда 459 тактіден кейін. Бұл сандар әртүрлі жолмен шығады: <span class="math-inline" data-tex="\gamma"></span> салмақтар мен күйлерден құралады, оны тікелей басқару мүмкін емес, ал <span class="math-inline" data-tex="f"></span> мәнін бөлек оқытылатын қабат есептейді, сондықтан желі оны тек есте сақтау керек жерде бірге жақын қоя алады.
</p>

<div class="slider-stage" id="decayLive">
<div class="slider-grid">
<div class="stage-figure">
<svg id="dlSvg" viewBox="0 0 680 420" role="img" aria-label="k тактіден кейінгі градиент көбейткіші: RNN-де және LSTM-нің жад сызығы бойымен"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><foreignObject x="22" y="348" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-6}"></div></foreignObject><line x1="70" y1="320" x2="650" y2="320" class="ls-grid"/><foreignObject x="22" y="308" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-5}"></div></foreignObject><line x1="70" y1="280" x2="650" y2="280" class="ls-grid"/><foreignObject x="22" y="268" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-4}"></div></foreignObject><line x1="70" y1="240" x2="650" y2="240" class="ls-grid"/><foreignObject x="22" y="228" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-3}"></div></foreignObject><line x1="70" y1="200" x2="650" y2="200" class="ls-grid"/><foreignObject x="22" y="188" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-2}"></div></foreignObject><line x1="70" y1="160" x2="650" y2="160" class="ls-grid"/><foreignObject x="22" y="148" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-1}"></div></foreignObject><line x1="70" y1="120" x2="650" y2="120" class="ls-grid"/><foreignObject x="22" y="108" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="1"></div></foreignObject><line x1="70" y1="80" x2="650" y2="80" class="ls-grid"/><foreignObject x="22" y="68" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10"></div></foreignObject><line x1="70" y1="40" x2="650" y2="40" class="ls-grid"/><foreignObject x="22" y="28" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{2}"></div></foreignObject><text x="70" y="380" text-anchor="middle" class="ls-tick">0</text><text x="186" y="380" text-anchor="middle" class="ls-tick">20</text><text x="302" y="380" text-anchor="middle" class="ls-tick">40</text><text x="418" y="380" text-anchor="middle" class="ls-tick">60</text><text x="534" y="380" text-anchor="middle" class="ls-tick">80</text><text x="650" y="380" text-anchor="middle" class="ls-tick">100</text><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="70" y1="40" x2="70" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">артқа қарай такт саны, k</text><text x="70" y="26" text-anchor="start" class="ls-cap">градиент неше есе өзгерді</text><path id="dlR" fill="none" stroke="#C30B0A" stroke-width="3.5" stroke-linecap="round"/><path id="dlB" fill="none" stroke="#3576C0" stroke-width="3.5" stroke-linecap="round"/><foreignObject x="480" y="53" width="180" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#A30908;font-weight:800"><span>RNN: <span data-tex="\gamma^k"></span></span></div></foreignObject><foreignObject x="480" y="79" width="180" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#2A5E9B;font-weight:800"><span>LSTM жады: <span data-tex="f^k"></span></span></div></foreignObject></svg>
</div>
<div class="slider-panel">
<label class="range-label" for="dlG">RNN тактісінің күшейтуі, <span style="text-transform:none">γ</span></label>
<input id="dlG" type="range" min="0.5" max="1.1" step="0.01" value="0.9">
<div id="dlGv" class="live-number small" style="color:#C30B0A">0,90</div>
<div id="dlGk" class="live-caption"></div>
<label class="range-label" for="dlF">ұмыту қақпасы, <span style="text-transform:none">f</span></label>
<input id="dlF" type="range" min="0.5" max="0.999" step="0.001" value="0.95">
<div id="dlFv" class="live-number small">0,950</div>
<div id="dlFk" class="live-caption"></div>
</div>
</div>
</div>
<p class="stage-hint">Қызыл қисық RNN-дегі, көк қисық LSTM-нің жад сызығы бойымен градиент көбейткішін көрсетеді. Шкала логарифмдік: әр торкөз он есеге сәйкес.</p>
<script>
(function () {
  var g = document.getElementById('dlG'), fr = document.getElementById('dlF');
  if (!g) return;
  function X(k) { return 70 + k / 100 * 580; }
  function Y(v) { var e = Math.log10(v); e = Math.max(-6.3, Math.min(2.3, e)); return 360 - (e + 6) / 8 * 320; }
  function curve(q) { var d = ''; for (var k = 0; k <= 100; k++) { var v = Math.pow(q, k); d += (k ? 'L' : 'M') + X(k).toFixed(1) + ' ' + Y(v).toFixed(1) + ' '; if (v < 1e-6 || v > 200) break; } return d; }
  function steps(q) { if (q >= 1) return Infinity; return Math.ceil(Math.log(0.01) / Math.log(q)); }
  function fmt(v, d) { return v.toFixed(d).replace('.', ','); }
  function say(n) { if (!isFinite(n)) return 'өшпейді: γ ≥ 1 болғанда градиент өседі немесе орнында тұрады'; return 'сигналдың 1 %-ы қалатын уақыт: <b>' + n + '</b> ' + (n % 10 === 1 && n % 100 !== 11 ? 'такт' : (n % 10 >= 2 && n % 10 <= 4 && (n % 100 < 12 || n % 100 > 14) ? 'такт' : 'такт')); }
  function draw() {
    var a = +g.value, b = +fr.value;
    document.getElementById('dlR').setAttribute('d', curve(a));
    document.getElementById('dlB').setAttribute('d', curve(b));
    document.getElementById('dlGv').textContent = fmt(a, 2);
    document.getElementById('dlFv').textContent = fmt(b, 3);
    document.getElementById('dlGk').innerHTML = a > 1 ? '100 тактіде <b>' + Math.round(Math.pow(a, 100)) + '</b> есе өседі: бұл жарылыс' : say(steps(a));
    document.getElementById('dlFk').innerHTML = say(steps(b));
  }
  g.addEventListener('input', draw); fr.addEventListener('input', draw); draw();
})();
</script>

## 2-бөлім. Екінші сызық: қосу арқылы жаңаратын жад

<p>
  RNN ұяшығынан LSTM-ді бір-бір бөлшектен құрастырамыз. Әр бөлшек алдыңғы нұсқаның нақты бір мәселесін шешеді.
</p>

<div class="stage" id="stageMorph" tabindex="0">
  <div class="stage-figure">
<svg id="lsM" viewBox="0 0 960 404" role="img" aria-label="RNN ұяшығынан LSTM ұяшығына көшу: жад сызығы мен үш қақпа"><style>#lsM { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsM-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsM-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsM-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsM-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsM-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="cell"><rect x="130" y="24" width="600" height="330" rx="18" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="148" y="344" font-size="12.5" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">ҰЯШЫҚ, t ТАКТІСІ</text></g>
<g data-key="cline"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="4.5" marker-end="url(#lsM-b)" stroke-linejoin="round"/><foreignObject x="27" y="17" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_{t-1}"></div></foreignObject><foreignObject x="856" y="17" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_t"></div></foreignObject></g>
<g data-key="hin"><path d="M 24 300 L 598 300" fill="none" stroke="#5E5850" stroke-width="2.6" stroke-linejoin="round"/><path d="M 180 388 L 180 307" fill="none" stroke="#5E5850" stroke-width="2.6" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="180" cy="300" r="5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><foreignObject x="27" y="261" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="h_{t-1}"></div></foreignObject><foreignObject x="130" y="363" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="x_t"></div></foreignObject><path d="M 255 300 L 255 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="255" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 368 300 L 368 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="368" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 478 300 L 478 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="478" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 598 300 L 598 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="598" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/></g>
<g data-key="forget"><rect x="207" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="225" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="220" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 255 191.0 L 255 77" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><circle cx="255" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="255" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="cand"><rect x="430" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="448" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="443" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\tanh"></div></foreignObject><path d="M 478 191.0 L 478 159" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><path d="M 478 123 L 478 77" fill="none" stroke="#3576C0" stroke-width="2.8" marker-end="url(#lsM-b)" stroke-linejoin="round"/></g>
<g data-key="input"><rect x="320" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="338" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="333" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 368 191.0 L 368 140 L 459 140" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><circle cx="478" cy="140" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="146" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="plus"><circle cx="478" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">+</text></g>
<g data-key="tanhc"><path d="M 672 58 L 672 121" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsM-b)" stroke-linejoin="round"/><rect x="636" y="122" width="72" height="36" rx="18" fill="#F0F6FC" stroke="#3576C0" stroke-width="2.2"/><text x="672" y="146" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">tanh</text><path d="M 672 158 L 672 203" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsM-b)" stroke-linejoin="round"/></g>
<g data-key="ogate"><rect x="550" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="568" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="563" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 646.0 222 L 653 222" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><circle cx="672" cy="222" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="672" y="228" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="hout"><path d="M 672 239 L 672 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsM-n)" stroke-linejoin="round"/><path d="M 852 332 L 852 196" fill="none" stroke="#73B222" stroke-width="2.6" marker-end="url(#lsM-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="yout"><rect x="752" y="104" width="184" height="90" rx="12" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><text x="844" y="136" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">шығыс қабаты</text><text x="844" y="158" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">және softmax</text><foreignObject x="814" y="167" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C" data-tex="\hat y_t"></div></foreignObject></g>
<g data-key="rnnpath" data-only="1"><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsM-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="redpath" data-only="1"><path d="M 24 300 L 478 300 L 478 255.0" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><foreignObject x="548" y="369" width="380" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#A30908;font-weight:700"><span>әр такт: <span data-tex="W_{hh}"></span>-ге көбейту және tanh</span></div></foreignObject></g>
<g data-key="cpath" data-only="1"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="10" stroke-linejoin="round"/><text x="480" y="102" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">бұл сызықта салмақ матрицасы жоқ</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cell hin cand rnnpath" data-focus="cand">
      <div class="step-kicker">1-қадам · RNN ұяшығы</div>
      <h4>Кәдімгі RNN ұяшығынан бастаймыз</h4>
      <div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right)"></div><p>RNN ұяшығын кейін LSTM сызылатын орналасумен салайық. <span class="math-inline" data-tex="g"></span> блогы бүкіл ескі ұяшықты білдіреді: кіріс пен жадты жалғау, матрицаларға көбейту және <span class="math-inline" data-tex="\tanh"></span>. Оның нәтижесі жаңа <span class="math-inline" data-tex="h_t"></span> күйіне айналады. Қалған бөлшектер әзірге бозғылт: оларды бір-бірлеп қосамыз.</p>
    </div>
    <div class="step-panel" data-on="cell hin cand rnnpath redpath" data-focus="redpath">
      <div class="step-kicker">2-қадам · градиент қай жерде жоғалады</div>
      <h4>Жад жолы матрица арқылы өтеді</h4>
      <div class="math-display" data-tex="dh_{t-1}=\left(dh_t\odot\left(1-h_t^2\right)\right)W_{hh}^{\top}"></div><p>Қызыл жол жадтың тактіден тактіге қалай өтетінін көрсетеді. <span class="math-inline" data-tex="h_{t-1}"></span> күйі жалғауға кіреді, <span class="math-inline" data-tex="W_{hh}"></span> матрицасына көбейтіледі, <span class="math-inline" data-tex="\tanh"></span> арқылы өтіп, <span class="math-inline" data-tex="h_t"></span> болады. Кері өтуде градиент сол жолмен жүреді: әр тактіде ол <span class="math-inline" data-tex="W_{hh}^{\top}"></span> матрицасына және <span class="math-inline" data-tex="1-h^2"></span> мәніне көбейтіледі. Бұл көбейткіштер әдетте бірден кіші, сондықтан 20–30 тактіде сигнал миллиондаған есе төмендейді (RNN туралы мақаланың 5-бөлімі).</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout" data-focus="cline plus">
      <div class="step-kicker">3-қадам · екінші сызық</div>
      <h4>Қосу арқылы жаңаратын жадты енгіземіз</h4>
      <div class="math-display" data-tex="\begin{gathered}c_t=c_{t-1}+g_t,\qquad h_t=\tanh(c_t)\\g_t=\tanh\left(x_tW_{xg}+h_{t-1}W_{hg}+b_g\right)\end{gathered}"></div><p>Ұяшық арқылы екінші сызық жүргіземіз: бұл ұзындығы сондай <span class="math-inline" data-tex="H"></span> болатын <span class="math-inline" data-tex="c_t"></span> векторы. Ұяшық оны қайта жазбайды, оған ескі ұяшықтың нәтижесін қосады: <span class="math-inline" data-tex="c_t = c_{t-1} + g_t"></span>. Қосындының <span class="math-inline" data-tex="c_{t-1}"></span> бойынша туындысы бірге тең, сондықтан градиент бұл сызықпен артқа әлсіремей өтеді. Сыртқа әзірге <span class="math-inline" data-tex="h_t = \tanh(c_t)"></span> шығарамыз.</p><p>Мұндай жадтың кемшілігі бар: ол тек жинала береді. Жүз тактіден кейін <span class="math-inline" data-tex="c"></span> ішінде жүз вектордың қосындысы жатады, ал ескісін өшіретін ештеңе жоқ.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget" data-focus="forget">
      <div class="step-kicker">4-қадам · ұмыту қақпасы</div>
      <h4>Жадтың әр координатасын әлсіретуге болады</h4>
      <div class="math-display" data-tex="\begin{gathered}c_t=f_t\odot c_{t-1}+g_t\\f_t=\sigma\left(x_tW_{xf}+h_{t-1}W_{hf}+b_f\right)\end{gathered}"></div><p>Қосудың алдында ескі жадты <span class="math-inline" data-tex="f_t"></span> векторына элемент бойынша көбейтеміз. Оны сигмоидасы бар шағын бөлек қабат есептейді, сондықтан <span class="math-inline" data-tex="f_t"></span> векторының әр координатасы 0 мен 1 арасында жатады. Бір жад координатасын сол күйінде қалдырады, нөл өшіреді, 0,5 екі есе әлсіретеді. Қабат ағымдағы токен мен алдыңғы шығысты көреді, сондықтан «нені ұмыту керек» деген шешім контекске тәуелді.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input" data-focus="input">
      <div class="step-kicker">5-қадам · кіріс қақпасы</div>
      <h4>Жазу да мөлшерленеді</h4>
      <div class="math-display" data-tex="\begin{gathered}c_t=f_t\odot c_{t-1}+i_t\odot g_t\\i_t=\sigma\left(x_tW_{xi}+h_{t-1}W_{hi}+b_i\right)\end{gathered}"></div><p><span class="math-inline" data-tex="g_t"></span> үміткері <em>нені</em> жазу керегін шешеді: бұл мәндері −1 мен 1 аралығындағы вектор. Екінші сигмоидалы қабат <span class="math-inline" data-tex="i_t"></span> оның <em>қаншасын</em> әр координатаға жазу керегін шешеді. Жадқа осы екеуінің <span class="math-inline" data-tex="i_t \odot g_t"></span> көбейтіндісі қосылады. <span class="math-inline" data-tex="i_t \approx 0"></span> болса, токен жадты мүлде өзгертпейді, мысалы, ол өткізіп жіберу керек шу болғанда.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input ogate" data-focus="ogate tanhc">
      <div class="step-kicker">6-қадам · шығыс қақпасы</div>
      <h4>Сыртқа бүкіл жад шықпайды</h4>
      <div class="math-display" data-tex="\begin{gathered}h_t=o_t\odot\tanh(c_t)\\o_t=\sigma\left(x_tW_{xo}+h_{t-1}W_{ho}+b_o\right)\end{gathered}"></div><p>Үшінші <span class="math-inline" data-tex="o_t"></span> қақпасы <span class="math-inline" data-tex="\tanh(c_t)"></span> мәніне көбейтіледі. <span class="math-inline" data-tex="\tanh"></span> жад мәндерін <span class="math-inline" data-tex="(-1;\,1)"></span> аралығына қайтарады: <span class="math-inline" data-tex="c_t"></span> өзі ештеңемен шектелмеген, ол 3-ке де, −5-ке де жетуі мүмкін. Ал <span class="math-inline" data-tex="o_t"></span> дәл қазір шығыс қабатына және келесі тактіге жадтың қай координаталары керек екенін таңдайды. Жад тек 40 токеннен кейін керек болатын белгіні сақтап, сол уақытқа дейін оны сыртқа шығармауы мүмкін.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input ogate yout" data-focus="hout cline">
      <div class="step-kicker">7-қадам · толық ұяшық</div>
      <h4>Келесі тактіге екі вектор өтеді</h4>
      <div class="math-display" data-tex="(c_{t-1},\,h_{t-1},\,x_t)\;\longrightarrow\;(c_t,\,h_t),\qquad z_t=h_tW_{hy}+b_y"></div><p>Ұяшық құрастырылды: төрт қабат (үш қақпа және үміткер) бірдей <span class="math-inline" data-tex="[x_t, h_{t-1}]"></span> кірісіне қарайды, ал элемент бойынша екі көбейту мен бір қосу олардың нәтижелерін біріктіреді. Тактілер арасында <span class="math-inline" data-tex="c_t"></span> мен <span class="math-inline" data-tex="h_t"></span> беріледі. Шығыс қабаты, softmax және кросс-энтропия RNN-дегідей қалады: олар тек <span class="math-inline" data-tex="h_t"></span> мәніне қарайды.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input ogate yout cpath" data-focus="cline">
      <div class="step-kicker">8-қадам · мұның бәрі не үшін</div>
      <h4>Жад бойынша градиент тек <span class="math-inline" data-tex="f"></span> мәніне көбейтіледі</h4>
      <div class="math-display" data-tex="c_t=f_t\odot c_{t-1}+\ldots\quad\Rightarrow\quad dc_{t-1}=dc_t\odot f_t+\ldots"></div><p>Жоғарғы сызық бойымен кері жолға қарайық. <span class="math-inline" data-tex="c_t = f_t \odot c_{t-1} + i_t\odot g_t"></span> формуласынан <span class="math-inline" data-tex="c_{t-1}"></span> бойынша градиенттің <span class="math-inline" data-tex="dc_t \odot f_t"></span> қосылғышын алатыны шығады. Бұл жолда салмақ матрицасы да, <span class="math-inline" data-tex="\tanh"></span> туындысы да жоқ. Желі керек координатада <span class="math-inline" data-tex="f_t \approx 1"></span> ұстауды үйренсе, градиент тізбектің басына шығынсыз дерлік жетеді. Формуладағы көп нүкте қақпалар мен <span class="math-inline" data-tex="h"></span> арқылы өтетін жолдарды білдіреді; олар RNN-дегідей өшеді, бірақ бұл жол сақталады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көрініс фокуста тұрғанда қадамдарды батырмалармен немесе пернетақтадағы ← → пернелерімен ауыстырыңыз.</p>

<p>
  Бүкіл ұяшық алты жолда. Төрт қабаттың бәрі бірдей <span class="math-inline" data-tex="x_t"></span> кірісін және алдыңғы <span class="math-inline" data-tex="h_{t-1}"></span> шығысын алады. Әрқайсысының өз матрицалары, яғни өлшемі <span class="math-inline" data-tex="[E\times H]"></span> болатын <span class="math-inline" data-tex="W_{x\cdot}"></span> мен өлшемі <span class="math-inline" data-tex="[H\times H]"></span> болатын <span class="math-inline" data-tex="W_{h\cdot}"></span>, және өз ығысуы бар.
</p>

<div class="math-display" data-tex="\begin{aligned}
f_t&=\sigma\left(x_tW_{xf}+h_{t-1}W_{hf}+b_f\right)&&\text{ұмыту қақпасы}\\
i_t&=\sigma\left(x_tW_{xi}+h_{t-1}W_{hi}+b_i\right)&&\text{кіріс қақпасы}\\
g_t&=\tanh\left(x_tW_{xg}+h_{t-1}W_{hg}+b_g\right)&&\text{үміткер}\\
o_t&=\sigma\left(x_tW_{xo}+h_{t-1}W_{ho}+b_o\right)&&\text{шығыс қақпасы}\\
c_t&=f_t\odot c_{t-1}+i_t\odot g_t&&\text{жад}\\
h_t&=o_t\odot\tanh(c_t)&&\text{шығыс}
\end{aligned}"></div>

<div class="lstm-table"><table class="shape-table">
  <tr><th>белгілеу</th><th>бұл не</th><th>аралық</th><th>пішін</th></tr>
  <tr><td><span class="math-inline" data-tex="f_t, i_t, o_t"></span></td><td>қақпа: өткізілетін үлес</td><td><span class="math-inline" data-tex="(0;\,1)"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="g_t"></span></td><td>жазуға үміткер, бұрынғы RNN ұяшығы</td><td><span class="math-inline" data-tex="(-1;\,1)"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="c_t"></span></td><td>жад (cell state), тек ұяшықтар арасында</td><td>шектелмеген</td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="h_t"></span></td><td>шығыс: шығыс қабатына, келесі тактіге</td><td><span class="math-inline" data-tex="(-1;\,1)"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\odot"></span></td><td>элемент бойынша көбейтінді</td><td></td><td></td></tr>
</table></div>

<div class="callout-blue">
  <strong>Белгілеулер туралы.</strong> Векторлар жолмен жазылған, салмақтар оң жақтан көбейтіледі: <span class="math-inline" data-tex="x_tW_{xf}"></span>, RNN туралы мақаладағыдай. Әдебиетте көбіне бағандар мен <span class="math-inline" data-tex="W_f[h_{t-1}, x_t]"></span> жазылады: бұл сол формула, тек транспонирленген. Үміткерді онда <span class="math-inline" data-tex="\tilde c_t"></span> деп белгілейді; біз PyTorch-тағыдай <span class="math-inline" data-tex="g_t"></span> деп жазамыз.
</div>

## 3-бөлім. Қақпалар бір-бірден: бірінші такт сандармен

<p>
  Қақпа шығысында сигмоидасы бар кәдімгі толық байланысқан қабат сияқты құрылған. Қабатты қақпаға айналдыратын сигмоида: оның мәндері 0 мен 1 арасында жатады, оларды өткізу керек үлес деп түсінуге болады.
</p>

<div class="callout-blue">
<p><strong>Анықтама: сигмоида</strong></p>
<p>
  <span class="math-inline" data-tex="\sigma(a) = \dfrac{1}{1+e^{-a}}"></span>. <span class="math-inline" data-tex="a = 0"></span> болғанда <span class="math-inline" data-tex="1/2"></span> шығады. <span class="math-inline" data-tex="a"></span> үлкен оң сан болғанда <span class="math-inline" data-tex="e^{-a}"></span> қосылғышы нөлге жуық, сонда <span class="math-inline" data-tex="\sigma \to 1"></span>; үлкен теріс сан болғанда <span class="math-inline" data-tex="e^{-a}"></span> өте үлкен, сонда <span class="math-inline" data-tex="\sigma \to 0"></span>. Сондықтан сигмоиданың шығысы әрдайым 0 мен 1 арасында жатады және үлес рөліне жарайды: қаншасын өткізу керек. Туындысы мәннің өзі арқылы өрнектеледі: <span class="math-inline" data-tex="\sigma'(a) = \sigma(a)\,(1-\sigma(a))"></span>. Ол <span class="math-inline" data-tex="0{,}25"></span> мәнінен аспайды: бұл <span class="math-inline" data-tex="a = 0"></span> болғандағы максимум.
</p>
</div>

<p>
  Предактивацияны жылжытып көріңіз. Жасыл қисық қақпаның мәнін, сары қисық туындыны көрсетеді. Туынды кері өтуде керек болады: қақпа арқылы өткен градиент <span class="math-inline" data-tex="\sigma(1-\sigma)"></span> мәніне көбейтіледі, қақпа 0-ге немесе 1-ге неғұрлым жақын болса, бұл көбейткіш соғұрлым кіші.
</p>

<div class="slider-stage" id="sigStage">
<div class="slider-grid">
<div class="stage-figure">
<svg id="sgSvg" viewBox="0 0 680 420" role="img" aria-label="Сигмоида және оның туындысы"><line x1="70" y1="60" x2="650" y2="60" class="ls-grid"/><text x="62" y="64" text-anchor="end" class="ls-tick">1</text><line x1="70" y1="210" x2="650" y2="210" class="ls-grid"/><text x="62" y="214" text-anchor="end" class="ls-tick">0,5</text><line x1="70" y1="285" x2="650" y2="285" class="ls-grid"/><text x="62" y="289" text-anchor="end" class="ls-tick">0,25</text><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><text x="62" y="364" text-anchor="end" class="ls-tick">0</text><text x="70" y="380" text-anchor="middle" class="ls-tick">-6</text><text x="215" y="380" text-anchor="middle" class="ls-tick">-3</text><text x="360" y="380" text-anchor="middle" class="ls-tick">0</text><text x="505" y="380" text-anchor="middle" class="ls-tick">3</text><text x="650" y="380" text-anchor="middle" class="ls-tick">6</text><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="360" y1="40" x2="360" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">предактивация a</text><path id="sgC" fill="none" stroke="#73B222" stroke-width="4" stroke-linecap="round"/><path id="sgD" fill="none" stroke="#C29E08" stroke-width="3.5" stroke-dasharray="9 5" stroke-linecap="round"/><line id="sgGuide" stroke="#3576C0" stroke-width="2" stroke-dasharray="5 5"/><circle id="sgDot" r="9" fill="#3576C0" stroke="#fff" stroke-width="3"/><circle id="sgDotD" r="7" fill="#C29E08" stroke="#fff" stroke-width="3"/><foreignObject x="90" y="56" width="200" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#5A8C1C" data-tex="\sigma(a)=\frac{1}{1+e^{-a}}"></div></foreignObject><foreignObject x="90" y="99" width="260" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#8C7106;font-weight:800"><span>туынды <span data-tex="\sigma(1-\sigma)"></span></span></div></foreignObject></svg>
</div>
<div class="slider-panel">
<label class="range-label" for="sgA">предактивация a</label>
<input id="sgA" type="range" min="-6" max="6" step="0.05" value="1.2">
<div id="sgAv" class="live-number small">1,20</div>
<div class="live-caption">токен, жад және ығысу үлестерінің қосындысы</div>
<div id="sgS" class="live-number" style="color:#5A8C1C">0,7685</div>
<div class="live-caption">қақпаның мәні σ(a): қандай үлес өтеді</div>
<div id="sgDv" class="live-number small" style="color:#8C7106">0,1779</div>
<div class="live-caption">туынды σ(1 − σ), 0,25-тен аспайды</div>
</div>
</div>
</div>
<p class="stage-hint">Бастапқы 1,2 мәні мысалдан алынған: бұл бірінші тактідегі ұмыту қақпасының бірінші координатасының предактивациясы.</p>
<script>
(function () {
  var r = document.getElementById('sgA'); if (!r) return;
  function X(a) { return 70 + (a + 6) / 12 * 580; } function Y(v) { return 360 - v * 300; }
  function s(a) { return 1 / (1 + Math.exp(-a)); }
  var c = '', d = '';
  for (var i = 0; i <= 240; i++) { var a = -6 + i * 0.05; c += (i ? 'L' : 'M') + X(a).toFixed(1) + ' ' + Y(s(a)).toFixed(1) + ' '; d += (i ? 'L' : 'M') + X(a).toFixed(1) + ' ' + Y(s(a) * (1 - s(a))).toFixed(1) + ' '; }
  document.getElementById('sgC').setAttribute('d', c); document.getElementById('sgD').setAttribute('d', d);
  function fmt(v, k) { return v.toFixed(k).replace('.', ',').replace('-', '−'); }
  function draw() {
    var a = +r.value, v = s(a), dv = v * (1 - v), x = X(a);
    var dot = document.getElementById('sgDot'), dd = document.getElementById('sgDotD'), gl = document.getElementById('sgGuide');
    dot.setAttribute('cx', x); dot.setAttribute('cy', Y(v)); dd.setAttribute('cx', x); dd.setAttribute('cy', Y(dv));
    gl.setAttribute('x1', x); gl.setAttribute('x2', x); gl.setAttribute('y1', 360); gl.setAttribute('y2', Y(v));
    document.getElementById('sgAv').textContent = fmt(a, 2);
    document.getElementById('sgS').textContent = fmt(v, 4);
    document.getElementById('sgDv').textContent = fmt(dv, 4);
  }
  r.addEventListener('input', draw); draw();
})();
</script>

<div class="callout-blue">
<p><strong>Анықтама: элемент бойынша көбейтінді ⊙</strong></p>
<p>
  <span class="math-inline" data-tex="u \odot v"></span> жазуы ұзындығы бірдей векторлардың координаталар бойынша көбейтілетінін білдіреді: <span class="math-inline" data-tex="(0{,}5;\,2) \odot (4;\,0{,}1) = (2;\,0{,}2)"></span>. Бұл скаляр көбейтінді емес (оның нәтижесі бір сан) және матрицаға көбейту де емес. <span class="math-inline" data-tex="f = (1;\,0)"></span> қақпасы <span class="math-inline" data-tex="c = (0{,}7;\,-0{,}3)"></span> жадына көбейтілгенде бірінші координата сақталады, екіншісі нөлге айналады: <span class="math-inline" data-tex="(0{,}7;\,0)"></span>.
</p>
</div>

<p>
  Енді біздің сөйлемнің бірінші тактісінде ұяшықтан өтейік. Қақпа салмақтары қолмен таңдалған, үтірден кейін бір таңбасы бар шағын сандар; олар толығымен 8-бөлімдегі кодта берілген.
</p>

<div class="stage" id="stageGates" tabindex="0">
  <div class="stage-figure">
<svg id="lsG" viewBox="0 0 960 404" role="img" aria-label="Бірінші тактідегі LSTM ұяшығы"><style>#lsG { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsG-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsG-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsG-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsG-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsG-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="cell"><rect x="130" y="24" width="600" height="330" rx="18" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="148" y="344" font-size="12.5" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">t = 1 ТАКТІСІ, КІРІС ⟨BOS⟩</text></g>
<g data-key="cline"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="4.5" marker-end="url(#lsG-b)" stroke-linejoin="round"/><foreignObject x="27" y="17" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_{t-1}"></div></foreignObject><foreignObject x="856" y="17" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_t"></div></foreignObject></g>
<g data-key="hin"><path d="M 24 300 L 598 300" fill="none" stroke="#5E5850" stroke-width="2.6" stroke-linejoin="round"/><path d="M 180 388 L 180 307" fill="none" stroke="#5E5850" stroke-width="2.6" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="180" cy="300" r="5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><foreignObject x="27" y="261" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="h_{t-1}"></div></foreignObject><foreignObject x="130" y="363" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="x_t"></div></foreignObject><path d="M 255 300 L 255 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="255" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 368 300 L 368 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="368" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 478 300 L 478 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="478" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 598 300 L 598 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="598" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/></g>
<g data-key="forget"><rect x="207" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="225" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="220" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 255 191.0 L 255 77" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><circle cx="255" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="255" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="cand"><rect x="430" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="448" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="443" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\tanh"></div></foreignObject><path d="M 478 191.0 L 478 159" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><path d="M 478 123 L 478 77" fill="none" stroke="#3576C0" stroke-width="2.8" marker-end="url(#lsG-b)" stroke-linejoin="round"/></g>
<g data-key="input"><rect x="320" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="338" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="333" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 368 191.0 L 368 140 L 459 140" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><circle cx="478" cy="140" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="146" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="plus"><circle cx="478" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">+</text></g>
<g data-key="tanhc"><path d="M 672 58 L 672 121" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsG-b)" stroke-linejoin="round"/><rect x="636" y="122" width="72" height="36" rx="18" fill="#F0F6FC" stroke="#3576C0" stroke-width="2.2"/><text x="672" y="146" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">tanh</text><path d="M 672 158 L 672 203" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsG-b)" stroke-linejoin="round"/></g>
<g data-key="ogate"><rect x="550" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="568" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="563" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 646.0 222 L 653 222" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><circle cx="672" cy="222" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="672" y="228" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="hout"><path d="M 672 239 L 672 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsG-n)" stroke-linejoin="round"/><path d="M 852 332 L 852 196" fill="none" stroke="#73B222" stroke-width="2.6" marker-end="url(#lsG-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="yout"><rect x="752" y="104" width="184" height="90" rx="12" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><text x="844" y="136" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">шығыс қабаты</text><text x="844" y="158" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">және softmax</text><foreignObject x="814" y="167" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C" data-tex="\hat y_t"></div></foreignObject></g>
<g data-key="rnnpath" data-only="1"><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsG-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="redpath" data-only="1"><path d="M 24 300 L 478 300 L 478 255.0" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><foreignObject x="548" y="369" width="380" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#A30908;font-weight:700"><span>әр такт: <span data-tex="W_{hh}"></span>-ге көбейту және tanh</span></div></foreignObject></g>
<g data-key="cpath" data-only="1"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="10" stroke-linejoin="round"/><text x="480" y="102" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">бұл сызықта салмақ матрицасы жоқ</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cell hin cline" data-focus="hin">
      <div class="step-kicker">1-қадам · кірістер</div>
      <h4>Бірінші тактіде жад бос</h4>
      <div class="math-display" data-tex="\begin{gathered}x_1=\langle\text{BOS}\rangle=(1;\,0;\,0;\,0),\qquad h_0=(0;\,0),\qquad c_0=(0;\,0)\\x_1W_x=W_x\text{ матрицасының 1-жолы},\qquad h_0W_h=0\end{gathered}"></div><p>Кіріске ⟨BOS⟩ токені келді, оның one-hot векторы <span class="math-inline" data-tex="x_1=(1;0;0;0)"></span>. Жад әлі бос: <span class="math-inline" data-tex="h_0 = 0"></span> және <span class="math-inline" data-tex="c_0 = 0"></span>. Осыдан екі жеңілдету шығады. One-hot жолды матрицаға көбейту матрицаның бір жолын, бір саны тұрған жолын таңдайды. Ал <span class="math-inline" data-tex="h_0W_h"></span> қосылғышы нөлге тең. Демек, әр қақпаның предактивациясы өз <span class="math-inline" data-tex="W_x"></span> матрицасының бірінші жолы мен ығысудың қосындысына тең.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget" data-focus="forget">
      <div class="step-kicker">2-қадам · ұмыту қақпасы</div>
      <h4><span class="math-inline" data-tex="f_1"></span>: жадтан қаншасын қалдыру керек</h4>
      <div class="math-display" data-tex="\begin{gathered}f_1=\sigma\left(x_1W_{xf}+h_0W_{hf}+b_f\right)\\a_f=\left(0{,}2;\ -0{,}3\right)+\left(1;\ 1\right)=\left(1{,}2;\ 0{,}7\right)\\f_1=\sigma(a_f)=\left(0{,}7685;\ 0{,}6682\right)\end{gathered}"></div><p><span class="math-inline" data-tex="W_{xf}"></span> матрицасының ⟨BOS⟩ жолы <span class="math-inline" data-tex="(0{,}2;\,-0{,}3)"></span>, ығысу <span class="math-inline" data-tex="b_f=(1;\,1)"></span>. Қосынды <span class="math-inline" data-tex="(1{,}2;\,0{,}7)"></span>, сигмоида <span class="math-inline" data-tex="(0{,}7685;\,0{,}6682)"></span> береді. Ығысу 1 әдейі алынған: сонда қақпа басынан бастап жадтың 73 %-ға жуығын өткізеді. Неге бұлай жасайтынын 6-бөлімде талдаймыз. Бірінші тактіде ұмытатын ештеңе жоқ, <span class="math-inline" data-tex="f_1"></span> қандай болса да <span class="math-inline" data-tex="f_1\odot c_0 = 0"></span>.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input" data-focus="input">
      <div class="step-kicker">3-қадам · кіріс қақпасы</div>
      <h4><span class="math-inline" data-tex="i_1"></span>: қаншасын жазу керек</h4>
      <div class="math-display" data-tex="\begin{gathered}i_1=\sigma\left(x_1W_{xi}+h_0W_{hi}+b_i\right)\\a_i=\left(0{,}3;\ 0{,}6\right)+\left(0;\ 0\right)=\left(0{,}3;\ 0{,}6\right)\\i_1=\sigma(a_i)=\left(0{,}5744;\ 0{,}6457\right)\end{gathered}"></div><p>Сол есептеу өз матрицасымен: жол <span class="math-inline" data-tex="(0{,}3;\,0{,}6)"></span>, ығысу 0, сигмоидадан кейін <span class="math-inline" data-tex="(0{,}5744;\,0{,}6457)"></span>. Жадтың бірінші координатасына үміткердің 57 %-ы, екіншісіне 65 %-ы жазылады.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand" data-focus="cand">
      <div class="step-kicker">4-қадам · үміткер</div>
      <h4><span class="math-inline" data-tex="g_1"></span> дегеніміз ескі RNN ұяшығы</h4>
      <div class="math-display" data-tex="\begin{gathered}g_1=\tanh\left(x_1W_{xg}+h_0W_{hg}+b_g\right)\\a_g=\left(0{,}5;\ -0{,}4\right)+\left(0{,}1;\ -0{,}1\right)=\left(0{,}6;\ -0{,}5\right)\\g_1=\tanh(a_g)=\left(0{,}5370;\ -0{,}4621\right)\end{gathered}"></div><p>Үміткер салмақтарын RNN туралы мақаладан алдық: <span class="math-inline" data-tex="W_{xg}=W_{xh}"></span>, <span class="math-inline" data-tex="W_{hg}=W_{hh}"></span>, <span class="math-inline" data-tex="b_g=b_h"></span>. Сондықтан <span class="math-inline" data-tex="g_1"></span> сол мақаладағы <span class="math-inline" data-tex="h_1"></span> мәнімен соңғы цифрына дейін бірдей: <span class="math-inline" data-tex="(0{,}5370;\,-0{,}4621)"></span>. LSTM RNN ұяшығын ішінде қалдырып, оны үш қақпамен қоршайды.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus" data-focus="plus input">
      <div class="step-kicker">5-қадам · жадты жаңарту</div>
      <h4><span class="math-inline" data-tex="c_1 = f_1\odot c_0 + i_1\odot g_1"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}c_1=f_1\odot c_0+i_1\odot g_1\\=(0;\,0)+\left(0{,}5744;\ 0{,}6457\right)\odot\left(0{,}5370;\ -0{,}4621\right)\\=\left(0{,}3085;\ -0{,}2984\right)\end{gathered}"></div><p>Ескі жад нөлге тең, сондықтан бүкіл <span class="math-inline" data-tex="c_1"></span> үміткердің жазылған бөлігінен тұрады: <span class="math-inline" data-tex="0{,}5744\cdot0{,}5370 = 0{,}3085"></span> және <span class="math-inline" data-tex="0{,}6457\cdot(-0{,}4621) = -0{,}2984"></span>. <span class="math-inline" data-tex="\odot"></span> таңбасы элемент бойынша көбейтіндіні білдіреді: бірінші координата біріншіге, екінші координата екіншіге көбейтіледі.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus tanhc ogate" data-focus="ogate tanhc">
      <div class="step-kicker">6-қадам · шығыс қақпасы</div>
      <h4><span class="math-inline" data-tex="o_1"></span> және <span class="math-inline" data-tex="\tanh c_1"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}o_1=\sigma\left(x_1W_{xo}+h_0W_{ho}+b_o\right)\\a_o=\left(0{,}4;\ 0{,}2\right)+\left(0;\ 0\right)=\left(0{,}4;\ 0{,}2\right)\\o_1=\sigma(a_o)=\left(0{,}5987;\ 0{,}5498\right)\\\tanh c_1=\left(0{,}2991;\ -0{,}2898\right)\end{gathered}"></div><p>Шығыс қақпасы қалғандары сияқты есептеледі: жол <span class="math-inline" data-tex="(0{,}4;\,0{,}2)"></span>, сигмоида, <span class="math-inline" data-tex="\left(0{,}5987;\ 0{,}5498\right)"></span>. Осымен қатар жад <span class="math-inline" data-tex="\tanh"></span> арқылы қысылады: <span class="math-inline" data-tex="\tanh(0{,}3085) = 0{,}2991"></span>, <span class="math-inline" data-tex="\tanh(-0{,}2984) = -0{,}2898"></span>.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus tanhc ogate hout" data-focus="hout">
      <div class="step-kicker">7-қадам · ұяшықтың шығысы</div>
      <h4><span class="math-inline" data-tex="h_1 = o_1\odot\tanh c_1"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}h_1=o_1\odot\tanh c_1\\=\left(0{,}5987;\ 0{,}5498\right)\odot\left(0{,}2991;\ -0{,}2898\right)=\left(0{,}1791;\ -0{,}1594\right)\end{gathered}"></div><p>Координаталар бойынша көбейтеміз: <span class="math-inline" data-tex="0{,}5987\cdot0{,}2991 = 0{,}1791"></span> және <span class="math-inline" data-tex="0{,}5498\cdot(-0{,}2898) = -0{,}1594"></span>. Бұл <span class="math-inline" data-tex="h_1"></span>. Ол RNN-дегі <span class="math-inline" data-tex="h_1"></span> мәнінен үш есе кіші: шығыс қақпасы да, кіріс қақпасы да шамамен жартысын өткізеді, ал бұл үлестер бір-біріне көбейтіледі.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus tanhc ogate hout yout" data-focus="yout">
      <div class="step-kicker">8-қадам · тактінің жауабы</div>
      <h4>Шығыс қабаты RNN-дегідей</h4>
      <div class="math-display" data-tex="\begin{gathered}z_1=h_1W_{hy}+b_y=\left(0{,}1653;\ -0{,}0851;\ -0{,}0727;\ -0{,}0279\right)\\\hat y_1=\operatorname{softmax}(z_1)=\left(0{,}2949;\ 0{,}2296;\ 0{,}2324;\ 0{,}2431\right)\\l_1=-\ln\hat y_1(\text{you})=-\ln 0{,}2296=1{,}4715\end{gathered}"></div><p>Әрі қарай бәрі RNN-дегідей: <span class="math-inline" data-tex="z_1 = h_1W_{hy}+b_y"></span>, softmax, кросс-энтропия. Келесі токен you болуы керек, оның ықтималдығы <span class="math-inline" data-tex="0{,}2296"></span>, тактінің қатесі <span class="math-inline" data-tex="-\ln 0{,}2296 = 1{,}4715"></span>. RNN-де бұл тактіде 1,9253 болған еді: айырма тек <span class="math-inline" data-tex="h_1"></span> басқаша болғандықтан шықты.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көрініс фокуста тұрғанда қадамдарды батырмалармен немесе пернетақтадағы ← → пернелерімен ауыстырыңыз.</p>

### Қолмен есептейік: бірінші такт

<p>
  Көріністегі есептеуді қағазда қайталайық. Әр координата бөлек есептеледі, сондықтан бір санның сигмоидасы мен <span class="math-inline" data-tex="\tanh"></span> мәнін есептей алу жеткілікті. Калькуляторда <span class="math-inline" data-tex="e^x"></span> батырмасы керек.
</p>

<div class="worked-example">
<div class="worked-label">Ұмыту қақпасы f₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="f_1=\sigma\left(x_1W_{xf}+h_0W_{hf}+b_f\right)"></div><div class="worked-trace-note">x₁ = ⟨BOS⟩, h₀ = 0</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">предактивация</div><div class="math-display worked-trace-math" data-tex="a_f=\left(0{,}2;\ -0{,}3\right)+(0;\,0)+(1;\,1)=\left(1{,}2;\ 0{,}7\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{xf}"></span> матрицасының бірінші жолы қосу ығысу</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">1-коорд.</div><div class="math-display worked-trace-math" data-tex="\sigma(1{,}2000)=\frac{1}{1+e^{-1{,}2000}}=\frac{1}{1+0{,}3012}=0{,}7685"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">2-коорд.</div><div class="math-display worked-trace-math" data-tex="\sigma(0{,}7000)=\frac{1}{1+e^{-0{,}7000}}=\frac{1}{1+0{,}4966}=0{,}6682"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Кіріс қақпасы i₁ және шығыс қақпасы o₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формулалар</div><div class="math-display worked-trace-math" data-tex="i_1=\sigma\left(x_1W_{xi}+b_i\right),\qquad o_1=\sigma\left(x_1W_{xo}+b_o\right)"></div><div class="worked-trace-note">h₀ бар қосылғыш нөлге тең</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">i, 1-сі</div><div class="math-display worked-trace-math" data-tex="\sigma(0{,}3000)=\frac{1}{1+e^{-0{,}3000}}=\frac{1}{1+0{,}7408}=0{,}5744"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{xi}"></span> жолы: (0,3; 0,6)</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">i, 2-сі</div><div class="math-display worked-trace-math" data-tex="\sigma(0{,}6000)=\frac{1}{1+e^{-0{,}6000}}=\frac{1}{1+0{,}5488}=0{,}6457"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">o, 1-сі</div><div class="math-display worked-trace-math" data-tex="\sigma(0{,}4000)=\frac{1}{1+e^{-0{,}4000}}=\frac{1}{1+0{,}6703}=0{,}5987"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{xo}"></span> жолы: (0,4; 0,2)</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">o, 2-сі</div><div class="math-display worked-trace-math" data-tex="\sigma(0{,}2000)=\frac{1}{1+e^{-0{,}2000}}=\frac{1}{1+0{,}8187}=0{,}5498"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Үміткер g₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="g_1=\tanh\left(x_1W_{xg}+h_0W_{hg}+b_g\right)"></div><div class="worked-trace-note">салмақтары RNN-дегідей</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">предактивация</div><div class="math-display worked-trace-math" data-tex="a_g=\left(0{,}5;\ -0{,}4\right)+\left(0{,}1;\ -0{,}1\right)=\left(0{,}6;\ -0{,}5\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">1-коорд.</div><div class="math-display worked-trace-math" data-tex="\tanh(0{,}6000)=\frac{e^{1{,}2000}-1}{e^{1{,}2000}+1}=\frac{2{,}3201}{4{,}3201}=0{,}5370"></div><div class="worked-trace-note"><span class="math-inline" data-tex="\tanh"></span> экспонента арқылы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">2-коорд.</div><div class="math-display worked-trace-math" data-tex="\tanh(-0{,}5000)=\frac{e^{-1{,}0000}-1}{e^{-1{,}0000}+1}=\frac{-0{,}6321}{1{,}3679}=-0{,}4621"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">c₁ жады және h₁ шығысы</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">c формуласы</div><div class="math-display worked-trace-math" data-tex="c_1=f_1\odot c_0+i_1\odot g_1"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">c сандары</div><div class="math-display worked-trace-math" data-tex="c_1=0+\left(0{,}5744\cdot0{,}5370;\ 0{,}6457\cdot(-0{,}4621)\right)=\left(0{,}3085;\ -0{,}2984\right)"></div><div class="worked-trace-note">c₀ = 0, ұмытатын ештеңе жоқ</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">tanh c</div><div class="math-display worked-trace-math" data-tex="\tanh(c_1)=\left(\tanh 0{,}3085;\ \tanh(-0{,}2984)\right)=\left(0{,}2991;\ -0{,}2898\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h формуласы</div><div class="math-display worked-trace-math" data-tex="h_1=o_1\odot\tanh(c_1)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h сандары</div><div class="math-display worked-trace-math" data-tex="h_1=\left(0{,}5987\cdot0{,}2991;\ 0{,}5498\cdot(-0{,}2898)\right)=\left(0{,}1791;\ -0{,}1594\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Бірінші тактінің жауабы</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="z_1=h_1W_{hy}+b_y,\qquad \hat y_1=\operatorname{softmax}(z_1),\qquad l_1=-\ln\hat y_1(\text{you})"></div><div class="worked-trace-note">RNN-нің шығыс қабаты</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">z, you</div><div class="math-display worked-trace-math" data-tex="z_1(\text{you})=0{,}1791\cdot(-0{,}5)+(-0{,}1594)\cdot0{,}6+0{,}1=-0{,}0851"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hy}"></span> матрицасының екінші бағаны</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">барлық z</div><div class="math-display worked-trace-math" data-tex="z_1=\left(0{,}1653;\ -0{,}0851;\ -0{,}0727;\ -0{,}0279\right)"></div><div class="worked-trace-note">қалған үш баған үшін де солай</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">экспоненталар</div><div class="math-display worked-trace-math" data-tex="e^{z_1}=\left(1{,}1797;\ 0{,}9184;\ 0{,}9299;\ 0{,}9725\right),\qquad \textstyle\sum=  4{,}0004"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">ықтималдық</div><div class="math-display worked-trace-math" data-tex="\hat y_1(\text{you})=\frac{0{,}9184}{4{,}0004}=0{,}2296"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қате</div><div class="math-display worked-trace-math" data-tex="l_1=-\ln 0{,}2296=1{,}4715"></div><div class="worked-trace-note">RNN-де бұл тактіде 1,9253 болған</div></div>
</div>
<p class="worked-reading">Логиттер бір-біріне тең дерлік, ықтималдықтар 1/4-ге жуық: кішкентай <span class="math-inline" data-tex="h_1"></span> шығысты аз ғана жылжытады. <span class="math-inline" data-tex="h"></span> мәнін оқыту мазмұнды етуі тиіс.</p>
</div>

## 4-бөлім. Бүкіл сөйлемдегі forward

<div class="stage" id="stageUnroll" tabindex="0">
  <div class="stage-figure">
<svg id="lsU" viewBox="0 0 960 340" role="img" aria-label="LSTM-нің үш тактіге жайылуы"><style>#lsU { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsU-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsU-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsU-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsU-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsU-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="lines"><path d="M 24 108 L 936 108" fill="none" stroke="#3576C0" stroke-width="4" marker-end="url(#lsU-b)" stroke-linejoin="round"/><path d="M 24 238 L 936 238" fill="none" stroke="#73B222" stroke-width="3" marker-end="url(#lsU-n)" stroke-linejoin="round"/></g>
<g data-key="c0"><foreignObject x="37" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_0"></div></foreignObject><foreignObject x="37" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_0"></div></foreignObject></g>
<g data-key="cell1"><rect x="110" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="122" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">1-ТАКТ</text><rect x="123" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="125" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="122" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="166" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="168" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="165" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="209" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="211" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="208" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="252" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="254" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="251" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 155 300 L 155 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsU-g)" stroke-linejoin="round"/><foreignObject x="80" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_1=\text{⟨BOS⟩}"></div></foreignObject></g>
<g data-key="out1"><path d="M 275 238 L 275 62" fill="none" stroke="#73B222" stroke-width="2.4" marker-end="url(#lsU-n)" stroke-linejoin="round"/><rect x="109" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="112" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="\hat y_1(\text{you}),\ \ l_1"></div></foreignObject></g>
<g data-key="v1"><foreignObject x="317" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_1"></div></foreignObject><foreignObject x="317" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_1"></div></foreignObject></g>
<g data-key="cell2"><rect x="385" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="397" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">2-ТАКТ</text><rect x="398" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="400" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="397" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="441" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="443" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="440" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="484" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="486" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="483" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="527" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="529" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="526" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 430 300 L 430 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsU-g)" stroke-linejoin="round"/><foreignObject x="355" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_2=\text{you}"></div></foreignObject></g>
<g data-key="out2"><path d="M 550 238 L 550 62" fill="none" stroke="#73B222" stroke-width="2.4" marker-end="url(#lsU-n)" stroke-linejoin="round"/><rect x="384" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="387" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="\hat y_2(\text{will}),\ \ l_2"></div></foreignObject></g>
<g data-key="v2"><foreignObject x="592" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_2"></div></foreignObject><foreignObject x="592" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_2"></div></foreignObject></g>
<g data-key="cell3"><rect x="660" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="672" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">3-ТАКТ</text><rect x="673" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="675" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="672" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="716" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="718" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="715" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="759" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="761" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="758" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="802" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="804" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="801" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 705 300 L 705 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsU-g)" stroke-linejoin="round"/><foreignObject x="630" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_3=\text{will}"></div></foreignObject></g>
<g data-key="out3"><path d="M 825 238 L 825 62" fill="none" stroke="#73B222" stroke-width="2.4" marker-end="url(#lsU-n)" stroke-linejoin="round"/><rect x="659" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="662" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="\hat y_3(\text{pass}),\ \ l_3"></div></foreignObject></g>
<g data-key="v3"><foreignObject x="875" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_3"></div></foreignObject><foreignObject x="875" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_3"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lines c0 cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="lines">
      <div class="step-kicker">1-қадам · жайылу</div>
      <h4>Бір ұяшықтың үш көшірмесі</h4>
      <div class="math-display" data-tex="c_t=f_t\odot c_{t-1}+i_t\odot g_t,\qquad h_t=o_t\odot\tanh c_t,\qquad t=1,2,3"></div><p>RNN-ді қалай жайсақ, LSTM-ді де үш тактіге солай жаямыз. Жоғарыда <span class="math-inline" data-tex="c"></span> жад сызығы, төменде <span class="math-inline" data-tex="h"></span> шығыс сызығы өтеді. Әр тактінің ішінде төрт қабат жұмыс істейді: <span class="math-inline" data-tex="f"></span>, <span class="math-inline" data-tex="i"></span>, <span class="math-inline" data-tex="o"></span> қақпалары және <span class="math-inline" data-tex="g"></span> үміткері. Тактілердің үстінде дұрыс келесі токеннің ықтималдығы мен тактінің қатесі есептеледі.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 out1 v1" data-focus="cell1 v1">
      <div class="step-kicker">2-қадам · 1-такт</div>
      <h4>Бірінші тактіні есептеп қойдық</h4>
      <div class="math-display" data-tex="\begin{gathered}c_1=f_1\odot c_0+i_1\odot g_1,\qquad h_1=o_1\odot\tanh c_1\\c_1=\left(0{,}3085;\ -0{,}2984\right)\\h_1=\left(0{,}1791;\ -0{,}1594\right),\qquad l_1=1{,}4715\end{gathered}"></div><p>Бұл алдыңғы көріністегі сандар: жад бос, сондықтан <span class="math-inline" data-tex="c_1 = i_1\odot g_1"></span>. Тактінің оң жағында әрі қарай кететін мәндер көрсетілген: жоғарғы сызықпен <span class="math-inline" data-tex="c_1"></span>, төменгі сызықпен <span class="math-inline" data-tex="h_1"></span>.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 cell2 out2 v1 v2" data-focus="cell2 v2">
      <div class="step-kicker">3-қадам · 2-такт</div>
      <h4>Екінші тактіде ұмыту іске қосылады</h4>
      <div class="math-display" data-tex="\begin{gathered}f_2=\left(0{,}6650;\ 0{,}8155\right),\quad i_2=\left(0{,}6271;\ 0{,}4340\right)\\g_2=\left(0{,}3414;\ 0{,}5944\right),\quad o_2=\left(0{,}5086;\ 0{,}4304\right)\\c_2=f_2\odot c_1+i_2\odot g_2\\=\left(0{,}2052;\ -0{,}2433\right)+\left(0{,}2141;\ 0{,}2580\right)=\left(0{,}4193;\ 0{,}0147\right)\\h_2=o_2\odot\tanh c_2=\left(0{,}2015;\ 0{,}0063\right),\qquad l_2=1{,}4410\end{gathered}"></div><p>Енді <span class="math-inline" data-tex="c_1 \ne 0"></span>, сондықтан ұмыту қақпасы әсер ете бастайды: жадтың бірінші координатасынан <span class="math-inline" data-tex="0{,}665"></span>, екіншісінен <span class="math-inline" data-tex="0{,}8155"></span> қалады. Екінші қосылғыш <span class="math-inline" data-tex="i_2\odot g_2"></span> жаңа жазбаны білдіреді. Екінші координатаға қақпа <span class="math-inline" data-tex="0{,}2580"></span> жазды, ал ондағы ескі жад <span class="math-inline" data-tex="-0{,}2984\cdot0{,}8155 = -0{,}2433"></span> еді; олар бірін-бірі жойып жібере жаздады, бұл координатада <span class="math-inline" data-tex="c_2"></span> бар болғаны <span class="math-inline" data-tex="0{,}0147"></span>.</p><p>Енді қақпалар <span class="math-inline" data-tex="h_1"></span> мәнін де көреді: предактивацияда <span class="math-inline" data-tex="h_1W_h"></span> қосылғышы пайда болды. Оның қалай есептелетінін төменде қолмен талдаймыз.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 cell2 cell3 out3 v2 v3" data-focus="cell3 v3">
      <div class="step-kicker">4-қадам · 3-такт</div>
      <h4>Үшінші такт дәл осылай есептеледі</h4>
      <div class="math-display" data-tex="\begin{gathered}f_3=\left(0{,}8401;\ 0{,}7543\right),\quad i_3=\left(0{,}6085;\ 0{,}5204\right)\\g_3=\left(-0{,}3959;\ 0{,}1614\right),\quad o_3=\left(0{,}4456;\ 0{,}6320\right)\\c_3=f_3\odot c_2+i_3\odot g_3\\=\left(0{,}3522;\ 0{,}0111\right)+\left(-0{,}2409;\ 0{,}0840\right)=\left(0{,}1113;\ 0{,}0951\right)\\h_3=o_3\odot\tanh c_3=\left(0{,}0494;\ 0{,}0599\right),\qquad l_3=1{,}3480\end{gathered}"></div><p>Үшінші тактідегі ұмыту қақпасы <span class="math-inline" data-tex="(0{,}8401;\,0{,}7543)"></span>: жад негізінен сақталады. Үміткердің бірінші координатасы теріс, <span class="math-inline" data-tex="-0{,}3959"></span>, сондықтан <span class="math-inline" data-tex="i_3\odot g_3"></span> жазбасы жадты <span class="math-inline" data-tex="0{,}3522"></span> мәнінен <span class="math-inline" data-tex="0{,}1113"></span> мәніне дейін азайтады.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="out1 out2 out3">
      <div class="step-kicker">5-қадам · қате</div>
      <h4>Шығын үш тактінің орташасына тең</h4>
      <div class="math-display" data-tex="\begin{gathered}\mathcal L=\tfrac13\left(l_1+l_2+l_3\right)\\=\tfrac13\left(1{,}4715+1{,}4410+1{,}3480\right)=1{,}4202\\\text{RNN-де: }\mathcal L=1{,}5192\end{gathered}"></div><p>Тізбектің қатесі RNN-дегідей есептеледі: кросс-энтропиялардың тактілер бойынша орташасы. Нәтиже <span class="math-inline" data-tex="1{,}4202"></span>, ал RNN-де <span class="math-inline" data-tex="1{,}5192"></span> болған. Бұдан LSTM сапасы туралы қорытынды жасауға болмайды: қақпа салмақтарын өзіміз таңдадық, желі ештеңе үйренген жоқ. Архитектураларды 1-бөлімдегідей оқытудан кейін ғана салыстырған жөн.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көрініс фокуста тұрғанда қадамдарды батырмалармен немесе пернетақтадағы ← → пернелерімен ауыстырыңыз.</p>

### Қолмен есептейік: екінші такт

<p>
  Екінші тактіде <span class="math-inline" data-tex="h_1 \ne 0"></span>, сондықтан предактивацияда <span class="math-inline" data-tex="h_1W_h"></span> қосылғышы пайда болады: екі саннан тұратын жол <span class="math-inline" data-tex="2\times2"></span> матрицасына көбейтіледі. Нәтиженің әр координатасы екі көбейтіндінің қосындысына тең: <span class="math-inline" data-tex="h_1"></span> векторының бірінші координатасы бірінші жолдың элементіне, екінші координатасы екінші жолдың сол бағандағы элементіне көбейтіледі. <span class="math-inline" data-tex="x_2"></span> = you кірісі <span class="math-inline" data-tex="W_x"></span> матрицасынан екінші жолды таңдайды.
</p>

<div class="worked-example">
<div class="worked-label">Ұмыту қақпасы: f₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="a_f=x_2W_{xf}+h_1W_{hf}+b_f,\qquad f_2=\sigma(a_f)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xf}=\left(-0{,}4;\ 0{,}5\right)"></div><div class="worked-trace-note">матрицаның екінші жолы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{hf}=\left(0{,}1791\cdot0{,}3+(-0{,}1594)\cdot-0{,}2;\ 0{,}1791\cdot0{,}1+(-0{,}1594)\cdot0{,}2\right)=\left(0{,}0856;\ -0{,}0140\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hf}=\begin{bmatrix}0{,}3&amp;0{,}1\\-0{,}2&amp;0{,}2\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="a_f=\left(-0{,}4;\ 0{,}5\right)+\left(0{,}0856;\ -0{,}0140\right)+\left(1{,}0;\ 1{,}0\right)=\left(0{,}6856;\ 1{,}4860\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">мән</div><div class="math-display worked-trace-math" data-tex="f_2=\sigma\,\left(0{,}6856;\ 1{,}4860\right)=\left(0{,}6650;\ 0{,}8155\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Кіріс қақпасы: i₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="a_i=x_2W_{xi}+h_1W_{hi}+b_i,\qquad i_2=\sigma(a_i)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xi}=\left(0{,}5;\ -0{,}2\right)"></div><div class="worked-trace-note">матрицаның екінші жолы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{hi}=\left(0{,}1791\cdot0{,}2+(-0{,}1594)\cdot0{,}1;\ 0{,}1791\cdot-0{,}1+(-0{,}1594)\cdot0{,}3\right)=\left(0{,}0199;\ -0{,}0657\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hi}=\begin{bmatrix}0{,}2&amp;-0{,}1\\0{,}1&amp;0{,}3\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="a_i=\left(0{,}5;\ -0{,}2\right)+\left(0{,}0199;\ -0{,}0657\right)+\left(0{,}0;\ 0{,}0\right)=\left(0{,}5199;\ -0{,}2657\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">мән</div><div class="math-display worked-trace-math" data-tex="i_2=\sigma\,\left(0{,}5199;\ -0{,}2657\right)=\left(0{,}6271;\ 0{,}4340\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Үміткер: g₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="a_g=x_2W_{xg}+h_1W_{hg}+b_g,\qquad g_2=\tanh(a_g)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xg}=\left(0{,}2;\ 0{,}9\right)"></div><div class="worked-trace-note">матрицаның екінші жолы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{hg}=\left(0{,}1791\cdot0{,}4+(-0{,}1594)\cdot0{,}1;\ 0{,}1791\cdot-0{,}2+(-0{,}1594)\cdot0{,}5\right)=\left(0{,}0557;\ -0{,}1155\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hg}=\begin{bmatrix}0{,}4&amp;-0{,}2\\0{,}1&amp;0{,}5\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="a_g=\left(0{,}2;\ 0{,}9\right)+\left(0{,}0557;\ -0{,}1155\right)+\left(0{,}1;\ -0{,}1\right)=\left(0{,}3557;\ 0{,}6845\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">мән</div><div class="math-display worked-trace-math" data-tex="g_2=\tanh\,\left(0{,}3557;\ 0{,}6845\right)=\left(0{,}3414;\ 0{,}5944\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Шығыс қақпасы: o₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="a_o=x_2W_{xo}+h_1W_{ho}+b_o,\qquad o_2=\sigma(a_o)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xo}=\left(0{,}1;\ -0{,}3\right)"></div><div class="worked-trace-note">матрицаның екінші жолы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{ho}=\left(0{,}1791\cdot-0{,}1+(-0{,}1594)\cdot0{,}3;\ 0{,}1791\cdot0{,}2+(-0{,}1594)\cdot0{,}1\right)=\left(-0{,}0657;\ 0{,}0199\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{ho}=\begin{bmatrix}-0{,}1&amp;0{,}2\\0{,}3&amp;0{,}1\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="a_o=\left(0{,}1;\ -0{,}3\right)+\left(-0{,}0657;\ 0{,}0199\right)+\left(0{,}0;\ 0{,}0\right)=\left(0{,}0343;\ -0{,}2801\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">мән</div><div class="math-display worked-trace-math" data-tex="o_2=\sigma\,\left(0{,}0343;\ -0{,}2801\right)=\left(0{,}5086;\ 0{,}4304\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Екінші тактінің жады мен шығысы</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">c формуласы</div><div class="math-display worked-trace-math" data-tex="c_2=f_2\odot c_1+i_2\odot g_2"></div><div class="worked-trace-note">алдымен ұмытамыз, содан кейін жазамыз</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">ұмытылды</div><div class="math-display worked-trace-math" data-tex="f_2\odot c_1=\left(0{,}6650\cdot0{,}3085;\ 0{,}8155\cdot(-0{,}2984)\right)=\left(0{,}2052;\ -0{,}2433\right)"></div><div class="worked-trace-note">әлсіретілген ескі жад</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">жазылды</div><div class="math-display worked-trace-math" data-tex="i_2\odot g_2=\left(0{,}6271\cdot0{,}3414;\ 0{,}4340\cdot0{,}5944\right)=\left(0{,}2141;\ 0{,}2580\right)"></div><div class="worked-trace-note">жаңа үлес</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">c₂</div><div class="math-display worked-trace-math" data-tex="c_2=\left(0{,}2052;\ -0{,}2433\right)+\left(0{,}2141;\ 0{,}2580\right)=\left(0{,}4193;\ 0{,}0147\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₂</div><div class="math-display worked-trace-math" data-tex="h_2=o_2\odot\tanh(c_2)=\left(0{,}5086;\ 0{,}4304\right)\odot\left(0{,}3963;\ 0{,}0147\right)=\left(0{,}2015;\ 0{,}0063\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қате</div><div class="math-display worked-trace-math" data-tex="\hat y_2(\text{will})=0{,}2367,\qquad l_2=-\ln0{,}2367=1{,}4410"></div><div class="worked-trace-note">RNN-де 1,3120 болған</div></div>
</div>
<p class="worked-reading">Екінші координатада ескі жад пен жаңа жазбаның таңбалары әртүрлі, модульдері тең дерлік, сондықтан ондағы <span class="math-inline" data-tex="c_2"></span> нөлге жуық. Қақпалар координатаны осылай «қайта жазады»: ескіні ұмытып, жаңасын салады.</p>
</div>

<p>Үшінші такт дәл осылай есептеледі. Тура өтудің барлық мәндері бір кестеге жиналған.</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>шама</th><th>1-такт · ⟨BOS⟩</th><th>2-такт · you</th><th>3-такт · will</th></tr>
  <tr><td>ұмыту қақпасы <span class="math-inline" data-tex="f_t"></span></td><td>(0,7685; 0,6682)</td><td>(0,6650; 0,8155)</td><td>(0,8401; 0,7543)</td></tr>
  <tr><td>кіріс қақпасы <span class="math-inline" data-tex="i_t"></span></td><td>(0,5744; 0,6457)</td><td>(0,6271; 0,4340)</td><td>(0,6085; 0,5204)</td></tr>
  <tr><td>үміткер <span class="math-inline" data-tex="g_t"></span></td><td>(0,5370; −0,4621)</td><td>(0,3414; 0,5944)</td><td>(−0,3959; 0,1614)</td></tr>
  <tr><td>шығыс қақпасы <span class="math-inline" data-tex="o_t"></span></td><td>(0,5987; 0,5498)</td><td>(0,5086; 0,4304)</td><td>(0,4456; 0,6320)</td></tr>
  <tr><td><span class="math-inline" data-tex="f_t\odot c_{t-1}"></span></td><td>(0,0000; 0,0000)</td><td>(0,2052; −0,2433)</td><td>(0,3522; 0,0111)</td></tr>
  <tr><td><span class="math-inline" data-tex="i_t\odot g_t"></span></td><td>(0,3085; −0,2984)</td><td>(0,2141; 0,2580)</td><td>(−0,2409; 0,0840)</td></tr>
  <tr><td>жад <span class="math-inline" data-tex="c_t"></span></td><td>(0,3085; −0,2984)</td><td>(0,4193; 0,0147)</td><td>(0,1113; 0,0951)</td></tr>
  <tr><td><span class="math-inline" data-tex="\tanh c_t"></span></td><td>(0,2991; −0,2898)</td><td>(0,3963; 0,0147)</td><td>(0,1109; 0,0948)</td></tr>
  <tr><td>шығыс <span class="math-inline" data-tex="h_t"></span></td><td>(0,1791; −0,1594)</td><td>(0,2015; 0,0063)</td><td>(0,0494; 0,0599)</td></tr>
  <tr><td><span class="math-inline" data-tex="\hat y_t"></span>(нысана)</td><td>0,2296 (you)</td><td>0,2367 (will)</td><td>0,2598 (pass)</td></tr>
  <tr><td>қате <span class="math-inline" data-tex="l_t"></span></td><td>1,4715</td><td>1,4410</td><td>1,3480</td></tr>
  <tr><td>RNN қатесі</td><td>1,9253</td><td>1,3120</td><td>1,3204</td></tr>
</table></div>

### Forward нені сақтап қалуы керек

<p>
  Кері өту үшін әр тактіде мыналар керек: <span class="math-inline" data-tex="x_t"></span> кірісі, алдыңғы <span class="math-inline" data-tex="h_{t-1}"></span> мен <span class="math-inline" data-tex="c_{t-1}"></span>, төрт қабаттың <span class="math-inline" data-tex="f_t, i_t, g_t, o_t"></span> мәндері, <span class="math-inline" data-tex="c_t"></span> жады және <span class="math-inline" data-tex="\tanh c_t"></span>. RNN-ге <span class="math-inline" data-tex="x_t"></span> мен <span class="math-inline" data-tex="h_t"></span> жеткілікті еді. Сондықтан ұзын тізбекте LSTM видеокарта жадында өлшемі бірдей RNN-нен шамамен бес есе көп орын алады: бұл RNN туралы мақаладағы қысқартылған BPTT-ді қолдануға тағы бір себеп.
</p>

## 5-бөлім. Уақыт бойынша кері өту

<p>
  RNN-де артқа бір ағын жүрді, <span class="math-inline" data-tex="dh_t"></span>. LSTM-де олар екеу: төменгі сызықпен <span class="math-inline" data-tex="dh_t"></span> және жоғарғы сызықпен <span class="math-inline" data-tex="dc_t"></span>. Бүкіл рекурсияны алты жол береді. Мұнда <span class="math-inline" data-tex="da_{k,t}"></span> деп <span class="math-inline" data-tex="t"></span> тактісіндегі <span class="math-inline" data-tex="k"></span> қабатының предактивациясы бойынша, яғни сигмоидаға немесе <span class="math-inline" data-tex="\tanh"></span> функциясына дейінгі қосынды бойынша градиент белгіленген.
</p>

<div class="math-display" data-tex="\begin{aligned}
dh_t&amp;=dz_tW_{hy}^{\top}+\textstyle\sum_{k}da_{k,t+1}W_{hk}^{\top}&amp;&amp;\text{өзінікі + }t+1\text{-ден}\\
dc_t&amp;=dh_t\odot o_t\odot\left(1-\tanh^2c_t\right)+dc_{t+1}\odot f_{t+1}&amp;&amp;h_t\text{-дан + жадтан}\\
da_{o,t}&amp;=dh_t\odot\tanh c_t\odot o_t(1-o_t)\\
da_{f,t}&amp;=dc_t\odot c_{t-1}\odot f_t(1-f_t)\\
da_{i,t}&amp;=dc_t\odot g_t\odot i_t(1-i_t)\\
da_{g,t}&amp;=dc_t\odot i_t\odot\left(1-g_t^2\right)
\end{aligned}"></div>

<p>
  Әр жол тура өтудің алты формуласының біреуін оңнан солға қарай оқып, тізбектік ережені қолданғанда шығады. Ең маңыздысы екінші жол: <span class="math-inline" data-tex="dc_t"></span> екі қосылғыштан тұрады, оның екіншісі <span class="math-inline" data-tex="dc_{t+1}\odot f_{t+1}"></span> матрица да, <span class="math-inline" data-tex="\tanh"></span> туындысы да жоқ жолмен жүреді.
</p>

<div class="callout-blue">
<p><strong>Анықтама: керек болатын туындылар</strong></p>
<p>
  Туынды кірісті сәл жылжытқанда шығыстың неше есе өзгеретінін айтады. Ұяшықтың үш функциясы үшін ол есептеліп қойған мән арқылы өрнектеледі, сондықтан кері өтуде ештеңені қайта есептеудің қажеті жоқ:
</p>
<ul>
  <li>сигмоида: <span class="math-inline" data-tex="\sigma' = \sigma(1-\sigma)"></span>; <span class="math-inline" data-tex="f = 0{,}8401"></span> үшін бұл <span class="math-inline" data-tex="0{,}8401\cdot0{,}1599 = 0{,}1343"></span>;</li>
  <li><span class="math-inline" data-tex="\tanh"></span>: <span class="math-inline" data-tex="\tanh' = 1-\tanh^2"></span>; <span class="math-inline" data-tex="\tanh c = 0{,}1109"></span> үшін бұл <span class="math-inline" data-tex="1 - 0{,}0123 = 0{,}9877"></span>;</li>
  <li><span class="math-inline" data-tex="u\odot v"></span> көбейтіндісі: <span class="math-inline" data-tex="u"></span> бойынша туынды <span class="math-inline" data-tex="v"></span>, <span class="math-inline" data-tex="v"></span> бойынша туынды <span class="math-inline" data-tex="u"></span>. Сонда <span class="math-inline" data-tex="c_t = f_t\odot c_{t-1} + \ldots"></span> формуласынан <span class="math-inline" data-tex="f_t"></span> бойынша <span class="math-inline" data-tex="dc_t \odot c_{t-1}"></span> градиенті шығады.</li>
</ul>
<p>
  <span class="math-inline" data-tex="dX"></span> белгілеуі шығынның <span class="math-inline" data-tex="X"></span> бойынша градиентін білдіреді, оның пішіні <span class="math-inline" data-tex="X"></span> пішінімен бірдей.
</p>
</div>

<div class="stage" id="stageBack" tabindex="0">
  <div class="stage-figure">
<svg id="lsB" viewBox="0 0 960 340" role="img" aria-label="Жайылған LSTM бойынша кері өту"><style>#lsB { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsB-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsB-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsB-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsB-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsB-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="lines"><path d="M 24 108 L 936 108" fill="none" stroke="#3576C0" stroke-width="4" marker-end="url(#lsB-b)" stroke-linejoin="round"/><path d="M 24 238 L 936 238" fill="none" stroke="#73B222" stroke-width="3" marker-end="url(#lsB-n)" stroke-linejoin="round"/></g>
<g data-key="c0"><foreignObject x="37" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_0"></div></foreignObject><foreignObject x="37" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_0"></div></foreignObject></g>
<g data-key="cell1"><rect x="110" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="122" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">1-ТАКТ</text><rect x="123" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="125" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="122" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="166" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="168" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="165" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="209" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="211" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="208" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="252" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="254" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="251" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 155 300 L 155 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsB-g)" stroke-linejoin="round"/><foreignObject x="80" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_1=\text{⟨BOS⟩}"></div></foreignObject></g>
<g data-key="out1"><path d="M 275 62 L 275 232" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><rect x="109" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><foreignObject x="112" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#A30908;font-weight:400"><span>такт қатесі → <span data-tex="dz_1"></span></span></div></foreignObject></g>
<g data-key="v1"><path d="M 366 124 L 318 124" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="297" y="131" width="90" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dc_1"></div></foreignObject><path d="M 366 222 L 318 222" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="294" y="186" width="96" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dh_1"></div></foreignObject></g>
<g data-key="cell2"><rect x="385" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="397" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">2-ТАКТ</text><rect x="398" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="400" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="397" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="441" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="443" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="440" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="484" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="486" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="483" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="527" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="529" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="526" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 430 300 L 430 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsB-g)" stroke-linejoin="round"/><foreignObject x="355" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_2=\text{you}"></div></foreignObject></g>
<g data-key="out2"><path d="M 550 62 L 550 232" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><rect x="384" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><foreignObject x="387" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#A30908;font-weight:400"><span>такт қатесі → <span data-tex="dz_2"></span></span></div></foreignObject></g>
<g data-key="v2"><path d="M 641 124 L 593 124" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="572" y="131" width="90" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dc_2"></div></foreignObject><path d="M 641 222 L 593 222" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="569" y="186" width="96" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dh_2"></div></foreignObject></g>
<g data-key="cell3"><rect x="660" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="672" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">3-ТАКТ</text><rect x="673" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="675" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="672" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="716" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="718" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="715" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="759" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="761" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="758" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="802" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="804" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="801" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 705 300 L 705 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsB-g)" stroke-linejoin="round"/><foreignObject x="630" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_3=\text{will}"></div></foreignObject></g>
<g data-key="out3"><path d="M 825 62 L 825 232" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><rect x="659" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><foreignObject x="662" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#A30908;font-weight:400"><span>такт қатесі → <span data-tex="dz_3"></span></span></div></foreignObject></g>
<g data-key="v3"><text x="900" y="138" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">4-такт жоқ</text><text x="900" y="216" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">4-такт жоқ</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lines out1 out2 out3" data-focus="out1 out2 out3">
      <div class="step-kicker">1-қадам · тактілердің қателері</div>
      <h4>Басталуы RNN-дегідей</h4>
      <div class="math-display" data-tex="\begin{gathered}dz_t=\frac{\hat y_t-y_t}{3},\qquad dh_t^{\text{out}}=dz_tW_{hy}^{\top}\\dh_3^{\text{out}}=\left(-0{,}0143;\ -0{,}0924\right),\quad dh_2^{\text{out}}=\left(-0{,}2015;\ -0{,}0026\right)\\dh_1^{\text{out}}=\left(0{,}2361;\ -0{,}1827\right)\end{gathered}"></div><p>Әр такт өз қатесін береді, оның логиттер бойынша градиенті <span class="math-inline" data-tex="dz_t = (\hat y_t - y_t)/3"></span>: ықтималдықтардан нысананың one-hot векторы шегеріліп, тактілер санына бөлінген. Шығыс қабаты оны <span class="math-inline" data-tex="h_t"></span> бойынша градиентке аударады: <span class="math-inline" data-tex="dh_t^{\text{out}} = dz_tW_{hy}^{\top}"></span>. Бұл есептеулердің бәрі жергілікті, тактілер арасында әлі байланыс жоқ.</p>
    </div>
    <div class="step-panel" data-on="lines cell3 out3 v3" data-focus="cell3">
      <div class="step-kicker">2-қадам · 3-такт: <span class="math-inline" data-tex="dh"></span> және <span class="math-inline" data-tex="dc"></span></div>
      <h4>Градиент <span class="math-inline" data-tex="h"></span> күйіне келіп, <span class="math-inline" data-tex="c"></span> жадына өтеді</h4>
      <div class="math-display" data-tex="\begin{gathered}dh_3=dh_3^{\text{out}}+0\\=\left(-0{,}0143;\ -0{,}0924\right)\\dc_3=dh_3\odot o_3\odot\left(1-\tanh^2c_3\right)+0\\=\left(-0{,}0063;\ -0{,}0579\right)\end{gathered}"></div><p>Соңғы тактіде жоғарыдан ештеңе келмейді: келесі такт жоқ. Демек, <span class="math-inline" data-tex="dh_3 = dh_3^{\text{out}}"></span>. Әрі қарай <span class="math-inline" data-tex="h_3 = o_3\odot\tanh c_3"></span> формуласы бойынша тізбектік ереже: градиент жадқа <span class="math-inline" data-tex="o_3"></span> мәніне және <span class="math-inline" data-tex="\tanh"></span> туындысына, яғни <span class="math-inline" data-tex="1-\tanh^2c_3"></span> мәніне көбейтіліп жетеді.</p>
    </div>
    <div class="step-panel" data-on="lines cell3 out3 v3" data-focus="cell3">
      <div class="step-kicker">3-қадам · 3-такт: қақпалар</div>
      <h4>Төрт предактивацияның градиенттері</h4>
      <div class="math-display" data-tex="\begin{gathered}da_f=dc_3\odot c_2\odot f_3(1-f_3)=\left(-0{,}0004;\ -0{,}0002\right)\\da_i=dc_3\odot g_3\odot i_3(1-i_3)=\left(0{,}0006;\ -0{,}0023\right)\\da_g=dc_3\odot i_3\odot(1-g_3^2)=\left(-0{,}0032;\ -0{,}0293\right)\\da_o=dh_3\odot\tanh c_3\odot o_3(1-o_3)=\left(-0{,}0004;\ -0{,}0020\right)\end{gathered}"></div><p>Әр қақпа өз үлесін алады. <span class="math-inline" data-tex="c_3 = f_3\odot c_2 + i_3\odot g_3"></span> формуласынан: <span class="math-inline" data-tex="f_3"></span> бойынша градиент <span class="math-inline" data-tex="dc_3\odot c_2"></span>, <span class="math-inline" data-tex="i_3"></span> бойынша <span class="math-inline" data-tex="dc_3\odot g_3"></span>, <span class="math-inline" data-tex="g_3"></span> бойынша <span class="math-inline" data-tex="dc_3\odot i_3"></span>. <span class="math-inline" data-tex="h_3=o_3\odot\tanh c_3"></span> формуласынан: <span class="math-inline" data-tex="o_3"></span> бойынша градиент <span class="math-inline" data-tex="dh_3\odot\tanh c_3"></span>. Содан кейін әрқайсысы өз активациясының туындысына көбейтіледі: қақпаларда <span class="math-inline" data-tex="\sigma(1-\sigma)"></span>, үміткерде <span class="math-inline" data-tex="1-g^2"></span>. Нәтижесінде предактивациялар бойынша <span class="math-inline" data-tex="da_f, da_i, da_g, da_o"></span> градиенттері шығады.</p>
    </div>
    <div class="step-panel" data-on="lines cell2 cell3 v2" data-focus="v2">
      <div class="step-kicker">4-қадам · артқа беру</div>
      <h4>2-тактіге екі градиент кетеді</h4>
      <div class="math-display" data-tex="\begin{gathered}dc_3\odot f_3=\left(-0{,}0063;\ -0{,}0579\right)\odot\left(0{,}8401;\ 0{,}7543\right)\\=\left(-0{,}0053;\ -0{,}0437\right)\\\textstyle\sum_k da_kW_{hk}^{\top}=\left(0{,}0044;\ -0{,}0159\right)\qquad(k=i,f,g,o)\end{gathered}"></div><p>Жоғарғы сызықпен 2-тактіге <span class="math-inline" data-tex="dc_3\odot f_3"></span> кетеді: бұл ұмыту қақпасына көбейтілген жад градиенті. Төменгі сызықпен төрт <span class="math-inline" data-tex="da_kW_{hk}^{\top}"></span> қосылғышының қосындысы кетеді: <span class="math-inline" data-tex="h_2"></span> 3-тактінің төрт қабатының бәрінің предактивациясына кірген, әрқайсысы өз үлесін қайтарады. Төменгі жол RNN-дегідей құрылған, тек матрица біреу емес, төртеу.</p>
    </div>
    <div class="step-panel" data-on="lines cell2 out2 v2" data-focus="cell2">
      <div class="step-kicker">5-қадам · 2-такт</div>
      <h4>Өзінікі мен жоғарыдан келгені қосылады</h4>
      <div class="math-display" data-tex="\begin{gathered}dh_2=dh_2^{\text{out}}+\textstyle\sum_k da_{k,3}W_{hk}^{\top}=\left(-0{,}1971;\ -0{,}0185\right)\\dc_2=dh_2\odot o_2\odot\left(1-\tanh^2c_2\right)+dc_3\odot f_3\\=\left(-0{,}0845;\ -0{,}0080\right)+\left(-0{,}0053;\ -0{,}0437\right)=\left(-0{,}0898;\ -0{,}0516\right)\end{gathered}"></div><p>2-тактіде <span class="math-inline" data-tex="h_2"></span> бойынша градиент оның өз қатесінен келген <span class="math-inline" data-tex="dh_2^{\text{out}}"></span> мен 3-тактіден келгеннің қосындысына тең. <span class="math-inline" data-tex="c_2"></span> бойынша градиент те екі бөліктен қосылады: <span class="math-inline" data-tex="h_2"></span> мәнінен (<span class="math-inline" data-tex="o_2"></span> және <span class="math-inline" data-tex="\tanh"></span> арқылы) және жоғарғы сызықпен <span class="math-inline" data-tex="c_3"></span> жадынан. Әрі қарай 2-тактінің қақпалары сол формулалармен есептеледі.</p>
    </div>
    <div class="step-panel" data-on="lines cell1 cell2 out1 v1" data-focus="cell1">
      <div class="step-kicker">6-қадам · 1-такт</div>
      <h4>Бірінші такт өтуді аяқтайды</h4>
      <div class="math-display" data-tex="\begin{gathered}dh_1=dh_1^{\text{out}}+\textstyle\sum_k da_{k,2}W_{hk}^{\top}=\left(0{,}2187;\ -0{,}2021\right)\\dc_1=dh_1\odot o_1\odot\left(1-\tanh^2c_1\right)+dc_2\odot f_2\\=\left(0{,}1192;\ -0{,}1018\right)+\left(-0{,}0597;\ -0{,}0421\right)=\left(0{,}0595;\ -0{,}1439\right)\end{gathered}"></div><p>Сол есептеу тағы бір рет. 1-тактіде <span class="math-inline" data-tex="c_0 = 0"></span>, сондықтан <span class="math-inline" data-tex="da_f = dc_1\odot c_0\odot\ldots = 0"></span>: бірінші тактінің ұмыту қақпасы градиент алмайды, өйткені оның ұмытатын ештеңесі болған жоқ. Бұл көріністен кейінгі кестеде көрінеді: 1-тактіде <span class="math-inline" data-tex="da_f"></span> жолы нөлге тең.</p>
    </div>
    <div class="step-panel" data-on="lines cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="cell1 cell2 cell3">
      <div class="step-kicker">7-қадам · салмақ градиенттері</div>
      <h4>Салмақтар ортақ, сондықтан тактілердің үлестері қосылады</h4>
      <div class="math-display" data-tex="\begin{gathered}dW_{xk}=\sum_t x_t^{\top}da_{k,t},\qquad dW_{hk}=\sum_t h_{t-1}^{\top}da_{k,t},\qquad db_k=\sum_t da_{k,t}\\db_f=\left(-0{,}0065;\ 0{,}0022\right),\quad db_i=\left(0{,}0012;\ 0{,}0053\right)\\db_g=\left(-0{,}0286;\ -0{,}1169\right),\quad db_o=\left(-0{,}0042;\ 0{,}0124\right)\end{gathered}"></div><p>Барлық такт бір матрицаларды қолданады, сондықтан әр матрицаның градиенті тактілер үлестерінің қосындысына тең. Формула RNN-дегідей, тек төрт қабат үшін қайталанады: тактінің транспонирленген кірісі предактивация градиентіне көбейтіледі. Ығысулар үшін <span class="math-inline" data-tex="da"></span> мәндерін тактілер бойынша қосу жеткілікті: бұл көріністен кейінгі кесте жолдарының қосындысы.</p>
    </div>
    <div class="step-panel" data-on="lines cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="lines v1 v2">
      <div class="step-kicker">8-қадам · артқа екі жол</div>
      <h4>Жоғарғы сызықта тек <span class="math-inline" data-tex="f"></span> мәндерінің көбейтіндісі қалады</h4>
      <div class="math-display" data-tex="\begin{gathered}dc_3\odot f_3\odot f_2\\=\left(-0{,}0063;\ -0{,}0579\right)\odot\left(0{,}8401;\ 0{,}7543\right)\odot\left(0{,}6650;\ 0{,}8155\right)\\=\left(-0{,}0035;\ -0{,}0356\right)\end{gathered}"></div><p>Үшінші тактінің қатесі жоғарғы сызықпен бірінші тактінің жадына қалай жететінін қарайық: <span class="math-inline" data-tex="dc_3"></span> алдымен <span class="math-inline" data-tex="f_3"></span> мәніне, содан кейін <span class="math-inline" data-tex="f_2"></span> мәніне көбейтіледі. Бұл жолда матрицалар да, <span class="math-inline" data-tex="\tanh"></span> туындылары да жоқ, тек желі өзі таңдайтын ұмыту қақпасының мәндері бар. Біздің мысалда олар 0,67–0,84, екі тактіде сигнал шамамен екі есе әлсірейді. Қақпалар 0,99 ұстап тұрса, жүз тактіден кейін <span class="math-inline" data-tex="0{,}99^{100}\approx0{,}37"></span> қалады.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көрініс фокуста тұрғанда қадамдарды батырмалармен немесе пернетақтадағы ← → пернелерімен ауыстырыңыз.</p>

### Қолмен есептейік: үшінші тактідегі кері өту

<p>
  Соңынан бастаймыз. Формулалар тура өтудің екі жолынан, <span class="math-inline" data-tex="c_t = f_t\odot c_{t-1} + i_t\odot g_t"></span> және <span class="math-inline" data-tex="h_t = o_t\odot \tanh c_t"></span>, тізбектік ережемен шығарылады; туындылар туралы анықтама жоғарыда берілген.
</p>

<div class="worked-example">
<div class="worked-label">Логиттер және h₃ бойынша градиент</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="dz_3=\frac{\hat y_3-y_3}{3},\qquad dh_3=dz_3W_{hy}^{\top}+dh_3^{\text{next}}"></div><div class="worked-trace-note">соңғы тактіден кейін ештеңе келмейді: <span class="math-inline" data-tex="dh_3^{\text{next}} = 0"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dz₃</div><div class="math-display worked-trace-math" data-tex="dz_3=\frac{\left(0{,}2444;\ 0{,}2807;\ 0{,}2152;\ 0{,}2598\right)-(0;\,0;\,0;\,1)}{3}=\left(0{,}0815;\ 0{,}0936;\ 0{,}0717;\ -0{,}2467\right)"></div><div class="worked-trace-note">нысана pass, төртінші координата</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dh₃, 1-сі</div><div class="math-display worked-trace-math" data-tex="0{,}0815\cdot0{,}3+0{,}0936\cdot(-0{,}5)+0{,}0717\cdot0{,}8+(-0{,}2467)\cdot0{,}2=-0{,}0143"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hy}"></span> матрицасының бірінші жолы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dh₃, 2-сі</div><div class="math-display worked-trace-math" data-tex="0{,}0815\cdot(-0{,}7)+0{,}0936\cdot0{,}6+0{,}0717\cdot0{,}1+(-0{,}2467)\cdot0{,}4=-0{,}0924"></div><div class="worked-trace-note">екінші жол</div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">h₃-тен жадқа және шығыс қақпасына</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формулалар</div><div class="math-display worked-trace-math" data-tex="dc_3=dh_3\odot o_3\odot\left(1-\tanh^2c_3\right)+dc_4\odot f_4,\qquad do_3=dh_3\odot\tanh c_3"></div><div class="worked-trace-note"><span class="math-inline" data-tex="dc_4 = 0"></span>: 4-такт жоқ</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dc₃, 1-сі</div><div class="math-display worked-trace-math" data-tex="-0{,}0143\cdot0{,}4456\cdot(1-0{,}1109^2)=-0{,}0063"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dc₃, 2-сі</div><div class="math-display worked-trace-math" data-tex="-0{,}0924\cdot0{,}6320\cdot(1-0{,}0948^2)=-0{,}0579"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">do₃</div><div class="math-display worked-trace-math" data-tex="do_3=\left(-0{,}0143;\ -0{,}0924\right)\odot\left(0{,}1109;\ 0{,}0948\right)=\left(-0{,}0016;\ -0{,}0088\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">3-такт предактивацияларының градиенттері</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">f, i формулалары</div><div class="math-display worked-trace-math" data-tex="da_f=dc\odot c_{t-1}\odot f(1-f),\qquad da_i=dc\odot g\odot i(1-i)"></div><div class="worked-trace-note">мән бойынша градиент × активация туындысы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">g, o формулалары</div><div class="math-display worked-trace-math" data-tex="da_g=dc\odot i\odot(1-g^2),\qquad da_o=do\odot o(1-o)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_f, 1-сі</div><div class="math-display worked-trace-math" data-tex="-0{,}0063\cdot0{,}4193\cdot0{,}8401\cdot0{,}1599=-0{,}0004"></div><div class="worked-trace-note">c₂: қақпа әлсіреткен жад</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_i, 1-сі</div><div class="math-display worked-trace-math" data-tex="-0{,}0063\cdot(-0{,}3959)\cdot0{,}6085\cdot0{,}3915=0{,}0006"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_g, 1-сі</div><div class="math-display worked-trace-math" data-tex="-0{,}0063\cdot0{,}6085\cdot(1-(-0{,}3959)^2)=-0{,}0032"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_o, 1-сі</div><div class="math-display worked-trace-math" data-tex="-0{,}0016\cdot0{,}4456\cdot0{,}5544=-0{,}0004"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">бәрі: f, i</div><div class="math-display worked-trace-math" data-tex="da_f=\left(-0{,}0004;\ -0{,}0002\right),\qquad da_i=\left(0{,}0006;\ -0{,}0023\right)"></div><div class="worked-trace-note">екінші координаталар дәл осылай есептеледі</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">бәрі: g, o</div><div class="math-display worked-trace-math" data-tex="da_g=\left(-0{,}0032;\ -0{,}0293\right),\qquad da_o=\left(-0{,}0004;\ -0{,}0020\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">2-тактіге не кетеді</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">жад бойынша</div><div class="math-display worked-trace-math" data-tex="dc_3\odot f_3=\left(-0{,}0063;\ -0{,}0579\right)\odot\left(0{,}8401;\ 0{,}7543\right)=\left(-0{,}0053;\ -0{,}0437\right)"></div><div class="worked-trace-note">тек қақпаға көбейту</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">шығыс бойынша</div><div class="math-display worked-trace-math" data-tex="dh_2^{\text{next}}=da_iW_{hi}^{\top}+da_fW_{hf}^{\top}+da_gW_{hg}^{\top}+da_oW_{ho}^{\top}"></div><div class="worked-trace-note">h₂ 3-тактінің төрт қабатына да кірген</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">i және f</div><div class="math-display worked-trace-math" data-tex="\left(0{,}0004;\ -0{,}0006\right)\;+\;\left(-0{,}0001;\ 0{,}0000\right)"></div><div class="worked-trace-note">кіріс және ұмыту қақпаларының үлестері</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">g және o</div><div class="math-display worked-trace-math" data-tex="+\;\left(0{,}0046;\ -0{,}0150\right)\;+\;\left(-0{,}0004;\ -0{,}0003\right)"></div><div class="worked-trace-note">үміткер мен шығыс қақпасының үлестері</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">қосынды</div><div class="math-display worked-trace-math" data-tex="dh_2^{\text{next}}=\left(0{,}0044;\ -0{,}0159\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

### Қолмен есептейік: 2-такт екі ағынды жинайды

<p>
  Екінші тактіде өз қатесіне үшінші тактіден келгені қосылады. Әрі қарай формулалар сол күйінде.
</p>

<div class="worked-example">
<div class="worked-label">dh₂ және dc₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">dh₂</div><div class="math-display worked-trace-math" data-tex="dh_2=dz_2W_{hy}^{\top}+dh_2^{\text{next}}=\left(-0{,}2015;\ -0{,}0026\right)+\left(0{,}0044;\ -0{,}0159\right)=\left(-0{,}1971;\ -0{,}0185\right)"></div><div class="worked-trace-note">өзінікі + 3-тактіден</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h арқылы</div><div class="math-display worked-trace-math" data-tex="dh_2\odot o_2\odot(1-\tanh^2c_2)=\left(-0{,}0845;\ -0{,}0080\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">сызықпен</div><div class="math-display worked-trace-math" data-tex="dc_3\odot f_3=\left(-0{,}0053;\ -0{,}0437\right)"></div><div class="worked-trace-note">жоғарыда есептелген</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dc₂</div><div class="math-display worked-trace-math" data-tex="dc_2=\left(-0{,}0845;\ -0{,}0080\right)+\left(-0{,}0053;\ -0{,}0437\right)=\left(-0{,}0898;\ -0{,}0516\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="lstm-table"><table class="shape-table">
  <tr><th>шама</th><th>1-такт</th><th>2-такт</th><th>3-такт</th></tr>
  <tr><td><span class="math-inline" data-tex="dh_t"></span></td><td>(0,2187; −0,2021)</td><td>(−0,1971; −0,0185)</td><td>(−0,0143; −0,0924)</td></tr>
  <tr><td><span class="math-inline" data-tex="dc_t"></span>, <span class="math-inline" data-tex="h_t"></span> арқылы</td><td>(0,1192; −0,1018)</td><td>(−0,0845; −0,0080)</td><td>(−0,0063; −0,0579)</td></tr>
  <tr><td><span class="math-inline" data-tex="dc_t"></span>, <span class="math-inline" data-tex="c_{t+1}"></span> жадынан</td><td>(−0,0597; −0,0421)</td><td>(−0,0053; −0,0437)</td><td>(0,0000; 0,0000)</td></tr>
  <tr><td><span class="math-inline" data-tex="dc_t"></span></td><td>(0,0595; −0,1439)</td><td>(−0,0898; −0,0516)</td><td>(−0,0063; −0,0579)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_f"></span></td><td>(0,0000; 0,0000)</td><td>(−0,0062; 0,0023)</td><td>(−0,0004; −0,0002)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_i"></span></td><td>(0,0078; 0,0152)</td><td>(−0,0072; −0,0075)</td><td>(0,0006; −0,0023)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_g"></span></td><td>(0,0243; −0,0731)</td><td>(−0,0497; −0,0145)</td><td>(−0,0032; −0,0293)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_o"></span></td><td>(0,0157; 0,0145)</td><td>(−0,0195; −0,0001)</td><td>(−0,0004; −0,0020)</td></tr>
</table></div>

<div class="worked-example">
<div class="worked-label">Салмақ градиенттері: тактілер бойынша қосынды</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формулалар</div><div class="math-display worked-trace-math" data-tex="dW_{xk}=\sum_{t}x_t^{\top}da_{k,t},\qquad dW_{hk}=\sum_t h_{t-1}^{\top}da_{k,t},\qquad db_k=\sum_t da_{k,t}"></div><div class="worked-trace-note">k = i, f, g, o</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">db_f</div><div class="math-display worked-trace-math" data-tex="db_f=\left(0{,}0000;\ 0{,}0000\right)+\left(-0{,}0062;\ 0{,}0023\right)+\left(-0{,}0004;\ -0{,}0002\right)=\left(-0{,}0065;\ 0{,}0022\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="da_f"></span> жолының тактілер бойынша қосындысы</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dW_xf</div><div class="math-display worked-trace-math" data-tex="dW_{xf}=\begin{bmatrix}0{,}0000&amp;0{,}0000\\-0{,}0062&amp;0{,}0023\\-0{,}0004&amp;-0{,}0002\\0{,}0000&amp;0{,}0000\end{bmatrix}"></div><div class="worked-trace-note">токен жолы ол кіріс болған тактінің <span class="math-inline" data-tex="da_f"></span> мәніне тең</div></div>
</div>
<p class="worked-reading">⟨BOS⟩ кіріс болғанымен, <span class="math-inline" data-tex="dW_{xf}"></span> матрицасындағы оның жолы нөлге тең: бірінші тактіде <span class="math-inline" data-tex="c_0 = 0"></span>, сондықтан ұмыту қақпасы ештеңеге әсер еткен жоқ. pass жолы нөлге тең, өйткені pass бірде-бір рет кіріс болмаған.</p>
</div>

### Градиентті тексеру және оқыту қадамы

<p>
  Мұндай есептеуде қателесу оңай, қатені байқау қиын, сондықтан оны сандық жолмен тексереді. 68 параметрдің әрқайсысын <span class="math-inline" data-tex="\pm\varepsilon"></span> шамасына жылжытып, шығынды қайта есептейді де, айырманы <span class="math-inline" data-tex="2\varepsilon"></span> мәніне бөледі. <span class="math-inline" data-tex="\varepsilon = 10^{-6}"></span> болғанда аналитикалық градиенттен ең үлкен ауытқу <span class="math-inline" data-tex="1{,}7\cdot10^{-10}"></span>: формулалар дұрыс.
</p>

<div class="worked-example">
<div class="worked-label">Градиенттік түсудің бір қадамы</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="\theta\leftarrow\theta-\eta\,d\theta,\qquad \eta=0{,}5"></div><div class="worked-trace-note">68 шаманың әрқайсысы үшін</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">мысал</div><div class="math-display worked-trace-math" data-tex="b_f\leftarrow(1;\,1)-0{,}5\cdot\left(-0{,}0065;\ 0{,}0022\right)=\left(1{,}0033;\ 0{,}9989\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">шығын</div><div class="math-display worked-trace-math" data-tex="\mathcal L:\ 1{,}4202\ \to\ 1{,}3606"></div><div class="worked-trace-note">RNN-де дәл сондай қадам 1,5192 → 1,3478 берген</div></div>
</div>
</div>

## 6-бөлім. Градиент неге басына дейін жетеді

<p>
  Жадтың тактіден тактіге өтуіне тағы бір рет қарайық. Қақпалар өткенге тәуелді болмаса, <span class="math-inline" data-tex="\partial c_t/\partial c_{t-1} = \operatorname{diag}(f_t)"></span> болар еді, бұл қақпа мәндері тұрған диагональ матрица. Шын мәнінде <span class="math-inline" data-tex="c_{t-1}"></span> жады <span class="math-inline" data-tex="c_t"></span> мәніне айналма жолмен де әсер етеді: төрт қабаттың бәрі тәуелді болатын <span class="math-inline" data-tex="h_{t-1} = o_{t-1}\odot\tanh c_{t-1}"></span> арқылы. Бұл айналма қосылғыштар RNN-дегідей құрылған: оларда <span class="math-inline" data-tex="W_{h\cdot}"></span> матрицалары мен активация туындылары бар, олар да солай тез өшеді. Тура жол қалады: ондағы градиент <span class="math-inline" data-tex="k"></span> тактіде саны <span class="math-inline" data-tex="k"></span> болатын <span class="math-inline" data-tex="f"></span> векторларының көбейтіндісіне көбейтіледі.
</p>

<div class="math-display" data-tex="\frac{\partial c_T}{\partial c_k}\Big|_{\text{тура жол}}=\operatorname{diag}\left(f_T\odot f_{T-1}\odot\cdots\odot f_{k+1}\right)"></div>

<p>
  Бұл әлі кепілдік емес. Ұмыту қақпалары 0,5 шамасында болса, мұндай елу санның көбейтіндісі <span class="math-inline" data-tex="10^{-15}"></span>, бұл RNN-дегіден де нашар. Ұзақ жад желі керек белгі жатқан жад координаталарында <span class="math-inline" data-tex="f\approx1"></span> ұстағанда ғана пайда болады. Төменде 1-бөлімдегі тәжірибенің 50 ұзындығындағы нақты градиенттері берілген: RNN үшін <span class="math-inline" data-tex="\partial\mathcal L/\partial h_k"></span> нормасы, LSTM үшін <span class="math-inline" data-tex="\partial\mathcal L/\partial c_k"></span> нормасы, екеуі де соңғы тактідегі мәннің үлесі түрінде.
</p>

<div class="slider-stage" id="grStage">
<div class="slider-grid">
<div class="stage-figure">
<svg id="grSvg" viewBox="0 0 680 420" role="img" aria-label="RNN мен LSTM градиентінің оқытуға дейінгі және кейінгі нормасы, артқа қарай тактілер бойынша"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><foreignObject x="22" y="348" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-10}"></div></foreignObject><line x1="70" y1="328" x2="650" y2="328" class="ls-grid"/><foreignObject x="22" y="316" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-9}"></div></foreignObject><line x1="70" y1="296" x2="650" y2="296" class="ls-grid"/><foreignObject x="22" y="284" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-8}"></div></foreignObject><line x1="70" y1="264" x2="650" y2="264" class="ls-grid"/><foreignObject x="22" y="252" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-7}"></div></foreignObject><line x1="70" y1="232" x2="650" y2="232" class="ls-grid"/><foreignObject x="22" y="220" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-6}"></div></foreignObject><line x1="70" y1="200" x2="650" y2="200" class="ls-grid"/><foreignObject x="22" y="188" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-5}"></div></foreignObject><line x1="70" y1="168" x2="650" y2="168" class="ls-grid"/><foreignObject x="22" y="156" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-4}"></div></foreignObject><line x1="70" y1="136" x2="650" y2="136" class="ls-grid"/><foreignObject x="22" y="124" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-3}"></div></foreignObject><line x1="70" y1="104" x2="650" y2="104" class="ls-grid"/><foreignObject x="22" y="92" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-2}"></div></foreignObject><line x1="70" y1="72" x2="650" y2="72" class="ls-grid"/><foreignObject x="22" y="60" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-1}"></div></foreignObject><line x1="70" y1="40" x2="650" y2="40" class="ls-grid"/><foreignObject x="22" y="28" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="1"></div></foreignObject><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="70" y1="40" x2="70" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">такт нөмірі t (1 = бірінші токен, 50 = жауап)</text><text x="70" y="26" text-anchor="start" class="ls-cap">градиент нормасы, соңғы тактіге қатысты үлес</text><text x="70" y="380" text-anchor="middle" class="ls-tick">1</text><text x="176.53" y="380" text-anchor="middle" class="ls-tick">10</text><text x="294.9" y="380" text-anchor="middle" class="ls-tick">20</text><text x="413.27" y="380" text-anchor="middle" class="ls-tick">30</text><text x="531.63" y="380" text-anchor="middle" class="ls-tick">40</text><text x="650" y="380" text-anchor="middle" class="ls-tick">50</text><path id="gl_rnn" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-linejoin="round"/><path id="gl_lstm1" fill="none" stroke="#8FB3DC" stroke-width="3.2" stroke-linejoin="round"/><path id="gl_lstm3" fill="none" stroke="#3576C0" stroke-width="3.2" stroke-linejoin="round"/><rect x="96" y="272" width="22" height="5" fill="#C30B0A"/><foreignObject x="126" y="263" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#111111;font-weight:400"><span>RNN: <span data-tex="\|\partial L/\partial h\|"></span></span></div></foreignObject><rect x="96" y="296" width="22" height="5" fill="#8FB3DC"/><foreignObject x="126" y="287" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=1"></span>: <span data-tex="\|\partial L/\partial c\|"></span></span></div></foreignObject><rect x="96" y="320" width="22" height="5" fill="#3576C0"/><foreignObject x="126" y="311" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=3"></span>: <span data-tex="\|\partial L/\partial c\|"></span></span></div></foreignObject></svg>
</div>
<div class="slider-panel">
<div class="range-label">желінің күйі</div>
<div class="toggle-row"><button type="button" data-ph="init" aria-pressed="true">оқытуға дейін</button><button type="button" data-ph="trained" aria-pressed="false">кейін</button></div>
<div id="grK1" class="live-number small" style="color:#C30B0A"></div>
<div class="live-caption">RNN: градиенттің бірінші токенге жеткен үлесі</div>
<div id="grK3" class="live-number small"></div>
<div class="live-caption">b<sub>f</sub> = 3 болатын LSTM: сол шама жад сызығымен</div>
<div id="grNote" class="live-caption"></div>
</div>
</div>
</div>
<p class="stage-hint">Сол жақта тізбектің бірінші токені, оң жақта қате есептелетін соңғы такт. Графикте ұзындығы 50 болатын 256 тізбек бойынша орташаланған нақты градиенттер көрсетілген.</p>
<script>
(function () {
  var D = {"rnn_init": [-13.28, -12.965, -12.67, -12.437, -12.248, -12.092, -11.9, -11.573, -11.185, -10.816, -10.495, -10.225, -10.007, -9.834, -9.69, -9.461, -9.089, -8.689, -8.333, -8.032, -7.773, -7.57, -7.414, -7.27, -7.003, -6.601, -6.204, -5.865, -5.567, -5.322, -5.134, -4.994, -4.844, -4.529, -4.111, -3.727, -3.397, -3.115, -2.887, -2.712, -2.592, -2.42, -2.037, -1.614, -1.239, -0.937, -0.66, -0.5, -0.185, 0.0], "rnn_trained": [-8.028, -7.804, -7.631, -7.465, -7.298, -7.131, -6.964, -6.798, -6.631, -6.464, -6.297, -6.131, -5.964, -5.798, -5.632, -5.465, -5.298, -5.132, -4.965, -4.799, -4.631, -4.465, -4.298, -4.131, -3.964, -3.798, -3.631, -3.465, -3.298, -3.134, -2.968, -2.801, -2.635, -2.469, -2.304, -2.138, -1.973, -1.807, -1.645, -1.483, -1.32, -1.154, -0.993, -0.84, -0.692, -0.534, -0.374, -0.236, -0.141, 0.0], "lstm1_init": [-4.443, -4.38, -4.315, -4.247, -4.176, -4.106, -4.033, -3.96, -3.886, -3.813, -3.741, -3.668, -3.595, -3.523, -3.451, -3.379, -3.308, -3.237, -3.167, -3.097, -3.029, -2.96, -2.891, -2.823, -2.756, -2.689, -2.622, -2.556, -2.491, -2.426, -2.36, -2.294, -2.228, -2.16, -2.091, -2.019, -1.944, -1.865, -1.78, -1.688, -1.589, -1.482, -1.369, -1.251, -1.126, -0.998, -0.866, -0.731, -0.593, -0.447], "lstm1_trained": [-11.18, -10.973, -10.763, -10.55, -10.337, -10.127, -9.911, -9.697, -9.48, -9.266, -9.053, -8.84, -8.624, -8.41, -8.197, -7.984, -7.77, -7.557, -7.345, -7.13, -6.921, -6.707, -6.494, -6.281, -6.069, -5.856, -5.646, -5.434, -5.228, -5.02, -4.803, -4.595, -4.385, -4.173, -3.961, -3.75, -3.539, -3.328, -3.113, -2.896, -2.678, -2.455, -2.229, -1.997, -1.759, -1.516, -1.268, -1.014, -0.756, -0.51], "lstm3_init": [-1.518, -1.546, -1.571, -1.591, -1.607, -1.619, -1.627, -1.633, -1.637, -1.639, -1.639, -1.637, -1.634, -1.63, -1.625, -1.619, -1.611, -1.603, -1.593, -1.581, -1.569, -1.556, -1.541, -1.525, -1.508, -1.49, -1.47, -1.449, -1.427, -1.405, -1.381, -1.357, -1.331, -1.305, -1.278, -1.25, -1.221, -1.192, -1.162, -1.132, -1.101, -1.07, -1.038, -1.006, -0.973, -0.941, -0.907, -0.873, -0.838, -0.801], "lstm3_trained": [-5.551, -5.495, -5.42, -5.359, -5.31, -5.269, -5.232, -5.199, -5.168, -5.139, -5.112, -5.085, -5.059, -5.034, -5.009, -4.984, -4.959, -4.935, -4.911, -4.886, -4.863, -4.838, -4.815, -4.791, -4.767, -4.743, -4.719, -4.695, -4.672, -4.648, -4.624, -4.6, -4.577, -4.553, -4.529, -4.506, -4.482, -4.458, -4.435, -4.411, -4.387, -4.364, -4.34, -4.316, -4.293, -4.269, -4.246, -4.22, -4.213, -4.074]}, I = {"f_mean3": 0.9802508354187012, "f_unit3": 0.9995831774205578, "f_unit3_min": 0.9988524913787842, "f_init": 0.9500448107719421, "f_init1": 0.7247270941734314, "acc": {"rnn": 0.4880000054836273, "lstm1": 0.47850000858306885, "lstm3": 1.0}};
  var root = document.getElementById('grStage'); if (!root) return;
  function X(k) { return 650 - k / 49 * 580; }
  function Y(e) { e = Math.max(-10.3, Math.min(0.3, e)); return 360 - (e + 10) / 10 * 320; }
  function sci(e) { var v = Math.pow(10, e); if (v >= 0.01) return v.toFixed(2).replace('.', ','); var p = Math.floor(e), m = Math.pow(10, e - p); return m.toFixed(1).replace('.', ',') + '·10' + String(p).replace('-', '⁻').replace(/[0-9]/g, function (c) { return '⁰¹²³⁴⁵⁶⁷⁸⁹'[+c]; }); }
  function pct(v) { return (v * 100).toFixed(1).replace('.', ',') + ' %'; }
  function draw(ph) {
    ['rnn', 'lstm1', 'lstm3'].forEach(function (m) {
      var a = D[m + '_' + ph], d = '';
      for (var t = 0; t < a.length; t++) { var k = a.length - 1 - t; d += (t ? 'L' : 'M') + X(k).toFixed(1) + ' ' + Y(a[t]).toFixed(1) + ' '; }
      document.getElementById('gl_' + m).setAttribute('d', d);
    });
    document.getElementById('grK1').textContent = sci(D['rnn_' + ph][0]);
    document.getElementById('grK3').textContent = sci(D['lstm3_' + ph][0]);
    document.getElementById('grNote').innerHTML = ph === 'init'
      ? 'Оқытуға дейін ұмыту қақпалары орта есеппен ' + I.f_init1.toFixed(2).replace('.', ',') + ' (b<sub>f</sub> = 1) және ' + I.f_init.toFixed(2).replace('.', ',') + ' (b<sub>f</sub> = 3).'
      : 'Оқытудан кейінгі дәлдік: RNN ' + pct(I.acc.rnn) + ', LSTM (b<sub>f</sub> = 1) ' + pct(I.acc.lstm1) + ', LSTM (b<sub>f</sub> = 3) ' + pct(I.acc.lstm3) + '. Жауап сақталатын координатаның ұмыту қақпасы орта есеппен ' + I.f_unit3.toFixed(4).replace('.', ',') + '.';
    root.querySelectorAll('[data-ph]').forEach(function (b) { b.setAttribute('aria-pressed', String(b.dataset.ph === ph)); });
  }
  root.querySelectorAll('[data-ph]').forEach(function (b) { b.addEventListener('click', function () { draw(b.dataset.ph); }); });
  draw('init');
})();
</script>

<p>
  Оқытуға дейін бірінші токенге соңғы такт градиентінің мынадай үлесі жетеді: RNN-де 5,3·10⁻¹⁴, LSTM-де ығысу 1 болғанда 3,6·10⁻⁵, ығысу 3 болғанда 3,0·10⁻². Тәжірибенің нәтижесін осы шешеді: желі жауап пен бірінші токеннің байланысын осы байланыстан шыққан градиент салмақтарға жеткенде ғана үйрене алады.
</p>

<p>
  Оқытудан кейін ығысуы 3 болатын LSTM бірінші токен жатқан жад координатасында ұмыту қақпасын орта есеппен 0,9996 деңгейінде ұстайды (минимумы 0,9989), ал жад бойынша градиент соңғы тактіден біріншіге дейін бар болғаны 30 есе өзгереді. Дегенмен көк сызық тұтасымен төмен жатыр: соңғы тактіде градиенттің бәрін дерлік <span class="math-inline" data-tex="c"></span> емес, <span class="math-inline" data-tex="h"></span> алады. Биіктігіне емес, көлбеуіне қарау керек. RNN-де оқытудан кейін де градиент 50 тактіде 1,1·10⁸ есе төмендейді. Ығысуы 1 болатын LSTM-де ұмыту қақпалары оқытудан кейін орта есеппен 0,51, бұл бастапқыдан кіші, сондықтан градиент RNN-дегіден тезірек өшеді.
</p>

### Ұмыту қақпасының ығысуы

<p>
  Қақпа салмақтары кішкентай кезде <span class="math-inline" data-tex="f\approx\sigma(b_f)"></span>. Осыдан қарапайым тәсіл шығады, оны Gers және әріптестері 2000 жылы ұсынған, Jozefowicz және әріптестері 2015 жылы растаған: <span class="math-inline" data-tex="b_f"></span> мәнін бірмен немесе одан үлкен санмен инициализациялау, сонда қақпалар оқытудың бірінші қадамынан бастап жадтың көп бөлігін өткізеді. PyTorch-та ығысулар әдепкіде нөлге жақын кездейсоқ сандар, яғни <span class="math-inline" data-tex="f\approx0{,}5"></span>. Ығысуды 8-бөлімдегі кодтағыдай өзіңіз қоюыңыз керек.
</p>

<div class="worked-example">
<div class="worked-label">T = 50 болғанда бірінші токенге градиенттің қаншасы жетеді</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">формула</div><div class="math-display worked-trace-math" data-tex="f=\sigma(b_f),\qquad \text{49 тактіден кейін: } f^{49}"></div><div class="worked-trace-note">қақпа салмақтары кішкентай кезде f ≈ σ(b_f)</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">b_f = 0</div><div class="math-display worked-trace-math" data-tex="\sigma(0)=0{,}5,\qquad 0{,}5^{49}=1{,}8\cdot10^{-15}"></div><div class="worked-trace-note">әдепкі ығысу</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">b_f = 1</div><div class="math-display worked-trace-math" data-tex="\sigma(1)=0{,}7311,\qquad 0{,}7311^{49}=2{,}2\cdot10^{-7}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">b_f = 3</div><div class="math-display worked-trace-math" data-tex="\sigma(3)=0{,}9526,\qquad 0{,}9526^{49}=0{,}0925"></div><div class="worked-trace-note">400 мың есе көп</div></div>
</div>
<p class="worked-reading">Бағалау жуық: нақты қақпалар кіріске тәуелді, есепте олар орта есеппен 0,72 және 0,95. Бірақ шаманың ретін ол дұрыс береді, жоғарыдағы графикте де осы көрінеді.</p>
</div>

<div class="callout-red">
  <strong>Клиппинг бәрібір керек.</strong> Жад сызығы өшуден қорғайды, бірақ жарылудан қорғамайды: <span class="math-inline" data-tex="h"></span> пен төрт <span class="math-inline" data-tex="W_{h\cdot}"></span> матрицасы арқылы өтетін жолдар градиентті RNN-дегідей күшейте алады, ал <span class="math-inline" data-tex="c_t"></span> өзі шектелмеген және өсуі мүмкін. 1-бөлімдегі тәжірибеде 1 нормасы бойынша клиппинг үш модельдің бәрінде қосылған.
</div>

## 7-бөлім. Тензор пішіндері және бір үлкен матрица

<div class="stage" id="stageShapes" tabindex="0">
  <div class="stage-figure">
<svg id="lsS" viewBox="0 0 960 412" role="img" aria-label="LSTM тензорларының пішіндері: біріктірілген матрицаға бір рет көбейту және төрт қабатқа бөлу"><style>#lsS { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsS-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsS-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsS-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsS-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsS-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="r1"><rect x="40" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="57" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0</text><rect x="74" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="91" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="108" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="125" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0</text><rect x="142" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="159" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0</text><foreignObject x="78" y="33" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="x_2"></div></foreignObject><text x="108" y="112" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">you · [1 × 4]</text><text x="214" y="84" font-size="28" fill="#111111" text-anchor="middle" font-weight="400">·</text><rect x="240" y="32" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="32" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="32" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="32" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="32" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="32" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="32" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="32" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="54" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="54" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="54" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="54" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="54" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="54" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="54" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="54" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="76" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="76" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="76" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="76" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="76" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="76" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="76" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="76" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="98" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="98" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="98" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="98" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="98" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="98" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="98" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="98" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><foreignObject x="336" y="5" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="W_x"></div></foreignObject><text x="376" y="138" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[4 × 8] · i, f, g, o бағандары</text><text x="540" y="84" font-size="24" fill="#111111" text-anchor="middle" font-weight="400">=</text><rect x="572" y="62" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="606" y="62" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="640" y="62" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="674" y="62" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="708" y="62" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="742" y="62" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="776" y="62" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="810" y="62" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><foreignObject x="608" y="33" width="200" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111" data-tex="x_2W_x"></div></foreignObject><text x="708" y="112" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 8]</text></g>
<g data-key="r2"><rect x="40" y="186" width="50" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><rect x="90" y="186" width="50" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><foreignObject x="60" y="157" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="h_1"></div></foreignObject><text x="90" y="236" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 2]</text><text x="214" y="206" font-size="28" fill="#111111" text-anchor="middle" font-weight="400">·</text><rect x="240" y="178" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="178" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="178" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="178" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="178" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="178" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="178" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="178" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="200" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="200" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="200" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="200" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="200" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="200" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="200" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="200" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><foreignObject x="336" y="151" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="W_h"></div></foreignObject><text x="376" y="240" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[2 × 8]</text><text x="540" y="206" font-size="24" fill="#111111" text-anchor="middle" font-weight="400">=</text><rect x="572" y="186" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="606" y="186" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="640" y="186" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="674" y="186" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="708" y="186" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="742" y="186" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="776" y="186" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="810" y="186" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><foreignObject x="608" y="157" width="200" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111" data-tex="h_1W_h"></div></foreignObject><text x="708" y="236" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 8]</text></g>
<g data-key="r3"><text x="240" y="296" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">екі жол мен ығысудың қосындысы</text><foreignObject x="533" y="276" width="30" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="a"></div></foreignObject><rect x="572" y="276" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="606" y="276" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="640" y="276" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="674" y="276" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="708" y="276" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="742" y="276" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="776" y="276" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="810" y="276" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><text x="708" y="324" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 8]</text></g>
<g data-key="r4"><foreignObject x="34" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106" data-tex="i_2"></div></foreignObject><foreignObject x="77" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="40" y="362" width="44" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="84" y="362" width="44" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><foreignObject x="184" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#C30B0A" data-tex="f_2"></div></foreignObject><foreignObject x="227" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="190" y="362" width="44" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="234" y="362" width="44" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><foreignObject x="334" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#3576C0" data-tex="g_2"></div></foreignObject><foreignObject x="377" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="340" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="384" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><foreignObject x="484" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#73B222" data-tex="o_2"></div></foreignObject><foreignObject x="527" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="490" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="534" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/></g>
<g data-key="r5"><foreignObject x="654" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#2A5E9B" data-tex="c_2"></div></foreignObject><rect x="660" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="704" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><foreignObject x="794" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="h_2"></div></foreignObject><rect x="800" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="844" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="r1 r2 r3 r4 r5" data-focus="r1 r2">
      <div class="step-kicker">1-қадам · жалпы көрініс</div>
      <h4>Бір матрицадағы төрт қабат</h4>
      <div class="math-display" data-tex="A=X_tW_x+H_{t-1}W_h+b,\qquad W_x\in\mathbb R^{E\times 4H},\quad W_h\in\mathbb R^{H\times 4H}"></div><p>Өлшемі <span class="math-inline" data-tex="[E\times H]"></span> болатын төрт <span class="math-inline" data-tex="W_{xi}, W_{xf}, W_{xg}, W_{xo}"></span> матрицасының орнына оларды бағандар бойынша біріктіріп, өлшемі <span class="math-inline" data-tex="[E\times 4H]"></span> болатын бір <span class="math-inline" data-tex="W_x"></span> алады. <span class="math-inline" data-tex="W_h"></span> мен ығысулар да солай біріктіріледі. Сонда бүкіл тактіге сегіз кіші көбейтудің орнына екі матрицалық көбейту мен бір қосу жетеді. Видеокартада бұл едәуір жылдам. Қадамдардың формулаларындағы сандар біздің мысалдың екінші тактісінен алынған.</p>
    </div>
    <div class="step-panel" data-on="r1" data-focus="r1">
      <div class="step-kicker">2-қадам · кіріс</div>
      <h4><span class="math-inline" data-tex="x_2W_x"></span>: ұзындығы <span class="math-inline" data-tex="4H"></span> жол</h4>
      <div class="math-display" data-tex="\begin{gathered}x_2W_x\in\mathbb R^{1\times8}\\=\left(0{,}5;\ -0{,}2;\ -0{,}4;\ 0{,}5;\ 0{,}2;\ 0{,}9;\ 0{,}1;\ -0{,}3\right)\end{gathered}"></div><p><span class="math-inline" data-tex="x_2"></span> жолының пішіні <span class="math-inline" data-tex="[1\times4]"></span>, <span class="math-inline" data-tex="W_x"></span> пішіні <span class="math-inline" data-tex="[4\times8]"></span>, көбейтіндінің пішіні <span class="math-inline" data-tex="[1\times 8]"></span>. you сөзінің one-hot векторы <span class="math-inline" data-tex="W_x"></span> матрицасының екінші жолын, яғни төрт матрицаның қатар тұрған екінші жолдарын таңдайды: <span class="math-inline" data-tex="W_{xi}"></span> матрицасынан <span class="math-inline" data-tex="(0{,}5;\,-0{,}2)"></span>, <span class="math-inline" data-tex="W_{xf}"></span> матрицасынан <span class="math-inline" data-tex="(-0{,}4;\,0{,}5)"></span> және осылай әрі қарай.</p>
    </div>
    <div class="step-panel" data-on="r2" data-focus="r2">
      <div class="step-kicker">3-қадам · жад</div>
      <h4><span class="math-inline" data-tex="h_1W_h"></span>: ұзындығы сол <span class="math-inline" data-tex="4H"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}h_1W_h\in\mathbb R^{1\times8}\\=\left(0{,}020;\ -0{,}066;\ 0{,}086;\ -0{,}014;\ 0{,}056;\ -0{,}115;\ -0{,}066;\ 0{,}020\right)\end{gathered}"></div><p><span class="math-inline" data-tex="h_1"></span> жолының пішіні <span class="math-inline" data-tex="[1\times2]"></span>, <span class="math-inline" data-tex="W_h"></span> пішіні <span class="math-inline" data-tex="[2\times 8]"></span>. Нәтиже тағы да <span class="math-inline" data-tex="[1\times 8]"></span>, сондықтан оны <span class="math-inline" data-tex="x_2W_x"></span> мәнімен элемент бойынша қосуға болады. <span class="math-inline" data-tex="B"></span> тізбектен тұратын батчта барлық жол <span class="math-inline" data-tex="[B\times\ldots]"></span> матрицасына айналады, ал салмақ пішіндері өзгермейді.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3" data-focus="r3">
      <div class="step-kicker">4-қадам · қосынды</div>
      <h4>Барлық қабаттың предактивациялары бірден</h4>
      <div class="math-display" data-tex="\begin{gathered}a=x_2W_x+h_1W_h+b\\=\left(0{,}520;\ -0{,}266;\ 0{,}686;\ 1{,}486;\ 0{,}356;\ 0{,}685;\ 0{,}034;\ -0{,}280\right)\end{gathered}"></div><p>Екі жол мен ығысуды қосып, ұзындығы 8 болатын <span class="math-inline" data-tex="a"></span> аламыз. Алғашқы екі координата кіріс қақпасына, келесі екеуі ұмыту қақпасына тиесілі, одан кейін үміткер мен шығыс қақпасы келеді.</p>
    </div>
    <div class="step-panel" data-on="r3 r4" data-focus="r4">
      <div class="step-kicker">5-қадам · бөлу</div>
      <h4>Ұзындығы <span class="math-inline" data-tex="H"></span> болатын төрт бөлікке кесеміз</h4>
      <div class="math-display" data-tex="\begin{gathered}i_2=\sigma\left(a[0{:}2]\right)=\left(0{,}6271;\ 0{,}4340\right)\\f_2=\sigma\left(a[2{:}4]\right)=\left(0{,}6650;\ 0{,}8155\right)\\g_2=\tanh\left(a[4{:}6]\right)=\left(0{,}3414;\ 0{,}5944\right)\\o_2=\sigma\left(a[6{:}8]\right)=\left(0{,}5086;\ 0{,}4304\right)\end{gathered}"></div><p><span class="math-inline" data-tex="a"></span> жолын ұзындығы <span class="math-inline" data-tex="H"></span> болатын төрт бөлікке кесіп, әрқайсысына өз функциясын қолданады: үш қақпаға сигмоида, үміткерге <span class="math-inline" data-tex="\tanh"></span>. Мәндер бөлек матрицалармен есептегендегімен бірдей: біріктіру арифметиканы өзгертпейді.</p>
    </div>
    <div class="step-panel" data-on="r4 r5" data-focus="r5">
      <div class="step-kicker">6-қадам · шығыс</div>
      <h4><span class="math-inline" data-tex="c_2"></span> мен <span class="math-inline" data-tex="h_2"></span> пішіні <span class="math-inline" data-tex="[B\times H]"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}c_2=f_2\odot c_1+i_2\odot g_2=\left(0{,}4193;\ 0{,}0147\right)\\h_2=o_2\odot\tanh c_2=\left(0{,}2015;\ 0{,}0063\right)\end{gathered}"></div><p>Әрі қарай тек элемент бойынша амалдар, пішіндер өзгермейді: <span class="math-inline" data-tex="c_2"></span> мен <span class="math-inline" data-tex="h_2"></span> ұзындығы <span class="math-inline" data-tex="H"></span> болатын жол күйінде қалады, ал батчта <span class="math-inline" data-tex="[B\times H]"></span> матрицалары болады.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5" data-focus="">
      <div class="step-kicker">7-қадам · PyTorch</div>
      <h4>Бұл nn.LSTM ішінде қалай сақталады</h4>
      <div class="math-display" data-tex="\begin{gathered}\texttt{weight\_ih\_l0}=W_x^{\top}\in\mathbb R^{4H\times E},\qquad \texttt{weight\_hh\_l0}=W_h^{\top}\in\mathbb R^{4H\times H}\\b=\texttt{bias\_ih\_l0}+\texttt{bias\_hh\_l0}\in\mathbb R^{4H}\end{gathered}"></div><p>PyTorch салмақтарды <code>[шығыс × кіріс]</code> түрінде сақтайды, сондықтан <code>weight_ih_l0</code> ішінде пішіні <span class="math-inline" data-tex="[4H\times E]"></span> болатын <span class="math-inline" data-tex="W_x^{\top}"></span> тұрады. Блоктардың жолдар бойынша реті: i, f, g, o. Ығысу екеу, <code>bias_ih_l0</code> және <code>bias_hh_l0</code>, формулаға олардың қосындысы кіреді. Мұны өз салмақтарыңызды <code>nn.LSTM</code>-ге жүктеу үшін білу керек; 8-бөлімдегі кодта дәл осылай жасалған.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Көрініс фокуста тұрғанда қадамдарды батырмалармен немесе пернетақтадағы ← → пернелерімен ауыстырыңыз.</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>тензор</th><th>пішін</th><th>мысалда</th></tr>
  <tr><td><span class="math-inline" data-tex="X_t"></span>: <span class="math-inline" data-tex="t"></span> тактісіндегі токендер батчы</td><td><span class="math-inline" data-tex="[B\times E]"></span></td><td><span class="math-inline" data-tex="[1\times4]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="H_{t-1},\ C_{t-1}"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td><td><span class="math-inline" data-tex="[1\times2]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="W_x = [W_{xi}\,|\,W_{xf}\,|\,W_{xg}\,|\,W_{xo}]"></span></td><td><span class="math-inline" data-tex="[E\times4H]"></span></td><td><span class="math-inline" data-tex="[4\times8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="W_h"></span></td><td><span class="math-inline" data-tex="[H\times4H]"></span></td><td><span class="math-inline" data-tex="[2\times8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td><span class="math-inline" data-tex="[4H]"></span></td><td><span class="math-inline" data-tex="[8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="A = X_tW_x + H_{t-1}W_h + b"></span></td><td><span class="math-inline" data-tex="[B\times4H]"></span></td><td><span class="math-inline" data-tex="[1\times8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="I, F, G, O"></span>: активациялардан кейінгі <span class="math-inline" data-tex="A"></span> бөліктері</td><td><span class="math-inline" data-tex="[B\times H]"></span></td><td><span class="math-inline" data-tex="[1\times2]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="C_t,\ H_t"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td><td><span class="math-inline" data-tex="[1\times2]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="W_{hy}"></span>, <span class="math-inline" data-tex="b_y"></span>: шығыс қабаты</td><td><span class="math-inline" data-tex="[H\times V]"></span>, <span class="math-inline" data-tex="[V]"></span></td><td><span class="math-inline" data-tex="[2\times4]"></span>, <span class="math-inline" data-tex="[4]"></span></td></tr>
</table></div>

<p>
  Ұяшықта <span class="math-inline" data-tex="4(EH + H^2 + H)"></span> параметр бар: төрт қабат, әрқайсысында екі матрица және ығысу. Мысалда <span class="math-inline" data-tex="4\cdot(8+4+2) = 56"></span>, оған шығыс қабаты <span class="math-inline" data-tex="2\cdot4+4 = 12"></span> қосылады, барлығы 68. Өлшемдері бірдей RNN-де <span class="math-inline" data-tex="8+4+2+12 = 26"></span> болған. PyTorch екі ығысу сақтайды, сондықтан <code>nn.LSTM</code> <span class="math-inline" data-tex="4(EH + H^2 + 2H)"></span> көрсетеді.
</p>

<div class="slider-stage" id="pmStage">
<div class="slider-grid">
<div class="stage-figure">
<svg id="pmSvg" viewBox="0 0 680 420" role="img" aria-label="RNN, GRU және LSTM ұяшықтарының параметрлер саны"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><line x1="70" y1="285" x2="650" y2="285" class="ls-grid"/><line x1="70" y1="210" x2="650" y2="210" class="ls-grid"/><line x1="70" y1="135" x2="650" y2="135" class="ls-grid"/><line x1="70" y1="60" x2="650" y2="60" class="ls-grid"/><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><text x="70" y="26" class="ls-cap">ұяшықтағы параметрлер, E = H</text><rect id="pb_rnn" x="130" width="120" fill="#C30B0A" opacity="0.85" rx="4"/><text x="190" y="384" text-anchor="middle" font-size="15" font-weight="800" fill="#111" font-family="Helvetica, Arial, sans-serif">RNN</text><text id="pt_rnn" x="190" text-anchor="middle" font-size="15" font-weight="700" fill="#111" font-family="Helvetica, Arial, sans-serif"></text><foreignObject x="105" y="388" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#5E5850" data-tex="EH+H^2+H"></div></foreignObject><rect id="pb_gru" x="310" width="120" fill="#C29E08" opacity="0.85" rx="4"/><text x="370" y="384" text-anchor="middle" font-size="15" font-weight="800" fill="#111" font-family="Helvetica, Arial, sans-serif">GRU</text><text id="pt_gru" x="370" text-anchor="middle" font-size="15" font-weight="700" fill="#111" font-family="Helvetica, Arial, sans-serif"></text><foreignObject x="285" y="388" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#5E5850" data-tex="3(EH+H^2+H)"></div></foreignObject><rect id="pb_lstm" x="490" width="120" fill="#3576C0" opacity="0.85" rx="4"/><text x="550" y="384" text-anchor="middle" font-size="15" font-weight="800" fill="#111" font-family="Helvetica, Arial, sans-serif">LSTM</text><text id="pt_lstm" x="550" text-anchor="middle" font-size="15" font-weight="700" fill="#111" font-family="Helvetica, Arial, sans-serif"></text><foreignObject x="465" y="388" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#5E5850" data-tex="4(EH+H^2+H)"></div></foreignObject></svg>
</div>
<div class="slider-panel">
<label class="range-label" for="pmH">күй өлшемі <span style="text-transform:none">H</span></label>
<input id="pmH" type="range" min="0" max="8" step="1" value="4">
<div id="pmHv" class="live-number small">256</div>
<div class="live-caption">кірістің өлшемі де сондай: E = H</div>
<div id="pmL" class="live-number" style="color:#3576C0"></div>
<div class="live-caption">LSTM параметрлері, RNN-дегіден дәл төрт есе көп</div>
<div id="pmT" class="live-caption"></div>
</div>
</div>
</div>
<p class="stage-hint">Бағандардың биіктігі бір масштабта берілген. 1 : 3 : 4 қатынасы H-қа тәуелді емес: GRU-де үш қабат, LSTM-де төрт қабат бар.</p>
<script>
(function () {
  var r = document.getElementById('pmH'); if (!r) return;
  var HS = [16, 32, 64, 128, 256, 512, 768, 1024, 2048];
  function sp(n) { return String(n).replace(/\B(?=(\d{3})+(?!\d))/g, ' '); }
  function draw() {
    var H = HS[+r.value], E = H, base = E * H + H * H + H;
    var v = { rnn: base, gru: 3 * base, lstm: 4 * base }, mx = 4 * base;
    ['rnn', 'gru', 'lstm'].forEach(function (k) {
      var h = v[k] / mx * 290, b = document.getElementById('pb_' + k), t = document.getElementById('pt_' + k);
      b.setAttribute('y', 360 - h); b.setAttribute('height', h); t.setAttribute('y', 352 - h); t.textContent = sp(v[k]);
    });
    document.getElementById('pmHv').textContent = H;
    document.getElementById('pmL').textContent = sp(4 * base);
    document.getElementById('pmT').innerHTML = 'LSTM-нің бір тактідегі көбейту саны ≈ ' + sp(4 * (E * H + H * H)) + ', бұл да RNN-дегіден төрт есе көп.';
  }
  r.addEventListener('input', draw); draw();
})();
</script>

## 8-бөлім. Код: бір LSTM-нің үш нұсқасы

<p>
  Үш нұсқаның бәрі бір сөйлемде бір желіні есептеп, бірдей сандар шығарады: 1,4202 шығынын, градиенттерді және <span class="math-inline" data-tex="\eta = 0{,}5"></span> болатын SGD-нің бір қадамынан кейінгі 1,3606 шығынын.
</p>

### 1-нұсқа. NumPy функциялары: қолмен жазылған forward және BPTT

<p>
  Әр қабат мақаладағы формулалардағыдай бөлек матрицада сақталады. <code>backward</code> функциясы 5-бөлімдегі алты жолды қайталайды: екі ағын <code>dh</code> мен <code>dc</code>, предактивациялардың төрт градиенті, тактілер бойынша қосу. Соңында орталық айырмалармен тексеру және түсудің бір қадамы тұр.
</p>

```python
import numpy as np

# Сөйлем: әр тактіде келесі сөзді болжаймыз.
vocab = ["<BOS>", "you", "will", "pass"]
idx = {w: i for i, w in enumerate(vocab)}
inp = ["<BOS>", "you", "will"]
tgt = ["you", "will", "pass"]
X = np.eye(4)[[idx[w] for w in inp]]          # (T, E) = (3, 4)
Y = np.eye(4)[[idx[w] for w in tgt]]          # (T, V) = (3, 4)
T = len(inp)

# Мақаладағы салмақтар. g үміткері мен шығыс қабаты RNN туралы мақаладан алынған.
P = {
    "Wx": {"i": [[0.3, 0.6], [0.5, -0.2], [0.4, 0.1], [-0.3, 0.2]],
           "f": [[0.2, -0.3], [-0.4, 0.5], [0.6, 0.1], [0.1, -0.2]],
           "g": [[0.5, -0.4], [0.2, 0.9], [-0.6, 0.3], [0.7, 0.1]],
           "o": [[0.4, 0.2], [0.1, -0.3], [-0.2, 0.5], [0.3, 0.4]]},
    "Wh": {"i": [[0.2, -0.1], [0.1, 0.3]], "f": [[0.3, 0.1], [-0.2, 0.2]],
           "g": [[0.4, -0.2], [0.1, 0.5]], "o": [[-0.1, 0.2], [0.3, 0.1]]},
    "b": {"i": [0, 0], "f": [1, 1], "g": [0.1, -0.1], "o": [0, 0]},
}
P = {k: {g: np.array(v, float) for g, v in d.items()} for k, d in P.items()}
Why = np.array([[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]])
by = np.array([0.0, 0.1, -0.2, 0.0])
G = "ifgo"

def sigmoid(a):
    return 1 / (1 + np.exp(-a))

def forward(P, Why, by):
    h, c = np.zeros(2), np.zeros(2)
    cache, loss = [], 0.0
    for t in range(T):
        a = {k: X[t] @ P["Wx"][k] + h @ P["Wh"][k] + P["b"][k] for k in G}
        i, f, o = sigmoid(a["i"]), sigmoid(a["f"]), sigmoid(a["o"])
        g = np.tanh(a["g"])
        c_new = f * c + i * g
        h_new = o * np.tanh(c_new)
        z = h_new @ Why + by
        p = np.exp(z - z.max()); p /= p.sum()
        loss += -np.log(p @ Y[t]) / T
        cache.append(dict(h_prev=h, c_prev=c, i=i, f=f, g=g, o=o, c=c_new, h=h_new, p=p))
        h, c = h_new, c_new
    return loss, cache

def backward(P, Why, cache):
    dP = {k: {g: np.zeros_like(v) for g, v in d.items()} for k, d in P.items()}
    dWhy, dby = np.zeros_like(Why), np.zeros_like(by)
    dh_next, dc_next, f_next = np.zeros(2), np.zeros(2), np.zeros(2)
    for t in reversed(range(T)):
        s = cache[t]
        dz = (s["p"] - Y[t]) / T
        dWhy += np.outer(s["h"], dz); dby += dz
        dh = dz @ Why.T + dh_next                                # өзінікі + t+1 тактісінен
        tc = np.tanh(s["c"])
        dc = dh * s["o"] * (1 - tc ** 2) + dc_next * f_next      # h арқылы + жад сызығымен
        da = {"i": dc * s["g"] * s["i"] * (1 - s["i"]),
              "f": dc * s["c_prev"] * s["f"] * (1 - s["f"]),
              "g": dc * s["i"] * (1 - s["g"] ** 2),
              "o": dh * tc * s["o"] * (1 - s["o"])}
        for k in G:
            dP["Wx"][k] += np.outer(X[t], da[k])
            dP["Wh"][k] += np.outer(s["h_prev"], da[k])
            dP["b"][k] += da[k]
        dh_next = sum(da[k] @ P["Wh"][k].T for k in G)
        dc_next, f_next = dc, s["f"]
    return dP, dWhy, dby

loss, cache = forward(P, Why, by)
dP, dWhy, dby = backward(P, Why, cache)
print("loss:", round(loss, 4))                          # 1.4202
print("dW_xf:\n", dP["Wx"]["f"].round(4))  # жолдар: 0 | (-0.0062, 0.0023) | (-0.0004, -0.0002) | 0

# Градиентті орталық айырмалармен тексеру.
eps, worst = 1e-6, 0.0
for k in G:
    for name in ("Wx", "Wh", "b"):
        A = P[name][k]
        for ix in np.ndindex(A.shape):
            old = A[ix]
            A[ix] = old + eps; lp, _ = forward(P, Why, by)
            A[ix] = old - eps; lm, _ = forward(P, Why, by)
            A[ix] = old
            worst = max(worst, abs((lp - lm) / (2 * eps) - dP[name][k][ix]))
print("max |analytic - numeric|: %.1e" % worst)          # 1.7e-10

# Градиенттік түсудің бір қадамы.
lr = 0.5
for k in G:
    for name in ("Wx", "Wh", "b"):
        P[name][k] -= lr * dP[name][k]
Why -= lr * dWhy; by -= lr * dby
print("loss after one step:", round(forward(P, Why, by)[0], 4))  # 1.3606
```

### 2-нұсқа. Салмақтары біріктірілген NumPy-класс

<p>
  Мұнда төрт қабат 7-бөлімдегідей пішіні <span class="math-inline" data-tex="[E\times4H]"></span> болатын <span class="math-inline" data-tex="W_x"></span> матрицасына және пішіні <span class="math-inline" data-tex="[H\times4H]"></span> болатын <span class="math-inline" data-tex="W_h"></span> матрицасына біріктірілген: такт бір көбейтуге және төрт бөлікке кесуге келеді. Сандар сол күйінде. Одан кейін осы сөйлемде түсудің 300 дәуірі: желі оны жаттап алады дерлік.
</p>

```python
import numpy as np

def sigmoid(a):
    return 1 / (1 + np.exp(-a))

class LSTM:
    """Салмақтары біріктірілген бір LSTM ұяшығы: бағандар i, f, g, o блоктарымен тұр."""

    def __init__(self, Wx, Wh, b, Why, by):
        self.Wx, self.Wh, self.b = Wx, Wh, b          # (E, 4H), (H, 4H), (4H,)
        self.Why, self.by = Why, by                   # (H, V), (V,)
        self.H = Wh.shape[0]

    def step(self, x, h, c):
        H = self.H
        a = x @ self.Wx + h @ self.Wh + self.b        # (4H,) бір көбейтумен
        i, f = sigmoid(a[:H]), sigmoid(a[H:2 * H])
        g, o = np.tanh(a[2 * H:3 * H]), sigmoid(a[3 * H:])
        c = f * c + i * g
        h = o * np.tanh(c)
        return h, c, (a, i, f, g, o)

    def forward(self, X, Y):
        h, c = np.zeros(self.H), np.zeros(self.H)
        self.cache, loss = [], 0.0
        for x, y in zip(X, Y):
            h_prev, c_prev = h, c
            h, c, gates = self.step(x, h, c)
            z = h @ self.Why + self.by
            p = np.exp(z - z.max()); p /= p.sum()
            loss += -np.log(p @ y) / len(X)
            self.cache.append((x, y, h_prev, c_prev, h, c, p, gates))
        return loss

    def backward(self):
        H, T = self.H, len(self.cache)
        dWx, dWh, db = np.zeros_like(self.Wx), np.zeros_like(self.Wh), np.zeros_like(self.b)
        dWhy, dby = np.zeros_like(self.Why), np.zeros_like(self.by)
        dh_next, dc_next, f_next = np.zeros(H), np.zeros(H), np.zeros(H)
        for x, y, h_prev, c_prev, h, c, p, (a, i, f, g, o) in reversed(self.cache):
            dz = (p - y) / T
            dWhy += np.outer(h, dz); dby += dz
            dh = dz @ self.Why.T + dh_next
            tc = np.tanh(c)
            dc = dh * o * (1 - tc ** 2) + dc_next * f_next
            da = np.concatenate([dc * g * i * (1 - i), dc * c_prev * f * (1 - f),
                                 dc * i * (1 - g ** 2), dh * tc * o * (1 - o)])
            dWx += np.outer(x, da); dWh += np.outer(h_prev, da); db += da
            dh_next, dc_next, f_next = da @ self.Wh.T, dc, f
        return dWx, dWh, db, dWhy, dby

    def sgd(self, lr):
        for p, d in zip((self.Wx, self.Wh, self.b, self.Why, self.by), self.backward()):
            p -= lr * d

# 1-нұсқадағы салмақтар, бағандар бойынша i, f, g, o ретімен біріктірілген.
Wx = np.array([[0.3, 0.6, 0.2, -0.3, 0.5, -0.4, 0.4, 0.2],
               [0.5, -0.2, -0.4, 0.5, 0.2, 0.9, 0.1, -0.3],
               [0.4, 0.1, 0.6, 0.1, -0.6, 0.3, -0.2, 0.5],
               [-0.3, 0.2, 0.1, -0.2, 0.7, 0.1, 0.3, 0.4]])
Wh = np.array([[0.2, -0.1, 0.3, 0.1, 0.4, -0.2, -0.1, 0.2],
               [0.1, 0.3, -0.2, 0.2, 0.1, 0.5, 0.3, 0.1]])
b = np.array([0, 0, 1, 1, 0.1, -0.1, 0, 0], float)
Why = np.array([[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]])
by = np.array([0.0, 0.1, -0.2, 0.0])

X = np.eye(4)[[0, 1, 2]]    # <BOS> you will
Y = np.eye(4)[[1, 2, 3]]    # you will pass

net = LSTM(Wx, Wh, b, Why, by)
print("loss:", round(net.forward(X, Y), 4))   # 1.4202
dWx, dWh, db, *_ = net.backward()
print("db (i, f, g, o):", db.round(4))
# [ 0.0012  0.0053 -0.0065  0.0022 -0.0286 -0.1169 -0.0042  0.0124]
for epoch in range(1, 301):
    net.forward(X, Y)
    net.sgd(0.5)
    if epoch in (1, 10, 100, 300):
        print(f"epoch {epoch:3d}  loss {net.forward(X, Y):.4f}")
# epoch 1: 1.3606, epoch 10: 1.1382, epoch 100: 0.1224, epoch 300: 0.0156
```

### 3-нұсқа. PyTorch: біздің салмақтармен nn.LSTM

<p>
  <code>nn.LSTM</code> сол ұяшықты есептейді, тек салмақтарды дұрыс жүктеу керек: транспонирлеу, i, f, g, o блоктарының ретін сақтау және ығысудың екеу екенін ескеру. <code>bias_hh_l0</code> оқытылатын болып қалса, екі ығысу да бірдей градиент алады, SGD олардың қосындысын екі есе көп жылжытады, қадамнан кейін 1,3606 орнына 1,3542 шығады. Сондықтан мұнда екінші ығысу қатырылған. <code>bias_ih_l0</code> градиенті 2-нұсқадағы <span class="math-inline" data-tex="db"></span> мәнімен бірдей.
</p>

```python
import torch
from torch import nn

torch.set_printoptions(precision=4, sci_mode=False)

class CharLSTM(nn.Module):
    def __init__(self, vocab_size, hidden_size):
        super().__init__()
        self.lstm = nn.LSTM(vocab_size, hidden_size, batch_first=True)
        self.out = nn.Linear(hidden_size, vocab_size)

    def forward(self, x):                 # x: (B, T, V)
        h, (h_T, c_T) = self.lstm(x)      # h: (B, T, H), барлық тактінің шығыстары
        return self.out(h)                # (B, T, V), логиттер

# Біріктірілген салмақтарымыз (E, 4H) және (H, 4H), блоктар 2-нұсқадағыдай i, f, g, o.
Wx = torch.tensor([[0.3, 0.6, 0.2, -0.3, 0.5, -0.4, 0.4, 0.2],
                   [0.5, -0.2, -0.4, 0.5, 0.2, 0.9, 0.1, -0.3],
                   [0.4, 0.1, 0.6, 0.1, -0.6, 0.3, -0.2, 0.5],
                   [-0.3, 0.2, 0.1, -0.2, 0.7, 0.1, 0.3, 0.4]])
Wh = torch.tensor([[0.2, -0.1, 0.3, 0.1, 0.4, -0.2, -0.1, 0.2],
                   [0.1, 0.3, -0.2, 0.2, 0.1, 0.5, 0.3, 0.1]])
b = torch.tensor([0, 0, 1, 1, 0.1, -0.1, 0, 0])
Why = torch.tensor([[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]])
by = torch.tensor([0.0, 0.1, -0.2, 0.0])

model = CharLSTM(4, 2)
with torch.no_grad():                     # PyTorch салмақтарды [шығыс × кіріс] түрінде сақтайды
    model.lstm.weight_ih_l0.copy_(Wx.T)   # (4H, E)
    model.lstm.weight_hh_l0.copy_(Wh.T)   # (4H, H)
    model.lstm.bias_ih_l0.copy_(b)
    model.lstm.bias_hh_l0.zero_()         # формулаға екі ығысудың қосындысы кіреді
    model.out.weight.copy_(Why.T)
    model.out.bias.copy_(by)
model.lstm.bias_hh_l0.requires_grad_(False)  # әйтпесе SGD ығысулар қосындысын екі рет жылжытады

x = torch.eye(4)[[0, 1, 2]].unsqueeze(0)  # (1, 3, 4): <BOS> you will
y = torch.tensor([[1, 2, 3]])             # you will pass
loss_fn = nn.CrossEntropyLoss()

logits = model(x)
loss = loss_fn(logits.reshape(-1, 4), y.reshape(-1))
loss.backward()
print("loss:", round(loss.item(), 4))   # 1.4202
print("grad bias_ih (i, f, g, o):", model.lstm.bias_ih_l0.grad)
# [0.0012, 0.0053, -0.0065, 0.0022, -0.0286, -0.1169, -0.0042, 0.0124], 2-нұсқадағы db сияқты

opt = torch.optim.SGD(model.parameters(), lr=0.5)
opt.step()
with torch.no_grad():
    print("loss after one step:", round(loss_fn(model(x).reshape(-1, 4), y.reshape(-1)).item(), 4))  # 1.3606
```

### 1-бөлімдегі жад тәжірибесі

<p>
  Дайын <code>nn.RNN</code> мен <code>nn.LSTM</code> арқылы жасалған тәжірибенің қысқа нұсқасы. Олардың бастапқы салмақтары негізгі тәжірибедегі ұяшықтардікінен басқаша құрылған, сондықтан жеке іске қосулар өзгеше шығуы мүмкін, бірақ жалпы көрініс сол.
</p>

```python
import torch
from torch import nn

H, STEPS, T = 8, 3000, 50

def batch(n, gen):
    """Бірінші токен A (0) немесе B (1), одан кейін T-1 шу токені x (2) / y (3)."""
    first = torch.randint(0, 2, (n,), generator=gen)
    noise = torch.randint(2, 4, (n, T - 1), generator=gen)
    tokens = torch.cat([first[:, None], noise], 1)
    return nn.functional.one_hot(tokens, 4).float(), first

class Memory(nn.Module):
    def __init__(self, kind, forget_bias=1.0):
        super().__init__()
        cls = nn.LSTM if kind == "lstm" else nn.RNN
        self.rnn = cls(4, H, batch_first=True)
        if kind == "lstm":
            with torch.no_grad():
                self.rnn.bias_ih_l0[H:2 * H] = forget_bias   # f блогы
                self.rnn.bias_hh_l0[H:2 * H] = 0.0
        self.out = nn.Linear(H, 2)

    def forward(self, x):
        h, _ = self.rnn(x)
        return self.out(h[:, -1])         # жауап тек соңғы тактіде

def train(kind, forget_bias=1.0, seed=0):
    torch.manual_seed(seed)
    gen = torch.Generator().manual_seed(1000 + seed)
    net = Memory(kind, forget_bias)
    opt = torch.optim.Adam(net.parameters(), lr=1e-2)
    for step in range(STEPS):
        x, y = batch(64, gen)
        loss = nn.functional.cross_entropy(net(x), y)
        opt.zero_grad()
        loss.backward()
        nn.utils.clip_grad_norm_(net.parameters(), 1.0)
        opt.step()
    x, y = batch(2000, torch.Generator().manual_seed(99))
    with torch.no_grad():
        return (net(x).argmax(1) == y).float().mean().item()

torch.set_num_threads(4)
print("RNN            T=50 accuracy:", train("rnn"))         # 0.4885
print("LSTM, b_f = 1  T=50 accuracy:", train("lstm", 1.0))  # 0.4785
print("LSTM, b_f = 3  T=50 accuracy:", train("lstm", 3.0))  # 1.0
```

## 9-бөлім. GRU және басқа нұсқалар

<p>
  LSTM-нің ең көп тараған туысы GRU деп аталады (gated recurrent unit, Cho және әріптестері, 2014). Оның бөлек жады жоқ: <span class="math-inline" data-tex="c"></span> сызығының рөлін <span class="math-inline" data-tex="h_t"></span> өзі атқарады, ал қақпасы екеу.
</p>

<div class="math-display" data-tex="\begin{aligned}
z_t&=\sigma\left(x_tW_{xz}+h_{t-1}W_{hz}+b_z\right)&&\text{жаңарту қақпасы}\\
r_t&=\sigma\left(x_tW_{xr}+h_{t-1}W_{hr}+b_r\right)&&\text{ысыру қақпасы}\\
\hat h_t&=\tanh\left(x_tW_{xh}+(r_t\odot h_{t-1})W_{hh}+b_h\right)&&\text{үміткер}\\
h_t&=(1-z_t)\odot h_{t-1}+z_t\odot\hat h_t
\end{aligned}"></div>

<p>
  Соңғы жол <span class="math-inline" data-tex="c_t = f\odot c_{t-1} + i\odot g"></span> идеясын қайталайды, тек ұмыту мен жазу үлестері байланысқан: <span class="math-inline" data-tex="f = 1-z"></span>, <span class="math-inline" data-tex="i = z"></span>, яғни қандай үлес өшірілсе, сондай үлес жазылады. <span class="math-inline" data-tex="r_t"></span> ысыру (reset) қақпасы үміткердің өткен күйдің қай бөлігін көретінін шешеді. PyTorch-та соңғы жолдағы <span class="math-inline" data-tex="z"></span> мен <span class="math-inline" data-tex="1-z"></span> рөлдері ауысқан; формулалар баламалы.
</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>ұяшық</th><th>күй</th><th>қабат саны</th><th>параметр саны</th><th>тура жолмен артқа градиент</th></tr>
  <tr><td>RNN</td><td><span class="math-inline" data-tex="h"></span></td><td>1</td><td><span class="math-inline" data-tex="EH + H^2 + H"></span></td><td><span class="math-inline" data-tex="\left(\cdot\odot(1-h^2)\right)W_{hh}^{\top}"></span></td></tr>
  <tr><td>LSTM</td><td><span class="math-inline" data-tex="h"></span> және <span class="math-inline" data-tex="c"></span></td><td>4</td><td><span class="math-inline" data-tex="4(EH + H^2 + H)"></span></td><td><span class="math-inline" data-tex="\odot f_t"></span></td></tr>
  <tr><td>GRU</td><td><span class="math-inline" data-tex="h"></span></td><td>3</td><td><span class="math-inline" data-tex="3(EH + H^2 + H)"></span></td><td><span class="math-inline" data-tex="\odot(1-z_t)"></span></td></tr>
  <tr><td>peephole бар LSTM</td><td><span class="math-inline" data-tex="h"></span> және <span class="math-inline" data-tex="c"></span></td><td>4</td><td><span class="math-inline" data-tex="+\,3H"></span></td><td>қақпалар <span class="math-inline" data-tex="c"></span> жадын да көреді</td></tr>
</table></div>

<p>
  Іс жүзінде GRU мен LSTM бірдей есептерді ұқсас сапамен шешеді; GRU төрттен бірге жеңіл. Peephole байланыстары (Gers және Schmidhuber, 2000) қақпаларға элемент бойынша <span class="math-inline" data-tex="c_{t-1}"></span> кірісін қосады, стандартты кітапханаларда олар жоқ. Кейін рекурренттіліктен мүлде бас тартты: <a href="article.html?slug=transformer">трансформер</a> кез келген екі токенді зейін арқылы тікелей байланыстырады, сондықтан градиенттің олардың арасындағы барлық тактіден өтуі қажет емес.
</p>

## 10-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>LSTM RNN ұяшығынан, <span class="math-inline" data-tex="c_t"></span> жадынан және үш қақпадан тұрады.</strong> <span class="math-inline" data-tex="g_t"></span> үміткері дегеніміз ескі RNN ұяшығы.</li>
  <li><strong>Қақпалар сигмоидасы бар толық байланысқан қабаттар сияқты құрылған</strong>, кірісі де бірдей <span class="math-inline" data-tex="[x_t, h_{t-1}]"></span>; олардың 0-ден 1-ге дейінгі мәндері үлес ретінде жұмыс істейді.</li>
  <li><strong>Жад:</strong> <span class="math-inline" data-tex="c_t = f_t\odot c_{t-1} + i_t\odot g_t"></span>: ескінің бір бөлігін ұмыту, жаңаның бір бөлігін жазу, тек элемент бойынша.</li>
  <li><strong>Шығыс:</strong> <span class="math-inline" data-tex="h_t = o_t\odot\tanh c_t"></span>; шығыс қабаты мен келесі такт тек <span class="math-inline" data-tex="h_t"></span> мәнін көреді.</li>
  <li><strong>Артқа екі ағын жүреді:</strong> төрт <span class="math-inline" data-tex="W_{h\cdot}"></span> матрицасы арқылы <span class="math-inline" data-tex="dh_t"></span> және жад сызығымен <span class="math-inline" data-tex="dc_t"></span>.</li>
  <li><strong>Жад сызығымен</strong> <span class="math-inline" data-tex="dc_{t-1}"></span> градиентіне <span class="math-inline" data-tex="dc_t\odot f_t"></span> келеді: матрица да, <span class="math-inline" data-tex="\tanh"></span> туындысы да жоқ.</li>
  <li><strong>Бұл тек <span class="math-inline" data-tex="f\approx1"></span> болғанда жұмыс істейді</strong>, яғни желі есте сақтау керек координаталарда қақпаны бірге жақын ұстауы тиіс. Инициализация кезінде <span class="math-inline" data-tex="b_f"></span> ығысуын міндетті түрде 1 мен 3 аралығында қою керек.</li>
  <li><strong>Пішіндер:</strong> <span class="math-inline" data-tex="W_x"></span> пішіні <span class="math-inline" data-tex="[E\times4H]"></span>, <span class="math-inline" data-tex="W_h"></span> пішіні <span class="math-inline" data-tex="[H\times4H]"></span>, <span class="math-inline" data-tex="[B\times4H]"></span> предактивациялары төрт <span class="math-inline" data-tex="[B\times H]"></span> бөлігіне кесіледі.</li>
  <li><strong>Құны:</strong> параметрлер мен көбейтулер RNN-дегіден төрт есе көп, әр тактіде сақталатын мәндер бес есе көп.</li>
  <li><strong>PyTorch-та</strong> салмақтар транспонирленген күйде жатады, блоктар i, f, g, o ретімен, ығысу екеу.</li>
</ol>

<p class="tiny">
  Тура және кері өтудің сандары NumPy-дағы скриптпен есептеліп, орталық айырмалармен тексерілген (<span class="math-inline" data-tex="\varepsilon = 10^{-6}"></span>, ауытқу <span class="math-inline" data-tex="1{,}7\cdot10^{-10}"></span>); мәндер төрт таңбаға дейін дөңгелектелген. Жад тәжірибесі: PyTorch, <code>nn.RNNCell</code> және <code>nn.LSTMCell</code> ұяшықтары, <span class="math-inline" data-tex="H = 8"></span>, қадамы 0,01 Adam, батч 64, 3000 қадам (бөлек <span class="math-inline" data-tex="T = 100"></span> бағаны үшін 8000), кестенің әр ұяшығына бес бастапқы тұқым (seed).
</p>
