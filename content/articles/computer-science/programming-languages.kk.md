<style>

  .term {
    background: #1B1D26;
    border-radius: 12px;
    padding: 0 0 12px;
    margin: 22px 0;
    overflow: hidden;
  }
  .term-title {
    padding: 8px 15px;
    background: #262935;
    color: #B9B4A6;
    font-size: 12px;
    font-weight: 800;
    letter-spacing: .06em;
    text-transform: uppercase;
  }
  .term pre {
    background: transparent;
    border: 0;
    border-radius: 0;
    margin: 0;
    padding: 12px 16px 0;
    color: #E6E3DA;
    font-size: 13.5px;
    line-height: 1.55;
  }
  .term .cmd { color: #9CC9FF; }
  .term .cmd::before { content: "$ "; color: #8FCB46; }
  .term .cm { color: #8E897C; }
  .term .hi { color: #E8C84A; }
  .term .ok { color: #8FCB46; }

  .sf {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    border: 1px solid #D9E4F0;
    border-radius: 10px;
    overflow: hidden;
    margin: 15px 0 2px;
    background: #F8FBFE;
  }
  .sf > div { padding: 9px 14px 11px; min-width: 0; }
  .sf > div:first-child { border-right: 1px solid #D9E4F0; }
  .sf > div > span {
    display: block;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: .06em;
    text-transform: uppercase;
    color: #2A5E9B;
    margin-bottom: 5px;
  }
  .sf .sf-num { background: #F3FAF0; }
  .sf > .sf-num > span { color: #5A8C1C; }
  .sf .math-display { margin: 0; text-align: left; font-size: 15px; overflow-x: auto; }
  .sf .math-display .katex { font-size: 1em; }
  .sf code { font-size: 13.5px; background: #EEF3F9; }
  .sf p { margin: 0; font-size: 14.5px; line-height: 1.45; }
  @media (max-width: 760px) {
    .sf { grid-template-columns: 1fr; }
    .sf > div:first-child { border-right: 0; border-bottom: 1px solid #D9E4F0; }
    .term pre { font-size: 12px; }
  }
</style>



<p class="lead">
  Әр бағдарламалау тілінің артында бір қабат төмен тұрған тілде жазылған, жұмыс істеп тұрған аударғыш бағдарлама бар. Тілдер тарихы аударманың адамнан машинаға біртіндеп қалай өткенін көрсетеді, ал жадта бұрынғыдай биттер ғана тұрады.
</p>

<p>
  <a href="article.html?slug=operating-system">Алдыңғы мақалада</a> операциялық жүйені талдап, оның өзі де бағдарлама екенін көрдік. Демек, оны біреу бір тілде жазған. Ал ол жазылған тілді де біреу жазған. Бұл мақала осындай пирамиданың негізінде не жатқаны және әр келесі қабат үшін не төлеуге тура келгені туралы.
</p>

<p>
  Төменнен жоғары қарай жүріп, әр қабатта бір есепті шығарамыз: бестің факториалын есептейміз. Алдымен қолмен байттармен, кейін мнемоникамен, одан соң циклдің бір жолымен. Мақаладағы барлық байт нақты: оларды x86-64 машинасында ассемблер мен компилятор шығарған, барлық өлшеу де сонда жасалған.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Не білу керек</span> <strong>Процессор сандарды орындайды</strong>
    <p>Бағдарлама жадта деректердің қасында жатқанын, ал процессор командаларды сол жерден кезекпен алатынын білсеңіз жеткілікті.</p>
  </div>
  <div class="contract-card">
    <span>Ортақ мысал</span> <strong>5! = 120 жеті қабатта</strong>
    <p>Бір есеп: 21 байт машиналық кодтан Python-дағы бес жолға дейін, мұның неше есе қымбат екені өлшеніп көрсетіледі.</p>
  </div>
  <div class="contract-card">
    <span>Не үйренесіз</span> <strong>Ассемблер компилятордан несімен өзгеше</strong>
    <p>Интерпретатордың неге мыңдаған емес, ондаған есе баяу екенін және «тіл тілде жазылған» деген не екенін түсіндіре аласыз.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Мақаладағы түстердің мағынасы">
  <span><i style="background:#3576C0"></i>деректер, байттар, бастапқы мәтін</span> <span><i style="background:#C29E08"></i>аударма және қазір талдап жатқанымыз</span> <span><i style="background:#73B222"></i>нәтиже</span> <span><i style="background:#C30B0A"></i>қиындық және құны</span>
</div>


<div class="callout-blue">
  <strong>Интерактивтермен қалай жұмыс істеу керек:</strong> «Келесі» түймесін басып, бүкіл схемаға бірден емес, тек айқын көрінген бөлігіне қараңыз. Объектілердің орны өзгермейді, сондықтан қадамнан қадамға көз алдыңыздағы карта емес, мағына өзгереді. Пернетақтадағы көрсеткілер көрініс фокуста тұрғанда жұмыс істейді.
</div>

## 1-бөлім. Нөлінші қабат: 21 байттық бағдарлама

<p>
  Процессор оқи алмайды. Ол жадтан санды алып, одан команданы танып, соны орындай алады. <strong>Машиналық код</strong> осындай сандар тізбегінен тұрады: мәтін де, атау да жоқ, тек байттар бар, олардың әрқайсысы процессордың дәл осы моделі үшін бірдеңе білдіреді.
</p>

<p>
  Міне, біздің есеп түгел. Бағдарлама бір регистрге бірді, екіншісіне бірді салады, біріншісін екіншісіне көбейтеді, санауышты арттырады, оны беспен салыстырады, әлі жетпесе, кері секіреді. Жиырма бір байт.
</p>

<div class="term">
  <div class="term-title">Ассемблерден өткізіп, жадта не шыққанын қараймыз</div>
<pre><span class="cmd">gcc -c fact.s -o fact.o</span>
<span class="cmd">objdump -d fact.o</span>

fact.o:     file format elf64-x86-64

0000000000000000 &lt;fact_asm&gt;:
   0:	b8 01 00 00 00       	mov    $0x1,%eax
   5:	b9 01 00 00 00       	mov    $0x1,%ecx

000000000000000a &lt;loop_body&gt;:
   a:	0f af c1             	imul   %ecx,%eax
   d:	ff c1                	inc    %ecx
   f:	83 f9 05             	cmp    $0x5,%ecx
  12:	7e f6                	jle    a &lt;loop_body&gt;
  14:	c3                   	ret</pre>
</div>

<p>
  Сол жақ баған адрестерді, ортаңғысы сол байттардың өзін, оң жақтағысы <code>objdump</code> адам үшін қосқан түсіндірмені көрсетеді. Жадта тек ортаңғы баған бар. Оны бөлшектеп талдайық.
</p>

<div class="stage" id="stageMc" tabindex="0">
  <div class="stage-figure">
<svg id="mc" viewBox="0 0 960 574" role="img" aria-label="Факториалдың жеті машиналық нұсқауының кестесі, жеке байттар өрістерге бөлінген">
  <style>
    #mc { font-family: Helvetica, Arial, sans-serif; }
    #mc .row  { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #mc .mono { font-family: "Courier New", Courier, monospace; font-size: 15px; fill: #111111; }
    #mc .addr { font-family: "Courier New", Courier, monospace; font-size: 14px; fill: #5E5850; }
    #mc .lbl  { font-size: 15px; fill: #111111; }
    #mc .cap  { font-size: 13.5px; fill: #5E5850; }
    #mc .hd   { font-size: 12.5px; fill: #5E5850; letter-spacing: .06em; }
    #mc .box  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mc .boxy { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #mc .boxg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #mc .bit  { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #mc .sel  { fill: none; stroke: #C29E08; stroke-width: 2.4; }
    #mc .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="52" y="36" class="hd">АДРЕС</text>
  <text x="115" y="36" class="hd">ЖАДТАҒЫ БАЙТТАР</text>
  <text x="325" y="36" class="hd">МНЕМОНИКА</text>
  <text x="525" y="36" class="hd">БҰЛ НЕ БІЛДІРЕДІ</text>

  <g data-key="tbl">
    <rect x="40" y="48"  width="880" height="40" rx="6" class="row"/>
    <rect x="40" y="92"  width="880" height="40" rx="6" class="row"/>
    <rect x="40" y="136" width="880" height="40" rx="6" class="row"/>
    <rect x="40" y="180" width="880" height="40" rx="6" class="row"/>
    <rect x="40" y="224" width="880" height="40" rx="6" class="row"/>
    <rect x="40" y="268" width="880" height="40" rx="6" class="row"/>
    <rect x="40" y="312" width="880" height="40" rx="6" class="row"/>
    <text x="52" y="74"  class="addr">00</text>
    <text x="52" y="118" class="addr">05</text>
    <text x="52" y="162" class="addr">0a</text>
    <text x="52" y="206" class="addr">0d</text>
    <text x="52" y="250" class="addr">0f</text>
    <text x="52" y="294" class="addr">12</text>
    <text x="52" y="338" class="addr">14</text>
    <text x="115" y="74"  class="mono">b8 01 00 00 00</text>
    <text x="115" y="118" class="mono">b9 01 00 00 00</text>
    <text x="115" y="162" class="mono">0f af c1</text>
    <text x="115" y="206" class="mono">ff c1</text>
    <text x="115" y="250" class="mono">83 f9 05</text>
    <text x="115" y="294" class="mono">7e f6</text>
    <text x="115" y="338" class="mono">c3</text>
  </g>

  <g data-key="mn">
    <text x="325" y="74"  class="mono">mov $1, %eax</text>
    <text x="325" y="118" class="mono">mov $1, %ecx</text>
    <text x="325" y="162" class="mono">imul %ecx, %eax</text>
    <text x="325" y="206" class="mono">inc %ecx</text>
    <text x="325" y="250" class="mono">cmp $5, %ecx</text>
    <text x="325" y="294" class="mono">jle 0x0a</text>
    <text x="325" y="338" class="mono">ret</text>
  </g>

  <g data-key="cm">
    <text x="525" y="74"  class="cap">нәтиже f = 1</text>
    <text x="525" y="118" class="cap">санауыш i = 1</text>
    <text x="525" y="162" class="cap">f = f × i</text>
    <text x="525" y="206" class="cap">i = i + 1</text>
    <text x="525" y="250" class="cap">беске жеттік пе</text>
    <text x="525" y="294" class="cap">жетпесе, көбейтуге қайтамыз</text>
    <text x="525" y="338" class="cap">басқаруды қайтару; жауап eax-та</text>
  </g>

  <g data-key="hA" data-only="1"><rect x="38" y="46" width="884" height="88" rx="8" class="sel"/></g>
  <g data-key="hB" data-only="1"><rect x="38" y="134" width="884" height="44" rx="8" class="sel"/></g>
  <g data-key="hC" data-only="1"><rect x="38" y="178" width="884" height="88" rx="8" class="sel"/></g>
  <g data-key="hD" data-only="1"><rect x="38" y="266" width="884" height="44" rx="8" class="sel"/></g>

  <text x="40" y="382" class="hd">НҰСҚАУДЫ ТАЛДАУ</text>

  <g data-key="dA" data-only="1">
    <rect x="60" y="394" width="88" height="46" rx="7" class="boxy"/>
    <text x="104" y="424" class="mono" text-anchor="middle">b8</text>
    <rect x="158" y="394" width="382" height="46" rx="7" class="box"/>
    <text x="349" y="424" class="mono" text-anchor="middle">01 00 00 00</text>
    <text x="104" y="462" class="cap" text-anchor="middle">опкод</text>
    <text x="349" y="462" class="cap" text-anchor="middle">төрт байттық сан</text>
    <text x="60" y="492" class="cap">b8 «келесі санды eax регистріне сал» дегенді білдіреді. Санның өзі</text>
    <text x="60" y="512" class="cap">кіші байтынан басталып жазылған: 01 00 00 00 деген 16 777 216 емес, бір.</text>
  </g>

  <g data-key="dA2" data-only="1">
    <rect x="60" y="394" width="88" height="46" rx="7" class="boxy"/>
    <text x="104" y="424" class="mono" text-anchor="middle">b9</text>
    <rect x="158" y="394" width="382" height="46" rx="7" class="box"/>
    <text x="349" y="424" class="mono" text-anchor="middle">01 00 00 00</text>
    <text x="104" y="462" class="cap" text-anchor="middle">опкод</text>
    <text x="349" y="462" class="cap" text-anchor="middle">дәл сол сан</text>
    <text x="60" y="492" class="cap">Екінші жолдың біріншіден айырмасы опкодтағы бір ғана бит: b8 eax үшін,</text>
    <text x="60" y="512" class="cap">b9 ecx үшін. Регистр нөмірі команда кодының ішінде, оған бөлек өріс жоқ.</text>
  </g>

  <g data-key="dB" data-only="1">
    <rect x="60" y="394" width="130" height="46" rx="7" class="boxy"/>
    <text x="125" y="424" class="mono" text-anchor="middle">0f af</text>
    <rect x="200" y="394" width="88" height="46" rx="7" class="box"/>
    <text x="244" y="424" class="mono" text-anchor="middle">c1</text>
    <text x="125" y="462" class="cap" text-anchor="middle">«көбейту»</text>
    <text x="244" y="462" class="cap" text-anchor="middle">кімді кіммен</text>
    <rect x="330" y="394" width="34" height="34" rx="4" class="bit"/><text x="347" y="417" class="mono" text-anchor="middle">1</text>
    <rect x="366" y="394" width="34" height="34" rx="4" class="bit"/><text x="383" y="417" class="mono" text-anchor="middle">1</text>
    <rect x="406" y="394" width="34" height="34" rx="4" class="bit"/><text x="423" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="442" y="394" width="34" height="34" rx="4" class="bit"/><text x="459" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="478" y="394" width="34" height="34" rx="4" class="bit"/><text x="495" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="518" y="394" width="34" height="34" rx="4" class="bit"/><text x="535" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="554" y="394" width="34" height="34" rx="4" class="bit"/><text x="571" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="590" y="394" width="34" height="34" rx="4" class="bit"/><text x="607" y="417" class="mono" text-anchor="middle">1</text>
    <text x="365" y="446" class="cap" text-anchor="middle">mod</text>
    <text x="459" y="446" class="cap" text-anchor="middle">кімге</text>
    <text x="571" y="446" class="cap" text-anchor="middle">кімді</text>
    <text x="330" y="478" class="cap">11: екі операнд та жадта емес, регистрлерде жатыр;</text>
    <text x="330" y="498" class="cap">000 бұл eax, 001 бұл ecx. Бір ғана c1 байты мына сұраққа жауап береді:</text>
    <text x="330" y="518" class="cap">дәл қай регистрлерді көбейту керек.</text>
    <text x="60" y="498" class="cap">Мұнда опкод</text>
    <text x="60" y="518" class="cap">екі байттық.</text>
  </g>

  <g data-key="dC" data-only="1">
    <rect x="60" y="394" width="130" height="46" rx="7" class="boxy"/>
    <text x="125" y="424" class="mono" text-anchor="middle">ff c1</text>
    <rect x="210" y="394" width="180" height="46" rx="7" class="boxy"/>
    <text x="300" y="424" class="mono" text-anchor="middle">83 f9 05</text>
    <text x="125" y="462" class="cap" text-anchor="middle">ecx-ке бірді қосу</text>
    <text x="300" y="462" class="cap" text-anchor="middle">ecx-ті 5 санымен салыстыру</text>
    <text x="60" y="494" class="cap">Екі команда да қысқа, өйткені процессорда олар үшін бөлек ықшам пішіндер бар:</text>
    <text x="60" y="514" class="cap">бірді қосу екі байт тұрады, ал салыстырудағы бес саны төрт емес, бір байтқа сыяды.</text>
  </g>

  <g data-key="dD" data-only="1">
    <rect x="60" y="394" width="88" height="46" rx="7" class="boxy"/>
    <text x="104" y="424" class="mono" text-anchor="middle">7e</text>
    <rect x="158" y="394" width="88" height="46" rx="7" class="box"/>
    <text x="202" y="424" class="mono" text-anchor="middle">f6</text>
    <text x="104" y="462" class="cap" text-anchor="middle">«≤ болса, секіру»</text>
    <text x="202" y="462" class="cap" text-anchor="middle">қаншаға</text>
    <foreignObject x="300" y="392" width="600" height="50">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="\text{0x14} + (-10) = \text{0x0a}"></div>
    </foreignObject>
    <text x="300" y="470" class="cap">f6 бұл қосымша кодтағы −10.</text>
    <text x="60" y="500" class="cap">Командада өту адресі емес, келесі нұсқаудың адресінен есептелген ығысу жазылған.</text>
    <text x="60" y="520" class="cap">Келесі нұсқау 0x14-тен басталады, он байт кері шегініп, дәл imul-ға түсеміз.</text>
  </g>

  <g data-key="sum" data-only="1">
    <rect x="60" y="394" width="840" height="58" rx="9" class="boxg"/>
    <text x="480" y="429" class="lbl" text-anchor="middle">жадта 21 байт · 23 нұсқау орындалады · eax-та 120 қалады</text>
    <text x="60" y="486" class="cap">Бірде-бір атау, бірде-бір әріп жоқ. Процессор тек осы жиырма бір байтты көреді;</text>
    <text x="60" y="506" class="cap">мнемоника мен түсініктемелерді адам оқысын деп дизассемблер қосқан.</text>
  </g>

  <text x="40" y="562" class="legend">көк: деректер мен сандар · сары: операция коды және талданып жатқан жер · жасыл: нәтиже</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="tbl" data-focus="tbl">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Бүкіл бағдарлама байттар бағаны болып жазылған</h4>
      <p>Сол жақта адрестер, оң жақта мазмұны. Процессор 00 адресінен бастайды, бірінші байтты алып, осы командаға тағы неше байт жататынын содан біледі. Командалардың ұзындығы әртүрлі: бір байттан беске дейін.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>Бағдарлама жадта кәдімгі деректер сияқты жатыр: фон Нейман архитектурасы осылай құрылған.</p></div>
        <div class="sf-num"><span>сандар</span><p>7 команда, 21 байт, 0x00-ден 0x14-ке дейінгі адрестер.</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hA dA" data-focus="dA">
      <div class="step-kicker">2-қадам · бірінші команда</div>
      <h4>Опкод және сан</h4>
      <p>Бірінші b8 байты операция кодын береді: «келесі санды eax-қа сал». Қалған төрт байтта кері ретпен жазылған санның өзі тұр. Бұл айнымалыны «f» деп атағанымызды процессордың білуі қажет емес: оның атауы жоқ, регистрі бар.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><p><code>b8</code> + санның төрт байты = команданың 5 байты</p></div>
        <div class="sf-num"><span>сандарды қою</span><p><code>01 00 00 00</code> → 1 (кіші байт бірінші)</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hA dA2" data-focus="dA2">
      <div class="step-kicker">3-қадам · екінші команда</div>
      <h4>Регистр нөмірі опкодтың ішінде жасырылған</h4>
      <p>Екінші жолдың біріншіден айырмасы бір ғана байт: b8 және b9. Процессор жасаушылар мұндай командаларға кодтардың тұтас аралығын бөлген, онда регистр нөмірі базалық мәнге қосылады. Ассемблердің нақты машинаға байлануы осыдан шығады: басқа процессорда бұл аралық басқа.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><p>опкод = <code>b8</code> базасы + регистр нөмірі</p></div>
        <div class="sf-num"><span>сандарды қою</span><p><code>b8</code> → eax (0 нөмірі), <code>b9</code> → ecx (1 нөмірі)</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hB dB" data-focus="dB">
      <div class="step-kicker">4-қадам · көбейту</div>
      <h4>Нені неге көбейтуді бір байт шешеді</h4>
      <p>Көбейту командасы үш байт алады: екеуі опкодқа, біреуі операндтарды сипаттауға. Осы үшінші байт үш өріске бөлінеді. Солар арқылы процессор eax пен ecx мазмұнын көбейтіп, нәтижені eax-та қалдыру керегін біледі.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><p><code>c1</code> = 11 · 000 · 001 (режим, кімге, кімді)</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>eax = eax × ecx, екі операнд та регистрлерде</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hC dC" data-focus="dC">
      <div class="step-kicker">5-қадам · санауыш және салыстыру</div>
      <h4>Жиі операциялар қысқа жасалған</h4>
      <p>Санауышты бірге арттыру екі байт тұрады. Оны беспен салыстыру үш байт тұрады, өйткені кішкентай тұрақты бір байтқа сыяды. Код неғұрлым қысқа болса, қымбат жадқа бағдарлама соғұрлым көп сыяды, ал елуінші жылдары жад өте қымбат болған.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>i = i + 1, содан кейін i-ді цикл шегімен салыстыру</p></div>
        <div class="sf-num"><span>сандарды қою</span><p><code>ff c1</code> 2 байт, <code>83 f9 05</code> 3 байт</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hD dD" data-focus="dD">
      <div class="step-kicker">6-қадам · цикл</div>
      <h4>Секіру адрес емес, қашықтық ретінде жазылған</h4>
      <p>7e байты «алдыңғы салыстыру кіші не тең берсе, секір» дегенді білдіреді. Екінші f6 байты −10-ға тең: келесі команданың басынан сонша кері шегіну керек. Сондықтан бағдарламаны жадтың кез келген адресіне жүктеуге болады: оның ішіндегі қашықтықтар өзгермейді.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><div class="math-display" data-tex="\begin{aligned}&\text{өту адресі} =\\ &\text{келесі команданың адресі} + \text{ығысу}\end{aligned}"></div></div>
        <div class="sf-num"><span>сандарды қою</span><div class="math-display" data-tex="\text{0x14} + (-10) = \text{0x0a}"></div></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl mn" data-focus="mn">
      <div class="step-kicker">7-қадам · адамға арналған аударма</div>
      <h4>Дәл сол байттар, бірақ сөзбен</h4>
      <p>Мнемоника бағаны енді ассемблер тілін көрсетеді: байттардың әр жолына мәтіннің дәл бір жолы сәйкес келеді. Мәтін жаңа ештеңе қоспайды, ештеңе жасырмайды, ол жай ғана оқылады. Бұл әзірге дизассемблер жасаған бір бағыттағы аударма.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>процессордың бір командасы ↔ мнемониканың бір жолы, қалдықсыз</p></div>
        <div class="sf-num"><span>сандар</span><p>7 жол мәтін және 21 байт код</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl mn cm sum" data-focus="sum">
      <div class="step-kicker">8-қадам · қорытынды</div>
      <h4>Жиырма бір байт және бірде-бір атау жоқ</h4>
      <p>Цикл бес рет орындалады, процессор барлығы 23 команда орындайды, eax-та 120 қалады. Бағдарлама жұмыс істейді, бірақ оны бұл түрде тек қолыңызда опкодтар кестесі болса ғана жаза аласыз, ал өзгерту үшін барлық ығысуды қайта есептеуге тура келеді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>бес көбейту: 1 → 1 → 2 → 6 → 24 → 120</p></div>
        <div class="sf-num"><span>сандар</span><p>21 байт код · 23 орындалған команда · жауап 120</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Цикл ішінде не болатынын қарайық. Көбейту мен санауышты арттыру салыстырудан бұрын жүреді, сондықтан соңғы айналым <code>i = 5</code> болғанда өтеді, ал санауыш алтыға тең болғанда циклден шығамыз.
</p>

<table class="shape-table">
  <tr><th>Айналым</th><th>eax бұрын</th><th>ecx</th><th>imul-дан кейін</th><th>inc-тен кейін</th><th>ecx ≤ 5?</th></tr>
  <tr><td>1</td><td>1</td><td>1</td><td>1</td><td>2</td><td>иә, кері</td></tr>
  <tr><td>2</td><td>1</td><td>2</td><td>2</td><td>3</td><td>иә, кері</td></tr>
  <tr><td>3</td><td>2</td><td>3</td><td>6</td><td>4</td><td>иә, кері</td></tr>
  <tr><td>4</td><td>6</td><td>4</td><td>24</td><td>5</td><td>иә, кері</td></tr>
  <tr><td>5</td><td>24</td><td>5</td><td>120</td><td>6</td><td>жоқ, шығу</td></tr>
</table>

<p>
  Ассемблер пайда болғанға дейін мұндай байттар бағанын қолмен терген: панельдегі тумблерлермен, штекерлермен, перфокартамен немесе перфотаспамен. Бір биттегі қатенің дұрыс биттен ешқандай айырмасы болмаған: бағдарлама жай ғана басқа нәрсе істеген. Мақалаға негіз болған Яндекс хендбугы бұл жұмысты сағатшының жұмысымен салыстырады: қол дір етсе, құны дәл сондай.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жадта атаулар да, жолдар да, белгілер де жоқ. Онда тек ұзындығы мен мағынасы бар сандар тұр. Әрі қарайғы барлық тіл бұл сандарды қолмен жазбаудың жолын береді, бірақ сандардың өзі қалады.
</div>

---

## 2-бөлім. Мнемоника және бірінші аударғыш бағдарлама

<p>
  Барлық тіл мына идеядан басталды: сандардың орнына әріп жазып, әріптерді қайтадан сандарға айналдыруды машинаның өзіне тапсыру. <strong>Ассемблер тілі</strong> қысқа мнемоникалар мен символдық белгілеулерден тұрады, олардың әрқайсысы нақты машиналық командаға сәйкес келеді. Бұл дәл сол машиналық код, тек оқуға болатындай етіп жазылған.
</p>

<p>
  Бастауында Кэтлин мен Эндрю Бут тұрды. 1947 жылы Принстондағы Перспективалық зерттеулер институтына барған сапарында олар өздерінің ARC машинасы туралы екі есеп жазды. Екінші есепте, <em>Coding for A.R.C.</em> дегенде, Кэтлин Бут қысқартылған символдық жазуды сипаттады. Ол мынадай болатын:
</p>

<pre><code>A 44   # жадтың 44-ұяшығындағы санды қосу</code></pre>

<p>
  Бұл жазу адамдар арасындағы келісім еді. Бағдарламаны қағазға символдармен жазып, кейін машиналық кодқа қолмен аударатын. Бутлардың еңбегі <em>идеяны</em> ойлап тапқанында: бағдарламаны сандармен жазбауға болады.
</p>

<p>
  Идеяны құралға айналдыру бөлек жұмыс болды. Оны Кембриджде EDSAC машинасында Морис Уилкс, Дэвид Уилер және Стэнли Гилл жасады. Уилер <strong>initial orders</strong> деген бағдарлама жазды, ол таспадан символдық жазуды өзі оқып, машиналық сөздерге айналдыратын. Осы сәттен бастап аударманы адам емес, бағдарлама жасады.
</p>

<div class="callout-blue">
  <strong>Неге бұл екі бөлек өнертабыс:</strong> жазу «қалай жазу керек» деген сұраққа жауап береді, ал ассемблер «кім аударады» деген сұраққа. Екіншісіз біріншісі бағдарламашының зейінін үнемдейді, бірақ уақытын үнемдемейді. Біріншісіз екіншісі мүлде мүмкін емес.
</div>

<p>
  Ассемблер бағдарламасының дәл не істейтіні біздің есептен жақсы көрінеді. Бастапқы мәтінде 0x0a адресінің орнына <code>loop_body</code> атауы тұр, оны санға тек бұл жолдың жадта қайда түсетіні белгілі болғанда ғана айналдыруға болады. Екі өтуді қадамдап қарайық.
</p>

<div class="stage" id="stageAs" tabindex="0">
  <div class="stage-figure">
<svg id="as" viewBox="0 0 960 566" role="img" aria-label="Ассемблер жұмысының схемасы: бастапқы мәтін, символдар кестесі және жадтағы байттар">
  <style>
    #as { font-family: Helvetica, Arial, sans-serif; }
    #as .panel { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1.2; }
    #as .mono  { font-family: "Courier New", Courier, monospace; font-size: 14px; fill: #111111; }
    #as .addr  { font-family: "Courier New", Courier, monospace; font-size: 13px; fill: #C29E08; }
    #as .cap   { font-size: 13.5px; fill: #5E5850; }
    #as .capr  { font-size: 13.5px; fill: #C30B0A; }
    #as .hd    { font-size: 12.5px; fill: #5E5850; letter-spacing: .06em; }
    #as .box   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #as .boxy  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #as .boxg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #as .boxr  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #as .cell  { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #as .edge  { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #as .lbl   { font-size: 15px; fill: #111111; }
    #as .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="as-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="src">
    <text x="40" y="60" class="hd">АДАМ НЕ ЖАЗДЫ</text>
    <rect x="40" y="72" width="290" height="280" rx="10" class="panel"/>
    <text x="54" y="100" class="mono">    mov  $1, %eax</text>
    <text x="54" y="134" class="mono">    mov  $1, %ecx</text>
    <text x="54" y="168" class="mono">loop_body:</text>
    <text x="54" y="202" class="mono">    imul %ecx, %eax</text>
    <text x="54" y="236" class="mono">    inc  %ecx</text>
    <text x="54" y="270" class="mono">    cmp  $5, %ecx</text>
    <text x="54" y="304" class="mono">    jle  loop_body</text>
    <text x="54" y="338" class="mono">    ret</text>
  </g>

  <g data-key="addrs">
    <text x="318" y="100" class="addr" text-anchor="end">00</text>
    <text x="318" y="134" class="addr" text-anchor="end">05</text>
    <text x="318" y="168" class="addr" text-anchor="end">0a</text>
    <text x="318" y="202" class="addr" text-anchor="end">0a</text>
    <text x="318" y="236" class="addr" text-anchor="end">0d</text>
    <text x="318" y="270" class="addr" text-anchor="end">0f</text>
    <text x="318" y="304" class="addr" text-anchor="end">12</text>
    <text x="318" y="338" class="addr" text-anchor="end">14</text>
  </g>

  <g data-key="sym">
    <text x="380" y="150" class="hd">СИМВОЛДАР КЕСТЕСІ</text>
    <rect x="380" y="162" width="220" height="96" rx="10" class="boxy"/>
    <text x="396" y="188" class="cap">атауы</text>
    <text x="512" y="188" class="cap">адресі</text>
    <text x="396" y="224" class="mono">loop_body</text>
    <rect x="505" y="204" width="80" height="28" rx="6" class="cell"/>
    <line x1="336" y1="212" x2="374" y2="212" class="edge" marker-end="url(#as-arw)"/>
  </g>
  <g data-key="symq" data-only="1"><text x="545" y="224" class="mono" text-anchor="middle">?</text></g>
  <g data-key="symval" data-only="1"><text x="545" y="224" class="mono" text-anchor="middle">0x0a</text></g>

  <g data-key="bytes">
    <text x="650" y="60" class="hd">АССЕМБЛЕР НЕ САЛДЫ</text>
    <rect x="650" y="72" width="270" height="280" rx="10" class="box"/>
    <line x1="606" y1="212" x2="644" y2="212" class="edge" marker-end="url(#as-arw)"/>
    <text x="666" y="100" class="mono">b8 01 00 00 00</text>
    <text x="666" y="134" class="mono">b9 01 00 00 00</text>
    <text x="666" y="202" class="mono">0f af c1</text>
    <text x="666" y="236" class="mono">ff c1</text>
    <text x="666" y="270" class="mono">83 f9 05</text>
    <text x="666" y="304" class="mono">7e f6</text>
    <text x="666" y="338" class="mono">c3</text>
  </g>

  <g data-key="jmpcalc">
    <rect x="40" y="384" width="560" height="64" rx="10" class="boxy"/>
    <foreignObject x="54" y="392" width="536" height="48">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="\text{0x0a} - \text{0x14} = -10 \;\rightarrow\; \text{f6}"></div>
    </foreignObject>
    <text x="40" y="468" class="cap">белгі адресінен келесі команда адресін алсақ, ығысу шығады</text>
  </g>

  <g data-key="same" data-only="1">
    <rect x="40" y="486" width="880" height="42" rx="9" class="boxg"/>
    <text x="480" y="513" class="lbl" text-anchor="middle">шығысында 1-бөлімде талдаған сол 21 байт</text>
  </g>

  <g data-key="ins" data-only="1">
    <rect x="620" y="384" width="300" height="84" rx="10" class="boxr"/>
    <text x="634" y="410" class="capr">басына үш команда қостық:</text>
    <text x="634" y="430" class="capr">белгі 0x0a-дан 0x0d-ға жылжыды,</text>
    <text x="634" y="450" class="capr">ал ығысу бұрынғыдай: f6</text>
  </g>

  <g data-key="dep" data-only="1">
    <rect x="620" y="384" width="300" height="84" rx="10" class="boxr"/>
    <text x="634" y="410" class="capr">сол бағдарлама ARM үшін:</text>
    <text x="634" y="432" class="mono">mov w0, #1</text>
    <text x="634" y="454" class="mono">mul w0, w0, w1</text>
  </g>

  <text x="40" y="552" class="legend">көк: машиналық код · сары: аударғыш жұмысы · жасыл: нәтиже · қызыл: шешімнің құны</text>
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
      <h4>Адрестің орнына атау тұрған мәтін</h4>
      <p>Сегіз жол. Олардың жетеуі командаға айналады, ал біреуі, <code>loop_body:</code>, ештеңеге айналмайды: бұл белгі, шеттегі жазба. Ол «мына жер осылай аталады, есіңде сақта» дейді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>адам опкодтар мен адрестерді емес, мнемоника мен атауларды жазады</p></div>
        <div class="sf-num"><span>сандар</span><p>8 жол мәтін, оның 7-еуі команда, 1-еуі белгі</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symq" data-focus="addrs">
      <div class="step-kicker">2-қадам · бірінші өту</div>
      <h4>Ұзындықтарды санап, адрестерді үлестіреміз</h4>
      <p>Ассемблер мәтінді жоғарыдан төмен қарап, адрес санауышын жүргізеді. Ол әлі байт шығармайды, бірақ әр команданың ұзындығын біледі: төрт байттық тұрақтысы бар <code>mov</code> бес байт, <code>imul</code> үш, <code>ret</code> бір байт алады. Санауыш әр кездескен команданың ұзындығына өседі.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><p>келесі команданың адресі = ағымдағы команданың адресі + оның ұзындығы</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>0 + 5 = 5, 5 + 5 = 0x0a, 0x0a + 3 = 0x0d, әрі қарай 0x0f, 0x12, 0x14</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval" data-focus="sym">
      <div class="step-kicker">3-қадам · символдар кестесі</div>
      <h4>Белгі санға ие болады</h4>
      <p>Белгі тұрған жолға жеткенде ассемблер бөлек кестеге «атау және санауыштың ағымдағы мәні» деген жұпты жазады. Бұрын бұл жұмысты қарындаш ұстаған адам істейтін: ол атаулар мен адрестердің сәйкестігін басында немесе парақтың шетінде сақтайтын.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p><code>loop_body</code> атауы адрес санауышының мәнімен байланысады</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>loop_body → 0x0a</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes" data-focus="bytes">
      <div class="step-kicker">4-қадам · екінші өту</div>
      <h4>Мнемоникалар опкодқа айналады</h4>
      <p>Енді ассемблер мәтінді екінші рет қарап шығып, әр жолға команданың лайықты пішінін таңдайды: қандай опкод, тұрақты неше байт алады, регистрлердің нөмірі қандай. Белгі сияқты командасыз жолдар жай өткізіліп жіберіледі.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>мәтіннің бір жолы → байттардың бір жиыны, дәл 1-бөлімдегідей</p></div>
        <div class="sf-num"><span>сандар</span><p>7 команда 21 байтқа айналады</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc" data-focus="jmpcalc">
      <div class="step-kicker">5-қадам · кері сілтеме</div>
      <h4>Екі өту не үшін керек болды</h4>
      <p><code>jle loop_body</code> жолы атауға сілтейді, ал байттарда қашықтық тұруы керек. Ассемблер символдар кестесінен адресті алып, одан ағымдағы команда аяқталатын адресті шегереді, сонда −10, яғни f6 байты шығады. Алға, әлі кездеспеген белгіге сілтемені бір өтуде есептеу мүлде мүмкін емес, екіге бөлінгені содан.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><div class="math-display" data-tex="\begin{aligned}&\text{ығысу} =\\ &\text{белгі адресі} - \text{келесі команданың адресі}\end{aligned}"></div></div>
        <div class="sf-num"><span>сандарды қою</span><div class="math-display" data-tex="\text{0x0a} - \text{0x14} = -10 = \text{f6}"></div></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc same" data-focus="same">
      <div class="step-kicker">6-қадам · салыстырып тексеру</div>
      <h4>Жадта жаңа ештеңе пайда болған жоқ</h4>
      <p>Оң жақтағы байттар бірінші бөлімде талдаған байттармен түгел сәйкес келеді. Ассемблер абстракция да, қосымша шығын да қосқан жоқ: ол әйтпесе қолмен істелетін жұмысты дәл орындады. Ассемблер әрқашан бірге бір аударады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударғыш бағдарлама опкодтар кестесін ұстаған адамды алмастырды</p></div>
        <div class="sf-num"><span>сандар</span><p>процессорға 21 байт кіреді, бұрын қанша болса, сонша</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc ins" data-focus="ins">
      <div class="step-kicker">7-қадам · бұл не берді</div>
      <h4>Түзетуден кейін қайта есептеудің қажеті жоқ</h4>
      <p>Басына бір байттық үш команда қосайық. Белгі 0x0a-дан 0x0d-ға жылжиды, одан кейінгі адрестердің бәрі де жылжиды, бірақ адам бір цифрды да түзетпейді: символдар кестесін ассемблер өзі қайта есептейді. Ал секірудегі ығысу тіпті өзгермейді, өйткені цикл ішіндегі қашықтық бұрынғыдай қалды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>адрестер кодқа қатып қалмай, мәтінге қатысты болды</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>белгі 0x0a → 0x0d, ығысу f6 → f6</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc dep" data-focus="dep">
      <div class="step-kicker">8-қадам · бұл не бермеді</div>
      <h4>Мнемоникалар бір процессорға байланған</h4>
      <p>Ассемблердің мүмкіндігі астындағы машинаның мүмкіндігімен бірдей. Регистрлер басқаша аталады, командалар жиыны басқа, бөлу мүлде болмауы мүмкін, сондықтан мәтін түгел қайта жазылады. x86-ға арналған бағдарлама ARM-да іске қосылмайды, керісінше де солай: бірге бір аударма тек нақты бір опкодтар кестесімен жұмыс істейді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тасымалдануы жоқ: тіл нақты жабдықты сипаттайды</p></div>
        <div class="sf-num"><span>сандар</span><p>сол есеп = әр архитектураға басқа мәтін</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Жетінші қадамдағы қосуды тексеруге болады: үш бос команда қосып, дизассемблер не айтатынын қарайық.
</p>

<div class="term">
  <div class="term-title">Басында артық үш байт, сонда барлық адрес басқа</div>
<pre><span class="cmd">objdump -d fact2.o</span>

0000000000000000 &lt;fact_asm&gt;:
   0:	b8 01 00 00 00       	mov    $0x1,%eax
   5:	90                   	nop
   6:	90                   	nop
   7:	90                   	nop
   8:	b9 01 00 00 00       	mov    $0x1,%ecx

<span class="hi">000000000000000d</span> &lt;loop_body&gt;:
   d:	0f af c1             	imul   %ecx,%eax
  10:	ff c1                	inc    %ecx
  12:	83 f9 05             	cmp    $0x5,%ecx
  15:	7e <span class="hi">f6</span>                	jle    d &lt;loop_body&gt;
  17:	c3                   	ret</pre>
</div>

<p>
  Белгі 0x0d-ға көшті, одан кейінгі командалардың адрестері жылжыды, ал секірудегі ығысу сол f6 болып қалды, өйткені секірудің соңынан циклдің басына дейінгі қашықтық өзгерген жоқ. Біз қолмен бір цифрды да түзеткен жоқпыз.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> ассемблер бірге бір аударады және адрестердің есебін жүргізеді. Ол машинаның өзінде ештеңені жеңілдетпейді, бірақ адамды ең көп қателесетін жұмысынан, байт санаудан босатады.
</div>

---

## 3-бөлім. EDSAC: өзін өзі жүктейтін машина

<p>
  Ассемблер де бағдарлама болса, оны жадқа қалай да жүктеу керек. Ал жүктеудің өзі де бағдарлама. Машинаға бірінші бағдарламаны біреу сырттан салуы керек, EDSAC-та бұл мәселені 1949 жылы былай шешті.
</p>

<p>
  Кембридж университетінің электрондық машинасы EDSAC 1949 жылғы 6 мамырда іске қосылды: 3000-ға жуық шам, сынапты кідіріс желілеріндегі жад, бес жолды қағаз таспадан енгізу, телетайпқа шығару. Оның энергияға тәуелсіз жады болмады: өшіргеннен кейін ұяшықтарда ештеңе қалмайтын.
</p>

<div class="stage" id="stageEd" tabindex="0">
  <div class="stage-figure">
<svg id="ed" viewBox="0 0 960 540" role="img" aria-label="EDSAC жүктелу схемасы: униселекторлар, 512 сөздік жад және перфотаспа">
  <style>
    #ed { font-family: Helvetica, Arial, sans-serif; }
    #ed .panel { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1.2; }
    #ed .mono  { font-family: "Courier New", Courier, monospace; font-size: 14px; fill: #111111; }
    #ed .cap   { font-size: 13.5px; fill: #5E5850; }
    #ed .capr  { font-size: 14px; fill: #C30B0A; }
    #ed .hd    { font-size: 12.5px; fill: #5E5850; letter-spacing: .06em; }
    #ed .lbl   { font-size: 15px; fill: #111111; }
    #ed .box   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ed .boxy  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ed .boxg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ed .boxr  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #ed .sw    { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.2; }
    #ed .hole  { fill: #5E5850; }
    #ed .edge  { stroke: #5E5850; stroke-width: 1.8; fill: none; }
    #ed .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ed-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="uni">
    <text x="40" y="98" class="hd">УНИСЕЛЕКТОРЛАР · 31 БҰЙРЫҚ</text>
    <rect x="40" y="110" width="200" height="196" rx="10" class="boxy"/>
    <rect x="52" y="130" width="24" height="18" rx="3" class="sw"/>
    <rect x="84" y="130" width="24" height="18" rx="3" class="sw"/>
    <rect x="116" y="130" width="24" height="18" rx="3" class="sw"/>
    <rect x="148" y="130" width="24" height="18" rx="3" class="sw"/>
    <rect x="180" y="130" width="24" height="18" rx="3" class="sw"/>
    <rect x="212" y="130" width="24" height="18" rx="3" class="sw"/>
    <rect x="52" y="160" width="24" height="18" rx="3" class="sw"/>
    <rect x="84" y="160" width="24" height="18" rx="3" class="sw"/>
    <rect x="116" y="160" width="24" height="18" rx="3" class="sw"/>
    <rect x="148" y="160" width="24" height="18" rx="3" class="sw"/>
    <rect x="180" y="160" width="24" height="18" rx="3" class="sw"/>
    <rect x="212" y="160" width="24" height="18" rx="3" class="sw"/>
    <rect x="52" y="190" width="24" height="18" rx="3" class="sw"/>
    <rect x="84" y="190" width="24" height="18" rx="3" class="sw"/>
    <rect x="116" y="190" width="24" height="18" rx="3" class="sw"/>
    <rect x="148" y="190" width="24" height="18" rx="3" class="sw"/>
    <rect x="180" y="190" width="24" height="18" rx="3" class="sw"/>
    <rect x="212" y="190" width="24" height="18" rx="3" class="sw"/>
    <rect x="52" y="220" width="24" height="18" rx="3" class="sw"/>
    <rect x="84" y="220" width="24" height="18" rx="3" class="sw"/>
    <rect x="116" y="220" width="24" height="18" rx="3" class="sw"/>
    <rect x="148" y="220" width="24" height="18" rx="3" class="sw"/>
    <rect x="180" y="220" width="24" height="18" rx="3" class="sw"/>
    <rect x="212" y="220" width="24" height="18" rx="3" class="sw"/>
    <rect x="52" y="250" width="24" height="18" rx="3" class="sw"/>
    <rect x="84" y="250" width="24" height="18" rx="3" class="sw"/>
    <rect x="116" y="250" width="24" height="18" rx="3" class="sw"/>
    <rect x="148" y="250" width="24" height="18" rx="3" class="sw"/>
    <rect x="180" y="250" width="24" height="18" rx="3" class="sw"/>
    <rect x="212" y="250" width="24" height="18" rx="3" class="sw"/>
    <rect x="52" y="280" width="24" height="18" rx="3" class="sw"/>
    <text x="140" y="326" class="cap" text-anchor="middle">биттердің орнына сымдар</text>
  </g>

  <g data-key="load">
    <line x1="248" y1="200" x2="360" y2="200" class="edge" marker-end="url(#ed-arw)"/>
    <text x="304" y="190" class="cap" text-anchor="middle">«іске қосу»</text>
  </g>

  <g data-key="mem">
    <text x="372" y="70" class="hd">EDSAC ЖАДЫ · 17 БИТТЕН 512 СӨЗ</text>
    <rect x="372" y="82" width="200" height="268" rx="10" class="panel"/>
    <text x="472" y="366" class="cap" text-anchor="middle">сынапты кідіріс желілері</text>
  </g>

  <g data-key="zoneA">
    <rect x="384" y="96" width="176" height="62" rx="8" class="boxy"/>
    <text x="472" y="122" class="lbl" text-anchor="middle">0–30 ұяшықтар</text>
    <text x="472" y="144" class="cap" text-anchor="middle">бастапқы бұйрықтар</text>
  </g>

  <g data-key="zoneB">
    <rect x="384" y="172" width="176" height="164" rx="8" class="box"/>
    <text x="472" y="200" class="lbl" text-anchor="middle">31-ұяшықтан бастап</text>
    <text x="472" y="222" class="cap" text-anchor="middle">таспадағы бағдарлама</text>
    <text x="472" y="258" class="mono" text-anchor="middle">A 44</text>
    <text x="472" y="282" class="mono" text-anchor="middle">↓</text>
    <text x="472" y="306" class="mono" text-anchor="middle">11100 0000101100 0</text>
  </g>

  <g data-key="tape">
    <text x="640" y="98" class="hd">ПЕРФОТАСПА · 5 ЖОЛ</text>
    <rect x="640" y="110" width="290" height="56" rx="6" class="box"/>
    <circle cx="666" cy="124" r="3" class="hole"/>
    <circle cx="666" cy="138" r="3" class="hole"/>
    <circle cx="666" cy="152" r="3" class="hole"/>
    <circle cx="694" cy="124" r="3" class="hole"/>
    <circle cx="694" cy="152" r="3" class="hole"/>
    <circle cx="722" cy="138" r="3" class="hole"/>
    <circle cx="750" cy="124" r="3" class="hole"/>
    <circle cx="750" cy="138" r="3" class="hole"/>
    <text x="850" y="145" class="mono" text-anchor="middle">A 44</text>
    <text x="640" y="186" class="cap">таспада бит емес, мнемоника</text>
    <text x="640" y="204" class="cap">және ондық адрестер</text>
    <line x1="636" y1="240" x2="580" y2="240" class="edge" marker-end="url(#ed-arw)"/>
  </g>

  <g data-key="asm">
    <rect x="640" y="216" width="290" height="52" rx="9" class="boxy"/>
    <text x="785" y="248" class="lbl" text-anchor="middle">бастапқы бұйрықтар: символ → сөз</text>
  </g>

  <g data-key="run">
    <rect x="640" y="286" width="290" height="60" rx="9" class="boxg"/>
    <text x="785" y="312" class="lbl" text-anchor="middle">басқару 31-ұяшыққа өтеді</text>
    <text x="785" y="334" class="cap" text-anchor="middle">бағдарлама есептейді</text>
  </g>

  <g data-key="prob" data-only="1">
    <rect x="40" y="392" width="880" height="76" rx="10" class="boxr"/>
    <text x="60" y="420" class="capr">Тауық пен жұмыртқа: таспаны оқу үшін таспа оқитын бағдарлама керек.</text>
    <text x="60" y="446" class="capr">Ал оны жадқа салудың жалғыз жолы... таспаны оқу.</text>
  </g>

  <g data-key="num" data-only="1">
    <rect x="40" y="392" width="280" height="76" rx="10" class="boxg"/>
    <text x="180" y="422" class="lbl" text-anchor="middle">1088 байт</text>
    <text x="180" y="448" class="cap" text-anchor="middle">бүкіл жад: 512 × 17 бит</text>
    <rect x="340" y="392" width="280" height="76" rx="10" class="boxg"/>
    <text x="480" y="422" class="lbl" text-anchor="middle">секундына 6⅔ символ</text>
    <text x="480" y="448" class="cap" text-anchor="middle">100 бұйрықтық бағдарламаға ≈75 с</text>
    <rect x="640" y="392" width="280" height="76" rx="10" class="boxg"/>
    <text x="780" y="422" class="lbl" text-anchor="middle">секундына ≈650 бұйрық</text>
    <text x="780" y="448" class="cap" text-anchor="middle">біздің факториал: шамамен 35 мс</text>
  </g>

  <text x="40" y="516" class="legend">көк: деректер мен жад · сары: аударма · жасыл: нәтиже · қызыл: тұйық</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="mem" data-focus="mem">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Бос жад және қасындағы таспа</h4>
      <p>17 биттен 512 ұяшық, оларда ештеңе жоқ. Бағдарлама қағаз таспада жатыр, бірақ таспада тек қағаздағы тесіктер бар: ол жадқа өздігінен түспейді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>қосқаннан кейін машинада бірде-бір команда жоқ</p></div>
        <div class="sf-num"><span>сандар</span><p>512 сөз × 17 бит = 8704 бит = бүкіл машинаға 1088 байт</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem tape prob" data-focus="prob">
      <div class="step-kicker">2-қадам · тұйық</div>
      <h4>Таспаны оқу да бағдарлама</h4>
      <p>Таспа тартқышты командалар басқарады: таспадан символ алу үшін оқу бұйрығын орындау керек. Демек, алғашқы оқуға дейін жадта қандай да бір бұйрықтар болуы тиіс. Ал оларды таспадан басқа алатын жер жоқ.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тұйық шеңбер: бағдарлама оны жүктеуге болатын сәттен бұрын керек</p></div>
        <div class="sf-num"><span>сандар</span><p>басында жадта 0 команда</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem tape uni" data-focus="uni">
      <div class="step-kicker">3-қадам · шеңберді үзу</div>
      <h4>Жабдыққа тігілген отыз бір бұйрық</h4>
      <p>Уилер ең шағын жүктегішті, <strong>initial orders</strong> (бастапқы бұйрықтар) жазды, оларды телефон техникасынан алынған қадамдық іздегіштерге, униселекторларға тікті. Бұл тек оқуға арналған механикалық жад: ондағы командалар ұяшықтардағы биттермен емес, сымдардың қалай тартылғанымен берілген.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>бірінші бағдарлама жүктелмейді, ол физикалық түрде бар</p></div>
        <div class="sf-num"><span>сандар</span><p>1949 жылғы мамыр нұсқасында 31 бұйрық; қыркүйекте оны 41 бұйрықтық нұсқа алмастырды</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA" data-focus="zoneA">
      <div class="step-kicker">4-қадам · бастау</div>
      <h4>«Іске қосу» түймесі оларды жадқа көшіреді</h4>
      <p>Түймені басқанда униселекторлардың мазмұны нөлінші ұяшықтан отызыншыға дейін көшіріледі, сонда машина олардың біріншісін орындай бастайды. Қазіргі компьютерде бұл рөлді BIOS немесе UEFI микробағдарламасы атқарады: ол жедел жадтан тыс тұрады және қалғанын жүктейді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>механикалық ROM мазмұны жедел жадқа көшеді</p></div>
        <div class="sf-num"><span>сандар</span><p>0–30 ұяшықтар бос емес, 481 сөз бос</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape" data-focus="tape">
      <div class="step-kicker">5-қадам · таспа</div>
      <h4>Таспада сөзбен жазылған</h4>
      <p>Бағдарлама таспаға машиналық кодпен тесілмеген: онда бұйрықтың әрпі мен ондық адрес тұр, мысалы, <code>A 44</code>, бұл «44-ұяшықтың мазмұнын қос» дегенді білдіреді. Бұл Бутлар ойлап тапқан жазу, тек енді оны адам оқымайды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>символдық жазу таспада сол күйінде сақталады</p></div>
        <div class="sf-num"><span>сандар</span><p>5 жолды таспа, оқу жылдамдығы секундына 6⅔ символ</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape asm zoneB" data-focus="asm">
      <div class="step-kicker">6-қадам · жүріп жатып аудару</div>
      <h4>Бастапқы бұйрықтар ассемблер болып жұмыс істейді</h4>
      <p>Бастапқы бұйрықтар оқылған символдарды 17 биттік сөзге айналдырады: әріпті операция кодына, цифрларды екілік адреске. Дайын сөз отыз бірінші ұяшықтан бастап кезекті ұяшыққа салынады. Бұл әлемдегі бірінші ассемблер еді, ол отыз бір командаға сыйды.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><p>сөз = әріп коды · 2¹² + адрес · 2 + ұзындық биті</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>«A 44» → 31-ұяшықта 17 биттік бір сөз</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape asm zoneB run" data-focus="run">
      <div class="step-kicker">7-қадам · іске қосу</div>
      <h4>Жүктегіш орнын бағдарламаға береді</h4>
      <p>Таспа біткенде соңғы бұйрық басқаруды 31-ұяшыққа береді, жаңа ғана құрастырылған бағдарлама сол жерден басталады. Бастапқы бұйрықтар жұмысын бітірді, жадта қалғанымен, енді керек емес.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>бір бағдарламадағы жүктегіш пен ассемблер басқаруды береді</p></div>
        <div class="sf-num"><span>сандар</span><p>бағдарлама 31-ұяшықтан басталады, оған 481 сөз қолжетімді</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape asm zoneB run num" data-focus="num">
      <div class="step-kicker">8-қадам · ауқым</div>
      <h4>EDSAC жадының көлемі және жылдамдығы</h4>
      <p>EDSAC-тың бүкіл жады 1088 байт. Жүз бұйрықтық бағдарлама таспадан шамамен жетпіс бес секунд жүктелетін. Машина секундына 650 шамасында бұйрық орындайтын, сондықтан 23 командалық факториалымызға шамамен 35 миллисекунд кетер еді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>әр команда қымбат болды, бәрін үнемдеу содан</p></div>
        <div class="sf-num"><span>сандар</span><p>1088 байт жад · енгізу 6⅔ символ/с · ≈650 бұйрық/с</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout-red">
  <strong>Дереккөзге түзету:</strong> хендбукта оператор бастапқы бұйрықтарды панельдегі ауыстырып-қосқыштармен бір-бір биттен тергені жазылған. Шындығында оларды әр жолы қайта термеген: 31 бұйрық униселекторларға қатаң тігілген және түймені басқанда жадқа көшірілетін. EDSAC панеліндегі тумблерлермен жеке мәндерді ғана берген, бүкіл бастапқы кодты жүктемеген.
</div>

<p>
  Гилл Уилкс және Уилермен бірге <em>The Preparation of Programs for an Electronic Digital Computer</em> (1951) кітабын жазды. Бұл ассемблердің бағдарламашыға не беретіні және ішкі бағдарламалар кітапханалары қалай құрылғаны туралы алғашқы толық нұсқаулық. Көп адам машиналық кодтан символдық тілдерге осы кітап арқылы өтті.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> кез келген машинаның бірінші бағдарламасын әдеттегі жолмен жүктеу мүмкін емес: оны сырттан, қолмен немесе сымдармен салады. Қалған бағдарламалардың бәрін сол жүктейді. Бүгін оны микробағдарлама (firmware) деп атайды.
</div>

---

## 4-бөлім. Жоғары деңгейлі алғашқы үш тіл

<p>
  Ассемблер байт санаудан босатты, бірақ қалғанының бәрін қалдырды. Бағдарламашы бұрынғыдай формуламен емес, регистрмен ойлады, ал басқа машинаға көшу бәрін қайта жазуды білдірді. Қырқыншы және елуінші жылдары бір қабат жоғары көтерілудің үш әрекеті болды. Бірі іске асқанға дейін жетпеді, екіншісі тым қымбат болып шықты, үшіншісі осы күнге дейін жұмыс істейді.
</p>

### Plankalkül: машиналардан озған тіл

<p>
  Конрад Цузе <strong>Plankalkül</strong> тілін 1942 мен 1945 жылдар арасында ойлап тапты, бұл тарихтағы жоғары деңгейлі бірінші тіл. Онда массивтер, құрама типтер, ішкі бағдарламалар, шарттар және көрсеткі арқылы меншіктеу бар болатын. Жағдай кедергі болды: Цузе алдымен нацистік Германияда, кейін соғыстан кейінгі қираған елде оқшау жұмыс істеді, өзінің Z3 машинасы мұндай бағдарламаларды орындай алмады, ал бұған қызығатын ғылыми орта айналасында болмады.
</p>

<p>
  Цузе тіл туралы мақаласын 1948 жылы жариялады, бірақ оған ешкім үн қатпады. Қолжазба толық күйінде тек 1972 жылы басылды, бірінші компилятор Йоахим Хоманның диссертациясында 1975 жылы пайда болды, ал жұмыс істейтін іске асырулар 1998 және 2000 жылдары Берлиннің Еркін университетінде жасалды. Идея мен іске қосудың арасында елу жыл өтті.
</p>

<div class="callout-blue">
  <strong>Тіл мен құрал екі бөлек нәрсе.</strong> Plankalkül бірінші тіл болды, бірақ бірінші бағдарламалау құралы болған жоқ: трансляторсыз жазу қағаздағы белгілеу болып қалады. Сондықтан тілдер тарихында басты орынды синтаксистер емес, аударғыштар алады.
</div>

### Short Code: аударма машинаның ішіне көшті

<p>
  <strong>Short Code</strong> тілін 1949 жылы Джон Мокли ұсынды, Уильям Шмитт іске асырды: алдымен BINAC үшін, бірақ ол нұсқаның қателері түзетілмей қалды, кейін UNIVAC I үшін, онда тіл 1950 жылы жұмыс істеп кетті. Идея жаңа еді: бағдарламашы математикалық өрнек жазады, ал орындау кезінде арнайы бағдарлама оны оқып, керекті ішкі бағдарламаларды шақырады. Бұл бірінші <strong>интерпретатор</strong>.
</p>

<p>
  Формуланы екі символдық кодтармен жазып, оларды машинаның он екі байттық сөздеріне өзің жинақтауың керек болатын. Сол кездің құжаттамасынан алынған нақты мысалды қарайық.
</p>

<div class="stage" id="stageSc" tabindex="0">
  <div class="stage-figure">
<svg id="sc" viewBox="0 0 960 540" role="img" aria-label="Формуланы Short Code кодтарына айналдыру және он екі байттық сөздерге жинақтау">
  <style>
    #sc { font-family: Helvetica, Arial, sans-serif; }
    #sc .cell  { fill: #FFFFFF; stroke: #C7C2B6; stroke-width: 1.2; }
    #sc .cellb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #sc .celly { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #sc .cellg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #sc .dash  { fill: #FFFFFF; stroke: #C30B0A; stroke-width: 1.4; stroke-dasharray: 5 4; }
    #sc .mono  { font-family: "Courier New", Courier, monospace; font-size: 15px; fill: #111111; }
    #sc .cap   { font-size: 13.5px; fill: #5E5850; }
    #sc .capr  { font-size: 14px; fill: #C30B0A; }
    #sc .hd    { font-size: 12.5px; fill: #5E5850; letter-spacing: .06em; }
    #sc .lbl   { font-size: 15px; fill: #111111; }
    #sc .boxy  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sc .boxb  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sc .boxr  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #sc .edge  { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #sc .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="sc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="expr">
    <text x="40" y="76" class="hd">ИНЖЕНЕР НЕНІ ЕСЕПТЕГІСІ КЕЛДІ</text>
    <rect x="76"  y="86" width="68" height="40" rx="6" class="cell"/><text x="110" y="113" class="mono" text-anchor="middle">a</text>
    <rect x="150" y="86" width="68" height="40" rx="6" class="cell"/><text x="184" y="113" class="mono" text-anchor="middle">=</text>
    <rect x="224" y="86" width="68" height="40" rx="6" class="cell"/><text x="258" y="113" class="mono" text-anchor="middle">(</text>
    <rect x="298" y="86" width="68" height="40" rx="6" class="cell"/><text x="332" y="113" class="mono" text-anchor="middle">b</text>
    <rect x="372" y="86" width="68" height="40" rx="6" class="cell"/><text x="406" y="113" class="mono" text-anchor="middle">+</text>
    <rect x="446" y="86" width="68" height="40" rx="6" class="cell"/><text x="480" y="113" class="mono" text-anchor="middle">c</text>
    <rect x="520" y="86" width="68" height="40" rx="6" class="cell"/><text x="554" y="113" class="mono" text-anchor="middle">)</text>
    <rect x="594" y="86" width="68" height="40" rx="6" class="cell"/><text x="628" y="113" class="mono" text-anchor="middle">/</text>
    <rect x="668" y="86" width="68" height="40" rx="6" class="cell"/><text x="702" y="113" class="mono" text-anchor="middle">b</text>
    <rect x="742" y="86" width="68" height="40" rx="6" class="cell"/><text x="776" y="113" class="mono" text-anchor="middle">*</text>
    <rect x="816" y="86" width="68" height="40" rx="6" class="cell"/><text x="850" y="113" class="mono" text-anchor="middle">c</text>
  </g>

  <g data-key="vars">
    <text x="40" y="146" class="hd">АЙНЫМАЛЫЛАРДЫ АУЫСТЫРУ</text>
    <rect x="76"  y="156" width="68" height="40" rx="6" class="cellb"/><text x="110" y="183" class="mono" text-anchor="middle">X3</text>
    <rect x="150" y="156" width="68" height="40" rx="6" class="cell"/><text x="184" y="183" class="mono" text-anchor="middle">=</text>
    <rect x="224" y="156" width="68" height="40" rx="6" class="cell"/><text x="258" y="183" class="mono" text-anchor="middle">(</text>
    <rect x="298" y="156" width="68" height="40" rx="6" class="cellb"/><text x="332" y="183" class="mono" text-anchor="middle">X1</text>
    <rect x="372" y="156" width="68" height="40" rx="6" class="cell"/><text x="406" y="183" class="mono" text-anchor="middle">+</text>
    <rect x="446" y="156" width="68" height="40" rx="6" class="cellb"/><text x="480" y="183" class="mono" text-anchor="middle">Y1</text>
    <rect x="520" y="156" width="68" height="40" rx="6" class="cell"/><text x="554" y="183" class="mono" text-anchor="middle">)</text>
    <rect x="594" y="156" width="68" height="40" rx="6" class="cell"/><text x="628" y="183" class="mono" text-anchor="middle">/</text>
    <rect x="668" y="156" width="68" height="40" rx="6" class="cellb"/><text x="702" y="183" class="mono" text-anchor="middle">X1</text>
    <rect x="742" y="156" width="68" height="40" rx="6" class="cell"/><text x="776" y="183" class="mono" text-anchor="middle">*</text>
    <rect x="816" y="156" width="68" height="40" rx="6" class="cellb"/><text x="850" y="183" class="mono" text-anchor="middle">Y1</text>
  </g>

  <g data-key="codes">
    <text x="40" y="216" class="hd">ОПЕРАТОРЛАР МЕН ЖАҚШАЛАРДЫ АУЫСТЫРУ</text>
    <rect x="76"  y="226" width="68" height="40" rx="6" class="cellb"/><text x="110" y="253" class="mono" text-anchor="middle">X3</text>
    <rect x="150" y="226" width="68" height="40" rx="6" class="celly"/><text x="184" y="253" class="mono" text-anchor="middle">03</text>
    <rect x="224" y="226" width="68" height="40" rx="6" class="celly"/><text x="258" y="253" class="mono" text-anchor="middle">09</text>
    <rect x="298" y="226" width="68" height="40" rx="6" class="cellb"/><text x="332" y="253" class="mono" text-anchor="middle">X1</text>
    <rect x="372" y="226" width="68" height="40" rx="6" class="celly"/><text x="406" y="253" class="mono" text-anchor="middle">07</text>
    <rect x="446" y="226" width="68" height="40" rx="6" class="cellb"/><text x="480" y="253" class="mono" text-anchor="middle">Y1</text>
    <rect x="520" y="226" width="68" height="40" rx="6" class="celly"/><text x="554" y="253" class="mono" text-anchor="middle">02</text>
    <rect x="594" y="226" width="68" height="40" rx="6" class="celly"/><text x="628" y="253" class="mono" text-anchor="middle">04</text>
    <rect x="668" y="226" width="68" height="40" rx="6" class="cellb"/><text x="702" y="253" class="mono" text-anchor="middle">X1</text>
    <rect x="816" y="226" width="68" height="40" rx="6" class="cellb"/><text x="850" y="253" class="mono" text-anchor="middle">Y1</text>
    <text x="40" y="288" class="cap">03: теңдік белгісі · 09: ашатын жақша · 02: жабатын жақша · 07: қосу · 04: бөлу</text>
  </g>

  <g data-key="mult" data-only="1">
    <rect x="742" y="226" width="68" height="40" rx="6" class="dash"/>
    <text x="776" y="253" class="mono" text-anchor="middle" fill="#C30B0A">—</text>
    <text x="776" y="310" class="capr" text-anchor="middle">көбейтудің коды жоқ:</text>
    <text x="776" y="330" class="capr" text-anchor="middle">ол қатар тұрумен жазылады</text>
  </g>

  <g data-key="words">
    <text x="40" y="366" class="hd">12 БАЙТТЫҚ СӨЗДЕРГЕ ЖИНАҚТАУ</text>
    <rect x="76"  y="376" width="60" height="40" rx="6" class="cellg"/><text x="106" y="403" class="mono" text-anchor="middle">07</text>
    <rect x="142" y="376" width="60" height="40" rx="6" class="cellg"/><text x="172" y="403" class="mono" text-anchor="middle">Y1</text>
    <rect x="208" y="376" width="60" height="40" rx="6" class="cellg"/><text x="238" y="403" class="mono" text-anchor="middle">02</text>
    <rect x="274" y="376" width="60" height="40" rx="6" class="cellg"/><text x="304" y="403" class="mono" text-anchor="middle">04</text>
    <rect x="340" y="376" width="60" height="40" rx="6" class="cellg"/><text x="370" y="403" class="mono" text-anchor="middle">X1</text>
    <rect x="406" y="376" width="60" height="40" rx="6" class="cellg"/><text x="436" y="403" class="mono" text-anchor="middle">Y1</text>
    <rect x="496" y="376" width="60" height="40" rx="6" class="celly"/><text x="526" y="403" class="mono" text-anchor="middle">00</text>
    <rect x="562" y="376" width="60" height="40" rx="6" class="celly"/><text x="592" y="403" class="mono" text-anchor="middle">00</text>
    <rect x="628" y="376" width="60" height="40" rx="6" class="cellg"/><text x="658" y="403" class="mono" text-anchor="middle">X3</text>
    <rect x="694" y="376" width="60" height="40" rx="6" class="cellg"/><text x="724" y="403" class="mono" text-anchor="middle">03</text>
    <rect x="760" y="376" width="60" height="40" rx="6" class="cellg"/><text x="790" y="403" class="mono" text-anchor="middle">09</text>
    <rect x="826" y="376" width="60" height="40" rx="6" class="cellg"/><text x="856" y="403" class="mono" text-anchor="middle">X1</text>
    <text x="271" y="438" class="cap" text-anchor="middle">машинаның бір сөзі</text>
    <text x="691" y="438" class="cap" text-anchor="middle">нөлмен толтырылған екінші сөз</text>
  </g>

  <g data-key="count" data-only="1">
    <rect x="40" y="300" width="660" height="46" rx="9" class="boxy"/>
    <text x="60" y="330" class="lbl">10 код × 2 байт = 20 байт, ал сөз 12 байт → екі сөз және 4 байт толтыру керек</text>
  </g>

  <g data-key="interp" data-only="1">
    <rect x="40" y="452" width="420" height="52" rx="9" class="boxb"/>
    <text x="250" y="484" class="lbl" text-anchor="middle">интерпретатор 07 кодымен ішкі бағдарламаға өтеді</text>
    <line x1="466" y1="478" x2="516" y2="478" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="522" y="452" width="398" height="52" rx="9" class="boxy"/>
    <text x="721" y="484" class="lbl" text-anchor="middle">«екі санды қос», әр кодта, әр жолы осылай</text>
  </g>

  <g data-key="cost" data-only="1">
    <rect x="40" y="452" width="880" height="52" rx="9" class="boxr"/>
    <text x="480" y="484" class="lbl" text-anchor="middle">жұмыс кезіндегі талдау машиналық кодпен салыстырғанда шамамен 50 есе баяулатты</text>
  </g>

  <text x="40" y="528" class="legend">көк: деректер · сары: қызметтік кодтар мен аударма · жасыл: жинақталған нәтиже · қызыл: құны</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="expr" data-focus="expr">
      <div class="step-kicker">1-қадам · не берілген</div>
      <h4>Кәдімгі формула</h4>
      <p>Инженерге өрнекті есептеу керек: b мен c қосындысын b-ға бөліп, c-ға көбейту. Ассемблерде бұл регистрлерге қолмен бөлінген он шақты команда. Short Code мұны дәптердегідей дерлік жазуға уәде берді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>есептің адамға түсінікті бастапқы жазуы</p></div>
        <div class="sf-num"><span>сандар</span><p>11 элемент: үш айнымалы, бес оператор, екі жақша</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars" data-focus="vars">
      <div class="step-kicker">2-қадам · айнымалылар</div>
      <h4>Атаулар ұяшықтарға айналады</h4>
      <p>Айнымалылар екі символдық белгілеу алады: a орнына X3, b орнына X1, c орнына Y1 жазылады. Мұнда ассемблердегідей атаулар кестесі жоқ: сәйкестікті бағдарламашы басында сақтайды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>әр атау екі символдық кодпен ауыстырылады</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>a → X3, b → X1, c → Y1</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes" data-focus="codes">
      <div class="step-kicker">3-қадам · операторлар</div>
      <h4>Таңбалар да санға айналады</h4>
      <p>Әр оператордың өз екі таңбалы коды бар: 03 меншіктеуге, 09 мен 02 жақшаларға, 07 қосуға, 04 бөлуге арналған. Кодтар тізімі тілдің бір бөлігі болды, оны есте сақтау немесе қасында карточкада ұстау керек еді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>операторлар тіл кестесіндегі сандық кодтармен ауыстырылады</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>= → 03, ( → 09, ) → 02, + → 07, / → 04</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes mult" data-focus="mult">
      <div class="step-kicker">4-қадам · үнемдеу</div>
      <h4>Көбейту орын алмайды</h4>
      <p>Көбейтуге код мүлде қарастырылмаған: қатар тұрған екі код көбейтіндіні білдіреді. Әр символ жад алатын тілде бұл орынды үнем, бірақ жазудың адамға емес, машинаға лайықталғанының алғашқы белгісі де осы.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>жұлдызша жоғалады, қатар тұрған кодтар қалады</p></div>
        <div class="sf-num"><span>сандар</span><p>11 элемент болған, 10 код қалды</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes count" data-focus="count">
      <div class="step-kicker">5-қадам · жинақтау арифметикасы</div>
      <h4>Жол машина сөздеріне сыюы керек</h4>
      <p>BINAC пен UNIVAC он екі байттық сөздермен жұмыс істеді. Екі символдық он код жиырма байт алады, бір сөзге сыймайды, екі сөзге төрт байт артық орынмен сыяды. Осы төрт байтты нөлмен толтыру керек, мұны бағдарламашы қолмен жасайтын.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><div class="math-display" data-tex="\lceil 10 \cdot 2 / 12 \rceil = 2 \text{ сөз}"></div></div>
        <div class="sf-num"><span>сандарды қою</span><p>20 байт код + 4 байт нөл = 24 байт = 2 сөз</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes words" data-focus="words">
      <div class="step-kicker">6-қадам · нәтиже</div>
      <h4>Жадқа не салынады</h4>
      <p>Сөздер өрнектің соңынан бастап толтырылады, сондықтан толтыратын нөлдер екінші сөздің басында болады. «Short Code бағдарламасы» деген осы жиырма төрт байт: олар машиналық кодқа дейін жеткізілмеген, жеткізілмейді де.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>формула процессор командаларына емес, екі сөз кодқа айналды</p></div>
        <div class="sf-num"><span>сандар</span><p>2 сөз × 12 байт; 24 байттың 4-еуі бос толтыру</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes words interp" data-focus="interp">
      <div class="step-kicker">7-қадам · жұмыс кезінде</div>
      <h4>Аударма әр жолы қайтадан жасалады</h4>
      <p>Бағдарлама іске қосылғанда жадта интерпретатор отырады: ол кезекті кодты алып, қандай операция екенін анықтайды да, ішкі бағдарламаны шақырады. Талдау іске қосар алдында бір рет емес, операция неше рет қайталанса да, әр кездескен сайын жүреді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударғыш орындауға дейін емес, орындау кезінде жұмыс істейді</p></div>
        <div class="sf-num"><span>сандар</span><p>1 код = 1 талдау + ішкі бағдарламаны 1 шақыру, циклдің әр айналымында</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes words cost" data-focus="cost">
      <div class="step-kicker">8-қадам · құны</div>
      <h4>Ыңғайлылық елу есеге түсті</h4>
      <p>Сол кездегі бағалау бойынша машиналық кодпен салыстырғанда шамамен елу есе баяулаған. Онсыз да баяу есептейтін машинада бұл тым қымбат болды, сондықтан Short Code қызықты эксперимент болып қалды. Машинаның ішінде тұратын аударғыш идеясы сақталды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тіл түсініктірек, бағдарлама баяуырақ: бұл айырбас осы күнге дейін талқыланады</p></div>
        <div class="sf-num"><span>сандар</span><p>машиналық кодтан ≈50× баяу</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

### Fortran: іске қосқанға дейінгі аударма

<p>
  Үшінші әрекетті Джон Бэкус басқарған IBM жасады. 1957 жылы <strong>Fortran</strong> компиляторы шықты, ол Short Code жасамағанды жасады: бағдарламаны іске қосқанға <em>дейін</em> машиналық кодқа түгел аударды. Жұмыс кезінде ешқандай талдау қалмады: процессор кәдімгі командаларды орындады.
</p>

<pre><code>      INTEGER N, I, F
      READ(*,*) N
      F = 1
      DO 10 I = 1, N
        F = F * I
   10 CONTINUE
      WRITE(*,*) F
      END</code></pre>

<p>
  Негізгі дәлел жылдамдық болды: компилятор шығарған код тиімділігі жағынан қолмен жазылған ассемблер кодына жақын еді, ал аздаған шығынды апталап үнемделген жұмыс өтейтін. 1960-жылдардың басында әртүрлі ЭЕМ үшін қырықтан астам Fortran компиляторы болды, сөйтіп бір бағдарлама әр машинаға тасымалданатын болды. Бүгін онда сызықтық алгебраны есептейді, физикалық процестерді модельдейді, аэроғарыш саласы мен энергетикада жобалайды.
</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> аудармасы бір рет және алдын ала жасалатын тіл жеңді. Аударманың іске қосқанға дейін немесе жұмыс кезінде жасалуы синтаксис айырмасынан маңызды болып шықты. Неге олай екенін келесі бөлімде талдаймыз.
</div>

---

## 5-бөлім. Компилятор мен интерпретатор

<p>
  Хендбук айырманы Вася мен Петя арқылы түсіндіреді: Вася он минут дайындалып, өлеңді мәнерлеп оқыды, ал Петяны қолына парақ ұстатып, сахнаға итеріп шығарды. Вася компиляторды, Петя интерпретаторды бейнелейді. Бірақ бұл ұқсастық «неше есе» деген сұраққа жауап бермейді. Өлшеп көрейік.
</p>

<p>
  Бір циклді алайық: жинақталған мәнді санауышқа он миллион рет көбейтіп, қалдығын аламыз. Оны C және Python тілдерінде жазып, біріншісін компилятормен құрастырамыз, екіншісін интерпретатормен іске қосамыз да, салыстырамыз.
</p>

<div class="term">
  <div class="term-title">Бір цикл, оны орындаудың екі тәсілі</div>
<pre><span class="cm"># C, gcc -O2 арқылы компиляцияланған</span>
<span class="cmd">./benchc</span>
C  best=0.0404 s   f=682498929   ns/iter=4.042

<span class="cm"># Python 3.12, функция ішіндегі сол цикл</span>
<span class="cmd">python3 bench2.py</span>
PY best=0.5254 s  f=<span class="ok">682498929</span>  ns/iter=52.5  ns/bytecode=5.84</pre>
</div>

<p>
  Жауап соңғы цифрына дейін бірдей, уақыты бөлек. Айырма қайда кететінін талдайық.
</p>

<div class="stage" id="stageCi" tabindex="0">
  <div class="stage-figure">
<svg id="ci" viewBox="0 0 960 600" role="img" aria-label="Бір циклді орындаудың екі жолы: іске қосқанға дейін компиляциялау және жұмыс кезінде интерпретациялау">
  <style>
    #ci { font-family: Helvetica, Arial, sans-serif; }
    #ci .box   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ci .boxy  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ci .boxg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ci .boxr  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #ci .lbl   { font-size: 15px; fill: #111111; }
    #ci .lbb   { font-size: 16px; fill: #111111; font-weight: 700; }
    #ci .cap   { font-size: 13px; fill: #5E5850; }
    #ci .mono  { font-family: "Courier New", Courier, monospace; font-size: 13.5px; fill: #111111; }
    #ci .hd    { font-size: 12.5px; fill: #5E5850; letter-spacing: .06em; }
    #ci .edge  { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #ci .barc  { fill: #73B222; }
    #ci .barp  { fill: #C29E08; }
    #ci .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ci-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="src">
    <rect x="40" y="205" width="150" height="100" rx="10" class="box"/>
    <text x="115" y="238" class="lbb" text-anchor="middle">бір цикл</text>
    <text x="115" y="262" class="cap" text-anchor="middle">f = f · i mod m</text>
    <text x="115" y="286" class="cap" text-anchor="middle">10 000 000 рет</text>
  </g>

  <g data-key="comp">
    <path d="M 196 235 C 226 235, 226 145, 246 142" class="edge" marker-end="url(#ci-arw)"/>
    <text x="250" y="86" class="hd">КОМПИЛЯТОР ЖОЛЫ</text>
    <rect x="250" y="104" width="170" height="72" rx="10" class="boxy"/>
    <text x="335" y="136" class="lbl" text-anchor="middle">компилятор</text>
    <text x="335" y="158" class="cap" text-anchor="middle">алдын ала, бір рет</text>
  </g>

  <g data-key="mcode">
    <line x1="424" y1="140" x2="446" y2="140" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="450" y="104" width="210" height="72" rx="10" class="box"/>
    <text x="555" y="136" class="lbl" text-anchor="middle">11 машиналық команда</text>
    <text x="555" y="158" class="cap" text-anchor="middle">цикл денесі: 43 байт</text>
  </g>

  <g data-key="cpu1">
    <line x1="664" y1="140" x2="686" y2="140" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="690" y="104" width="230" height="72" rx="10" class="boxg"/>
    <text x="805" y="136" class="lbl" text-anchor="middle">процессор соларды ғана</text>
    <text x="805" y="158" class="cap" text-anchor="middle">орындайды</text>
  </g>

  <g data-key="trick" data-only="1">
    <rect x="450" y="190" width="470" height="52" rx="9" class="boxy"/>
    <text x="464" y="212" class="cap">машиналық кодта бөлу жоқ: компилятор қалдықты ауыстырды</text>
    <text x="464" y="232" class="mono">umul 0x89705f3112a28fe5 → shr → imul → sub</text>
  </g>

  <g data-key="bcode">
    <path d="M 196 275 C 226 275, 226 375, 246 378" class="edge" marker-end="url(#ci-arw)"/>
    <text x="250" y="326" class="hd">ИНТЕРПРЕТАТОР ЖОЛЫ</text>
    <rect x="250" y="344" width="170" height="72" rx="10" class="boxy"/>
    <text x="335" y="376" class="lbl" text-anchor="middle">байт-кодқа талдау</text>
    <text x="335" y="398" class="cap" text-anchor="middle">импортта бір рет</text>
  </g>

  <g data-key="bc">
    <line x1="424" y1="380" x2="446" y2="380" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="450" y="344" width="210" height="72" rx="10" class="box"/>
    <text x="555" y="376" class="lbl" text-anchor="middle">9 байт-код операциясы</text>
    <text x="555" y="398" class="cap" text-anchor="middle">әр итерацияға</text>
  </g>

  <g data-key="eval">
    <line x1="664" y1="380" x2="686" y2="380" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="690" y="344" width="230" height="72" rx="10" class="boxy"/>
    <text x="805" y="372" class="lbl" text-anchor="middle">интерпретатор циклі</text>
    <text x="805" y="394" class="cap" text-anchor="middle">56 311 байт машиналық код</text>
  </g>

  <g data-key="evloop" data-only="1">
    <path d="M 800 420 C 800 450, 560 450, 558 422" class="edge" marker-end="url(#ci-arw)"/>
    <text x="679" y="456" class="cap" text-anchor="middle">осылай қатарынан он миллион рет</text>
  </g>

  <g data-key="bars">
    <text x="40" y="486" class="hd">БІР ИТЕРАЦИЯ УАҚЫТЫ</text>
    <text x="140" y="512" class="lbl" text-anchor="end">C</text>
    <rect x="150" y="496" width="57" height="22" rx="4" class="barc"/>
    <text x="216" y="513" class="lbl">4,04 нс</text>
    <text x="140" y="546" class="lbl" text-anchor="end">Python</text>
    <rect x="150" y="530" width="735" height="22" rx="4" class="barp"/>
    <text x="875" y="547" class="lbl" text-anchor="end">52,5 нс</text>
  </g>

  <g data-key="same" data-only="1">
    <rect x="450" y="190" width="470" height="52" rx="9" class="boxg"/>
    <text x="685" y="222" class="lbl" text-anchor="middle">екі нұсқа да 682 498 929 берді</text>
  </g>

  <text x="40" y="586" class="legend">көк: деректер мен код · сары: аударғыш жұмысы · жасыл: нәтиже</text>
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
      <h4>Бір есеп, екі жол</h4>
      <p>Цикл қарапайым: көбейту, қалдық алу, қайталау. Денесі он миллион рет орындалады, алдын ала аудару мен жүріп жатып аударудың айырмасы осы қайталауларда көрінеді.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><div class="math-display" data-tex="f_{k+1} = f_k \cdot k \bmod 1000000007"></div></div>
        <div class="sf-num"><span>сандарды қою</span><p>10 000 000 итерация, жауап 682 498 929</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp" data-focus="comp">
      <div class="step-kicker">2-қадам · жоғарғы жол</div>
      <h4>Компилятор жұмысын іске қосқанға дейін бітіреді</h4>
      <p>Ол бүкіл мәтінді оқиды, талдайды, типтерін тексереді, командаларды таңдайды және нәтижені файлға жазады. Бұл сәтте бағдарлама ештеңе есептемейді. Есесіне кейін әр іске қосқанда бұл жұмыс қайталанбайды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударма мен орындау уақыт бойынша бөлінген</p></div>
        <div class="sf-num"><span>сандар</span><p>кез келген іске қосу санына 1 аударма</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode trick" data-focus="trick">
      <div class="step-kicker">3-қадам · не шықты</div>
      <h4>Компилятор жолма-жол аудармайды</h4>
      <p>Цикл денесінде қырық үш байт алатын он бір машиналық команда бар, олардың арасында бөлу жоқ. Компилятор модульдің тұрақты екенін білді де, қалдық алуды арнайы таңдалған тұрақтыға көбейту мен жылжытуға ауыстырды: солай жылдамырақ. Ассемблер мұны істей алмайды, ол бірге бір аударады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>жауап сәйкес келсе болды, аударғыш бағдарламаны қайта жазуға құқылы</p></div>
        <div class="sf-num"><span>сандар</span><p>11 команда, 43 байт, нөл бөлу</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode cpu1" data-focus="cpu1">
      <div class="step-kicker">4-қадам · орындау</div>
      <h4>Процессордың басқа істейтіні жоқ</h4>
      <p>Жұмыс кезінде жадта ешқандай аударғыш жоқ: процессор он бір команданы айналдырып, екі регистрді жаңартады. Бір итерацияға 4,04 наносекунд содан шығады, біздің машинада бұл шамамен тоғыз такт.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><p>уақыт = итерациялар саны × бір итерация уақыты</p></div>
        <div class="sf-num"><span>сандарды қою</span><p>10⁷ × 4,04 нс = 0,0404 с</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src bcode bc" data-focus="bc">
      <div class="step-kicker">5-қадам · төменгі жол</div>
      <h4>Python да компиляциялайды, бірақ машиналық кодқа емес</h4>
      <p>Алғаш іске қосқанда файл талданып, байт-кодқа, ойдан шығарылған машинаның ықшам командаларына айналады: айнымалыны алу, көбейту, қалдық алу, қайта салу, кері секіру. Біздің бір итерацияға олардың тоғызы керек. Процессор оларды түсінбейді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударма бар, бірақ ол жарты жолда тоқтайды</p></div>
        <div class="sf-num"><span>сандар</span><p>бір итерацияға 9 байт-код операциясы</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src bcode bc eval evloop" data-focus="eval">
      <div class="step-kicker">6-қадам · байт-кодты кім орындайды</div>
      <h4>Бір-бір командадан талдайтын үлкен цикл</h4>
      <p>Байт-кодты интерпретатордың ішіндегі функция орындайды: 56 311 байт машиналық код, онда әр байт-код операциясына өз бөлігі бар. Тоғыз операцияның әрқайсысына тексеру, өту және объектілермен жұмыс келеді. Осылай он миллион рет.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>талдау бір рет емес, әр итерацияда жасалады</p></div>
        <div class="sf-num"><span>сандар</span><p>9 × 10⁷ = бір іске қосуда 90 000 000 талдау</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode cpu1 bcode bc eval bars" data-focus="bars">
      <div class="step-kicker">7-қадам · өлшеу</div>
      <h4>Айырма он үш есе</h4>
      <p>4,04 орнына 52,5 наносекунд, айырма он үш есе. Бір байт-код операциясына шамамен 5,8 наносекунд келеді, интерпретатор бұл жолды барынша қысқартатындай жазылған. Short Code үшін айтылған елу есе де сол шамада, жетпіс бес жылда алшақтық азайған да болар.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><div class="math-display" data-tex="52{,}5 / 4{,}04 = 13{,}0"></div></div>
        <div class="sf-num"><span>сандарды қою</span><p>10⁷ итерацияға 0,0404 с орнына 0,525 с</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode cpu1 bcode bc eval bars same" data-focus="same">
      <div class="step-kicker">8-қадам · не сатып алдық</div>
      <h4>Жауап бірдей, тек құны бөлек</h4>
      <p>Екі жол да 682 498 929 берді. Компиляцияланатын нұсқа жылдамырақ, бірақ оны әр архитектураға қайта құрастыру керек. Интерпретацияланатыны интерпретатор бар жердің бәрінде жұмыс істейді және түзеткен бойда іске қосылады. Өлеңді он миллион рет оқу керек болса, Вася ұтады; бір рет, дәл қазір керек болса, Петя ұтады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>таңдау қайда төлеуде: әзірлеу уақытымен бе, жұмыс уақытымен бе</p></div>
        <div class="sf-num"><span>сандар</span><p>уақыт бойынша ×13, дұрыстық бойынша нөл</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Байт-кодты өз көзіңізбен көруге болады: Python-да ол үшін <code>dis</code> модулі бар. Міне, цикл денесі: белгі мен кері секіру арасында тоғыз операция.
</p>

<div class="term">
  <div class="term-title">Python циклінде шын мәнінде не орындалады</div>
<pre><span class="cmd">python3 -m dis bench.py</span>

  4     &gt;&gt;   36 FOR_ITER                10 (to 60)
             40 STORE_FAST               2 (i)

  5          42 LOAD_FAST                1 (f)
             44 LOAD_FAST                2 (i)
             46 BINARY_OP                5 (*)
             50 LOAD_CONST               2 (1000000007)
             52 BINARY_OP                6 (%)
             56 STORE_FAST               1 (f)
             58 JUMP_BACKWARD           12 (to 36)</pre>
</div>

<div class="callout-yellow">
  <strong>Шекара көмескіленді.</strong> Java байт-кодқа компиляцияланады, кейін виртуалды машина жиі орындалатын жерлерді жүріп жатып машиналық кодқа құрастырады. Браузердегі JavaScript те солай істейді. Сондықтан «компиляцияланатын» және «интерпретацияланатын» деген сөздер тілді емес, нақты іске асыруды сипаттайды: бір тіл олай да, бұлай да бола алады.
</div>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> компилятор мен интерпретатор бір міндетті шешеді, адам жазғанын процессор командаларына аударады, ал айырмасы мұны қай сәтте істейтінінде. Жылдамдық айырмасы да осыдан шығады.
</div>

---

## 6-бөлім. Пирамида: тілдер тілдерде жазылған

<p>
  Тіл неде жазылған деген сұраққа оралайық. «Python интерпретацияланатын тіл» дегенде, оның артында дискідегі файлда жатқан нақты бағдарлама тұр. Оны көруге болады.
</p>

<div class="term">
  <div class="term-title">Бұл машинада «Python тілі» неден жасалған</div>
<pre><span class="cmd">python3 -c "import sys; print(sys.version)"</span>
3.12.3 (main, Mar  3 2026, 12:15:18) [<span class="hi">GCC 13.3.0</span>]

<span class="cmd">ls -l /usr/bin/python3.12 /usr/lib/x86_64-linux-gnu/libpython3.12.so.1.0</span>
-rwxr-xr-x 1 root root <span class="hi">8020928</span> /usr/bin/python3.12
-rw-r--r-- 1 root root <span class="hi">9056904</span> /usr/lib/x86_64-linux-gnu/libpython3.12.so.1.0

<span class="cm"># интерпретатордың негізгі циклі, кәдімгі машиналық код</span>
<span class="cmd">objdump -d libpython3.12.so.1.0</span>
0000000000119500 &lt;_PyEval_EvalFrameDefault&gt;:
  119500:	f3 0f 1e fa          	endbr64
  119504:	55                   	push   %rbp
  119505:	48 89 e5             	mov    %rsp,%rbp
  119508:	41 57                	push   %r15
     ...                          <span class="cm">(барлығы 56 311 байт)</span></pre>
</div>

<p>
  <code>[GCC 13.3.0]</code> жолы Python интерпретаторы C тілінде жазылып, GCC компиляторымен құрастырылғанын айтады. Ал GCC-дің өзі де бағдарлама, оны да бірдеңе құрастырған. Осы баспалдақты жоғарыдан төмен қарай талдайық.
</p>

<div class="stage" id="stagePy" tabindex="0">
  <div class="stage-figure">
<svg id="py" viewBox="0 0 960 586" role="img" aria-label="Деңгейлер пирамидасы: машиналық кодтан ассемблер мен C арқылы Python скриптіне дейін">
  <style>
    #py { font-family: Helvetica, Arial, sans-serif; }
    #py .box   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #py .boxy  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #py .boxg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #py .boxr  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #py .lbl   { font-size: 16px; fill: #111111; }
    #py .cap   { font-size: 13px; fill: #5E5850; }
    #py .mono  { font-family: "Courier New", Courier, monospace; font-size: 13.5px; fill: #111111; }
    #py .hd    { font-size: 12.5px; fill: #5E5850; letter-spacing: .06em; }
    #py .edge  { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #py .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="py-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="250" y="62" class="hd">СІЗ НЕНІ ІСКЕ ҚОСАСЫЗ</text>
  <text x="726" y="62" class="hd">ОНЫҢ САЛМАҒЫ ҚАНША</text>

  <g data-key="l5">
    <rect x="250" y="72" width="450" height="60" rx="10" class="boxg"/>
    <text x="475" y="98" class="lbl" text-anchor="middle">fact.py, сіздің скриптіңіз</text>
    <text x="475" y="120" class="cap" text-anchor="middle">бес жол мәтін</text>
    <text x="726" y="108" class="cap">81 байт</text>
  </g>

  <g data-key="l4">
    <line x1="475" y1="136" x2="475" y2="160" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="164" width="450" height="60" rx="10" class="boxy"/>
    <text x="475" y="190" class="lbl" text-anchor="middle">CPython интерпретаторы</text>
    <text x="475" y="212" class="cap" text-anchor="middle">байт-кодқа талдап, оны орындайды</text>
    <text x="726" y="192" class="cap">8 020 928 байт python3</text>
    <text x="726" y="212" class="cap">9 056 904 байт libpython</text>
  </g>

  <g data-key="l3">
    <line x1="475" y1="228" x2="475" y2="252" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="256" width="450" height="60" rx="10" class="boxy"/>
    <text x="475" y="282" class="lbl" text-anchor="middle">C-дегі бастапқы код және GCC компиляторы</text>
    <text x="475" y="304" class="cap" text-anchor="middle">C-ді процессор командаларына аударады</text>
    <text x="726" y="284" class="cap">cc1: 30 487 984 байт,</text>
    <text x="726" y="304" class="cap">бұл компилятордың өзі</text>
  </g>

  <g data-key="l2">
    <line x1="475" y1="320" x2="475" y2="344" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="348" width="450" height="60" rx="10" class="boxy"/>
    <text x="475" y="374" class="lbl" text-anchor="middle">ассемблер</text>
    <text x="475" y="396" class="cap" text-anchor="middle">мнемониканы опкодқа, бірге бір</text>
    <text x="726" y="386" class="cap">1949 жылы 31 бұйрыққа сыйған</text>
  </g>

  <g data-key="l1">
    <line x1="475" y1="412" x2="475" y2="436" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="440" width="450" height="60" rx="10" class="box"/>
    <text x="475" y="466" class="lbl" text-anchor="middle">x86-64 машиналық коды</text>
    <text x="475" y="488" class="mono" text-anchor="middle">0f af c1</text>
    <text x="726" y="478" class="cap">факториалымызға 21 байт</text>
  </g>

  <g data-key="boot" data-only="1">
    <rect x="40" y="164" width="190" height="244" rx="10" class="boxr"/>
    <text x="135" y="196" class="lbl" text-anchor="middle">бутстрап</text>
    <text x="54" y="228" class="cap">GCC C тілінде жазылған,</text>
    <text x="54" y="248" class="cap">оны өзінің алдыңғы</text>
    <text x="54" y="268" class="cap">нұсқасы құрастырады.</text>
    <text x="54" y="300" class="cap">Fortran компиляторының</text>
    <text x="54" y="320" class="cap">біріншісі ассемблерде.</text>
    <text x="54" y="352" class="cap">Бірінші ассемблер қолмен</text>
    <text x="54" y="372" class="cap">машиналық кодта.</text>
  </g>

  <g data-key="sum2" data-only="1">
    <rect x="40" y="516" width="880" height="46" rx="9" class="boxg"/>
    <text x="480" y="545" class="lbl" text-anchor="middle">«тіл неде жазылған» деген сұрақ әрқашан «кім және қашан аударады» дегенді білдіреді</text>
  </g>

  <text x="40" y="578" class="legend">көк: машиналық код · сары: аударғыштар · жасыл: адам жазатыны · қызыл: бәрі қалай басталды</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="l5" data-focus="l5">
      <div class="step-kicker">1-қадам · пирамиданың төбесі</div>
      <h4>Ештеңе орындамайтын бес жол</h4>
      <p><code>fact.py</code> файлында кәдімгі мәтін жатыр. Ол өздігінен бірінші бөлімдегі жиырма бір байт сияқты бағдарлама емес: процессор одан бірде-бір команда ала алмайды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>бастапқы мәтін командаларды емес, есепті сипаттайды</p></div>
        <div class="sf-num"><span>сандар</span><p>5 жол, 81 байт мәтін</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4" data-focus="l4">
      <div class="step-kicker">2-қадам · оны кім оқиды</div>
      <h4>Тілдің артында дискідегі бағдарлама тұр</h4>
      <p>Мәтінді <code>python3</code> оқиды, бұл сегіз мегабайттық орындалатын файл және тоғыз мегабайттық кітапхана. Оның ішінде байт-кодты айналдыратын 56 311 байт машиналық кодтан тұратын сол функция бар. Іс жүзінде «Python тілі» деген осы.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тіл идея ретінде емес, нақты файлдар жиыны ретінде бар</p></div>
        <div class="sf-num"><span>сандар</span><p>8 020 928 + 9 056 904 байт, ал скрипт 81 байт</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3" data-focus="l3">
      <div class="step-kicker">3-қадам · бір қабат төмен</div>
      <h4>Интерпретатор C тілінде жазылған</h4>
      <p>Python-ның өзі шығаратын <code>[GCC 13.3.0]</code> жолы оны қандай компилятор құрастырғанын айтады. Демек, бір жерде C тіліндегі бастапқы код бар, ал бір жерде осы C-ді машиналық кодқа аударған бағдарлама бар: cc1, отыз мегабайт процессор командасы.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>бір тілдің аударғышы басқа тілде жазылған</p></div>
        <div class="sf-num"><span>сандар</span><p>cc1: 30 487 984 байт машиналық код</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2" data-focus="l2">
      <div class="step-kicker">4-қадам · одан да төмен</div>
      <h4>Компилятор ассемблерге сүйенеді</h4>
      <p>GCC байттарды тікелей шығармайды: ол ассемблер мәтінін жасайды, ал ассемблер екінші бөлімде талдағандай мнемониканы опкодқа айналдырады. Мақаланың басындағы <code>gcc -c fact.s</code> командасы сондықтан жұмыс істеді: ассемблер компилятормен бірге келеді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>қабаттар бір-бірін алмастырмайды, кезекпен шақырады</p></div>
        <div class="sf-num"><span>сандар</span><p>бірге бір аударма: 7 жол → 21 байт</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1" data-focus="l1">
      <div class="step-kicker">5-қадам · негізі</div>
      <h4>Төменде баяғы сол байттар</h4>
      <p>Жоғарыда не жазылса да, процессорға бір нәрсе жетеді: сандар тізбегі. <code>0f af c1</code> байттары C-ден құрастырылған бағдарламада да, скриптімізді орындайтын интерпретатордың ішінде де бірдей.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>бірде-бір қабат төменгісін жойған жоқ, бәрі машиналық кодқа келіп тіреледі</p></div>
        <div class="sf-num"><span>сандар</span><p>қай қабаттан келсек те, факториалға 21 байт</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1 boot" data-focus="boot">
      <div class="step-kicker">6-қадам · тауық пен жұмыртқа, екінші рет</div>
      <h4>Компилятор өзін өзі компиляциялайды</h4>
      <p>GCC C тілінде жазылған. Жаңа GCC құрастыру үшін жұмыс істейтін GCC керек, сондықтан жаңа нұсқаны алдыңғысымен құрастырады. Бұл <strong>бутстрап</strong> деп аталады. Тізбек төмен қарай ассемблерде жазылған бірінші Fortran компиляторына, одан тікелей машиналық кодта жазылған бірінші ассемблерге дейін барады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>әр құрал алдыңғы құралмен жасалған</p></div>
        <div class="sf-num"><span>сандар</span><p>негізінде Уилердің қолмен терілген 31 бұйрығы жатыр</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1 boot sum2" data-focus="sum2">
      <div class="step-kicker">7-қадам · мұны қалай түсіну керек</div>
      <h4>«Тіл неде жазылған» деген сұрақтың жауабы бар</h4>
      <p>Жазу туралы келісім бар және осы жазуды бірдеңеге айналдыратын бағдарлама бар. «Python неде жазылған» деп сұрау кім және қашан аударатынын сұраумен бірдей: CPython C тілінде, PyPy Python-да, ал Go компиляторы Go-да жазылған.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тіл мен оның іске асырылуы екі бөлек нәрсе, іске асыру бірнешеу болуы мүмкін</p></div>
        <div class="sf-num"><span>сандар</span><p>бір тілдің аударғышы қанша болса да болады</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1 sum2" data-focus="sum2">
      <div class="step-kicker">8-қадам · бұл сурет не үшін керек</div>
      <h4>Әр қабаттың құны да, беретіні де бар</h4>
      <p>Бір қабат көтерілгенде жұмыс уақытымен төлейсіз және егжей-тегжейді басқарудан айырыласыз. Есесіне әзірлеу жылдамдығын, тасымалданымдылықты және қателесу мүмкіндігінің азаюын аласыз. Әр тіл осы айырбаста өз нүктесін таңдайды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>қабатты сәнге қарап емес, инженерлік міндетке қарап таңдайды</p></div>
        <div class="sf-num"><span>сандар</span><p>мнемониканың 7 жолы орнына 5 жол, бірақ жұмыс уақыты ×13</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> әр аударғыш бұрыннан аудара алатын тілде жазылған, ал ең төменгі баспалдақты кезінде адам қолмен, бір рет жасаған.
</div>

---

## 7-бөлім. Тармақталу: тілдер неге көбейді

<p>
  Fortran-нан кейін бұл тәсілдің жұмыс істейтіні белгілі болды да, тілдер бірінен соң бірі пайда бола бастады. Әрқайсысының өз себебі болды: нақты бір жұмыста артық нәрсе жазуға тура келетін.
</p>

<div class="stage" id="stageTl" tabindex="0">
  <div class="stage-figure">
<svg id="tl" viewBox="0 0 960 604" role="img" aria-label="Бағдарламалау тілдерінің қолдану салалары бойынша пайда болу уақыт шкаласы">
  <style>
    #tl { font-family: Helvetica, Arial, sans-serif; }
    #tl .lane  { stroke: #E0DDD3; stroke-width: 2; }
    #tl .axis  { stroke: #5E5850; stroke-width: 1.6; }
    #tl .lname { font-size: 12.5px; fill: #5E5850; letter-spacing: .05em; }
    #tl .name  { font-size: 14.5px; fill: #111111; }
    #tl .year  { font-size: 12.5px; fill: #5E5850; }
    #tl .cap   { font-size: 13px; fill: #5E5850; }
    #tl .dotb  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 2.2; }
    #tl .doty  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 2.2; }
    #tl .dotg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 2.2; }
    #tl .boxg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #tl .lbl   { font-size: 15px; fill: #111111; }
    #tl .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <g data-key="axis">
    <line x1="44" y1="495" x2="920" y2="495" class="axis"/>
    <line x1="60"  y1="490" x2="60"  y2="500" class="axis"/>
    <line x1="225" y1="490" x2="225" y2="500" class="axis"/>
    <line x1="390" y1="490" x2="390" y2="500" class="axis"/>
    <line x1="555" y1="490" x2="555" y2="500" class="axis"/>
    <line x1="720" y1="490" x2="720" y2="500" class="axis"/>
    <line x1="885" y1="490" x2="885" y2="500" class="axis"/>
    <text x="60"  y="518" class="year" text-anchor="middle">1950</text>
    <text x="225" y="518" class="year" text-anchor="middle">1960</text>
    <text x="390" y="518" class="year" text-anchor="middle">1970</text>
    <text x="555" y="518" class="year" text-anchor="middle">1980</text>
    <text x="720" y="518" class="year" text-anchor="middle">1990</text>
    <text x="885" y="518" class="year" text-anchor="middle">2000</text>
  </g>

  <g data-key="lanes">
    <text x="44" y="74"  class="lname">ҒЫЛЫМ ЖӘНЕ ИНЖЕНЕРИЯ</text>
    <line x1="44" y1="110" x2="920" y2="110" class="lane"/>
    <text x="44" y="139" class="lname">БИЗНЕС ЖӘНЕ ЕСЕП</text>
    <line x1="44" y1="175" x2="920" y2="175" class="lane"/>
    <text x="44" y="224" class="lname">ОҚЫТУ</text>
    <line x1="44" y1="240" x2="920" y2="240" class="lane"/>
    <text x="44" y="289" class="lname">ОБЪЕКТІЛЕР</text>
    <line x1="44" y1="305" x2="920" y2="305" class="lane"/>
    <text x="44" y="354" class="lname">ЖҮЙЕЛІК</text>
    <line x1="44" y1="370" x2="920" y2="370" class="lane"/>
    <text x="44" y="419" class="lname">СКРИПТ ЖӘНЕ ВЕБ</text>
    <line x1="44" y1="435" x2="920" y2="435" class="lane"/>
  </g>

  <g data-key="pA">
    <circle cx="176" cy="110" r="7" class="dotb"/>
    <text x="176" y="92" class="name" text-anchor="middle">Fortran · 1957</text>
    <circle cx="225" cy="110" r="7" class="dotb"/>
    <text x="243" y="134" class="name">Algol · 1960</text>
  </g>

  <g data-key="pB">
    <circle cx="209" cy="175" r="7" class="dotb"/>
    <text x="209" y="157" class="name" text-anchor="middle">COBOL · 1959</text>
  </g>

  <g data-key="pC">
    <circle cx="291" cy="240" r="7" class="dotb"/>
    <text x="291" y="222" class="name" text-anchor="middle">BASIC · 1964</text>
    <circle cx="390" cy="240" r="7" class="dotb"/>
    <text x="408" y="264" class="name">Pascal · 1970</text>
  </g>

  <g data-key="pD">
    <circle cx="341" cy="305" r="7" class="dotb"/>
    <text x="341" y="287" class="name" text-anchor="middle">Simula 67</text>
    <circle cx="605" cy="305" r="7" class="dotb"/>
    <text x="605" y="287" class="name" text-anchor="middle">C++ · 1983</text>
    <circle cx="803" cy="305" r="7" class="dotb"/>
    <text x="803" y="287" class="name" text-anchor="middle">Java · 1995</text>
  </g>

  <g data-key="pE">
    <circle cx="423" cy="370" r="7" class="dotb"/>
    <text x="423" y="352" class="name" text-anchor="middle">C · 1972</text>
  </g>

  <g data-key="pF">
    <circle cx="737" cy="435" r="7" class="dotb"/>
    <text x="737" y="417" class="name" text-anchor="middle">Python · 1991</text>
    <circle cx="770" cy="435" r="7" class="dotb"/>
    <text x="780" y="459" class="name" text-anchor="end">Lua · 1993</text>
    <circle cx="803" cy="435" r="7" class="dotb"/>
    <text x="856" y="417" class="name" text-anchor="middle">PHP · 1995</text>
    <circle cx="820" cy="435" r="7" class="dotb"/>
    <text x="858" y="459" class="name" text-anchor="middle">JavaScript · 1995</text>
  </g>

  <g data-key="rule" data-only="1">
    <rect x="44" y="540" width="876" height="46" rx="9" class="boxg"/>
    <text x="482" y="569" class="lbl" text-anchor="middle">жаңа тіл ескісі артық нәрсе жаздыратын жерде пайда болады</text>
  </g>

  <text x="44" y="600" class="legend">көлденеңінен жылдар, тігінен тіл не үшін ойлап табылғаны</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="axis lanes" data-focus="lanes">
      <div class="step-kicker">1-қадам · картаны қалай оқу керек</div>
      <h4>Тігінен міндет берілген</h4>
      <p>Схемадағы жолақтар адамдарға тар болған салаларды білдіреді. Тілдер алдыңғылары ескіргендіктен емес, жаңа міндетке алдыңғылары тым көп қол жұмысын талап еткендіктен пайда болды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>алты сала, әрқайсысында жаңа тілдің өз себебі бар</p></div>
        <div class="sf-num"><span>сандар</span><p>1957–1995: қазіргі тілдердің бәрі дерлік 38 жылда қалыптасты</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA" data-focus="pA">
      <div class="step-kicker">2-қадам · формулалар</div>
      <h4>Fortran және Algol: есептеу және алгоритмді сипаттау</h4>
      <p>Fortran циклдерді, массивтерді, ішкі бағдарламаларды және жылдам машиналық кодты берді. Питер Наур, Фридрих Бауэр және Джон Бэкус басқарған халықаралық топ жасаған Algol <code>begin…end</code> блоктық құрылымын қосты, мақалалар мен оқулықтарда алгоритмдердің өзін сонда жаза бастады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>командалар тізбегі ғана емес, бағдарлама құрылымы деген ұғым пайда болады</p></div>
        <div class="sf-num"><span>сандар</span><p>1960-жылдардың басында 40-тан астам Fortran компиляторы</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB" data-focus="pB">
      <div class="step-kicker">3-қадам · ақша</div>
      <h4>COBOL: бағдарламаны бухгалтер оқи алсын деп</h4>
      <p>Ірі бизнес пен АҚШ Қорғаныс министрлігі он шақты түрлі тіл білетін бағдарламашыларға ақша төлеуден шаршады. Жұмысын Грейс Хоппер үйлестірген CODASYL салалық комитеті синтаксисі ағылшын тіліне жақын тіл шығарды. Ол банк және мемлекеттік жүйелерде осы күнге дейін қолданылады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тіл жылдамдыққа емес, оқылуы мен қолдауына қарай жобаланады</p></div>
        <div class="sf-num"><span>сандар</span><p>1959 жыл, тілді бизнеске арналған барлық машинамен бірге беру талабы</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC" data-focus="pC">
      <div class="step-kicker">4-қадам · кіру табалдырығы</div>
      <h4>BASIC және Pascal: қинау емес, үйрету</h4>
      <p>BASIC тілін Дартмут колледжінде Джон Кемени мен Томас Курц гуманитар студенттер де бағдарламалай алсын деп ойлап тапты: қарапайым синтаксис және бірден іске қосу. Никлаус Вирт Pascal тілін қатаң типтеумен жасады, сонда қате түзету кезінде емес, компиляция кезінде табылады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тіл оқу құралына айналып, үй компьютерлеріне жетеді</p></div>
        <div class="sf-num"><span>сандар</span><p>1964 және 1970 жылдар</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD" data-focus="pD">
      <div class="step-kicker">5-қадам · объектілер</div>
      <h4>Simula, C++, Java: әлемді бөліктермен модельдеу</h4>
      <p>Оле-Йохан Даль мен Кристен Нюгор имитациялық модельдеу бағдарламаларын жазып, Simula 67-ге кластарды, объектілерді, мұрагерлікті және виртуалды әдістерді енгізді. Бьёрн Страуструп бұл идеяларды жылдамдығын сақтай отырып C-ге көшірді. Джеймс Гослинг бір құрастырылған бағдарлама барлық жерде жұмыс істесін деп оларға виртуалды машина қосты.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>бағдарламаны өз күйі бар тәуелсіз бөліктерден құрастыру тәсілі пайда болады</p></div>
        <div class="sf-num"><span>сандар</span><p>1967 → 1983 → 1995: идеядан көпшілік платформаға дейін он алты жыл</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD pE" data-focus="pE">
      <div class="step-kicker">6-қадам · жүйелер</div>
      <h4>C: операциялық жүйені ассемблерсіз жазу</h4>
      <p>Деннис Ритчи C тілін Bell Labs-та Unix үшін жасады. Тіл жад пен адрестерге тікелей қол жеткізуді берді, бұрын ол үшін ассемблерге түсетін, бірақ циклдерді, функцияларды және тасымалданымдылықты сақтады. Сондықтан ядролар, драйверлер, компиляторлар және жоғарыда көргеніміздей басқа тілдердің интерпретаторлары C-де жазылған.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>төменгі қабатқа да тасымалданатын код жазуға болатын тіл келді</p></div>
        <div class="sf-num"><span>сандар</span><p>1972 жыл; CPython да, GCC-дің өзі де C-де жазылған</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD pE pF" data-focus="pF">
      <div class="step-kicker">7-қадам · желі</div>
      <h4>Python, Lua, PHP, JavaScript: біріктіру және жандандыру</h4>
      <p>1980-жылдардың ортасынан клиент-сервер архитектурасы, 1990-жылдардың басынан интернет тарайды. Есептеу жылдамдығынан әзірлеу жылдамдығы маңызды тілдер пайда болады: Python бәрін біріктіретін әмбебап тіл, Lua ойындарға кірістіруге, PHP сервердегі беттерге, JavaScript браузердегі беттерге арналған.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>машина уақытының бағасы түседі, адам уақытының бағасы өседі</p></div>
        <div class="sf-num"><span>сандар</span><p>1991, 1993, 1995, 1995: бес жылда төрт тіл</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD pE pF rule" data-focus="rule">
      <div class="step-kicker">8-қадам · заңдылық</div>
      <h4>Әр тіл бір артық жұмысты жояды</h4>
      <p>Fortran регистрлерге қолмен бөлуді, COBOL маман емес адамға түсініксіздікті, Simula деректер мен процедураларды қолмен байланыстыруды, C тасымалданымдылық пен бақылаудың бірін таңдауды, JavaScript әр әрекет үшін бетті қайта жүктеуді жойды.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>тіл тек белгілі бір міндетке жақсырақ бола алады</p></div>
        <div class="sf-num"><span>сандар</span><p>6 сала, схемада 12 тіл</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<p>
  Қайта оралып қарауға ыңғайлы болу үшін сол тілдер кесте түрінде.
</p>

<table class="shape-table">
  <tr><th>Тіл</th><th>Жылы</th><th>Кім</th><th>Не әкелді</th><th>Бүгін қайда қолданылады</th></tr>
  <tr><td>Fortran</td><td>1957</td><td>Джон Бэкус, IBM</td><td>жылдам кодқа компиляция, циклдер мен массивтер</td><td>сандық модельдеу, аэроғарыш, энергетика</td></tr>
  <tr><td>COBOL</td><td>1959</td><td>CODASYL комитеті</td><td>ағылшын тіліне жақын синтаксис</td><td>банк және мемлекеттік жүйелер</td></tr>
  <tr><td>Algol</td><td>1960</td><td>Наур, Бауэр, Бэкус</td><td>блоктық құрылым және құрылымдық бағдарламалау</td><td>ұрпақтары: қазіргі тілдердің бәрі дерлік</td></tr>
  <tr><td>BASIC</td><td>1964</td><td>Кемени мен Курц</td><td>төмен кіру табалдырығы, интерактивті іске қосу</td><td>Visual Basic, офис пакеттеріндегі макростар</td></tr>
  <tr><td>Simula 67</td><td>1967</td><td>Даль мен Нюгор</td><td>кластар, объектілер, мұрагерлік</td><td>барлық тілдегі ООП идеясы</td></tr>
  <tr><td>Pascal</td><td>1970</td><td>Никлаус Вирт</td><td>қатаң типтеу, модульдік</td><td>оқыту, Delphi</td></tr>
  <tr><td>C</td><td>1972</td><td>Деннис Ритчи</td><td>тасымалданатын кодта жадты бақылау</td><td>ядролар, драйверлер, кірістірілген жүйелер</td></tr>
  <tr><td>C++</td><td>1983</td><td>Бьёрн Страуструп</td><td>жылдамдықты жоғалтпай объектілер мен шаблондар</td><td>ойын қозғалтқыштары, браузерлер, ауыр қолданбалар</td></tr>
  <tr><td>Python</td><td>1991</td><td>Гвидо ван Россум</td><td>қысқалық және үлкен кітапхана</td><td>деректер талдауы, машиналық оқыту, автоматтандыру</td></tr>
  <tr><td>Lua</td><td>1993</td><td>Иерузалимски және әріптестері</td><td>кірістіруге болатын жеңіл скрипт тілі</td><td>ойындар және қолданба кеңейтімдері</td></tr>
  <tr><td>Java</td><td>1995</td><td>Джеймс Гослинг</td><td>виртуалды машина: «бір рет жаздың, барлық жерде істейді»</td><td>корпоративтік жүйелер, Android</td></tr>
  <tr><td>PHP</td><td>1995</td><td>Расмус Лердорф</td><td>серверде веб-беттерді құрастыру</td><td>WordPress, Уикипедия</td></tr>
  <tr><td>JavaScript</td><td>1995</td><td>Брендан Эйк</td><td>тікелей браузердегі интерактивтілік</td><td>бүкіл веб дерлік және Node.js серверлері</td></tr>
</table>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> жаңа тіл алдыңғыларын жоймайды. Тілдер әр салаға тарайды, ал тіл өзі жасалған міндет тұрғанда өмір сүреді.
</div>

---

## 8-бөлім. Жеті қабаттағы бір факториал

<p>
  Бүкіл жолды бір суретке жинайық. Есеп баяғы, 5! есептеу, бірақ ол бес түрлі тәсілмен жазылған, әр жағдайда тек бір нәрсе бөлек: бұл жазуды процессор командаларына кім және қашан аударады.
</p>

<div class="stage" id="stageSt" tabindex="0">
  <div class="stage-figure">
<svg id="st" viewBox="0 0 960 566" role="img" aria-label="Жиынтық кесте: абстракцияның әр деңгейіндегі сол есеп, аударғышы және құны">
  <style>
    #st { font-family: Helvetica, Arial, sans-serif; }
    #st .row   { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1.1; }
    #st .hrow  { fill: #F4F8FD; stroke: #D9E4F0; stroke-width: 1.1; }
    #st .hd    { font-size: 12.5px; fill: #244F81; letter-spacing: .06em; }
    #st .lbl   { font-size: 15.5px; fill: #111111; }
    #st .cap   { font-size: 13px; fill: #5E5850; }
    #st .num   { font-size: 13.5px; fill: #111111; }
    #st .mono  { font-family: "Courier New", Courier, monospace; font-size: 13.5px; fill: #111111; }
    #st .chip  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.4; }
    #st .chipg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.4; }
    #st .colsel{ fill: none; stroke: #C29E08; stroke-width: 2.4; }
    #st .boxg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #st .boxb  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #st .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <g data-key="hdr">
    <rect x="40" y="48" width="880" height="38" rx="7" class="hrow"/>
    <text x="52"  y="73" class="hd">ҚАБАТ</text>
    <text x="202" y="73" class="hd">ЕСЕП ҚАЛАЙ КӨРІНЕДІ</text>
    <text x="482" y="73" class="hd">КІМ АУДАРАДЫ</text>
    <text x="662" y="73" class="hd">ҚАШАН</text>
    <text x="802" y="73" class="hd">ҚҰНЫ</text>
  </g>

  <g data-key="r1">
    <rect x="40" y="92" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="126" class="lbl">машиналық код</text>
    <text x="202" y="120" class="mono">b8 01 00 00 00 …</text>
    <text x="202" y="142" class="cap">21 байт, 7 команда, атау жоқ</text>
    <text x="482" y="126" class="lbl">ешкім</text>
    <text x="482" y="146" class="cap">командалардың өзі</text>
    <text x="662" y="126" class="lbl">—</text>
  </g>

  <g data-key="r2">
    <rect x="40" y="166" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="200" class="lbl">ассемблер</text>
    <text x="202" y="194" class="mono">imul %ecx, %eax</text>
    <text x="202" y="216" class="cap">7 жол мнемоника және бір белгі</text>
    <rect x="474" y="182" width="150" height="26" rx="13" class="chip"/>
    <text x="549" y="200" class="num" text-anchor="middle">ассемблер</text>
    <text x="482" y="224" class="cap">бірге бір</text>
    <text x="662" y="200" class="lbl">алдын ала</text>
  </g>

  <g data-key="r3">
    <rect x="40" y="240" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="274" class="lbl">C және Fortran</text>
    <text x="202" y="268" class="mono">for (i = 1; i &lt;= n; i++)</text>
    <text x="202" y="290" class="cap">циклдің бір жолы</text>
    <rect x="474" y="256" width="150" height="26" rx="13" class="chip"/>
    <text x="549" y="274" class="num" text-anchor="middle">компилятор</text>
    <text x="482" y="298" class="cap">қайта жазуға құқылы</text>
    <text x="662" y="274" class="lbl">алдын ала</text>
  </g>

  <g data-key="r4">
    <rect x="40" y="314" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="348" class="lbl">Python</text>
    <text x="202" y="342" class="mono">for i in range(1, n + 1):</text>
    <text x="202" y="364" class="cap">бес жол</text>
    <rect x="474" y="330" width="150" height="26" rx="13" class="chip"/>
    <text x="549" y="348" class="num" text-anchor="middle">байт-код, кейін</text>
    <text x="482" y="372" class="cap">интерпретатор циклі</text>
    <text x="662" y="342" class="lbl">импортта</text>
    <text x="662" y="364" class="cap">әр итерацияда да</text>
  </g>

  <g data-key="r5">
    <rect x="40" y="388" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="422" class="lbl">бәрінің астында</text>
    <text x="202" y="416" class="mono">0f af c1</text>
    <text x="202" y="438" class="cap">регистрлерді дәл сол көбейту</text>
    <rect x="474" y="404" width="150" height="26" rx="13" class="chipg"/>
    <text x="549" y="422" class="num" text-anchor="middle">процессор</text>
    <text x="662" y="422" class="lbl">әрқашан</text>
  </g>

  <g data-key="cost" data-only="1">
    <rect x="788" y="90" width="134" height="368" rx="8" class="colsel"/>
    <text x="802" y="132" class="num">толық бақылау</text>
    <text x="802" y="206" class="num">тек x86-64</text>
    <text x="802" y="280" class="num">4,04 нс</text>
    <text x="802" y="354" class="num">52,5 нс</text>
    <text x="802" y="428" class="num">жауап 120</text>
  </g>

  <g data-key="port" data-only="1">
    <rect x="40" y="474" width="880" height="60" rx="9" class="boxb"/>
    <text x="480" y="500" class="lbl" text-anchor="middle">әр қабат үшін жұмыс уақытымен төленген, ал сатып алынғаны тасымалданымдылық</text>
    <text x="480" y="522" class="cap" text-anchor="middle">Python-дағы бес жол ARM-да да, RISC-V-те де іске қосылады; 21 байт x86-64-тен басқа жерде қосылмайды</text>
  </g>

  <g data-key="sum" data-only="1">
    <rect x="40" y="474" width="880" height="60" rx="9" class="boxg"/>
    <text x="480" y="500" class="lbl" text-anchor="middle">бес жолдың бәрінде 120 шығады</text>
    <text x="480" y="522" class="cap" text-anchor="middle">айырма адамның қанша, машинаның қанша жұмыс істейтінінде</text>
  </g>

  <text x="40" y="556" class="legend">сары: аударғыштар · жасыл: ешбір қабатта өзгермейтіні</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Артқа</button>
    <button type="button" data-nav="next">Келесі →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="hdr r1" data-focus="r1">
      <div class="step-kicker">1-қадам · төменгі қабат</div>
      <h4>Жиырма бір байт</h4>
      <p>Біз осыдан бастадық. Бағдарламаны опкодтар кестесі бойынша жазу керек, кез келген кірістіру барлық ығысуды бұзады, ол тек бір топтың процессорларында жұмыс істейді. Есесіне сіздің жазғаныңыз бен орындалатынның арасында мүлде ештеңе жоқ.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударғыштың бүкіл жұмысын адамның өзі істейді</p></div>
        <div class="sf-num"><span>сандар</span><p>21 байт, 23 орындалған команда</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2" data-focus="r2">
      <div class="step-kicker">2-қадам · бірінші аударғыш</div>
      <h4>Ассемблер: сол командалар, бірақ оқуға болады</h4>
      <p>Мнемоникалар мен белгілер, бірге бір аударма, адрестердің бүкіл есебі машинада. Машиналық кодта жаңа ештеңе пайда болмайды, нәтиже әр байтына дейін алдын ала белгілі.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударма бағдарламаға берілді, бірақ сөзбе-сөз болып қалды</p></div>
        <div class="sf-num"><span>сандар</span><p>7 жол → сол 21 байт</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3" data-focus="r3">
      <div class="step-kicker">3-қадам · компилятор</div>
      <h4>Жетеудің орнына бір жол</h4>
      <p>C тілінде цикл бір жолмен жазылады, аударғыш оны сөзбе-сөз орындамауға құқылы: командаларды таңдайды, регистрлерді бөледі, циклді жазып шығады, бөлуді көбейтуге ауыстырады. Оның жұмысын бұрынғыдай дизассемблермен тексеруге болады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударма сөзбе-сөз болудан қалды</p></div>
        <div class="sf-num"><span>сандар</span><p>цикл денесінде 11 команда, бір итерацияға 4,04 нс</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4" data-focus="r4">
      <div class="step-kicker">4-қадам · интерпретатор</div>
      <h4>Аяқталмайтын аударма</h4>
      <p>Python мәтінді тек байт-кодқа дейін жеткізеді, ал соңғы қадамды жұмыс кезінде, әр итерацияда қайтадан жасайды. Есесіне ештеңені қайта құрастырудың қажеті жоқ: файлды түзеттің, іске қостың, нәтижесін көрдің.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>аударманың бір бөлігі орындау сәтіне көшірілген</p></div>
        <div class="sf-num"><span>сандар</span><p>9 байт-код операциясы, бір итерацияға 52,5 нс</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5" data-focus="r5">
      <div class="step-kicker">5-қадам · негізі</div>
      <h4>Төменде бәрінде бір нәрсе</h4>
      <p><code>0f af c1</code> байттары төрт жағдайдың бәрінде орындалады: бірінде оларды адам, екіншісінде ассемблер, үшіншісінде компилятор жазған, ал төртіншісінде олар интерпретатордың ішінде жатыр. Қабаттар үстінен қосылады, төмендегі машиналық код қалады.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>абстракция машиналық кодты жасырады, бірақ алмастырмайды</p></div>
        <div class="sf-num"><span>сандар</span><p>әр қабатта дәл сол көбейту командасы</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5 cost" data-focus="cost">
      <div class="step-kicker">6-қадам · есеп айырысу</div>
      <h4>Құны жазылған баған</h4>
      <p>Қабат неғұрлым жоғары болса, итерация соғұрлым қымбат: төмендегі толық бақылаудан жоғарыдағы он үш есе баяулауға дейін. Бірақ мұндағы шама мыңдаған есе емес, ондаған пайыз бен бірнеше есе. Сондықтан көтерілу тиімді болып шықты.</p>
      <div class="sf">
        <div><span>осы қадамның формуласы</span><div class="math-display" data-tex="52{,}5\ \text{нс} \;/\; 4{,}04\ \text{нс} = 13"></div></div>
        <div class="sf-num"><span>сандарды қою</span><p>10 000 000 итерацияға 0,0404 с орнына 0,525 с</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5 cost port" data-focus="port">
      <div class="step-kicker">7-қадам · не сатып алынды</div>
      <h4>Бағдарлама енді машинаға байланбаған</h4>
      <p>Бірінші бөлімдегі жиырма бір байт процессорлардың бір тобында ғана жұмыс істейді. Python-дағы бес жол интерпретатор бар жердің бәрінде іске қосылады. 1957 жылы Fortran-ды дәл осы дәлелмен сатты, ол жылдамдық туралы дәлелден күшті болып шықты.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>жоғары деңгейлі тілдердің басты бергені: тасымалданымдылық</p></div>
        <div class="sf-num"><span>сандар</span><p>1960-жылдардың басында әртүрлі ЭЕМ үшін 40+ Fortran компиляторы</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5 cost sum" data-focus="sum">
      <div class="step-kicker">8-қадам · қорытынды</div>
      <h4>Жауап барлық жерде бірдей</h4>
      <p>Ешбір қабат есептеуді дәлірек немесе дұрысырақ еткен жоқ: 120 сол
      120. Тек жұмыстың адам мен машина арасында бөлінуі өзгерді.</p>
      <div class="sf">
        <div><span>не болып жатыр</span><p>абстракция еңбекті қайта бөледі, математика сол күйінде қалады</p></div>
        <div class="sf-num"><span>сандар</span><p>кестенің бес жолында да 5! = 120</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Көріністі таңдап, ← → пернелерімен қадамдарды ауыстырыңыз.</p>

<div class="callout">
  <strong>Бөлімнің негізгі ойы:</strong> қабатқа көтерілу адамның қанша ойлайтынын және машинаның қанша жұмыс істейтінін өзгертеді. Тіл таңдағанда осы айырбастағы нүктені таңдайсыз.
</div>

---

## 9-бөлім. Жатқа қалпына келтіре алу керек

<ol class="end-list">
  <li><strong>Жадта тек сандар жатады.</strong> Команданың ұзындығы мен операция коды бар, өтуде адрес емес, ығысу тұр. Бұл деңгейде ешбір тілде атау, жол және белгі болмайды.</li>

  <li><strong>Ассемблер тілі бірге бір аударылады.</strong> Бір мнемоника бір машиналық командаға сәйкес келеді, сондықтан ассемблер ештеңені оңтайландырмайды, ештеңені жасырмайды; ол символдар кестесін жүргізіп, ығысуларды есептейді.</li>

  <li><strong>Жазу мен құралды әртүрлі адамдар ойлап тапты.</strong> Кэтлин мен Эндрю Бут 1947 жылы қолмен аударылатын символдық жазуды ұсынды; Уилер, Уилкс және Гилл EDSAC-та оны өзі аударатын бағдарлама жасады.</li>

  <li><strong>Бірінші бағдарламаны әдеттегі жолмен жүктеу мүмкін емес.</strong> EDSAC-та 31 бастапқы бұйрық униселекторларға тігілген және түймемен жадқа көшірілетін. Бүгін бұл рөлді микробағдарлама атқарады.</li>

  <li><strong>Аударма сәті синтаксистен маңызды.</strong> Компилятор іске қосқанға дейін аударып, машиналық код шығарады; интерпретатор бағдарламаны жұмыс кезінде талдайды. Жылдамдық пен ыңғайлылықтағы бүкіл айырма осыдан шығады.</li>

  <li><strong>Алшақтық бірнеше есе, бірнеше рет он есе емес.</strong> 1950 жылы Short Code 50 есе баяу деп бағаланды, қазіргі CPython өлшенген циклде GCC кодынан 13 есе қалады. Жауап соңғы цифрына дейін сәйкес келеді.</li>

  <li><strong>Компилятор қайта жазуға құқылы.</strong> Біздің циклде тұрақтыға бөлу көбейту мен жылжытуға айналды, ал факториал оңтайландырылғанда бір айналымға екі көбейту болып жазылды. Мұны дизассемблермен тексеруге болады.</li>

  <li><strong>Тілдер тілдерде жазылған.</strong> CPython C-де жазылған, C-ді GCC аударады, GCC өзінің алдыңғы нұсқасымен құрастырылады, ал тізбектің негізінде біреу бір кезде байттарды қолмен терген. «Тіл неде жазылған» деген сұрақ «кім аударады» дегенді білдіреді.</li>

  <li><strong>Жаңа тіл артық жұмысты жояды.</strong> Fortran регистрлермен қол жұмысын, COBOL маман емес адамға түсініксіздікті, C бақылау мен тасымалданымдылықтың бірін таңдауды, JavaScript бетті қайта жүктеуді жойды. Артық жазудың жолы көп болған соң, тілдер де көп.</li>
</ol>

<p>
  Алтыншы бөлімдегі пирамиданы есте сақтау ең ыңғайлы. Төменде жиырма бір байт, жоғарыда бес жол, олардың арасында аударғыштар тұр, олардың әрқайсысы бір кезде біреудің бағдарламасы болған. Сіз <code>f *= i</code> деп жазғанда, оның астында бір жерде бұрынғыдай <code>0f af c1</code> орындалады, ал тілдердің айырмасы осы үш байтты сіз үшін кім және қай сәтте жазғанында.
</p>

<p class="tiny">
  Сандар қайдан алынды. Барлық байт пен дизассемблерленген листинг x86-64 машинасында алынды (Ubuntu 24.04, GCC 13.3.0, CPython 3.12.3): құрастыру <code>gcc -c</code>, талдау <code>objdump -d</code>, байт-код <code>dis</code> модулімен. Өлшеулер үшін Intel Xeon 2,1 ГГц бір ядросындағы бірнеше іске қосудың ең жақсысы алынды: 10 000 000 итерациялық цикл, екі нұсқа да 682 498 929 береді; уақыттар үш мәнді цифрға дейін дөңгелектелген. Файл өлшемдерін сол жүйедегі <code>ls -l</code> көрсетті, интерпретатор функциясының өлшемі libpython символдар кестесінен алынды. Тарихи сандар машиналардың сипаттамаларынан алынған: EDSAC-та 17 биттен 512 сөз, 3000-ға жуық шам, 1949 жылғы мамыр нұсқасында 31 бастапқы бұйрық (қыркүйекте 41), таспаны секундына 6⅔ символ оқу, секундына 650 шамасында бұйрық; Short Code «машиналық кодтан шамамен 50 есе баяу» деген баға тіл тарихы туралы әдебиеттен алынған. Short Code кодтау мысалы сол кездің құжаттамасынан, x86 ассемблер командаларының мысалы мақалаға негіз болған Яндекс хендбугының бөлімінен алынған.
</p>
