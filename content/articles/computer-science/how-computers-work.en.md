Every day we use computers, smartphones, and thousands of devices with chips inside. We know how to open a browser, write a program, save a file. But what happens inside when you press Enter?

In this article we walk the whole chain: from the computer to the transistor, from Python to the electrons running through wires. No formulas and no heavy jargon.

We go from the bottom up.

---

## Part 1. What a computer is

Let's start with the simplest question: what is a computer?

Besides “computer”, there is an older descriptive name: “electronic computing machine”, or ECM (in Russian this name became the everyday abbreviation ЭВМ). These are two names for one device. Let's take the abbreviation letter by letter, and it will be clear what a computer is.

<figure class="embedded-interactive" id="section-viz-evm">
  <div class="interactive-meta">Interactive 1</div>
  <h3>Computer = ECM: decoding it letter by letter</h3>
  <p class="interactive-desc">6 steps: decoding ECM (Electronic Computing Machine), one letter at a time</p>
  <div class="interactive-svg-wrap">
<svg id="viz-evm" viewBox="0 0 960 680" width="100%" role="img" aria-label="What an ECM is">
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
    <text id="ev-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. Two names, one device",
          subtitle: "“Computer” and “ECM” mean the same thing",
          scene: `
            <rect x="80" y="220" width="360" height="180" class="box-blue"/>
            <text x="260" y="280" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#3576C0">Computer</text>
            <text x="260" y="320" text-anchor="middle" class="small">an English word</text>
            <text x="260" y="345" text-anchor="middle" class="small">from Latin computare</text>
            <text x="260" y="375" text-anchor="middle" class="text" font-style="italic">“to count, to calculate”</text>

            <text x="480" y="320" text-anchor="middle" font-size="48" font-weight="800" fill="#73B222">=</text>

            <rect x="520" y="220" width="360" height="180" class="box-yellow"/>
            <text x="700" y="280" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#C29E08">ECM</text>
            <text x="700" y="320" text-anchor="middle" class="small">an abbreviation made of</text>
            <text x="700" y="345" text-anchor="middle" class="small">three words</text>
            <text x="700" y="375" text-anchor="middle" class="text" font-style="italic">let's see which ones</text>

            <text x="480" y="475" text-anchor="middle" class="text">Originally a “computer” was a person who did calculations</text>
            <text x="480" y="500" text-anchor="middle" class="small">“computer” means “one who computes”; it was a real job in the 18th century</text>
          `
        },
        {
          title: "Step 2. Letter by letter",
          subtitle: "Each letter of ECM names an important property of the device",
          scene: `
            <text x="120" y="230" class="big-letter">E</text>
            <text x="180" y="195" class="text" font-size="22" font-weight="700">Electronic</text>
            <text x="180" y="225" class="small">runs on moving electrons,</text>
            <text x="180" y="247" class="small">not on gears or steam</text>

            <line x1="100" y1="265" x2="900" y2="265" stroke="#e0e0e0" stroke-width="1"/>

            <text x="120" y="345" class="big-letter">C</text>
            <text x="180" y="310" class="text" font-size="22" font-weight="700">Computing</text>
            <text x="180" y="340" class="small">can calculate, from simple</text>
            <text x="180" y="362" class="small">arithmetic to complex algorithms</text>

            <line x1="100" y1="385" x2="900" y2="385" stroke="#e0e0e0" stroke-width="1"/>

            <text x="120" y="465" class="big-letter">M</text>
            <text x="180" y="430" class="text" font-size="22" font-weight="700">Machine</text>
            <text x="180" y="460" class="small">a device that does the work</text>
            <text x="180" y="482" class="small">by itself, without a human</text>

            <text x="480" y="565" text-anchor="middle" class="text">Next we look at each word separately</text>
          `
        },
        {
          title: "Step 3. E: Electronic",
          subtitle: "Every operation inside a computer happens because electrons move",
          scene: `
            <text x="100" y="180" class="big-letter">E</text>
            <text x="180" y="170" class="text" font-size="20" font-weight="700">Electronic</text>

            <rect x="80" y="230" width="380" height="280" class="box-gray"/>
            <text x="270" y="265" text-anchor="middle" class="text" font-weight="700" fill="#5E5850">Before electronics</text>

            <rect x="120" y="290" width="300" height="50" fill="#ffffff" stroke="#5E5850" stroke-width="1" rx="6"/>
            <text x="270" y="320" text-anchor="middle" class="small">Abacus: wooden beads</text>

            <rect x="120" y="350" width="300" height="50" fill="#ffffff" stroke="#5E5850" stroke-width="1" rx="6"/>
            <text x="270" y="380" text-anchor="middle" class="small">Arithmometer: gears</text>

            <rect x="120" y="410" width="300" height="50" fill="#ffffff" stroke="#5E5850" stroke-width="1" rx="6"/>
            <text x="270" y="440" text-anchor="middle" class="small">Babbage's engine: steam and metal</text>

            <text x="270" y="490" text-anchor="middle" class="small">slow, noisy, breaks down</text>

            <rect x="500" y="230" width="380" height="280" class="box-yellow"/>
            <text x="690" y="265" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Electronic computing machine</text>

            <rect x="540" y="290" width="300" height="50" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="690" y="320" text-anchor="middle" class="small">moving electrons = current</text>

            <rect x="540" y="350" width="300" height="50" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="690" y="380" text-anchor="middle" class="small">no moving parts inside the chip</text>

            <rect x="540" y="410" width="300" height="50" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="690" y="440" text-anchor="middle" class="small">speed of light → billions of ops/sec</text>

            <text x="690" y="490" text-anchor="middle" class="small">fast, silent, reliable</text>

            <text x="480" y="580" text-anchor="middle" class="text">“Electronic” = computes with electric current, not with mechanics</text>
          `
        },
        {
          title: "Step 4. C: Computing",
          subtitle: "Anything a computer does comes down to calculations on numbers",
          scene: `
            <text x="100" y="180" class="big-letter">C</text>
            <text x="180" y="170" class="text" font-size="20" font-weight="700">Computing</text>

            <text x="480" y="230" text-anchor="middle" class="text" font-weight="700">Everything in a computer is stored as numbers</text>

            <rect x="60" y="270" width="280" height="220" class="box-green"/>
            <text x="200" y="305" text-anchor="middle" class="text" font-weight="700" fill="#73B222">What you see</text>
            <text x="200" y="345" text-anchor="middle" class="small">a cat photo</text>
            <text x="200" y="375" text-anchor="middle" class="small">a TikTok video</text>
            <text x="200" y="405" text-anchor="middle" class="small">the text of this article</text>
            <text x="200" y="435" text-anchor="middle" class="small">music</text>
            <text x="200" y="465" text-anchor="middle" class="small">a game</text>

            <text x="480" y="385" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="620" y="270" width="280" height="220" class="box-yellow"/>
            <text x="760" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">What the CPU computes</text>
            <text x="760" y="345" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="760" y="375" text-anchor="middle" class="mono">11010010 00010100</text>
            <text x="760" y="405" text-anchor="middle" class="mono">01010111 11000011</text>
            <text x="760" y="435" text-anchor="middle" class="mono">00101101 10010101</text>
            <text x="760" y="465" text-anchor="middle" class="mono">…</text>

            <text x="480" y="555" text-anchor="middle" class="small">“Show a photo” = compute the color of every pixel</text>
            <text x="480" y="580" text-anchor="middle" class="small">“Play music” = compute the volume at every moment</text>
          `
        },
        {
          title: "Step 5. M: Machine",
          subtitle: "A device that does its work on its own, following a given program",
          scene: `
            <text x="100" y="180" class="big-letter">M</text>
            <text x="180" y="170" class="text" font-size="20" font-weight="700">Machine</text>

            <text x="480" y="230" text-anchor="middle" class="text" font-weight="700">Machine = works without a human, following a program</text>

            <rect x="60" y="280" width="260" height="220" class="box-blue"/>
            <text x="190" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Washing machine</text>
            <text x="190" y="360" text-anchor="middle" class="small">program:</text>
            <text x="190" y="385" text-anchor="middle" class="small">“cotton 60°”</text>
            <text x="190" y="425" text-anchor="middle" class="small">→ start it and walk away</text>
            <text x="190" y="465" text-anchor="middle" class="small">knows what to do</text>

            <rect x="340" y="280" width="260" height="220" class="box-blue"/>
            <text x="470" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Coffee machine</text>
            <text x="470" y="360" text-anchor="middle" class="small">program:</text>
            <text x="470" y="385" text-anchor="middle" class="small">“cappuccino”</text>
            <text x="470" y="425" text-anchor="middle" class="small">→ press a button</text>
            <text x="470" y="465" text-anchor="middle" class="small">does everything itself</text>

            <rect x="620" y="280" width="260" height="220" class="box-yellow"/>
            <text x="750" y="320" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Computer</text>
            <text x="750" y="360" text-anchor="middle" class="small">program:</text>
            <text x="750" y="385" text-anchor="middle" class="small">any (universal!)</text>
            <text x="750" y="425" text-anchor="middle" class="small">→ run a script</text>
            <text x="750" y="465" text-anchor="middle" class="small">executes instructions itself</text>

            <text x="480" y="555" text-anchor="middle" class="text">The main difference: a computer can be reprogrammed to do anything,</text>
            <text x="480" y="580" text-anchor="middle" class="small">while a washing machine can only wash</text>
          `
        },
        {
          title: "Step 6. Putting it all together",
          subtitle: "ECM: a machine that computes with electricity, following a given program",
          scene: `
            <rect x="180" y="160" width="600" height="100" class="box-yellow"/>
            <text x="480" y="200" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#C29E08">ECM = Electronic Computing Machine</text>
            <text x="480" y="232" text-anchor="middle" class="small">= computer</text>

            <rect x="60" y="290" width="280" height="180" class="box-blue"/>
            <text x="200" y="325" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">E: Electronic</text>
            <line x1="80" y1="340" x2="320" y2="340" stroke="#e0e0e0" stroke-width="1"/>
            <text x="200" y="375" text-anchor="middle" class="small">runs on</text>
            <text x="200" y="397" text-anchor="middle" class="small">electric current</text>
            <text x="200" y="435" text-anchor="middle" class="small">(we explain it next)</text>

            <rect x="340" y="290" width="280" height="180" class="box-yellow"/>
            <text x="480" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">C: Computing</text>
            <line x1="360" y1="340" x2="600" y2="340" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="375" text-anchor="middle" class="small">turns everything it does</text>
            <text x="480" y="397" text-anchor="middle" class="small">into calculations</text>
            <text x="480" y="435" text-anchor="middle" class="small">on binary numbers</text>

            <rect x="620" y="290" width="280" height="180" class="box-green"/>
            <text x="760" y="325" text-anchor="middle" class="text" font-weight="700" fill="#73B222">M: Machine</text>
            <line x1="640" y1="340" x2="880" y2="340" stroke="#e0e0e0" stroke-width="1"/>
            <text x="760" y="375" text-anchor="middle" class="small">executes</text>
            <text x="760" y="397" text-anchor="middle" class="small">the program on its own</text>
            <text x="760" y="435" text-anchor="middle" class="small">the program can be changed</text>

            <text x="480" y="550" text-anchor="middle" class="text">Now a natural question: what is the “electric current”</text>
            <text x="480" y="575" text-anchor="middle" class="text">that all of this runs on?</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("ev-title").textContent = step.title;
        $("ev-subtitle").textContent = step.subtitle;
        $("ev-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("ev-scene").innerHTML = step.scene;
        $("ev-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("ev-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

A computer turned out to be an <strong>electronic</strong> machine. All its operations happen because electrons move. And moving electrons are electric current.

So to understand a computer, we first need to understand current.

---

## Part 2. Electric current in simple terms

The word “current” comes from the Latin for “to run”. Something runs through the wires. The handiest analogy is water in a pipe. Water flows through a pipe, electrons flow through a wire. And almost all the rules are the same.

This explanation is largely based on <a href="https://thecode.media/gumanitarniy-tok/">an article by Maxim Ilyakhov in the magazine Kod</a> (in Russian). I recommend it if you want to go deeper.

<figure class="embedded-interactive" id="section-viz-current">
  <div class="interactive-meta">Interactive 2</div>
  <h3>Electric current: an explanation for non-physicists</h3>
  <p class="interactive-desc">8 steps: water analogy → electron → difference in pressure and potential → conductor vs insulator → direct/alternating current → uses → back to ECM</p>
  <div class="interactive-svg-wrap">
<svg id="viz-current" viewBox="0 0 960 680" width="100%" role="img" aria-label="What electric current is">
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
    <text id="cu-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. Current: something flows",
          subtitle: "“Current” comes from “to run”, so let's compare it with water",
          scene: `
            <text x="100" y="160" class="text" font-weight="700" font-size="18">An analogy:</text>

            <rect x="80" y="200" width="380" height="300" class="box-blue"/>
            <text x="270" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Water in a pipe</text>

            <rect x="120" y="280" width="60" height="180" fill="#F0FAF0" stroke="#3576C0" stroke-width="2" rx="6"/>
            <text x="150" y="270" text-anchor="middle" class="small">tank</text>

            <line x1="180" y1="365" x2="400" y2="365" stroke="#3576C0" stroke-width="20" stroke-linecap="round"/>
            <line x1="180" y1="365" x2="400" y2="365" stroke="#a8d4ff" stroke-width="14" stroke-linecap="round"/>

            <circle cx="220" cy="365" r="4" fill="#3576C0"/>
            <circle cx="260" cy="365" r="4" fill="#3576C0"/>
            <circle cx="300" cy="365" r="4" fill="#3576C0"/>
            <circle cx="340" cy="365" r="4" fill="#3576C0"/>
            <circle cx="380" cy="365" r="4" fill="#3576C0"/>

            <text x="270" y="490" text-anchor="middle" class="small">water molecules flow through the pipe</text>

            <rect x="500" y="200" width="380" height="300" class="box-yellow"/>
            <text x="690" y="240" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Current in a wire</text>

            <rect x="540" y="280" width="60" height="180" fill="#FFFBEB" stroke="#C29E08" stroke-width="2" rx="6"/>
            <text x="570" y="270" text-anchor="middle" class="small">battery</text>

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

            <text x="690" y="490" text-anchor="middle" class="small">electrons (e⁻) flow through the wire</text>

            <text x="480" y="565" text-anchor="middle" class="text">Current is electrons moving through a conductor</text>
          `
        },
        {
          title: "Step 2. The electron: a particle with a charge",
          subtitle: "An electron carries a small portion of energy",
          scene: `
            <rect x="280" y="180" width="400" height="200" class="box-blue"/>
            <circle cx="480" cy="280" r="60" fill="#FFFBEB" stroke="#3576C0" stroke-width="2"/>
            <text x="480" y="285" text-anchor="middle" class="text" font-size="24" font-weight="800" fill="#3576C0">e⁻</text>
            <text x="480" y="365" text-anchor="middle" class="small">electron</text>

            <text x="480" y="430" text-anchor="middle" class="text">The electron is an elementary particle</text>
            <text x="480" y="455" text-anchor="middle" class="small">“elementary” means the simplest: it cannot be taken apart</text>

            <text x="480" y="510" text-anchor="middle" class="text">It carries the smallest possible negative charge (“−”)</text>
            <text x="480" y="535" text-anchor="middle" class="small">“Charge” = a bit of energy that can make something spin, heat up, or glow</text>
          `
        },
        {
          title: "Step 3. A water tank: difference in pressure",
          subtitle: "For water to flow, there must be a difference: a lot here, little there",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Water flows downhill: from “a lot” to “a little”</text>

            <rect x="160" y="200" width="120" height="100" fill="#a8d4ff" stroke="#3576C0" stroke-width="2"/>
            <text x="220" y="190" text-anchor="middle" class="small">tank A (full)</text>
            <text x="220" y="255" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">high</text>
            <text x="220" y="278" text-anchor="middle" class="small">level</text>

            <line x1="280" y1="290" x2="540" y2="290" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="280" y1="290" x2="540" y2="290" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <line x1="540" y1="290" x2="540" y2="440" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="540" y1="290" x2="540" y2="440" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <rect x="480" y="440" width="120" height="80" fill="#cce5ff" stroke="#3576C0" stroke-width="2"/>
            <text x="540" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">low</text>
            <text x="540" y="540" text-anchor="middle" class="small">tank B (empty)</text>

            <line x1="350" y1="270" x2="450" y2="270" stroke="#3576C0" stroke-width="3" marker-end="url(#cu-arrowBlue)"/>
            <text x="400" y="255" text-anchor="middle" class="small" fill="#3576C0">water flow</text>

            <text x="700" y="290" class="text" font-weight="700">The bigger</text>
            <text x="700" y="315" class="text" font-weight="700">the level difference,</text>
            <text x="700" y="345" class="text" font-weight="700">the stronger the flow</text>
            <text x="700" y="395" class="small">once the levels are equal,</text>
            <text x="700" y="415" class="small">the water stops flowing</text>
          `
        },
        {
          title: "Step 4. Electricity: the same thing, but with electrons",
          subtitle: "Minus and plus are like the “full” and “empty” tanks of the electron world",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Electrons run from “−” to “+”: from excess to shortage</text>

            <rect x="160" y="220" width="120" height="180" fill="#FFFBEB" stroke="#C29E08" stroke-width="2" rx="6"/>
            <text x="220" y="205" text-anchor="middle" class="small">“−” excess electrons</text>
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
            <text x="490" y="275" text-anchor="middle" class="small" fill="#C29E08">moving electrons = CURRENT</text>

            <rect x="680" y="220" width="120" height="180" fill="#FFFBEB" stroke="#C29E08" stroke-width="2" rx="6"/>
            <text x="740" y="205" text-anchor="middle" class="small">“+” shortage</text>
            <text x="740" y="290" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#C29E08">+</text>
            <text x="740" y="335" text-anchor="middle" class="small">empty</text>

            <text x="480" y="475" text-anchor="middle" class="text">The difference in electron levels is called “voltage” (V)</text>
            <text x="480" y="500" text-anchor="middle" class="small">The higher the voltage, the stronger the current (like water pressure in a hose)</text>
          `
        },
        {
          title: "Step 5. A conductor: a pipe for electrons",
          subtitle: "Not every material lets electrons through: it takes a special structure",
          scene: `
            <rect x="60" y="170" width="400" height="280" class="box-green"/>
            <text x="260" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Conductors</text>
            <text x="260" y="232" text-anchor="middle" class="small">electrons can move freely</text>

            <rect x="100" y="260" width="320" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="260" y="285" text-anchor="middle" class="small">copper (in wires)</text>

            <rect x="100" y="310" width="320" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="260" y="335" text-anchor="middle" class="small">aluminum, gold, silver</text>

            <rect x="100" y="360" width="320" height="40" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="260" y="385" text-anchor="middle" class="small">silicon (in chips, in a special way)</text>

            <text x="260" y="425" text-anchor="middle" class="small">electrons pass through easily</text>

            <rect x="500" y="170" width="400" height="280" class="box-red"/>
            <text x="700" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Insulators</text>
            <text x="700" y="232" text-anchor="middle" class="small">electrons cannot get through</text>

            <rect x="540" y="260" width="320" height="40" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="6"/>
            <text x="700" y="285" text-anchor="middle" class="small">rubber (wire coating)</text>

            <rect x="540" y="310" width="320" height="40" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="6"/>
            <text x="700" y="335" text-anchor="middle" class="small">plastic, glass</text>

            <rect x="540" y="360" width="320" height="40" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="6"/>
            <text x="700" y="385" text-anchor="middle" class="small">dry wood, ceramics</text>

            <text x="700" y="425" text-anchor="middle" class="small">used to insulate wires</text>

            <text x="480" y="510" text-anchor="middle" class="text">So a wire = metal inside + plastic outside</text>
            <text x="480" y="535" text-anchor="middle" class="small">the metal conducts current, the plastic keeps it in</text>
          `
        },
        {
          title: "Step 6. Direct and alternating current",
          subtitle: "Two ways to move electrons: in one direction or back and forth",
          scene: `
            <text x="240" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Direct (DC)</text>
            <text x="720" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Alternating (AC)</text>

            <rect x="60" y="180" width="360" height="300" class="box-blue"/>

            <text x="80" y="215" class="small">always in one direction:</text>
            <line x1="80" y1="260" x2="400" y2="260" stroke="#3576C0" stroke-width="3" marker-end="url(#cu-arrowBlue)"/>
            <text x="240" y="246" text-anchor="middle" class="small" fill="#3576C0">e⁻ → → → → →</text>

            <text x="80" y="305" class="text" font-weight="700">where it is used:</text>
            <text x="80" y="335" class="small">• batteries</text>
            <text x="80" y="360" class="small">• phone batteries</text>
            <text x="80" y="385" class="small">• USB cables</text>
            <text x="80" y="410" class="small">• inside computers and chips</text>

            <text x="240" y="455" text-anchor="middle" class="small">+ ────⊳────  −</text>

            <rect x="540" y="180" width="360" height="300" class="box-yellow"/>

            <text x="560" y="215" class="small">changes direction 50 times/sec:</text>
            <line x1="560" y1="260" x2="880" y2="260" stroke="#C29E08" stroke-width="3"/>
            <text x="720" y="246" text-anchor="middle" class="small" fill="#C29E08">e⁻ ⇄ ⇄ ⇄ ⇄ ⇄</text>

            <text x="560" y="305" class="text" font-weight="700">where it is used:</text>
            <text x="560" y="335" class="small">• wall outlets at home</text>
            <text x="560" y="360" class="small">• power lines</text>
            <text x="560" y="385" class="small">• industrial grids</text>

            <text x="560" y="430" class="small">a phone charger contains</text>
            <text x="560" y="450" class="small">an AC → DC converter</text>

            <text x="480" y="525" text-anchor="middle" class="small">AC is easier to send over long distances, that is why outlets use it</text>
          `
        },
        {
          title: "Step 7. What current can do",
          subtitle: "Electrons pass energy to devices that turn it into work",
          scene: `
            <rect x="60" y="160" width="200" height="170" class="box-blue"/>
            <text x="160" y="195" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">⚙</text>
            <text x="160" y="225" text-anchor="middle" class="text" font-weight="700">Motors</text>
            <text x="160" y="265" text-anchor="middle" class="small">create a magnetic field</text>
            <text x="160" y="285" text-anchor="middle" class="small">→ spin a shaft</text>
            <text x="160" y="315" text-anchor="middle" class="small">washer, drill, pump</text>

            <rect x="280" y="160" width="200" height="170" class="box-blue"/>
            <text x="380" y="200" text-anchor="middle" class="text" font-size="26" font-weight="700" fill="#C30B0A">🔥</text>
            <text x="380" y="225" text-anchor="middle" class="text" font-weight="700">Heaters</text>
            <text x="380" y="265" text-anchor="middle" class="small">electrons hit atoms</text>
            <text x="380" y="285" text-anchor="middle" class="small">→ atoms jiggle → heat</text>
            <text x="380" y="315" text-anchor="middle" class="small">kettle, toaster, iron</text>

            <rect x="500" y="160" width="200" height="170" class="box-blue"/>
            <text x="600" y="200" text-anchor="middle" class="text" font-size="26" font-weight="700" fill="#C29E08">💡</text>
            <text x="600" y="225" text-anchor="middle" class="text" font-weight="700">LEDs</text>
            <text x="600" y="265" text-anchor="middle" class="small">in silicon, energy</text>
            <text x="600" y="285" text-anchor="middle" class="small">→ turns into photons</text>
            <text x="600" y="315" text-anchor="middle" class="small">lamps, screens, lights</text>

            <rect x="720" y="160" width="200" height="170" class="box-yellow"/>
            <text x="820" y="200" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">⚡</text>
            <text x="820" y="225" text-anchor="middle" class="text" font-weight="700">Chips (CPU)</text>
            <text x="820" y="265" text-anchor="middle" class="small">current opens/closes</text>
            <text x="820" y="285" text-anchor="middle" class="small">microscopic “doors”</text>
            <text x="820" y="315" text-anchor="middle" class="small">→ that is computing</text>

            <text x="480" y="420" text-anchor="middle" class="text">The same current does different things</text>
            <text x="480" y="445" text-anchor="middle" class="text">depending on the device it flows into</text>

            <text x="480" y="510" text-anchor="middle" class="small">A computer uses current as a signal: “1” (current) or “0” (no current)</text>
          `
        },
        {
          title: "Step 8. Back to ECM",
          subtitle: "Now it is clear why a computer is called an “electronic” machine",
          scene: `
            <rect x="60" y="170" width="380" height="280" class="box-yellow"/>
            <text x="250" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">What happens inside</text>

            <rect x="100" y="230" width="300" height="60" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="250" y="255" text-anchor="middle" class="small">through billions of tiny wires</text>
            <text x="250" y="278" text-anchor="middle" class="small">electrons are running</text>

            <rect x="100" y="300" width="300" height="60" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="250" y="325" text-anchor="middle" class="small">current in the wire = “1”</text>
            <text x="250" y="348" text-anchor="middle" class="small">no current = “0”</text>

            <rect x="100" y="370" width="300" height="60" fill="#FFFBEB" stroke="#C29E08" stroke-width="1" rx="6"/>
            <text x="250" y="395" text-anchor="middle" class="small">these 1s and 0s make up</text>
            <text x="250" y="418" text-anchor="middle" class="small">all programs and data</text>

            <rect x="480" y="170" width="420" height="280" class="box-green"/>
            <text x="690" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Why this is handy</text>

            <text x="500" y="245" class="small">• speed of light → billions of ops/sec</text>
            <text x="500" y="280" class="small">• no moving parts</text>
            <text x="500" y="315" class="small">• chips can be made microscopic</text>
            <text x="500" y="350" class="small">• little energy per operation</text>
            <text x="500" y="385" class="small">• reliable: works for years</text>
            <text x="500" y="420" class="small">• can be programmed for anything</text>

            <rect x="180" y="490" width="600" height="80" class="box-blue"/>
            <text x="480" y="520" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Computer = ECM</text>
            <text x="480" y="548" text-anchor="middle" class="small">a machine that computes by moving electrons</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("cu-title").textContent = step.title;
        $("cu-subtitle").textContent = step.subtitle;
        $("cu-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("cu-scene").innerHTML = step.scene;
        $("cu-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("cu-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

We have established this: a computer is powered by current, current consists of moving electrons, and in wires those electrons can be either let through or held back.

Everything else is built on these two actions, “let through” and “hold back”.

---

## Part 3. The transistor: a tiny switch

What if we build a device that controls a current with <strong>another current</strong>? A small control signal opens or closes a “door” for a large flow of electrons. Such a device is called a transistor.

All modern electronics is built on transistors. Without them there would be no computers, no phones, not even an ordinary microwave. Let's see how a transistor works.

<figure class="embedded-interactive" id="section-viz-tr1">
  <div class="interactive-meta">Interactive 3</div>
  <h3>The transistor: a tiny current switch</h3>
  <p class="interactive-desc">7 steps: tap analogy → the transistor's three legs (source/drain/gate) → closed state → open state → bit = 0 or 1 → transistor size through history → 28 billion transistors on a chip</p>
  <div class="interactive-svg-wrap">
<svg id="viz-tr1" viewBox="0 0 960 680" width="100%" role="img" aria-label="What a transistor is">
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
    <text id="tr1-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. Recall the water analogy",
          subtitle: "To control a flow of water, we use a tap. Current needs something similar",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Tap open → water flows   ·   tap closed → water stands still</text>

            <rect x="60" y="200" width="400" height="280" class="box-blue"/>
            <text x="260" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Tap closed</text>

            <rect x="100" y="280" width="80" height="120" fill="#a8d4ff" stroke="#3576C0" stroke-width="2"/>
            <text x="140" y="270" text-anchor="middle" class="small">tank</text>

            <line x1="180" y1="340" x2="280" y2="340" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="180" y1="340" x2="280" y2="340" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <rect x="280" y="305" width="40" height="70" fill="#C30B0A" stroke="#5E5850" stroke-width="1.5" rx="4"/>
            <text x="300" y="295" text-anchor="middle" class="small" fill="#C30B0A">tap</text>

            <line x1="320" y1="340" x2="420" y2="340" stroke="#5E5850" stroke-width="3" stroke-dasharray="4 4"/>
            <text x="370" y="365" text-anchor="middle" class="small">dry</text>

            <rect x="500" y="200" width="400" height="280" class="box-green"/>
            <text x="700" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Tap open</text>

            <rect x="540" y="280" width="80" height="120" fill="#a8d4ff" stroke="#3576C0" stroke-width="2"/>
            <text x="580" y="270" text-anchor="middle" class="small">tank</text>

            <line x1="620" y1="340" x2="860" y2="340" stroke="#3576C0" stroke-width="14" stroke-linecap="round"/>
            <line x1="620" y1="340" x2="860" y2="340" stroke="#a8d4ff" stroke-width="10" stroke-linecap="round"/>

            <rect x="720" y="305" width="40" height="70" fill="#73B222" stroke="#5E5850" stroke-width="1.5" rx="4"/>
            <text x="740" y="295" text-anchor="middle" class="small" fill="#73B222">tap</text>

            <text x="830" y="365" text-anchor="middle" class="small">→ → →</text>

            <text x="480" y="540" text-anchor="middle" class="text">A transistor works like the same kind of “tap”, but for electric current</text>
          `
        },
        {
          title: "Step 2. A transistor has three legs",
          subtitle: "Two for the current we want to let through, the third for control",
          scene: `
            <rect x="280" y="180" width="400" height="320" class="box-blue"/>
            <text x="480" y="220" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Transistor (simplified)</text>

            <rect x="380" y="260" width="200" height="180" fill="#F5F5F5" stroke="#3576C0" stroke-width="2" rx="8"/>

            <line x1="370" y1="300" x2="380" y2="300" stroke="#3576C0" stroke-width="3"/>
            <circle cx="365" cy="300" r="5" fill="#3576C0"/>
            <text x="350" y="305" text-anchor="end" class="text" font-weight="700" fill="#3576C0">Source</text>
            <text x="350" y="325" text-anchor="end" class="small">current in</text>

            <line x1="580" y1="400" x2="590" y2="400" stroke="#3576C0" stroke-width="3"/>
            <circle cx="595" cy="400" r="5" fill="#3576C0"/>
            <text x="610" y="405" class="text" font-weight="700" fill="#3576C0">Drain</text>
            <text x="610" y="425" class="small">current out</text>

            <line x1="480" y1="260" x2="480" y2="250" stroke="#C29E08" stroke-width="3"/>
            <circle cx="480" cy="245" r="5" fill="#C29E08"/>
            <text x="480" y="235" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Gate</text>

            <text x="480" y="365" text-anchor="middle" class="small">the “door”</text>

            <text x="480" y="555" text-anchor="middle" class="text">The gate decides whether current passes from source to drain</text>
          `
        },
        {
          title: "Step 3. No current at the gate → the door is closed",
          subtitle: "Without voltage on the gate, current cannot pass from source to drain",
          scene: `
            <rect x="280" y="180" width="400" height="320" class="box-red"/>
            <text x="480" y="220" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Gate = 0 → transistor closed</text>

            <rect x="380" y="260" width="200" height="180" fill="#F5F5F5" stroke="#C30B0A" stroke-width="2" rx="8"/>

            <line x1="320" y1="300" x2="380" y2="300" stroke="#3576C0" stroke-width="3"/>
            <text x="305" y="305" text-anchor="end" class="small">Source (+)</text>
            <circle cx="335" cy="300" r="4" fill="#3576C0"/>
            <circle cx="355" cy="300" r="4" fill="#3576C0"/>

            <line x1="580" y1="400" x2="640" y2="400" stroke="#5E5850" stroke-width="3" stroke-dasharray="4 4"/>
            <text x="655" y="405" class="small" fill="#5E5850">Drain: dry</text>

            <line x1="480" y1="260" x2="480" y2="220" stroke="#5E5850" stroke-width="3" stroke-dasharray="4 4"/>
            <text x="480" y="205" text-anchor="middle" class="small" fill="#5E5850">Gate: 0 V</text>

            <line x1="420" y1="320" x2="540" y2="380" stroke="#C30B0A" stroke-width="3"/>
            <line x1="540" y1="320" x2="420" y2="380" stroke="#C30B0A" stroke-width="3"/>
            <text x="480" y="365" text-anchor="middle" class="small" fill="#C30B0A">⊗ closed</text>

            <text x="480" y="555" text-anchor="middle" class="text">Electrons cannot pass: there is a barrier inside the transistor</text>
          `
        },
        {
          title: "Step 4. Current at the gate → the door opens",
          subtitle: "A small current at the gate opens the way for a large current through the transistor",
          scene: `
            <rect x="280" y="180" width="400" height="320" class="box-green"/>
            <text x="480" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Gate = 1 → transistor open</text>

            <rect x="380" y="260" width="200" height="180" fill="#F0FAF0" stroke="#73B222" stroke-width="2" rx="8"/>

            <line x1="320" y1="300" x2="380" y2="300" stroke="#3576C0" stroke-width="3"/>
            <text x="305" y="305" text-anchor="end" class="small">Source (+)</text>

            <line x1="380" y1="300" x2="580" y2="400" stroke="#73B222" stroke-width="3" marker-end="url(#tr1-arrowGreen)"/>
            <circle cx="420" cy="320" r="4" fill="#73B222"/>
            <circle cx="460" cy="340" r="4" fill="#73B222"/>
            <circle cx="500" cy="360" r="4" fill="#73B222"/>
            <circle cx="540" cy="380" r="4" fill="#73B222"/>

            <line x1="580" y1="400" x2="640" y2="400" stroke="#3576C0" stroke-width="3"/>
            <text x="655" y="405" class="small">Drain: current!</text>

            <line x1="480" y1="260" x2="480" y2="220" stroke="#C29E08" stroke-width="3" marker-start="url(#tr1-arrowBlue)"/>
            <text x="480" y="205" text-anchor="middle" class="small" fill="#C29E08">Gate: +5 V</text>

            <text x="480" y="555" text-anchor="middle" class="text">Electrons pass freely: current flows from source to drain</text>
          `
        },
        {
          title: "Step 5. Two states = a bit = 0 or 1",
          subtitle: "A transistor is always in one of two states: “current at the output” or “no current”",
          scene: `
            <rect x="60" y="170" width="400" height="300" class="box-red"/>
            <text x="260" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">State: closed</text>

            <rect x="160" y="240" width="200" height="120" fill="#F5F5F5" stroke="#C30B0A" stroke-width="2" rx="8"/>
            <text x="260" y="310" text-anchor="middle" class="text" font-size="36" font-weight="800" fill="#C30B0A">⊗</text>

            <text x="260" y="400" text-anchor="middle" class="small">no current at the output</text>
            <text x="260" y="435" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#C30B0A">0</text>

            <rect x="500" y="170" width="400" height="300" class="box-green"/>
            <text x="700" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">State: open</text>

            <rect x="600" y="240" width="200" height="120" fill="#F0FAF0" stroke="#73B222" stroke-width="2" rx="8"/>
            <line x1="640" y1="320" x2="760" y2="280" stroke="#73B222" stroke-width="3" marker-end="url(#tr1-arrowGreen)"/>
            <circle cx="670" cy="310" r="4" fill="#73B222"/>
            <circle cx="710" cy="300" r="4" fill="#73B222"/>

            <text x="700" y="400" text-anchor="middle" class="small">current at the output</text>
            <text x="700" y="435" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#73B222">1</text>

            <text x="480" y="540" text-anchor="middle" class="text">One transistor stores one bit of information</text>
          `
        },
        {
          title: "Step 6. A transistor is tiny and fast",
          subtitle: "A modern transistor is a few nanometers in size. That is 50 000 times thinner than a hair",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Transistor size in modern chips</text>

            <line x1="80" y1="280" x2="880" y2="280" stroke="#5E5850" stroke-width="1.5"/>

            <line x1="100" y1="270" x2="100" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="100" y="305" text-anchor="middle" class="small">1947</text>
            <text x="100" y="325" text-anchor="middle" class="small" fill="#5E5850">the first</text>
            <text x="100" y="343" text-anchor="middle" class="small" fill="#5E5850">transistor</text>
            <rect x="60" y="220" width="80" height="40" class="box-blue"/>
            <text x="100" y="247" text-anchor="middle" class="small">~1 cm</text>

            <line x1="320" y1="270" x2="320" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="320" y="305" text-anchor="middle" class="small">1971</text>
            <text x="320" y="325" text-anchor="middle" class="small" fill="#5E5850">Intel 4004</text>
            <rect x="295" y="235" width="50" height="25" class="box-blue"/>
            <text x="320" y="252" text-anchor="middle" class="small">10 µm</text>

            <line x1="540" y1="270" x2="540" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="540" y="305" text-anchor="middle" class="small">2000</text>
            <text x="540" y="325" text-anchor="middle" class="small" fill="#5E5850">Pentium 4</text>
            <rect x="525" y="240" width="30" height="20" class="box-blue"/>
            <text x="540" y="254" text-anchor="middle" class="small">180 nm</text>

            <line x1="760" y1="270" x2="760" y2="290" stroke="#5E5850" stroke-width="1.5"/>
            <text x="760" y="305" text-anchor="middle" class="small">2024</text>
            <text x="760" y="325" text-anchor="middle" class="small" fill="#5E5850">Apple M4</text>
            <rect x="753" y="245" width="14" height="15" class="box-green"/>
            <text x="760" y="256" text-anchor="middle" class="small" font-size="10">3 nm</text>

            <rect x="180" y="400" width="600" height="120" class="box-yellow"/>
            <text x="480" y="437" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">3 nanometers: how small is that?</text>
            <text x="480" y="465" text-anchor="middle" class="small">diameter of a hair = ~70 000 nm</text>
            <text x="480" y="487" text-anchor="middle" class="small">size of one DNA molecule = ~2 nm</text>
            <text x="480" y="509" text-anchor="middle" class="small">a modern transistor is between these two</text>
          `
        },
        {
          title: "Step 7. One chip holds billions of transistors",
          subtitle: "A modern CPU has more transistors than there are people on Earth",
          scene: `
            <rect x="180" y="160" width="600" height="280" class="box-blue"/>
            <text x="200" y="190" class="small" fill="#3576C0">CPU chip (magnified fragment)</text>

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

            <text x="480" y="475" text-anchor="middle" class="text">each dot is one transistor</text>

            <rect x="120" y="495" width="720" height="85" class="box-green"/>
            <text x="480" y="525" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Apple M4 = 28 billion transistors</text>
            <text x="480" y="552" text-anchor="middle" class="small">on a chip the size of a fingernail</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("tr1-title").textContent = step.title;
        $("tr1-subtitle").textContent = step.subtitle;
        $("tr1-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("tr1-scene").innerHTML = step.scene;
        $("tr1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("tr1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

Remember: <strong>one transistor stores one bit</strong>. Open is “1”, closed is “0”. Everything you see on the screen is made of these zeros and ones.

A single transistor can only open and close. To get logic, transistors are connected together.

---

## Part 4. Logic gates: from transistors to logic

Connect two or three transistors in a particular way, and you get a device that can make very simple decisions. For example: “output 1 only if both inputs are ones”. Or: “output the opposite of the input”.

Such circuits are called <strong>logic gates</strong>. There are only three basic ones: NOT, AND, and OR. Any processor, any memory, any digital device in the world comes down to these three gates in the end.

<figure class="embedded-interactive" id="section-viz-tr2">
  <div class="interactive-meta">Interactive 4</div>
  <h3>From transistors to logic gates</h3>
  <p class="interactive-desc">7 steps: the idea of connecting transistors → NOT → AND → OR → any logic from three gates → half adder example (1+1=2) → the big picture</p>
  <div class="interactive-svg-wrap">
<svg id="viz-tr2" viewBox="0 0 960 680" width="100%" role="img" aria-label="Logic gates made of transistors">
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
    <text id="tr2-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. The idea: connect transistors together",
          subtitle: "One transistor works as a switch. Several connected ones already give logic",
          scene: `
            <rect x="60" y="200" width="380" height="240" class="box-blue"/>
            <text x="250" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">One transistor</text>

            <rect x="170" y="270" width="160" height="120" class="box-blue"/>
            <text x="250" y="335" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#3576C0">⊕</text>

            <text x="250" y="420" text-anchor="middle" class="small">just “open/closed”</text>

            <text x="480" y="320" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="520" y="200" width="380" height="240" class="box-green"/>
            <text x="710" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Several transistors</text>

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

            <text x="710" y="420" text-anchor="middle" class="small">can make decisions</text>

            <text x="480" y="510" text-anchor="middle" class="text">Such combinations are called logic gates</text>
            <text x="480" y="535" text-anchor="middle" class="small">There are only three basic gates: NOT, AND, OR</text>
          `
        },
        {
          title: "Step 2. NOT flips the value",
          subtitle: "If the input is 1, the output is 0. And vice versa",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">NOT, or the “inverter”: the simplest gate</text>

            <rect x="80" y="200" width="400" height="240" class="box-blue"/>
            <text x="280" y="240" text-anchor="middle" class="small" fill="#3576C0">circuit</text>

            <line x1="120" y1="320" x2="180" y2="320" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="100" y="325" text-anchor="end" class="text" font-weight="700">A</text>

            <polygon points="200,280 200,360 280,320" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>
            <circle cx="290" cy="320" r="8" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>

            <line x1="298" y1="320" x2="400" y2="320" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="420" y="325" class="text" font-weight="700">not A</text>

            <text x="240" y="400" text-anchor="middle" class="small">circle = inversion</text>

            <rect x="520" y="200" width="380" height="240" class="box-yellow"/>
            <text x="710" y="235" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Truth table</text>

            <line x1="540" y1="250" x2="880" y2="250" stroke="#e0e0e0" stroke-width="1"/>
            <text x="600" y="275" class="text">A</text>
            <text x="800" y="275" text-anchor="middle" class="text">not A</text>
            <line x1="540" y1="285" x2="880" y2="285" stroke="#e0e0e0" stroke-width="1"/>

            <text x="600" y="320" class="mono" font-size="18" fill="#C30B0A">0</text>
            <text x="800" y="320" text-anchor="middle" class="mono" font-size="18" fill="#73B222">1</text>

            <text x="600" y="365" class="mono" font-size="18" fill="#73B222">1</text>
            <text x="800" y="365" text-anchor="middle" class="mono" font-size="18" fill="#C30B0A">0</text>

            <text x="710" y="415" text-anchor="middle" class="small">always flips</text>

            <text x="480" y="540" text-anchor="middle" class="small">Takes only 2 transistors</text>
          `
        },
        {
          title: "Step 3. AND: both inputs must be 1",
          subtitle: "Like two switches in series: the lamp is on only when both are pressed",
          scene: `
            <rect x="80" y="170" width="400" height="270" class="box-blue"/>
            <text x="280" y="200" text-anchor="middle" class="small" fill="#3576C0">AND circuit</text>

            <line x1="100" y1="280" x2="180" y2="280" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="285" text-anchor="end" class="text" font-weight="700">A</text>

            <line x1="100" y1="350" x2="180" y2="350" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="355" text-anchor="end" class="text" font-weight="700">B</text>

            <path d="M 180,240 L 240,240 A 80 80 0 0 1 240,390 L 180,390 Z" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>
            <text x="240" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">AND</text>

            <line x1="320" y1="315" x2="400" y2="315" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="415" y="320" class="text" font-weight="700">Y</text>

            <rect x="520" y="170" width="380" height="270" class="box-yellow"/>
            <text x="710" y="200" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Y = 1 only if A=1 AND B=1</text>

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

            <text x="710" y="415" text-anchor="middle" class="small">a one in only one row out of four</text>

            <text x="480" y="545" text-anchor="middle" class="small">Analogy: “open if key A AND key B are both turned”</text>
          `
        },
        {
          title: "Step 4. OR: one input is enough",
          subtitle: "Like two switches in parallel: at least one pressed → the lamp is on",
          scene: `
            <rect x="80" y="170" width="400" height="270" class="box-blue"/>
            <text x="280" y="200" text-anchor="middle" class="small" fill="#3576C0">OR circuit</text>

            <line x1="100" y1="280" x2="200" y2="280" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="285" text-anchor="end" class="text" font-weight="700">A</text>

            <line x1="100" y1="350" x2="200" y2="350" stroke="#3576C0" stroke-width="3"/>
            <text x="90" y="355" text-anchor="end" class="text" font-weight="700">B</text>

            <path d="M 195,240 Q 240,315 195,390 Q 250,390 320,315 Q 250,240 195,240 Z" fill="#ffffff" stroke="#3576C0" stroke-width="2"/>
            <text x="240" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">OR</text>

            <line x1="320" y1="315" x2="400" y2="315" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="415" y="320" class="text" font-weight="700">Y</text>

            <rect x="520" y="170" width="380" height="270" class="box-yellow"/>
            <text x="710" y="200" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Y = 1 if A=1 OR B=1</text>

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

            <text x="710" y="415" text-anchor="middle" class="small">zero only when both inputs are zero</text>

            <text x="480" y="545" text-anchor="middle" class="small">Analogy: “the light goes on if you flip the switch by the door OR by the bed”</text>
          `
        },
        {
          title: "Step 5. Any logic can be built from three gates",
          subtitle: "NOT, AND, and OR are enough to build any digital circuit",
          scene: `
            <rect x="60" y="170" width="280" height="100" class="box-blue"/>
            <text x="200" y="210" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">NOT</text>
            <text x="200" y="240" text-anchor="middle" class="small">2 transistors</text>

            <rect x="340" y="170" width="280" height="100" class="box-blue"/>
            <text x="480" y="210" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">AND</text>
            <text x="480" y="240" text-anchor="middle" class="small">6 transistors</text>

            <rect x="620" y="170" width="280" height="100" class="box-blue"/>
            <text x="760" y="210" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">OR</text>
            <text x="760" y="240" text-anchor="middle" class="small">6 transistors</text>

            <line x1="480" y1="285" x2="480" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#tr2-arrowGray)"/>
            <text x="495" y="307" class="small">combine</text>

            <rect x="120" y="335" width="720" height="200" class="box-yellow"/>
            <text x="480" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">You can build anything</text>

            <text x="150" y="410" class="small">• XOR (exclusive OR) = (A OR B) AND NOT(A AND B)</text>
            <text x="150" y="438" class="small">• adder: adds two bits</text>
            <text x="150" y="466" class="small">• flip-flop: remembers 1 bit (this is a memory cell!)</text>
            <text x="150" y="494" class="small">• multiplexer, decoder, counter…</text>
            <text x="150" y="520" class="small">• in the end, the whole processor</text>
          `
        },
        {
          title: "Step 6. Example: adding two bits",
          subtitle: "A half adder consists of XOR and AND. It adds A + B",
          scene: `
            <rect x="80" y="170" width="800" height="260" class="box-blue"/>
            <text x="100" y="200" class="small" fill="#3576C0">half adder circuit</text>

            <line x1="120" y1="260" x2="280" y2="260" stroke="#3576C0" stroke-width="3"/>
            <text x="110" y="265" text-anchor="end" class="text" font-weight="700">A</text>

            <line x1="120" y1="340" x2="280" y2="340" stroke="#3576C0" stroke-width="3"/>
            <text x="110" y="345" text-anchor="end" class="text" font-weight="700">B</text>

            <line x1="200" y1="260" x2="200" y2="380" stroke="#3576C0" stroke-width="2"/>
            <line x1="240" y1="340" x2="240" y2="380" stroke="#3576C0" stroke-width="2"/>

            <rect x="280" y="220" width="140" height="80" class="box-yellow"/>
            <text x="350" y="255" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">XOR</text>
            <text x="350" y="285" text-anchor="middle" class="small">“exactly one”</text>

            <rect x="280" y="360" width="140" height="80" class="box-yellow"/>
            <text x="350" y="395" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">AND</text>
            <text x="350" y="425" text-anchor="middle" class="small">“both”</text>

            <line x1="420" y1="260" x2="600" y2="260" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="640" y="265" class="text" font-weight="700" fill="#73B222">Sum</text>
            <text x="640" y="287" class="small">low bit</text>

            <line x1="420" y1="400" x2="600" y2="400" stroke="#3576C0" stroke-width="3" marker-end="url(#tr2-arrowGray)"/>
            <text x="640" y="405" class="text" font-weight="700" fill="#73B222">Carry</text>
            <text x="640" y="427" class="small">high bit</text>

            <text x="480" y="480" text-anchor="middle" class="text">A=1, B=1  →  XOR gives 0, AND gives 1  →  the result is “10” (binary 2!)</text>
            <text x="480" y="510" text-anchor="middle" class="text">1 + 1 = 2: computed just by current flowing through gates</text>
          `
        },
        {
          title: "Step 7. What we have just built",
          subtitle: "Transistors → gates → adder: these are the beginnings of CPU arithmetic",
          scene: `
            <rect x="60" y="180" width="200" height="80" class="box-blue"/>
            <text x="160" y="220" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Transistor</text>
            <text x="160" y="245" text-anchor="middle" class="small">just a switch</text>

            <text x="280" y="225" text-anchor="middle" font-size="20" fill="#5E5850">→</text>

            <rect x="300" y="180" width="200" height="80" class="box-yellow"/>
            <text x="400" y="220" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Gate</text>
            <text x="400" y="245" text-anchor="middle" class="small">NOT · AND · OR · XOR</text>

            <text x="520" y="225" text-anchor="middle" font-size="20" fill="#5E5850">→</text>

            <rect x="540" y="180" width="200" height="80" class="box-yellow"/>
            <text x="640" y="220" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Adder</text>
            <text x="640" y="245" text-anchor="middle" class="small">adds numbers</text>

            <text x="760" y="225" text-anchor="middle" font-size="20" fill="#5E5850">→</text>

            <rect x="780" y="180" width="140" height="80" class="box-green"/>
            <text x="850" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="850" y="245" text-anchor="middle" class="small">all arithmetic</text>

            <rect x="180" y="320" width="600" height="200" class="box-green"/>
            <text x="480" y="358" text-anchor="middle" class="text" font-weight="700" fill="#73B222">What happens when you add</text>
            <text x="480" y="392" text-anchor="middle" class="small">When you add two numbers in Python (a + b),</text>
            <text x="480" y="414" text-anchor="middle" class="small">millions of transistors inside the CPU open and close,</text>
            <text x="480" y="436" text-anchor="middle" class="small">letting current through or stopping it.</text>
            <text x="480" y="470" text-anchor="middle" class="text" font-weight="700">This is how you get the result</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("tr2-title").textContent = step.title;
        $("tr2-subtitle").textContent = step.subtitle;
        $("tr2-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("tr2-scene").innerHTML = step.scene;
        $("tr2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("tr2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

When you write <code>a + b</code> in Python, millions of transistors in the processor open and close, and the output is the result of the addition. This fact amazed me when I first learned it.

But wait. Transistors work with zeros and ones, and I want to store the number 305, write the word “hello”, and show a photo of a cat. Where are the zeros and ones here? How do light bulbs turn into real data?

---

## Part 5. How current turns into numbers

The smallest thing a computer can store is “current” or “no current”. One transistor is like a light bulb on a door: on means “yes”, off means “no”. But we want to store a million. Six hundred forty-two. Minus eighteen. How do we do that?

Several light bulbs in a row can together stand for any number. We write the number “305” with three digits, and a computer writes any number with several bits.

<figure class="embedded-interactive" id="section-viz-bin">
  <div class="interactive-meta">Interactive 5</div>
  <h3>From light bulbs to numbers: what the binary system is</h3>
  <p class="interactive-desc">7 steps: one bulb = a bit → 2 numbers → 2 bulbs = 4 numbers → table of powers of two → how to read a number from bulbs → comparison with the decimal system → the main idea</p>
  <div class="interactive-svg-wrap">
<svg id="viz-bin" viewBox="0 0 960 680" width="100%" role="img" aria-label="The binary system with light bulbs">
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
    <text id="bin-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. A transistor as a “light bulb”",
          subtitle: "Every transistor is always in one of two states: current or no current",
          scene: `
            <rect x="60" y="170" width="400" height="340" class="box-red"/>
            <text x="260" y="210" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">No current</text>

            <use href="#bulb-off" x="180" y="250" width="160" height="208"/>

            <rect x="160" y="475" width="200" height="25" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1" rx="4"/>
            <text x="260" y="493" text-anchor="middle" class="mono" font-weight="700" fill="#C30B0A">0</text>

            <rect x="500" y="170" width="400" height="340" class="box-green"/>
            <text x="700" y="210" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Current</text>

            <use href="#bulb-on" x="620" y="250" width="160" height="208"/>

            <rect x="600" y="475" width="200" height="25" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="700" y="493" text-anchor="middle" class="mono" font-weight="700" fill="#73B222">1</text>

            <text x="480" y="555" text-anchor="middle" class="text">This is a bit: one of two possible states</text>
          `
        },
        {
          title: "Step 2. One bulb can represent only 2 numbers",
          subtitle: "That is not much, we need more",
          scene: `
            <rect x="180" y="180" width="600" height="280" class="box-blue"/>
            <text x="480" y="215" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">1 bulb = 1 bit = 2 options</text>

            <use href="#bulb-off" x="290" y="250" width="120" height="156"/>
            <text x="350" y="430" text-anchor="middle" class="mono" font-weight="700" fill="#C30B0A">0</text>

            <text x="480" y="345" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">or</text>

            <use href="#bulb-on" x="550" y="250" width="120" height="156"/>
            <text x="610" y="430" text-anchor="middle" class="mono" font-weight="700" fill="#73B222">1</text>

            <text x="480" y="510" text-anchor="middle" class="text">Only two numbers: 0 and 1</text>
            <text x="480" y="540" text-anchor="middle" class="small">How do we write 2? 3? 100? 1 000 000? We need more bulbs</text>
          `
        },
        {
          title: "Step 3. Two bulbs: already 4 numbers",
          subtitle: "Each combination stands for its own number",
          scene: `
            <rect x="60" y="170" width="840" height="320" class="box-blue"/>
            <text x="480" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2 bulbs = 2 bits = 4 options</text>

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

            <text x="480" y="540" text-anchor="middle" class="text">Each bulb doubles the number of options</text>
            <text x="480" y="565" text-anchor="middle" class="small">2 → 4 → 8 → 16 → 32 → …</text>
          `
        },
        {
          title: "Step 4. 3 bulbs = 8 numbers, 4 = 16, and so on",
          subtitle: "Each added bulb doubles the count: we get powers of two",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">How many numbers N bulbs can represent</text>

            <rect x="100" y="190" width="180" height="80" class="box-blue"/>
            <text x="190" y="218" text-anchor="middle" class="small">1 bulb</text>
            <text x="190" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2¹ = 2 numbers</text>

            <rect x="300" y="190" width="180" height="80" class="box-blue"/>
            <text x="390" y="218" text-anchor="middle" class="small">2 bulbs</text>
            <text x="390" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2² = 4 numbers</text>

            <rect x="500" y="190" width="180" height="80" class="box-blue"/>
            <text x="590" y="218" text-anchor="middle" class="small">3 bulbs</text>
            <text x="590" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2³ = 8 numbers</text>

            <rect x="700" y="190" width="180" height="80" class="box-blue"/>
            <text x="790" y="218" text-anchor="middle" class="small">4 bulbs</text>
            <text x="790" y="252" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">2⁴ = 16 numbers</text>

            <rect x="100" y="300" width="180" height="80" class="box-yellow"/>
            <text x="190" y="328" text-anchor="middle" class="small">8 bulbs</text>
            <text x="190" y="362" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">2⁸ = 256</text>

            <rect x="300" y="300" width="180" height="80" class="box-yellow"/>
            <text x="390" y="328" text-anchor="middle" class="small">16 bulbs</text>
            <text x="390" y="362" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">2¹⁶ = 65 536</text>

            <rect x="500" y="300" width="180" height="80" class="box-green"/>
            <text x="590" y="328" text-anchor="middle" class="small">32 bulbs</text>
            <text x="590" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">~4 billion</text>

            <rect x="700" y="300" width="180" height="80" class="box-green"/>
            <text x="790" y="328" text-anchor="middle" class="small">64 bulbs</text>
            <text x="790" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">~10¹⁹</text>

            <rect x="180" y="420" width="600" height="120" class="box-yellow"/>
            <text x="480" y="455" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">8 bits got a special name: a byte</text>
            <text x="480" y="485" text-anchor="middle" class="small">1 byte = 8 bits = a number from 0 to 255</text>
            <text x="480" y="510" text-anchor="middle" class="small">that is enough for one letter or one shade of color</text>
          `
        },
        {
          title: "Step 5. How to read a number from bulbs",
          subtitle: "Each position is a power of two. Add up the ones that are on",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Example: 8 bulbs show the number 53</text>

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

            <text x="480" y="430" text-anchor="middle" class="text">we add only the positions where the bulb is on:</text>
            <text x="480" y="465" text-anchor="middle" class="mono" font-size="20" fill="#C29E08" font-weight="700">32 + 16 + 4 + 1 = 53</text>

            <rect x="280" y="490" width="400" height="60" class="box-green"/>
            <text x="480" y="528" text-anchor="middle" class="text" font-weight="700" fill="#73B222">00110101₂ = 53₁₀</text>
          `
        },
        {
          title: "Step 6. We do the same thing in the decimal system every day",
          subtitle: "In the usual system, positions are powers of ten; in a computer, powers of two",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">The number 305 in the familiar decimal system</text>

            <rect x="200" y="200" width="180" height="100" class="box-yellow"/>
            <text x="290" y="235" text-anchor="middle" class="text">hundreds</text>
            <text x="290" y="270" text-anchor="middle" class="mono" font-size="32" font-weight="800" fill="#C29E08">3</text>
            <text x="290" y="293" text-anchor="middle" class="small">× 100</text>

            <rect x="390" y="200" width="180" height="100" class="box-yellow"/>
            <text x="480" y="235" text-anchor="middle" class="text">tens</text>
            <text x="480" y="270" text-anchor="middle" class="mono" font-size="32" font-weight="800" fill="#C29E08">0</text>
            <text x="480" y="293" text-anchor="middle" class="small">× 10</text>

            <rect x="580" y="200" width="180" height="100" class="box-yellow"/>
            <text x="670" y="235" text-anchor="middle" class="text">ones</text>
            <text x="670" y="270" text-anchor="middle" class="mono" font-size="32" font-weight="800" fill="#C29E08">5</text>
            <text x="670" y="293" text-anchor="middle" class="small">× 1</text>

            <text x="480" y="345" text-anchor="middle" class="mono" font-size="18" fill="#C29E08">300 + 0 + 5 = 305</text>

            <text x="480" y="410" text-anchor="middle" class="text">A bulb has 2 states, and we have 10 fingers,</text>
            <text x="480" y="435" text-anchor="middle" class="text">so a computer counts in twos and people count in tens</text>

            <text x="480" y="495" text-anchor="middle" class="small">decimal: 10⁰=1, 10¹=10, 10²=100, 10³=1000…</text>
            <text x="480" y="520" text-anchor="middle" class="small">binary:  2⁰=1, 2¹=2,  2²=4,  2³=8,  2⁴=16…</text>
          `
        },
        {
          title: "Step 7. Any number can be written with bulbs",
          subtitle: "This is how a computer stores, sends, and processes any number",
          scene: `
            <rect x="80" y="170" width="800" height="120" class="box-yellow"/>
            <text x="100" y="200" class="small" fill="#C29E08">examples: a byte = 8 bits</text>

            <text x="100" y="235" class="mono">7</text>
            <text x="180" y="235" class="mono" fill="#C29E08">= 00000111₂</text>
            <text x="350" y="235" class="small" fill="#5E5850">(4 + 2 + 1)</text>

            <text x="100" y="265" class="mono">42</text>
            <text x="180" y="265" class="mono" fill="#C29E08">= 00101010₂</text>
            <text x="350" y="265" class="small" fill="#5E5850">(32 + 8 + 2)</text>

            <text x="510" y="235" class="mono">128</text>
            <text x="610" y="235" class="mono" fill="#C29E08">= 10000000₂</text>
            <text x="780" y="235" class="small" fill="#5E5850">(only 128)</text>

            <text x="510" y="265" class="mono">255</text>
            <text x="610" y="265" class="mono" fill="#C29E08">= 11111111₂</text>
            <text x="780" y="265" class="small" fill="#5E5850">(all eight)</text>

            <rect x="80" y="320" width="800" height="220" class="box-green"/>
            <text x="480" y="355" text-anchor="middle" class="text" font-weight="700" fill="#73B222">The main idea</text>
            <text x="480" y="390" text-anchor="middle" class="small">Every transistor inside the CPU and RAM works as one “light bulb”</text>
            <text x="480" y="415" text-anchor="middle" class="small">A group of transistors stores a number in binary form</text>
            <text x="480" y="450" text-anchor="middle" class="small">The CPU can add, compare, and move these numbers</text>
            <text x="480" y="490" text-anchor="middle" class="text" font-weight="700">What is left is to learn to encode data as numbers:</text>
            <text x="480" y="515" text-anchor="middle" class="small">text, pictures, and sound must turn into numbers</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("bin-title").textContent = step.title;
        $("bin-subtitle").textContent = step.subtitle;
        $("bin-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("bin-scene").innerHTML = step.scene;
        $("bin-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("bin-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

Now we can store numbers. But a computer shows letters, pictures, and video. How do they turn into numbers?

---

## Part 6. How text and pictures are encoded

<strong>Any data can be turned into numbers</strong> if we agree on the rules in advance. This is called encoding.

We assign the number 65 to the letter <code>A</code>, 66 to the letter <code>B</code>, and so on through the alphabet. The color red is written with three numbers: 255 for red, 0 for green, 0 for blue. Each pixel takes three numbers, and a picture consists of millions of pixels. A computer already knows how to store numbers.

<figure class="embedded-interactive" id="section-viz-enc">
  <div class="interactive-meta">Interactive 6</div>
  <h3>How text and pictures are encoded</h3>
  <p class="interactive-desc">8 steps: the problem (the CPU understands only numbers) → letter = number → ASCII table → “Hi!” in bits → picture = grid of pixels → pixel = RGB → photo = a huge list of numbers → sound, video, and programs are numbers too</p>
  <div class="interactive-svg-wrap">
<svg id="viz-enc" viewBox="0 0 960 680" width="100%" role="img" aria-label="Encoding text and images">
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
    <text id="enc-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. The problem: the CPU understands only numbers",
          subtitle: "But we want to store letters, pictures, music. What do we do?",
          scene: `
            <rect x="60" y="200" width="380" height="240" class="box-blue"/>
            <text x="250" y="240" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">What a person wants</text>

            <rect x="120" y="270" width="240" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="240" y="295" text-anchor="middle" class="text">“Hello, world!”</text>

            <rect x="120" y="320" width="240" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="240" y="345" text-anchor="middle" class="small">a cat photo</text>

            <rect x="120" y="370" width="240" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="240" y="395" text-anchor="middle" class="small">a favorite song</text>

            <text x="480" y="335" text-anchor="middle" font-size="40" font-weight="800" fill="#C30B0A">≠</text>

            <rect x="520" y="200" width="380" height="240" class="box-yellow"/>
            <text x="710" y="240" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">What the CPU understands</text>

            <text x="710" y="295" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="710" y="320" text-anchor="middle" class="mono">11010010 00010100</text>
            <text x="710" y="345" text-anchor="middle" class="mono">01010111 11000011</text>
            <text x="710" y="380" text-anchor="middle" class="small">only numbers in binary form</text>

            <text x="480" y="495" text-anchor="middle" class="text">The solution: agree on which number stands for “A”, which for “B”, which for the color red…</text>
            <text x="480" y="525" text-anchor="middle" class="small">This is encoding</text>
          `
        },
        {
          title: "Step 2. Letters: each gets its own number",
          subtitle: "The simplest way: number the alphabet and store those numbers",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-yellow"/>
            <text x="480" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">The simplest idea: a lookup table</text>

            <line x1="220" y1="230" x2="740" y2="230" stroke="#e0e0e0" stroke-width="1"/>

            <text x="280" y="265" class="text" font-weight="700">letter</text>
            <text x="500" y="265" text-anchor="middle" class="text" font-weight="700">→</text>
            <text x="640" y="265" text-anchor="middle" class="text" font-weight="700">number</text>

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

            <text x="280" y="475" class="mono" font-size="20">space</text>
            <text x="500" y="475" text-anchor="middle" class="text">→</text>
            <text x="640" y="475" text-anchor="middle" class="mono" fill="#C29E08">32</text>

            <text x="280" y="505" class="mono" font-size="20">1</text>
            <text x="500" y="505" text-anchor="middle" class="text">→</text>
            <text x="640" y="505" text-anchor="middle" class="mono" fill="#C29E08">49</text>

            <text x="480" y="585" text-anchor="middle" class="text">This table has existed since 1963 and is called ASCII</text>
          `
        },
        {
          title: "Step 3. ASCII: the standard character table",
          subtitle: "One byte (a number from 0 to 255) encodes one character: letters, digits, signs",
          scene: `
            <rect x="60" y="160" width="840" height="320" class="box-yellow"/>
            <text x="80" y="190" class="text" font-size="16" font-weight="700" fill="#C29E08">ASCII (American Standard Code for Information Interchange)</text>

            <text x="100" y="225" class="text" font-weight="700">0–31</text>
            <rect x="180" y="210" width="700" height="30" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="4"/>
            <text x="200" y="230" class="small">control codes (line feed, tab, end of file…)</text>

            <text x="100" y="265" class="text" font-weight="700">32–47</text>
            <rect x="180" y="250" width="700" height="30" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="4"/>
            <text x="200" y="270" class="mono">space  !  "  #  $  %  &amp;  '  (  )  *  +  ,  -  .  /</text>

            <text x="100" y="305" class="text" font-weight="700">48–57</text>
            <rect x="180" y="290" width="700" height="30" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="200" y="310" class="mono">digits:  0  1  2  3  4  5  6  7  8  9</text>

            <text x="100" y="345" class="text" font-weight="700">65–90</text>
            <rect x="180" y="330" width="700" height="30" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="200" y="350" class="mono">uppercase:  A  B  C  D  E  F  G  H … X  Y  Z</text>

            <text x="100" y="385" class="text" font-weight="700">97–122</text>
            <rect x="180" y="370" width="700" height="30" fill="#F0FAF0" stroke="#73B222" stroke-width="1" rx="4"/>
            <text x="200" y="390" class="mono">lowercase:  a  b  c  d  e  f  g  h … x  y  z</text>

            <text x="100" y="425" class="text" font-weight="700">the rest</text>
            <rect x="180" y="410" width="700" height="30" fill="#ffffff" stroke="#C29E08" stroke-width="1" rx="4"/>
            <text x="200" y="430" class="small">punctuation, brackets, special characters</text>

            <rect x="180" y="500" width="600" height="80" class="box-blue"/>
            <text x="480" y="530" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">128 characters in total were enough for English</text>
            <text x="480" y="555" text-anchor="middle" class="small">For Russian, Chinese, and emoji, Unicode came later (millions of characters)</text>
          `
        },
        {
          title: "Step 4. Turning “Hi!” into bits",
          subtitle: "Each letter → its ASCII code → that code in binary",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Encoding the string “Hi!”</text>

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

            <text x="220" y="415" text-anchor="middle" class="text">↓ to bits</text>
            <text x="480" y="415" text-anchor="middle" class="text">↓ to bits</text>
            <text x="740" y="415" text-anchor="middle" class="text">↓ to bits</text>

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

            <text x="480" y="555" text-anchor="middle" class="text">“Hi!” takes 3 bytes = 24 bits in the computer's memory</text>
          `
        },
        {
          title: "Step 5. A picture is made of a grid of pixels",
          subtitle: "Zoom in on any photo and you will see little squares. Each square is a pixel",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Up close, a picture looks like a grid of colored dots</text>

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

            <text x="480" y="475" text-anchor="middle" class="text">This “emoji”: 6×4 = 24 pixels</text>
            <text x="480" y="510" text-anchor="middle" class="small">An ordinary phone photo has millions of pixels</text>
            <text x="480" y="540" text-anchor="middle" class="text">If we can store one pixel, we can store any picture</text>
          `
        },
        {
          title: "Step 6. Each pixel: three numbers (RGB)",
          subtitle: "Any color is a mix of red, green, and blue, each from 0 to 255",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">One pixel = three bytes = three numbers</text>

            <rect x="160" y="190" width="160" height="160" fill="#C30B0A" stroke="#5E5850" stroke-width="1"/>
            <text x="240" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">red</text>
            <text x="240" y="395" text-anchor="middle" class="mono">R = 255</text>
            <text x="240" y="415" text-anchor="middle" class="mono">G = 0</text>
            <text x="240" y="435" text-anchor="middle" class="mono">B = 0</text>

            <rect x="400" y="190" width="160" height="160" fill="#73B222" stroke="#5E5850" stroke-width="1"/>
            <text x="480" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">green</text>
            <text x="480" y="395" text-anchor="middle" class="mono">R = 0</text>
            <text x="480" y="415" text-anchor="middle" class="mono">G = 255</text>
            <text x="480" y="435" text-anchor="middle" class="mono">B = 0</text>

            <rect x="640" y="190" width="160" height="160" fill="#3576C0" stroke="#5E5850" stroke-width="1"/>
            <text x="720" y="370" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">blue</text>
            <text x="720" y="395" text-anchor="middle" class="mono">R = 0</text>
            <text x="720" y="415" text-anchor="middle" class="mono">G = 0</text>
            <text x="720" y="435" text-anchor="middle" class="mono">B = 255</text>

            <rect x="280" y="475" width="400" height="100" class="box-yellow"/>
            <text x="480" y="505" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">The color orange:</text>
            <text x="480" y="535" text-anchor="middle" class="mono">R=255  G=140  B=0</text>
            <text x="480" y="560" text-anchor="middle" class="small">255·255·255 = 16 million possible colors</text>
          `
        },
        {
          title: "Step 7. A photo = a huge list of numbers",
          subtitle: "A 4000×3000 pixel photo: 4000 × 3000 × 3 = 36 million numbers",
          scene: `
            <rect x="80" y="160" width="320" height="240" class="box-blue"/>
            <text x="240" y="190" text-anchor="middle" class="small" fill="#3576C0">photo</text>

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

            <text x="240" y="385" text-anchor="middle" class="small">a cat, 7×4 pixels</text>

            <line x1="410" y1="280" x2="450" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#enc-arrowGray)"/>

            <rect x="460" y="160" width="440" height="240" class="box-yellow"/>
            <text x="680" y="190" text-anchor="middle" class="small" fill="#C29E08">in the computer's memory</text>

            <text x="480" y="220" class="mono" font-size="11">pixel (0,0): 255, 179,  71</text>
            <text x="480" y="240" class="mono" font-size="11">pixel (1,0): 255, 213, 128</text>
            <text x="480" y="260" class="mono" font-size="11">pixel (2,0):  91,  58,  41</text>
            <text x="480" y="280" class="mono" font-size="11">pixel (3,0):  58,  37,  23</text>
            <text x="480" y="300" class="mono" font-size="11">pixel (4,0):  91,  58,  41</text>
            <text x="480" y="320" class="mono" font-size="11">pixel (5,0): 255, 213, 128</text>
            <text x="480" y="340" class="mono" font-size="11">pixel (6,0): 255, 179,  71</text>
            <text x="480" y="360" class="mono" font-size="11">pixel (0,1): 255, 213, 128</text>
            <text x="480" y="380" class="mono" font-size="11">… 21 more lines for the remaining pixels</text>

            <rect x="180" y="430" width="600" height="120" class="box-green"/>
            <text x="480" y="465" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Real sizes</text>
            <text x="480" y="495" text-anchor="middle" class="small">An iPhone photo (4032 × 3024) = ~36 million numbers = ~36 MB</text>
            <text x="480" y="520" text-anchor="middle" class="small">That is why photos are compressed: JPEG, HEIC, and PNG store fewer numbers</text>
          `
        },
        {
          title: "Step 8. Sound, video, and programs are numbers too",
          subtitle: "Any data on a computer is stored as a long sequence of numbers",
          scene: `
            <rect x="60" y="170" width="200" height="160" class="box-blue"/>
            <text x="160" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Text</text>
            <text x="160" y="240" text-anchor="middle" class="small">each character →</text>
            <text x="160" y="260" text-anchor="middle" class="small">an ASCII/Unicode number</text>
            <text x="160" y="295" text-anchor="middle" class="mono" fill="#C29E08">72  105  33</text>

            <rect x="280" y="170" width="200" height="160" class="box-blue"/>
            <text x="380" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Picture</text>
            <text x="380" y="240" text-anchor="middle" class="small">each pixel →</text>
            <text x="380" y="260" text-anchor="middle" class="small">three RGB numbers</text>
            <text x="380" y="295" text-anchor="middle" class="mono" fill="#C29E08">255  140  0</text>

            <rect x="500" y="170" width="200" height="160" class="box-blue"/>
            <text x="600" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Sound</text>
            <text x="600" y="240" text-anchor="middle" class="small">44 100 times a second →</text>
            <text x="600" y="260" text-anchor="middle" class="small">volume as a number</text>
            <text x="600" y="295" text-anchor="middle" class="mono" fill="#C29E08">−12  +7  +22</text>

            <rect x="720" y="170" width="200" height="160" class="box-blue"/>
            <text x="820" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Video</text>
            <text x="820" y="240" text-anchor="middle" class="small">30 pictures a second</text>
            <text x="820" y="260" text-anchor="middle" class="small">+ sound</text>
            <text x="820" y="295" text-anchor="middle" class="small">= a lot of numbers</text>

            <rect x="60" y="350" width="440" height="160" class="box-yellow"/>
            <text x="280" y="385" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Program</text>
            <text x="280" y="420" text-anchor="middle" class="small">each CPU instruction</text>
            <text x="280" y="442" text-anchor="middle" class="small">is also a number (opcode)</text>
            <text x="280" y="478" text-anchor="middle" class="mono" fill="#C29E08">10110000  01100001</text>

            <rect x="520" y="350" width="380" height="160" class="box-green"/>
            <text x="710" y="385" text-anchor="middle" class="text" font-weight="700" fill="#73B222">The main idea</text>
            <text x="710" y="420" text-anchor="middle" class="small">inside a computer there is no text,</text>
            <text x="710" y="442" text-anchor="middle" class="small">no pictures, no songs</text>
            <text x="710" y="478" text-anchor="middle" class="text" font-weight="700" fill="#73B222">only numbers in binary form</text>

            <text x="480" y="585" text-anchor="middle" class="text">And numbers are stored as combinations of bulbs that are on or off</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("enc-title").textContent = step.title;
        $("enc-subtitle").textContent = step.subtitle;
        $("enc-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("enc-scene").innerHTML = step.scene;
        $("enc-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("enc-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

Now we can put the whole picture together. <strong>Everything in a computer is stored as numbers.</strong> The text you are reading, the photos in your gallery, the song in your headphones, even the program that shows all of this: inside, it is a long chain of zeros and ones. Zeros and ones are like light bulbs that are on or off. Transistors play the role of the bulbs. And transistors control the electrons running through the wire.

This is how the data on the screen is connected to the electrons in the wires.

---

## Part 7. From a transistor to a whole processor

We have transistors and gates. How do we build a whole processor out of them?

Layer by layer. Each level is built from the elements of the level below. Transistors → gates → adders and flip-flops → ALU and registers → CPU.

<figure class="embedded-interactive" id="section-viz-tr3">
  <div class="interactive-meta">Interactive 7</div>
  <h3>From a transistor to a whole processor</h3>
  <p class="interactive-desc">7 steps: ladder of abstractions → the adder becomes an ALU → the flip-flop becomes a register → a CU made of gates → the whole CPU assembled → Moore's law → the big picture</p>
  <div class="interactive-svg-wrap">
<svg id="viz-tr3" viewBox="0 0 960 680" width="100%" role="img" aria-label="How a CPU is built from transistors">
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
    <text id="tr3-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. The ladder of abstractions from bottom to top",
          subtitle: "Each level is built from the previous one",
          scene: `
            <rect x="280" y="160" width="400" height="60" class="box-green"/>
            <text x="480" y="197" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Processor (CPU)</text>

            <line x1="480" y1="220" x2="480" y2="245" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,235 485,235 480,250" fill="#5E5850"/>

            <rect x="280" y="250" width="400" height="60" class="box-yellow"/>
            <text x="480" y="287" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Blocks: ALU, registers, CU</text>

            <line x1="480" y1="310" x2="480" y2="335" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,325 485,325 480,340" fill="#5E5850"/>

            <rect x="280" y="340" width="400" height="60" class="box-yellow"/>
            <text x="480" y="377" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Adder, flip-flop, multiplexer</text>

            <line x1="480" y1="400" x2="480" y2="425" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,415 485,415 480,430" fill="#5E5850"/>

            <rect x="280" y="430" width="400" height="60" class="box-yellow"/>
            <text x="480" y="467" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Logic gates: NOT, AND, OR</text>

            <line x1="480" y1="490" x2="480" y2="515" stroke="#5E5850" stroke-width="2"/>
            <polygon points="475,505 485,505 480,520" fill="#5E5850"/>

            <rect x="280" y="520" width="400" height="60" class="box-blue"/>
            <text x="480" y="557" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Transistor</text>

            <text x="80" y="200" class="small" fill="#5E5850">complex</text>
            <text x="80" y="557" class="small" fill="#5E5850">simple</text>
          `
        },
        {
          title: "Step 2. Adder → the whole ALU",
          subtitle: "Adders, subtractors, and comparators are joined into one arithmetic unit",
          scene: `
            <rect x="60" y="180" width="380" height="260" class="box-yellow"/>
            <text x="250" y="215" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">One adder</text>

            <rect x="120" y="250" width="260" height="80" class="box-yellow"/>
            <text x="250" y="295" text-anchor="middle" class="text">adds 2 numbers</text>

            <text x="250" y="380" text-anchor="middle" class="small">+ more for subtraction,</text>
            <text x="250" y="400" text-anchor="middle" class="small">multiplication, comparison, AND, OR…</text>

            <text x="480" y="320" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="520" y="180" width="380" height="260" class="box-green"/>
            <text x="710" y="215" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="710" y="238" text-anchor="middle" class="small">arithmetic logic unit</text>

            <rect x="555" y="255" width="140" height="40" class="box-green"/>
            <text x="625" y="280" text-anchor="middle" class="small">+ addition</text>
            <rect x="715" y="255" width="160" height="40" class="box-green"/>
            <text x="795" y="280" text-anchor="middle" class="small">− subtraction</text>

            <rect x="555" y="305" width="140" height="40" class="box-green"/>
            <text x="625" y="330" text-anchor="middle" class="small">× multiplication</text>
            <rect x="715" y="305" width="160" height="40" class="box-green"/>
            <text x="795" y="330" text-anchor="middle" class="small">= comparison</text>

            <rect x="555" y="355" width="140" height="40" class="box-green"/>
            <text x="625" y="380" text-anchor="middle" class="small">AND, OR</text>
            <rect x="715" y="355" width="160" height="40" class="box-green"/>
            <text x="795" y="380" text-anchor="middle" class="small">bit shifts</text>

            <text x="480" y="510" text-anchor="middle" class="text">An ALU that can calculate takes ~10 000 transistors</text>
          `
        },
        {
          title: "Step 3. Flip-flop → memory cell → register",
          subtitle: "A combination of gates that remembers one bit already works as memory",
          scene: `
            <rect x="60" y="170" width="280" height="280" class="box-yellow"/>
            <text x="200" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Flip-flop</text>
            <text x="200" y="227" text-anchor="middle" class="small">~6 transistors</text>

            <rect x="100" y="260" width="200" height="120" class="box-yellow"/>
            <text x="200" y="305" text-anchor="middle" class="text">remembers</text>
            <text x="200" y="340" text-anchor="middle" class="text" font-size="32" font-weight="800" fill="#C29E08">0 or 1</text>

            <text x="200" y="420" text-anchor="middle" class="small">1 bit of memory</text>

            <text x="370" y="320" text-anchor="middle" font-size="28" font-weight="800" fill="#5E5850">→</text>

            <rect x="400" y="170" width="220" height="280" class="box-blue"/>
            <text x="510" y="205" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Byte = 8 bits</text>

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

            <text x="510" y="365" text-anchor="middle" class="small">8 flip-flops in a row</text>
            <text x="510" y="395" text-anchor="middle" class="small">= a number from 0 to 255</text>

            <text x="650" y="320" text-anchor="middle" font-size="28" font-weight="800" fill="#5E5850">→</text>

            <rect x="680" y="170" width="220" height="280" class="box-green"/>
            <text x="790" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Register</text>
            <text x="790" y="227" text-anchor="middle" class="small">32 or 64 bits</text>

            <rect x="710" y="245" width="160" height="40" fill="#ffffff" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="725" y="272" class="mono">EAX:</text>
            <text x="855" y="272" text-anchor="end" class="mono">12</text>

            <rect x="710" y="290" width="160" height="40" fill="#ffffff" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="725" y="317" class="mono">EBX:</text>
            <text x="855" y="317" text-anchor="end" class="mono">5</text>

            <rect x="710" y="335" width="160" height="40" fill="#ffffff" stroke="#73B222" stroke-width="1" rx="6"/>
            <text x="725" y="362" class="mono">IP:</text>
            <text x="855" y="362" text-anchor="end" class="mono">0xF1</text>

            <text x="480" y="510" text-anchor="middle" class="small">CPU registers: very fast memory made of flip-flops</text>
          `
        },
        {
          title: "Step 4. The CU is made of gates too",
          subtitle: "The Control Unit decodes instructions: it is a large logic circuit",
          scene: `
            <rect x="60" y="170" width="380" height="280" class="box-yellow"/>
            <text x="250" y="205" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">CU input</text>

            <rect x="100" y="230" width="300" height="50" class="box-yellow"/>
            <text x="250" y="262" text-anchor="middle" class="mono">10110000 01100001</text>

            <text x="250" y="305" text-anchor="middle" class="small">instruction bits from memory</text>

            <rect x="100" y="325" width="300" height="100" class="box-yellow"/>
            <text x="250" y="358" text-anchor="middle" class="small">tens of thousands of gates</text>
            <text x="250" y="380" text-anchor="middle" class="small">recognize “the MOV command”</text>
            <text x="250" y="402" text-anchor="middle" class="small">“register EAX”, “value 7”</text>

            <text x="480" y="320" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="520" y="170" width="380" height="280" class="box-green"/>
            <text x="710" y="205" text-anchor="middle" class="text" font-weight="700" fill="#73B222">CU output: control signals</text>

            <rect x="540" y="225" width="340" height="40" class="box-green"/>
            <text x="710" y="252" text-anchor="middle" class="small">“ALU, add”</text>

            <rect x="540" y="275" width="340" height="40" class="box-green"/>
            <text x="710" y="302" text-anchor="middle" class="small">“register EAX, take the result”</text>

            <rect x="540" y="325" width="340" height="40" class="box-green"/>
            <text x="710" y="352" text-anchor="middle" class="small">“IP, increase by 1”</text>

            <rect x="540" y="375" width="340" height="40" class="box-green"/>
            <text x="710" y="402" text-anchor="middle" class="small">“RAM, read at address…”</text>

            <text x="480" y="510" text-anchor="middle" class="text">The CU: a huge logic circuit that turns bits into commands for the other blocks</text>
          `
        },
        {
          title: "Step 5. Assembling the whole processor",
          subtitle: "ALU + registers + CU + buses = CPU. And all of it is built from transistors",
          scene: `
            <rect x="60" y="140" width="840" height="420" class="box-blue"/>
            <text x="80" y="170" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="100" y="200" width="240" height="100" class="box-green"/>
            <text x="220" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="220" y="270" text-anchor="middle" class="small">~10 000 transistors</text>

            <rect x="360" y="200" width="240" height="100" class="box-green"/>
            <text x="480" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Registers</text>
            <text x="480" y="270" text-anchor="middle" class="small">~1 000 transistors</text>

            <rect x="620" y="200" width="240" height="100" class="box-green"/>
            <text x="740" y="240" text-anchor="middle" class="text" font-weight="700" fill="#73B222">CU</text>
            <text x="740" y="270" text-anchor="middle" class="small">~50 000 transistors</text>

            <line x1="220" y1="300" x2="220" y2="340" stroke="#5E5850" stroke-width="2"/>
            <line x1="480" y1="300" x2="480" y2="340" stroke="#5E5850" stroke-width="2"/>
            <line x1="740" y1="300" x2="740" y2="340" stroke="#5E5850" stroke-width="2"/>
            <line x1="220" y1="340" x2="740" y2="340" stroke="#5E5850" stroke-width="2"/>

            <rect x="280" y="360" width="400" height="80" class="box-yellow"/>
            <text x="480" y="395" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Buses: wires between blocks</text>
            <text x="480" y="420" text-anchor="middle" class="small">the blocks exchange data over them</text>

            <rect x="180" y="470" width="600" height="70" class="box-blue"/>
            <text x="480" y="505" text-anchor="middle" class="small">+ caches, memory controllers, decoders…</text>
            <text x="480" y="525" text-anchor="middle" class="small">billions of transistors in total on one chip</text>

            <text x="480" y="595" text-anchor="middle" class="text" font-weight="700">All these blocks are built from the same three gates</text>
          `
        },
        {
          title: "Step 6. Moore's law: why everything got faster",
          subtitle: "Every ~2 years the number of transistors on a chip doubles",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">Transistors in one CPU (by year)</text>

            <line x1="100" y1="510" x2="900" y2="510" stroke="#5E5850" stroke-width="1.5"/>
            <line x1="100" y1="200" x2="100" y2="510" stroke="#5E5850" stroke-width="1.5"/>

            <text x="120" y="195" class="small" fill="#5E5850">28B</text>
            <text x="120" y="290" class="small" fill="#5E5850">1B</text>
            <text x="120" y="390" class="small" fill="#5E5850">42M</text>
            <text x="120" y="450" class="small" fill="#5E5850">3.1M</text>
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

            <text x="700" y="240" class="small" fill="#C29E08">exponential</text>

            <text x="480" y="615" text-anchor="middle" class="small">12 000 000 times more in 50 years</text>
          `
        },
        {
          title: "Step 7. The big picture",
          subtitle: "When you run a program, billions of transistors open and close doors for current",
          scene: `
            <rect x="60" y="140" width="200" height="80" class="box-blue"/>
            <text x="160" y="178" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Program</text>
            <text x="160" y="203" text-anchor="middle" class="mono">a + b</text>

            <line x1="265" y1="180" x2="305" y2="180" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="310" y="140" width="200" height="80" class="box-yellow"/>
            <text x="410" y="178" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Machine code</text>
            <text x="410" y="203" text-anchor="middle" class="mono">ADD EAX,EBX</text>

            <line x1="515" y1="180" x2="555" y2="180" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="560" y="140" width="200" height="80" class="box-yellow"/>
            <text x="660" y="178" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">The CU decodes</text>
            <text x="660" y="203" text-anchor="middle" class="small">“add”</text>

            <line x1="765" y1="180" x2="800" y2="180" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="800" y="140" width="120" height="80" class="box-green"/>
            <text x="860" y="178" text-anchor="middle" class="text" font-weight="700" fill="#73B222">ALU</text>
            <text x="860" y="203" text-anchor="middle" class="small">adder</text>

            <line x1="860" y1="225" x2="860" y2="265" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="180" y="270" width="600" height="120" class="box-yellow"/>
            <text x="480" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Adder = AND and XOR gates</text>
            <text x="480" y="335" text-anchor="middle" class="small">that work on zeros and ones</text>
            <text x="480" y="365" text-anchor="middle" class="small">where “1” = current, “0” = no current</text>

            <line x1="480" y1="395" x2="480" y2="430" stroke="#5E5850" stroke-width="2" marker-end="url(#tr3-arrowGray)"/>

            <rect x="180" y="435" width="600" height="120" class="box-blue"/>
            <text x="480" y="470" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Gates = transistors</text>
            <text x="480" y="500" text-anchor="middle" class="small">microscopic switches that let through</text>
            <text x="480" y="525" text-anchor="middle" class="small">or stop the flow of electrons</text>

            <text x="480" y="600" text-anchor="middle" class="text" font-weight="700">Program = a flow of electrons</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("tr3-title").textContent = step.title;
        $("tr3-subtitle").textContent = step.subtitle;
        $("tr3-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("tr3-scene").innerHTML = step.scene;
        $("tr3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("tr3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

By Moore's law, the number of transistors on a chip doubles about every two years. In fifty years the number of transistors in one processor grew twelve million times. That is why the computer in your pocket is more powerful than the one that sent people to the Moon.

Now we have a processor. By itself it does nothing: it needs programs. Where do they come from?

---

## Part 8. How the whole computer works

Before we move on to programming, let's look at the whole system. A computer consists of a CPU, memory (RAM, ROM), a disk, and input/output devices, and they all work together.

<figure class="embedded-interactive" id="section-viz-arch">
  <div class="interactive-meta">Interactive 8</div>
  <h3>Architecture: Hardware, Software, and the Driver</h3>
  <p class="interactive-desc">6 steps: hardware vs software → what hardware consists of → what the OS consists of → the driver as a translator → programs on top of the OS → the layered model</p>
  <div class="interactive-svg-wrap">
<svg id="viz-arch" viewBox="0 0 960 680" width="100%" role="img" aria-label="Computer architecture: Hardware, Software, Driver, Program">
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
    <text id="a-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. Two worlds",
          subtitle: "Any computer consists of hardware and programs",
          scene: `
            <rect x="100" y="220" width="320" height="180" class="box-blue"/>
            <text x="260" y="300" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">Computer</text>
            <text x="260" y="333" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">(physical parts)</text>
            <text x="260" y="430" text-anchor="middle" class="small">Hardware</text>

            <text x="480" y="325" text-anchor="middle" font-size="44" font-weight="800" fill="#5E5850">+</text>

            <rect x="540" y="220" width="320" height="180" class="box-yellow"/>
            <text x="700" y="300" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#C29E08">Operating</text>
            <text x="700" y="333" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#C29E08">system</text>
            <text x="700" y="430" text-anchor="middle" class="small">Software</text>

            <text x="480" y="510" text-anchor="middle" class="text">You can touch hardware, you cannot touch software</text>
          `
        },
        {
          title: "Step 2. Hardware: the physical parts",
          subtitle: "Physical components: processor, memory, disks, devices",
          scene: `
            <rect x="180" y="170" width="600" height="340" class="box-blue"/>
            <text x="200" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">Hardware</text>

            <rect x="220" y="225" width="170" height="100" class="box-blue"/>
            <text x="305" y="270" text-anchor="middle" class="text" font-weight="700">CPU</text>
            <text x="305" y="296" text-anchor="middle" class="small">processor</text>

            <rect x="395" y="225" width="170" height="100" class="box-blue"/>
            <text x="480" y="270" text-anchor="middle" class="text" font-weight="700">RAM</text>
            <text x="480" y="296" text-anchor="middle" class="small">random-access memory</text>

            <rect x="570" y="225" width="170" height="100" class="box-blue"/>
            <text x="655" y="270" text-anchor="middle" class="text" font-weight="700">ROM</text>
            <text x="655" y="296" text-anchor="middle" class="small">read-only memory</text>

            <rect x="220" y="350" width="350" height="120" class="box-blue"/>
            <text x="395" y="395" text-anchor="middle" class="text" font-weight="700">Input/output devices</text>
            <text x="395" y="425" text-anchor="middle" class="small">keyboard · mouse · screen · printer</text>

            <rect x="575" y="350" width="165" height="120" class="box-blue"/>
            <text x="657" y="395" text-anchor="middle" class="text" font-weight="700">Disk</text>
            <text x="657" y="425" text-anchor="middle" class="small">HDD / SSD</text>

            <text x="480" y="550" text-anchor="middle" class="small">Everything inside the case (and connected to it)</text>
          `
        },
        {
          title: "Step 3. Software: programs",
          subtitle: "The main program of a computer is called the operating system",
          scene: `
            <rect x="180" y="170" width="600" height="320" class="box-yellow"/>
            <text x="200" y="200" class="text" font-size="18" font-weight="700" fill="#C29E08">Operating system</text>

            <rect x="220" y="230" width="240" height="100" class="box-yellow"/>
            <text x="340" y="275" text-anchor="middle" class="text">Manages memory</text>
            <text x="340" y="300" text-anchor="middle" class="small">divides RAM between programs</text>

            <rect x="500" y="230" width="240" height="100" class="box-yellow"/>
            <text x="620" y="275" text-anchor="middle" class="text">Runs programs</text>
            <text x="620" y="300" text-anchor="middle" class="small">creates and ends processes</text>

            <rect x="220" y="350" width="240" height="100" class="box-yellow"/>
            <text x="340" y="395" text-anchor="middle" class="text">Works with files</text>
            <text x="340" y="420" text-anchor="middle" class="small">reads and writes to disk</text>

            <rect x="500" y="350" width="240" height="100" class="box-yellow"/>
            <text x="620" y="395" text-anchor="middle" class="text">Talks to the hardware</text>
            <text x="620" y="420" text-anchor="middle" class="small">through drivers</text>

            <text x="480" y="530" text-anchor="middle" class="small">Examples: Windows · macOS · Linux · Android · iOS</text>
          `
        },
        {
          title: "Step 4. The driver as a translator",
          subtitle: "The OS does not talk to the hardware directly: it needs a driver",
          scene: `
            <rect x="60" y="240" width="220" height="160" class="box-blue"/>
            <text x="170" y="305" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Computer</text>
            <text x="170" y="330" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">(physical parts)</text>
            <text x="170" y="425" text-anchor="middle" class="small">Hardware</text>

            <rect x="370" y="240" width="220" height="160" class="box-red"/>
            <text x="480" y="328" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Driver</text>
            <text x="480" y="425" text-anchor="middle" class="small">Software</text>

            <rect x="680" y="240" width="220" height="160" class="box-yellow"/>
            <text x="790" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Operating</text>
            <text x="790" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">system</text>
            <text x="790" y="425" text-anchor="middle" class="small">Software</text>

            <line x1="280" y1="310" x2="370" y2="310" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="370" y1="335" x2="280" y2="335" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>

            <line x1="590" y1="310" x2="680" y2="310" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="680" y1="335" x2="590" y2="335" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>

            <text x="480" y="495" text-anchor="middle" class="text">The driver translates OS commands into signals for the hardware</text>
            <text x="480" y="520" text-anchor="middle" class="small">Every device has its own driver</text>
          `
        },
        {
          title: "Step 5. Programs on top of the OS",
          subtitle: "Browsers, games, editors: they all run inside the OS",
          scene: `
            <rect x="40" y="300" width="180" height="130" class="box-blue"/>
            <text x="130" y="360" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Hardware</text>
            <text x="130" y="455" text-anchor="middle" class="small">Hardware</text>

            <rect x="250" y="300" width="170" height="130" class="box-red"/>
            <text x="335" y="365" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Driver</text>

            <rect x="450" y="300" width="180" height="130" class="box-yellow"/>
            <text x="540" y="365" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">OS</text>

            <rect x="660" y="300" width="240" height="130" class="box-green"/>
            <text x="780" y="360" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Program</text>
            <text x="780" y="385" text-anchor="middle" class="small">browser · game · IDE</text>

            <line x1="220" y1="365" x2="250" y2="365" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="420" y1="365" x2="450" y2="365" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>
            <line x1="660" y1="365" x2="630" y2="365" stroke="#5E5850" stroke-width="2" marker-end="url(#a-arrowGray)"/>

            <text x="480" y="510" text-anchor="middle" class="text">The program asks the OS → the OS asks the driver → the driver runs the hardware</text>
          `
        },
        {
          title: "Step 6. The layered model",
          subtitle: "Each layer relies on the one below it",
          scene: `
            <rect x="160" y="130" width="640" height="430" class="box-blue"/>
            <text x="180" y="160" class="small" fill="#3576C0">Hardware</text>

            <rect x="220" y="190" width="520" height="340" class="box-yellow"/>
            <text x="240" y="220" class="small" fill="#C29E08">Operating system</text>

            <rect x="310" y="260" width="340" height="240" class="box-green"/>
            <text x="330" y="290" class="small" fill="#73B222">Program</text>
            <text x="480" y="385" text-anchor="middle" class="text" font-weight="700">Your code</text>
            <text x="480" y="415" text-anchor="middle" class="small">runs inside the OS,</text>
            <text x="480" y="435" text-anchor="middle" class="small">which runs on the hardware</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("a-title").textContent = step.title;
        $("a-subtitle").textContent = step.subtitle;
        $("a-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("a-scene").innerHTML = step.scene;
        $("a-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("a-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

Inside a computer there are several key components, and each has its own job.

<figure class="embedded-interactive" id="section-viz-int">
  <div class="interactive-meta">Interactive 9</div>
  <h3>Inside the computer: CPU, RAM, ROM</h3>
  <p class="interactive-desc">7 steps: the ECM as a case → CPU → RAM → ROM → RAM vs ROM → I/O → how the CPU reads RAM</p>
  <div class="interactive-svg-wrap">
<svg id="viz-int" viewBox="0 0 960 680" width="100%" role="img" aria-label="The inside of a computer">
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
    <text id="i-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. A look inside the ECM",
          subtitle: "Several key components sit inside the case",
          scene: `
            <rect x="270" y="170" width="420" height="360" class="box-blue"/>
            <text x="295" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ECM</text>

            <rect x="320" y="225" width="320" height="70" fill="none" stroke="#cccccc" stroke-width="1.5" stroke-dasharray="5 4" rx="12"/>
            <text x="480" y="265" text-anchor="middle" class="small">? ? ?</text>

            <rect x="320" y="315" width="320" height="70" fill="none" stroke="#cccccc" stroke-width="1.5" stroke-dasharray="5 4" rx="12"/>
            <text x="480" y="355" text-anchor="middle" class="small">? ? ?</text>

            <rect x="320" y="405" width="320" height="70" fill="none" stroke="#cccccc" stroke-width="1.5" stroke-dasharray="5 4" rx="12"/>
            <text x="480" y="445" text-anchor="middle" class="small">? ? ?</text>

            <text x="480" y="560" text-anchor="middle" class="text">What exactly works inside?</text>
          `
        },
        {
          title: "Step 2. CPU: the processor",
          subtitle: "The brain of the computer: it reads instructions and executes them",
          scene: `
            <rect x="270" y="170" width="420" height="360" class="box-blue"/>
            <text x="295" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ECM</text>

            <rect x="320" y="225" width="320" height="100" class="box-blue"/>
            <text x="480" y="270" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#3576C0">CPU</text>
            <text x="480" y="298" text-anchor="middle" class="small">Processor</text>

            <text x="480" y="390" text-anchor="middle" class="text">Performs billions of operations per second</text>
            <text x="480" y="420" text-anchor="middle" class="small">addition, comparison, moving data…</text>
            <text x="480" y="475" text-anchor="middle" class="small">But the CPU has nowhere to keep data for long:</text>
            <text x="480" y="495" text-anchor="middle" class="small">it needs memory</text>
          `
        },
        {
          title: "Step 3. RAM: working memory",
          subtitle: "Fast memory where the CPU keeps its current data",
          scene: `
            <rect x="270" y="170" width="420" height="360" class="box-blue"/>
            <text x="295" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ECM</text>

            <rect x="320" y="225" width="320" height="80" class="box-blue"/>
            <text x="480" y="272" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>

            <line x1="460" y1="305" x2="460" y2="335" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>
            <line x1="500" y1="335" x2="500" y2="305" stroke="#5E5850" stroke-width="2" marker-end="url(#i-arrowGray)"/>

            <rect x="320" y="335" width="320" height="80" class="box-yellow"/>
            <text x="480" y="372" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>
            <text x="480" y="395" text-anchor="middle" class="small">random-access memory</text>

            <text x="480" y="470" text-anchor="middle" class="text">Fast but temporary</text>
            <text x="480" y="495" text-anchor="middle" class="small">When the computer is turned off, it is erased</text>
          `
        },
        {
          title: "Step 4. ROM: permanent memory",
          subtitle: "Stores data even when the computer is turned off",
          scene: `
            <rect x="270" y="140" width="420" height="400" class="box-blue"/>
            <text x="295" y="170" class="text" font-size="18" font-weight="700" fill="#3576C0">ECM</text>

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

            <text x="480" y="500" text-anchor="middle" class="text">Slower than RAM, but data is not lost</text>
            <text x="480" y="525" text-anchor="middle" class="small">programs, files, BIOS firmware</text>
          `
        },
        {
          title: "Step 5. RAM vs ROM",
          subtitle: "Different roles, different rules for working with memory",
          scene: `
            <text x="240" y="160" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#5E5850">ROM</text>
            <text x="240" y="183" text-anchor="middle" class="small">read-only memory</text>

            <rect x="120" y="200" width="240" height="270" class="box-gray"/>
            <text x="240" y="270" text-anchor="middle" class="text" font-weight="700" fill="#5E5850">ROM</text>

            <rect x="160" y="305" width="160" height="55" fill="#ffffff" stroke="#5E5850" stroke-width="1.2" rx="10"/>
            <text x="240" y="340" text-anchor="middle" class="text">Read only</text>

            <text x="240" y="410" text-anchor="middle" class="small">Stores programs and files</text>
            <text x="240" y="430" text-anchor="middle" class="small">written in advance</text>
            <text x="240" y="450" text-anchor="middle" class="small">(kept after power-off)</text>

            <text x="480" y="335" text-anchor="middle" font-size="28" font-weight="800" fill="#5E5850">VS</text>

            <text x="720" y="160" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">RAM</text>
            <text x="720" y="183" text-anchor="middle" class="small">random-access memory</text>

            <rect x="600" y="200" width="240" height="270" class="box-yellow"/>
            <text x="720" y="270" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>

            <rect x="640" y="295" width="160" height="75" fill="#ffffff" stroke="#C29E08" stroke-width="1.2" rx="10"/>
            <text x="720" y="322" text-anchor="middle" class="text">Read</text>
            <text x="720" y="350" text-anchor="middle" class="text">Write</text>

            <text x="720" y="410" text-anchor="middle" class="small">Stores intermediate data</text>
            <text x="720" y="430" text-anchor="middle" class="small">and calculation results</text>
            <text x="720" y="450" text-anchor="middle" class="small">(erased at power-off)</text>
          `
        },
        {
          title: "Step 6. I/O: a link to the outside world",
          subtitle: "Keyboard, screen, and disks connect through input/output devices",
          scene: `
            <rect x="380" y="170" width="380" height="380" class="box-blue"/>
            <text x="405" y="200" class="text" font-size="18" font-weight="700" fill="#3576C0">ECM</text>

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

            <text x="240" y="275" text-anchor="middle" class="small">Keyboard · Mouse</text>
            <text x="240" y="295" text-anchor="middle" class="small">Screen · Disk · Network</text>

            <text x="480" y="580" text-anchor="middle" class="small">Data gets into RAM through I/O, and the CPU processes it</text>
          `
        },
        {
          title: "Step 7. How the CPU reads RAM",
          subtitle: "The processor sends an address, the memory returns the data",
          scene: `
            <rect x="160" y="240" width="240" height="200" class="box-blue"/>
            <text x="280" y="350" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#3576C0">CPU</text>

            <rect x="560" y="240" width="240" height="200" class="box-yellow"/>
            <text x="680" y="350" text-anchor="middle" class="text" font-size="28" font-weight="800" fill="#C29E08">RAM</text>

            <line x1="400" y1="295" x2="555" y2="295" stroke="#3576C0" stroke-width="2.5" marker-end="url(#i-arrowBlue)"/>
            <text x="480" y="280" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Address</text>

            <line x1="560" y1="385" x2="405" y2="385" stroke="#C29E08" stroke-width="2.5" marker-end="url(#i-arrowYellow)"/>
            <text x="480" y="408" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Data</text>

            <text x="480" y="500" text-anchor="middle" class="text">“Give me what is at address X”  →  RAM returns the value</text>
            <text x="480" y="525" text-anchor="middle" class="small">This happens billions of times a second</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("i-title").textContent = step.title;
        $("i-subtitle").textContent = step.subtitle;
        $("i-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("i-scene").innerHTML = step.scene;
        $("i-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("i-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

## Part 9. Where a program comes from

First a programmer writes text: ordinary readable code. Then this text is turned into machine instructions. Then it is loaded into memory. And only then does it start running.

<figure class="embedded-interactive" id="section-viz-life">
  <div class="interactive-meta">Interactive 10</div>
  <h3>The life cycle of a program: from code to execution</h3>
  <p class="interactive-desc">7 steps: source code → compilation → executable file on disk → loading into RAM → process → the CPU executes the process → the full chain</p>
  <div class="interactive-svg-wrap">
<svg id="viz-life" viewBox="0 0 960 680" width="100%" role="img" aria-label="The life cycle of a program">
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
    <text id="l-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. Source code",
          subtitle: "A programmer writes the program text in an ordinary file",
          scene: `
            <rect x="280" y="200" width="400" height="240" class="box-blue"/>
            <text x="480" y="255" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#3576C0">Source code</text>
            <text x="480" y="282" text-anchor="middle" class="small">program.c</text>

            <line x1="320" y1="305" x2="640" y2="305" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="335" class="mono">int main() {</text>
            <text x="320" y="358" class="mono">    printf("Hello!");</text>
            <text x="320" y="381" class="mono">    return 0;</text>
            <text x="320" y="404" class="mono">}</text>

            <text x="480" y="490" text-anchor="middle" class="text">An ordinary text file on disk (HDD/SSD)</text>
            <text x="480" y="515" text-anchor="middle" class="small">The CPU does not understand this code directly yet</text>
          `
        },
        {
          title: "Step 2. Compilation",
          subtitle: "The compiler translates source code into machine instructions",
          scene: `
            <rect x="60" y="245" width="220" height="140" class="box-blue"/>
            <text x="170" y="300" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Source code</text>
            <text x="170" y="328" text-anchor="middle" class="small">program.c</text>
            <text x="170" y="355" text-anchor="middle" class="mono">text</text>

            <line x1="280" y1="315" x2="380" y2="315" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>
            <text x="330" y="300" text-anchor="middle" class="small">Compile</text>

            <rect x="380" y="245" width="200" height="140" class="box-yellow"/>
            <text x="480" y="305" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Compiler</text>
            <text x="480" y="335" text-anchor="middle" class="small">gcc · clang ·</text>
            <text x="480" y="355" text-anchor="middle" class="small">javac · rustc</text>

            <line x1="580" y1="315" x2="680" y2="315" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>

            <rect x="680" y="245" width="220" height="140" class="box-blue"/>
            <text x="790" y="300" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Executable</text>
            <text x="790" y="328" text-anchor="middle" class="small">program.exe</text>
            <text x="790" y="355" text-anchor="middle" class="mono">01101001…</text>

            <text x="480" y="470" text-anchor="middle" class="text">From text to instructions the processor understands</text>
          `
        },
        {
          title: "Step 3. An executable file on disk",
          subtitle: "The finished program sits on disk and waits to be run",
          scene: `
            <rect x="220" y="180" width="520" height="320" class="box-gray"/>
            <text x="245" y="210" class="text" font-size="16" font-weight="700" fill="#5E5850">HDD / SSD (disk)</text>

            <rect x="320" y="260" width="320" height="180" class="box-blue"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#3576C0">program.exe</text>
            <text x="480" y="365" text-anchor="middle" class="small">machine instructions</text>
            <text x="480" y="400" text-anchor="middle" class="mono">01101001 11010010 …</text>

            <text x="480" y="555" text-anchor="middle" class="text">The file exists but does nothing yet</text>
          `
        },
        {
          title: "Step 4. Launch: loading into RAM",
          subtitle: "The OS copies the program from disk into RAM",
          scene: `
            <rect x="60" y="240" width="280" height="200" class="box-gray"/>
            <text x="80" y="270" class="small" fill="#5E5850">HDD</text>
            <rect x="100" y="290" width="200" height="120" class="box-blue"/>
            <text x="200" y="345" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">program.exe</text>
            <text x="200" y="375" text-anchor="middle" class="small">original file</text>

            <line x1="350" y1="340" x2="610" y2="340" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l-arrowGray)"/>
            <text x="480" y="320" text-anchor="middle" class="text" font-weight="700">copying</text>
            <text x="480" y="365" text-anchor="middle" class="small">the OS does this</text>

            <rect x="620" y="240" width="280" height="200" class="box-yellow"/>
            <text x="640" y="270" class="small" fill="#C29E08">RAM</text>
            <rect x="660" y="290" width="200" height="120" class="box-yellow"/>
            <text x="760" y="345" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">copy of the program</text>
            <text x="760" y="375" text-anchor="middle" class="small">in memory</text>

            <text x="480" y="510" text-anchor="middle" class="text">The program must be in RAM: the CPU reads it fastest from there</text>
          `
        },
        {
          title: "Step 5. The process",
          subtitle: "A running instance of a program is called a process",
          scene: `
            <rect x="180" y="180" width="600" height="320" class="box-yellow"/>
            <text x="200" y="210" class="text" font-size="16" font-weight="700" fill="#C29E08">RAM</text>

            <rect x="280" y="240" width="400" height="220" class="box-green"/>
            <text x="480" y="290" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#73B222">Process</text>

            <line x1="310" y1="310" x2="650" y2="310" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="340" class="small">• program code (instructions)</text>
            <text x="320" y="365" class="small">• data and variables</text>
            <text x="320" y="390" class="small">• function call stack</text>
            <text x="320" y="415" class="small">• current state (registers, counter)</text>

            <text x="480" y="540" text-anchor="middle" class="text">One program.exe file → you can start many processes</text>
          `
        },
        {
          title: "Step 6. The CPU executes the process",
          subtitle: "The processor reads instructions from RAM and executes them one by one",
          scene: `
            <rect x="80" y="230" width="240" height="220" class="box-blue"/>
            <text x="200" y="345" text-anchor="middle" class="text" font-size="24" font-weight="800" fill="#3576C0">CPU</text>

            <rect x="440" y="200" width="440" height="280" class="box-yellow"/>
            <text x="460" y="230" class="small" fill="#C29E08">RAM</text>
            <rect x="500" y="245" width="340" height="220" class="box-green"/>
            <text x="670" y="295" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Process</text>
            <text x="670" y="335" text-anchor="middle" class="mono">instruction 1</text>
            <text x="670" y="360" text-anchor="middle" class="mono">instruction 2</text>
            <text x="670" y="385" text-anchor="middle" class="mono">instruction 3</text>
            <text x="670" y="410" text-anchor="middle" class="mono">…</text>

            <line x1="500" y1="320" x2="325" y2="320" stroke="#73B222" stroke-width="2.5" marker-end="url(#l-arrowGreen)"/>
            <text x="412" y="305" text-anchor="middle" class="small" fill="#73B222">reads an instruction</text>

            <line x1="325" y1="380" x2="500" y2="380" stroke="#3576C0" stroke-width="2.5" marker-end="url(#l-arrowBlue)"/>
            <text x="412" y="400" text-anchor="middle" class="small" fill="#3576C0">writes the result</text>

            <text x="480" y="540" text-anchor="middle" class="text">The “read → execute → write” cycle repeats billions of times</text>
          `
        },
        {
          title: "Step 7. The whole path: from text to a running program",
          subtitle: "The full chain that turns source code into a running program",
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
            <text x="670" y="290" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Processor</text>
            <text x="670" y="320" text-anchor="middle" class="small">hardware</text>

            <line x1="745" y1="285" x2="780" y2="285" stroke="#5E5850" stroke-width="2" marker-end="url(#l-arrowGray)"/>

            <rect x="780" y="230" width="140" height="110" class="box-green"/>
            <text x="850" y="280" text-anchor="middle" class="small" fill="#73B222">Result</text>
            <text x="850" y="298" text-anchor="middle" class="small" fill="#73B222">of the run</text>
            <text x="850" y="322" text-anchor="middle" class="small">screen · file</text>

            <text x="480" y="430" text-anchor="middle" class="text">Text → machine code → process in memory → execution → result</text>
            <text x="480" y="475" text-anchor="middle" class="small">Every time you run a program, this whole chain happens</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l-title").textContent = step.title;
        $("l-subtitle").textContent = step.subtitle;
        $("l-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("l-scene").innerHTML = step.scene;
        $("l-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

A program is stored as a set of bytes in memory. The CPU reads them one after another and executes them.

How exactly does text turn into these bytes? To answer that, let's look at programming languages.

---

## Part 10. Programming languages and machine code

A processor understands only machine code: a sequence of zeros and ones. People do not want to write in zeros and ones (and should not have to). So programming languages were invented that people can understand, along with tools that translate them into code the processor understands.

These tools come in two kinds: <strong>compilers</strong> and <strong>interpreters</strong>. They differ in when the translation happens. But first let's see why we need translation at all.

<figure class="embedded-interactive" id="section-viz-lang1">
  <div class="interactive-meta">Interactive 11</div>
  <h3>Programming languages and machine code</h3>
  <p class="interactive-desc">7 steps: high-level code → machine code → the gap between them → two ways to translate → different processors with different ISAs → one language for several architectures → the full picture</p>
  <div class="interactive-svg-wrap">
<svg id="viz-lang1" viewBox="0 0 960 680" width="100%" role="img" aria-label="Programming languages and machine code">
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
    <text id="l1-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. What a person sees",
          subtitle: "A programmer writes in a readable high-level language",
          scene: `
            <rect x="240" y="220" width="480" height="180" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">High-level code</text>
            <line x1="280" y1="285" x2="680" y2="285" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="325" text-anchor="middle" class="mono">print('Hello world')</text>
            <text x="480" y="355" text-anchor="middle" class="small">reads like ordinary text</text>

            <text x="480" y="465" text-anchor="middle" class="text">Python, C/C++, Java, JavaScript, Rust…</text>
            <text x="480" y="495" text-anchor="middle" class="small">Any modern programming language</text>
          `
        },
        {
          title: "Step 2. What the processor understands",
          subtitle: "The CPU reads only binary instructions: zeros and ones",
          scene: `
            <rect x="240" y="220" width="480" height="180" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Machine code</text>
            <line x1="280" y1="285" x2="680" y2="285" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="320" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="480" y="345" text-anchor="middle" class="mono">11010010 00010100</text>
            <text x="480" y="375" text-anchor="middle" class="small">ones and zeros that only the CPU understands</text>

            <text x="480" y="465" text-anchor="middle" class="text">This is the processor's “language”</text>
            <text x="480" y="495" text-anchor="middle" class="small">Each instruction does one simple thing: add, copy, compare</text>
          `
        },
        {
          title: "Step 3. There is a gap between them",
          subtitle: "Writing in zeros is hard for people, and the CPU does not understand text",
          scene: `
            <rect x="40" y="240" width="280" height="160" class="box-blue"/>
            <text x="180" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Person</text>
            <text x="180" y="325" text-anchor="middle" class="mono">print('Hello')</text>
            <text x="180" y="370" text-anchor="middle" class="small">writes readable text</text>

            <text x="480" y="285" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#C30B0A">do not understand</text>
            <text x="480" y="315" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#C30B0A">each other</text>
            <text x="480" y="365" text-anchor="middle" font-size="48" font-weight="800" fill="#C30B0A">↔</text>

            <rect x="640" y="240" width="280" height="160" class="box-blue"/>
            <text x="780" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <text x="780" y="325" text-anchor="middle" class="mono">10110000 01100001</text>
            <text x="780" y="370" text-anchor="middle" class="small">understands only bits</text>

            <text x="480" y="495" text-anchor="middle" class="text">A translator is needed</text>
          `
        },
        {
          title: "Step 4. Two ways to translate",
          subtitle: "Compiler and interpreter: two strategies for turning code into CPU instructions",
          scene: `
            <rect x="380" y="140" width="200" height="80" class="box-blue"/>
            <text x="480" y="187" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">High-level code</text>

            <line x1="420" y1="220" x2="290" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="540" y1="220" x2="670" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <rect x="80" y="290" width="280" height="140" class="box-yellow"/>
            <text x="220" y="335" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Compiler</text>
            <text x="220" y="365" text-anchor="middle" class="small">translates the whole program</text>
            <text x="220" y="385" text-anchor="middle" class="small">at once, one time</text>
            <text x="220" y="412" text-anchor="middle" class="small">C, C++, Rust, Go</text>

            <rect x="600" y="290" width="280" height="140" class="box-yellow"/>
            <text x="740" y="335" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Interpreter</text>
            <text x="740" y="365" text-anchor="middle" class="small">reads and executes</text>
            <text x="740" y="385" text-anchor="middle" class="small">line by line</text>
            <text x="740" y="412" text-anchor="middle" class="small">Python, Ruby, JavaScript</text>

            <line x1="220" y1="430" x2="380" y2="490" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="740" y1="430" x2="580" y2="490" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <rect x="360" y="500" width="240" height="60" class="box-blue"/>
            <text x="480" y="538" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Machine code</text>
          `
        },
        {
          title: "Step 5. Different processors have different “languages”",
          subtitle: "x86 and ARM do not understand each other's instructions, like Russian and Japanese",
          scene: `
            <rect x="60" y="200" width="240" height="160" class="box-blue"/>
            <text x="180" y="245" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Intel x86</text>
            <text x="180" y="280" text-anchor="middle" class="small">desktops, laptops,</text>
            <text x="180" y="300" text-anchor="middle" class="small">servers</text>
            <text x="180" y="335" text-anchor="middle" class="mono">mov eax, 5</text>

            <rect x="360" y="200" width="240" height="160" class="box-blue"/>
            <text x="480" y="245" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">ARM</text>
            <text x="480" y="280" text-anchor="middle" class="small">smartphones,</text>
            <text x="480" y="300" text-anchor="middle" class="small">Apple Silicon, IoT</text>
            <text x="480" y="335" text-anchor="middle" class="mono">mov r0, #5</text>

            <rect x="660" y="200" width="240" height="160" class="box-blue"/>
            <text x="780" y="245" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">MIPS / RISC-V</text>
            <text x="780" y="280" text-anchor="middle" class="small">embedded</text>
            <text x="780" y="300" text-anchor="middle" class="small">electronics</text>
            <text x="780" y="335" text-anchor="middle" class="mono">li $t0, 5</text>

            <text x="480" y="430" text-anchor="middle" class="text">The same operation, “put 5 into a register”, but three different commands</text>
            <text x="480" y="460" text-anchor="middle" class="small">Each architecture has its own instruction set</text>
          `
        },
        {
          title: "Step 6. One language, many target processors",
          subtitle: "For Python to work everywhere, each architecture needs its own “translation”",
          scene: `
            <rect x="380" y="160" width="200" height="80" class="box-green"/>
            <text x="480" y="207" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#73B222">Python</text>

            <rect x="380" y="295" width="200" height="80" class="box-yellow"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">translator</text>
            <text x="480" y="355" text-anchor="middle" class="small">for each platform</text>

            <line x1="480" y1="240" x2="480" y2="290" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <line x1="420" y1="375" x2="220" y2="450" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="480" y1="375" x2="480" y2="450" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>
            <line x1="540" y1="375" x2="740" y2="450" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l1-arrowGray)"/>

            <rect x="100" y="460" width="240" height="80" class="box-blue"/>
            <text x="220" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">x86</text>
            <text x="220" y="525" text-anchor="middle" class="small">machine code for Intel</text>

            <rect x="360" y="460" width="240" height="80" class="box-blue"/>
            <text x="480" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">ARM</text>
            <text x="480" y="525" text-anchor="middle" class="small">machine code for ARM</text>

            <rect x="620" y="460" width="240" height="80" class="box-blue"/>
            <text x="740" y="500" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">MIPS</text>
            <text x="740" y="525" text-anchor="middle" class="small">machine code for MIPS</text>
          `
        },
        {
          title: "Step 7. The full picture",
          subtitle: "High-level code → translator → machine code → the processor executes it",
          scene: `
            <rect x="60" y="240" width="180" height="100" class="box-green"/>
            <text x="150" y="285" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Program</text>
            <text x="150" y="312" text-anchor="middle" class="small">print('Hello')</text>

            <line x1="240" y1="290" x2="290" y2="290" stroke="#5E5850" stroke-width="2" marker-end="url(#l1-arrowGray)"/>

            <rect x="290" y="240" width="220" height="100" class="box-yellow"/>
            <text x="400" y="282" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Compiler or</text>
            <text x="400" y="308" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">interpreter</text>

            <line x1="510" y1="290" x2="560" y2="290" stroke="#5E5850" stroke-width="2" marker-end="url(#l1-arrowGray)"/>

            <rect x="560" y="240" width="200" height="100" class="box-blue"/>
            <text x="660" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Machine code</text>
            <text x="660" y="312" text-anchor="middle" class="mono">10110000…</text>

            <line x1="760" y1="290" x2="810" y2="290" stroke="#5E5850" stroke-width="2" marker-end="url(#l1-arrowGray)"/>

            <rect x="810" y="240" width="120" height="100" class="box-blue"/>
            <text x="870" y="285" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <text x="870" y="312" text-anchor="middle" class="small">executes</text>

            <text x="480" y="430" text-anchor="middle" class="text">Next we look at these two translation strategies in more detail</text>
            <text x="480" y="460" text-anchor="middle" class="small">first the compiler, then the interpreter</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l1-title").textContent = step.title;
        $("l1-subtitle").textContent = step.subtitle;
        $("l1-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("l1-scene").innerHTML = step.scene;
        $("l1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

Now the compiler in detail.

<figure class="embedded-interactive" id="section-viz-lang2">
  <div class="interactive-meta">Interactive 12</div>
  <h3>The compiler: translating everything in advance</h3>
  <p class="interactive-desc">6 steps: a programmer writes the source → the compiler processes the whole file → the result: an executable file → running it with data → advantages → the platform problem</p>
  <div class="interactive-svg-wrap">
<svg id="viz-lang2" viewBox="0 0 960 680" width="100%" role="img" aria-label="How a compiler works">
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
    <text id="l2-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. A programmer writes the source",
          subtitle: "A text file with a program, for languages like C, C++, Rust, Go",
          scene: `
            <rect x="280" y="220" width="400" height="220" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Source code</text>
            <text x="480" y="287" text-anchor="middle" class="small">file program.c</text>
            <line x1="320" y1="305" x2="640" y2="305" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="335" class="mono">int main() {</text>
            <text x="320" y="360" class="mono">    printf("Hello!");</text>
            <text x="320" y="385" class="mono">    return 0;</text>
            <text x="320" y="410" class="mono">}</text>

            <text x="480" y="500" text-anchor="middle" class="text">This is ordinary text: the CPU cannot execute it yet</text>
          `
        },
        {
          title: "Step 2. The compiler processes the whole file at once",
          subtitle: "It translates the entire program in one pass",
          scene: `
            <rect x="60" y="270" width="240" height="120" class="box-blue"/>
            <text x="180" y="315" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Source</text>
            <text x="180" y="345" text-anchor="middle" class="mono">program.c</text>
            <text x="180" y="370" text-anchor="middle" class="small">the whole file as input</text>

            <line x1="300" y1="330" x2="360" y2="330" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="360" y="270" width="240" height="120" class="box-yellow"/>
            <text x="480" y="315" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">Compiler</text>
            <text x="480" y="345" text-anchor="middle" class="small">gcc · clang ·</text>
            <text x="480" y="365" text-anchor="middle" class="small">rustc · javac</text>

            <line x1="600" y1="330" x2="660" y2="330" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="660" y="270" width="240" height="120" class="box-green"/>
            <text x="780" y="315" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Machine code</text>
            <text x="780" y="345" text-anchor="middle" class="mono">program.exe</text>
            <text x="780" y="370" text-anchor="middle" class="small">finished file</text>

            <text x="480" y="465" text-anchor="middle" class="text">One run → one fully translated file</text>
            <text x="480" y="495" text-anchor="middle" class="small">if the code has errors, the compiler will not produce an .exe</text>
          `
        },
        {
          title: "Step 3. The result: an executable file",
          subtitle: "The .exe is on disk, ready to run; the compiler is no longer needed",
          scene: `
            <rect x="220" y="180" width="520" height="320" class="box-gray"/>
            <text x="245" y="210" class="text" font-size="16" font-weight="700" fill="#5E5850">Disk (HDD / SSD)</text>

            <rect x="320" y="260" width="320" height="200" class="box-green"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-size="22" font-weight="700" fill="#73B222">program.exe</text>
            <text x="480" y="365" text-anchor="middle" class="small">CPU machine instructions</text>
            <text x="480" y="400" text-anchor="middle" class="mono">10110000 01100001 11010010…</text>
            <text x="480" y="430" text-anchor="middle" class="small">the file is fully self-contained</text>

            <text x="480" y="555" text-anchor="middle" class="text">You can run it as many times as you like: the compiler is no longer involved</text>
          `
        },
        {
          title: "Step 4. Running: data + .exe → result",
          subtitle: "The program takes input data and produces a result",
          scene: `
            <rect x="60" y="280" width="180" height="80" class="box-blue"/>
            <text x="150" y="318" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Data</text>
            <text x="150" y="343" text-anchor="middle" class="small">user input</text>

            <line x1="240" y1="320" x2="340" y2="320" stroke="#5E5850" stroke-width="2.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="340" y="260" width="280" height="120" class="box-green"/>
            <text x="480" y="305" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program.exe</text>
            <text x="480" y="333" text-anchor="middle" class="small">machine code</text>
            <text x="480" y="358" text-anchor="middle" class="small">executed by the CPU</text>

            <line x1="620" y1="320" x2="720" y2="320" stroke="#73B222" stroke-width="2.5" marker-end="url(#l2-arrowGreen)"/>

            <rect x="720" y="280" width="180" height="80" class="box-green"/>
            <text x="810" y="318" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Result</text>
            <text x="810" y="343" text-anchor="middle" class="small">program output</text>

            <text x="480" y="460" text-anchor="middle" class="text">Inside the .exe there are only CPU instructions, with no “translator” at run time,</text>
            <text x="480" y="490" text-anchor="middle" class="small">so compiled programs run very fast</text>
          `
        },
        {
          title: "Step 5. Advantages of compilation",
          subtitle: "The main benefits: speed and control",
          scene: `
            <rect x="80" y="180" width="380" height="120" class="box-green"/>
            <text x="270" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Fast from the start</text>
            <text x="270" y="250" text-anchor="middle" class="small">the translation is already done</text>
            <text x="270" y="275" text-anchor="middle" class="small">the CPU executes instructions right away</text>

            <rect x="500" y="180" width="380" height="120" class="box-green"/>
            <text x="690" y="220" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Can be heavily optimized</text>
            <text x="690" y="250" text-anchor="middle" class="small">the compiler sees all the code</text>
            <text x="690" y="275" text-anchor="middle" class="small">and simplifies it during the build</text>

            <rect x="80" y="330" width="380" height="120" class="box-green"/>
            <text x="270" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Errors show up early</text>
            <text x="270" y="400" text-anchor="middle" class="small">typos and wrong types</text>
            <text x="270" y="425" text-anchor="middle" class="small">are found before the program runs</text>

            <rect x="500" y="330" width="380" height="120" class="box-green"/>
            <text x="690" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">A finished product</text>
            <text x="690" y="400" text-anchor="middle" class="small">the user needs only the .exe</text>
            <text x="690" y="425" text-anchor="middle" class="small">(no source code needed)</text>

            <text x="480" y="510" text-anchor="middle" class="small">That is why games, operating systems, and drivers are written in compiled languages</text>
          `
        },
        {
          title: "Step 6. The downside: a new .exe for every platform",
          subtitle: "A file compiled for x86 will not run on ARM or MIPS",
          scene: `
            <rect x="380" y="120" width="200" height="80" class="box-blue"/>
            <text x="480" y="167" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">program.c</text>

            <line x1="430" y1="200" x2="220" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="480" y1="200" x2="480" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="530" y1="200" x2="740" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="100" y="290" width="240" height="100" class="box-yellow"/>
            <text x="220" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">x86 compiler</text>
            <text x="220" y="365" text-anchor="middle" class="small">builds for Intel</text>

            <rect x="360" y="290" width="240" height="100" class="box-yellow"/>
            <text x="480" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">ARM compiler</text>
            <text x="480" y="365" text-anchor="middle" class="small">builds for ARM</text>

            <rect x="620" y="290" width="240" height="100" class="box-yellow"/>
            <text x="740" y="325" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">MIPS compiler</text>
            <text x="740" y="365" text-anchor="middle" class="small">builds for MIPS</text>

            <line x1="220" y1="390" x2="220" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="480" y1="390" x2="480" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>
            <line x1="740" y1="390" x2="740" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l2-arrowGray)"/>

            <rect x="100" y="440" width="240" height="70" class="box-green"/>
            <text x="220" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program_x86.exe</text>

            <rect x="360" y="440" width="240" height="70" class="box-green"/>
            <text x="480" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program_arm.exe</text>

            <rect x="620" y="440" width="240" height="70" class="box-green"/>
            <text x="740" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">program_mips.exe</text>

            <text x="480" y="560" text-anchor="middle" class="small">That is why downloads often ask: “Mac (Intel) or Mac (Apple Silicon)?”</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l2-title").textContent = step.title;
        $("l2-subtitle").textContent = step.subtitle;
        $("l2-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("l2-scene").innerHTML = step.scene;
        $("l2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

And now the interpreter.

<figure class="embedded-interactive" id="section-viz-lang3">
  <div class="interactive-meta">Interactive 13</div>
  <h3>The interpreter: translating on the fly</h3>
  <p class="interactive-desc">7 steps: a script with no build → reading line by line → executing each line → inside Python (source → bytecode → machine code) → portability → pros and cons → comparison with a compiler</p>
  <div class="interactive-svg-wrap">
<svg id="viz-lang3" viewBox="0 0 960 680" width="100%" role="img" aria-label="How an interpreter works">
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
    <text id="l3-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. A Python script: no separate build",
          subtitle: "An ordinary .py text file, no .exe is created",
          scene: `
            <rect x="280" y="220" width="400" height="220" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Python script</text>
            <text x="480" y="287" text-anchor="middle" class="small">file script.py</text>
            <line x1="320" y1="305" x2="640" y2="305" stroke="#e0e0e0" stroke-width="1"/>

            <text x="320" y="335" class="mono">x = 5</text>
            <text x="320" y="360" class="mono">y = int(input())</text>
            <text x="320" y="385" class="mono">print(x + y)</text>

            <text x="480" y="490" text-anchor="middle" class="text">We run it with the command: python script.py</text>
            <text x="480" y="515" text-anchor="middle" class="small">there is no compilation stage. What happens next?</text>
          `
        },
        {
          title: "Step 2. The interpreter reads line by line",
          subtitle: "A special program takes your program apart: Python itself",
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
            <text x="445" y="275" text-anchor="middle" class="small">now reading</text>
            <text x="445" y="293" text-anchor="middle" class="small">the first line</text>

            <rect x="540" y="280" width="320" height="120" class="box-yellow"/>
            <text x="700" y="320" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">Interpreter</text>
            <text x="700" y="350" text-anchor="middle" class="small">the python.exe program</text>
            <text x="700" y="375" text-anchor="middle" class="small">it was written and built in advance</text>
          `
        },
        {
          title: "Step 3. Each line is executed right away",
          subtitle: "Translated one line → executed it → moved on to the next",
          scene: `
            <rect x="80" y="170" width="800" height="340" class="box-yellow"/>
            <text x="100" y="200" class="small" fill="#C29E08">Interpreter: a loop</text>

            <rect x="120" y="240" width="180" height="80" class="box-blue"/>
            <text x="210" y="278" text-anchor="middle" class="small" fill="#3576C0">reads a line</text>
            <text x="210" y="300" text-anchor="middle" class="mono">x = 5</text>

            <line x1="305" y1="280" x2="345" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="345" y="240" width="180" height="80" class="box-yellow"/>
            <text x="435" y="278" text-anchor="middle" class="small" fill="#C29E08">translates it</text>
            <text x="435" y="300" text-anchor="middle" class="small" fill="#C29E08">into instructions</text>

            <line x1="530" y1="280" x2="570" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="570" y="240" width="180" height="80" class="box-green"/>
            <text x="660" y="278" text-anchor="middle" class="small" fill="#73B222">The CPU executes</text>
            <text x="660" y="300" text-anchor="middle" class="small" fill="#73B222">this instruction</text>

            <line x1="755" y1="280" x2="830" y2="280" stroke="#5E5850" stroke-width="2"/>
            <line x1="830" y1="280" x2="830" y2="360" stroke="#5E5850" stroke-width="2"/>
            <line x1="830" y1="360" x2="210" y2="360" stroke="#5E5850" stroke-width="2"/>
            <line x1="210" y1="360" x2="210" y2="325" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>
            <text x="520" y="385" text-anchor="middle" class="small">next line…</text>

            <text x="480" y="475" text-anchor="middle" class="text">The interpreter keeps working as long as the program is running</text>
          `
        },
        {
          title: "Step 4. Inside Python: source → bytecode → machine code",
          subtitle: "Real Python works in two stages for efficiency",
          scene: `
            <rect x="320" y="130" width="320" height="80" class="box-blue"/>
            <text x="480" y="172" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">script.py</text>
            <text x="480" y="195" text-anchor="middle" class="mono">print('Hello world')</text>

            <line x1="480" y1="210" x2="480" y2="245" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="320" y="245" width="320" height="65" class="box-yellow"/>
            <text x="480" y="282" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Python interpreter</text>

            <line x1="480" y1="310" x2="480" y2="345" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="320" y="345" width="320" height="80" class="box-yellow"/>
            <text x="480" y="378" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Bytecode</text>
            <text x="480" y="402" text-anchor="middle" class="mono">BB 11 01 B9 0D 00 B4</text>

            <line x1="480" y1="425" x2="480" y2="460" stroke="#5E5850" stroke-width="2" marker-end="url(#l3-arrowGray)"/>

            <rect x="320" y="460" width="320" height="80" class="box-green"/>
            <text x="480" y="493" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Machine code</text>
            <text x="480" y="517" text-anchor="middle" class="mono">00101101 10010101…</text>

            <text x="100" y="285" class="small">stage 1:</text>
            <text x="100" y="305" class="small">into intermediate</text>
            <text x="100" y="325" class="small">format</text>

            <text x="780" y="455" class="small">stage 2:</text>
            <text x="780" y="475" class="small">into instructions</text>
            <text x="780" y="495" class="small">for a specific CPU</text>
          `
        },
        {
          title: "Step 5. One script on any processor",
          subtitle: "If a platform has an interpreter, the script runs without changes",
          scene: `
            <rect x="380" y="140" width="200" height="80" class="box-blue"/>
            <text x="480" y="187" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">script.py</text>

            <line x1="420" y1="220" x2="200" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="480" y1="220" x2="480" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="540" y1="220" x2="760" y2="280" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>

            <rect x="60" y="290" width="280" height="100" class="box-yellow"/>
            <text x="200" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Python for x86</text>
            <text x="200" y="362" text-anchor="middle" class="small">built for Intel</text>

            <rect x="340" y="290" width="280" height="100" class="box-yellow"/>
            <text x="480" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Python for ARM</text>
            <text x="480" y="362" text-anchor="middle" class="small">built for ARM</text>

            <rect x="620" y="290" width="280" height="100" class="box-yellow"/>
            <text x="760" y="330" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Python for MIPS</text>
            <text x="760" y="362" text-anchor="middle" class="small">built for MIPS</text>

            <line x1="200" y1="390" x2="200" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="480" y1="390" x2="480" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>
            <line x1="760" y1="390" x2="760" y2="430" stroke="#5E5850" stroke-width="1.5" marker-end="url(#l3-arrowGray)"/>

            <rect x="60" y="440" width="280" height="70" class="box-green"/>
            <text x="200" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">the same result</text>

            <rect x="340" y="440" width="280" height="70" class="box-green"/>
            <text x="480" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">the same result</text>

            <rect x="620" y="440" width="280" height="70" class="box-green"/>
            <text x="760" y="482" text-anchor="middle" class="text" font-weight="700" fill="#73B222">the same result</text>

            <text x="480" y="560" text-anchor="middle" class="small">The script is the same, only the interpreters differ. The language authors write them</text>
          `
        },
        {
          title: "Step 6. Pros and cons of an interpreter",
          subtitle: "Convenient development in exchange for execution speed",
          scene: `
            <text x="240" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#73B222">Pros</text>
            <text x="720" y="155" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C30B0A">Cons</text>

            <rect x="60" y="180" width="360" height="80" class="box-green"/>
            <text x="240" y="215" text-anchor="middle" class="text" font-weight="700">One script works everywhere</text>
            <text x="240" y="240" text-anchor="middle" class="small">where there is an interpreter</text>

            <rect x="540" y="180" width="360" height="80" class="box-red"/>
            <text x="720" y="215" text-anchor="middle" class="text" font-weight="700">Slower from the start</text>
            <text x="720" y="240" text-anchor="middle" class="small">translation happens at run time</text>

            <rect x="60" y="280" width="360" height="80" class="box-green"/>
            <text x="240" y="315" text-anchor="middle" class="text" font-weight="700">Quick to change and try</text>
            <text x="240" y="340" text-anchor="middle" class="small">save the file and run it right away</text>

            <rect x="540" y="280" width="360" height="80" class="box-red"/>
            <text x="720" y="315" text-anchor="middle" class="text" font-weight="700">The user needs an interpreter</text>
            <text x="720" y="340" text-anchor="middle" class="small">a .py file will not run on its own</text>

            <rect x="60" y="380" width="360" height="80" class="box-green"/>
            <text x="240" y="415" text-anchor="middle" class="text" font-weight="700">Less “boilerplate”</text>
            <text x="240" y="440" text-anchor="middle" class="small">no types, headers, or build</text>

            <rect x="540" y="380" width="360" height="80" class="box-red"/>
            <text x="720" y="415" text-anchor="middle" class="text" font-weight="700">Errors show up only when</text>
            <text x="720" y="440" text-anchor="middle" class="small">the interpreter reaches them</text>

            <text x="480" y="525" text-anchor="middle" class="small">That is why Python and JavaScript are loved for a quick start, and C++ is chosen for performance</text>
          `
        },
        {
          title: "Step 7. Compiler vs Interpreter",
          subtitle: "The main difference: when the translation happens",
          scene: `
            <text x="240" y="155" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">Compiler</text>
            <text x="720" y="155" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">Interpreter</text>

            <line x1="480" y1="170" x2="480" y2="520" stroke="#e0e0e0" stroke-width="1"/>

            <rect x="60" y="190" width="360" height="80" class="box-yellow"/>
            <text x="240" y="225" text-anchor="middle" class="text" font-weight="700">Translates the WHOLE program</text>
            <text x="240" y="248" text-anchor="middle" class="text" font-weight="700">once, in advance</text>

            <rect x="540" y="190" width="360" height="80" class="box-yellow"/>
            <text x="720" y="225" text-anchor="middle" class="text" font-weight="700">Translates ONE line at a time</text>
            <text x="720" y="248" text-anchor="middle" class="text" font-weight="700">while the program runs</text>

            <rect x="60" y="290" width="360" height="80" class="box-green"/>
            <text x="240" y="325" text-anchor="middle" class="text">creates an .exe</text>
            <text x="240" y="350" text-anchor="middle" class="small">a self-contained file</text>

            <rect x="540" y="290" width="360" height="80" class="box-green"/>
            <text x="720" y="325" text-anchor="middle" class="text">creates no .exe</text>
            <text x="720" y="350" text-anchor="middle" class="small">needs the interpreter itself</text>

            <rect x="60" y="390" width="360" height="80" class="box-blue"/>
            <text x="240" y="425" text-anchor="middle" class="text">Fast, but “heavy” to build</text>
            <text x="240" y="450" text-anchor="middle" class="small">C, C++, Rust, Go</text>

            <rect x="540" y="390" width="360" height="80" class="box-blue"/>
            <text x="720" y="425" text-anchor="middle" class="text">Slower, but easier to write</text>
            <text x="720" y="450" text-anchor="middle" class="small">Python, Ruby, JavaScript, PHP</text>

            <text x="480" y="555" text-anchor="middle" class="small">Modern languages are often hybrids: Java and C# compile to bytecode, which is then interpreted</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("l3-title").textContent = step.title;
        $("l3-subtitle").textContent = step.subtitle;
        $("l3-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("l3-scene").innerHTML = step.scene;
        $("l3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("l3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

In short: C/C++/Rust are compiled, so they are fast but tied to a platform. Python/JavaScript are interpreted, so they are slower but work anywhere there is an interpreter.

---

## Part 11. What an operating system does

While there is only one program, it is simple: you start it, it does its job, you close it. But what if there are several programs? Who will share processor time, memory, and disk access between them? Who will switch you from the browser to YouTube without a reboot?

This is the job of the operating system: Windows, macOS, Linux, Android. A modern computer cannot work without one.

<figure class="embedded-interactive" id="section-viz-os1">
  <div class="interactive-meta">Interactive 14</div>
  <h3>Why we need an operating system</h3>
  <p class="interactive-desc">6 steps: history (one program at a time) → conflict over resources → the OS as a universal interface → OS functions → multitasking → the OS as the go-between for everyone</p>
  <div class="interactive-svg-wrap">
<svg id="viz-os1" viewBox="0 0 960 680" width="100%" role="img" aria-label="Why we need an operating system">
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
    <text id="os1-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. In the past: one program at a time",
          subtitle: "A computer could work with only one program, the others waited",
          scene: `
            <rect x="80" y="220" width="280" height="220" class="box-blue"/>
            <text x="220" y="270" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#3576C0">ECM</text>
            <text x="220" y="298" text-anchor="middle" class="small">works with one program</text>

            <rect x="135" y="340" width="170" height="60" class="box-green"/>
            <text x="220" y="377" text-anchor="middle" class="text" fill="#73B222">Program A</text>

            <text x="510" y="240" class="small" fill="#5E5850">waiting queue:</text>
            <rect x="430" y="260" width="320" height="50" class="box-gray"/>
            <text x="590" y="291" text-anchor="middle" class="text" fill="#5E5850">Program B is waiting…</text>
            <rect x="430" y="320" width="320" height="50" class="box-gray"/>
            <text x="590" y="351" text-anchor="middle" class="text" fill="#5E5850">Program C is waiting…</text>
            <rect x="430" y="380" width="320" height="50" class="box-gray"/>
            <text x="590" y="411" text-anchor="middle" class="text" fill="#5E5850">Program D is waiting…</text>

            <text x="480" y="495" text-anchor="middle" class="text">An expensive computer often sits idle: this is very inefficient</text>
          `
        },
        {
          title: "Step 2. The problem: who will share the resources?",
          subtitle: "Several programs want the same CPU, RAM, and devices",
          scene: `
            <rect x="80" y="200" width="180" height="60" class="box-yellow"/>
            <text x="170" y="237" text-anchor="middle" class="text" fill="#C29E08">Program A</text>
            <rect x="80" y="280" width="180" height="60" class="box-yellow"/>
            <text x="170" y="317" text-anchor="middle" class="text" fill="#C29E08">Program B</text>
            <rect x="80" y="360" width="180" height="60" class="box-yellow"/>
            <text x="170" y="397" text-anchor="middle" class="text" fill="#C29E08">Program C</text>

            <rect x="700" y="200" width="180" height="60" class="box-blue"/>
            <text x="790" y="237" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <rect x="700" y="280" width="180" height="60" class="box-blue"/>
            <text x="790" y="317" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">RAM</text>
            <rect x="700" y="360" width="180" height="60" class="box-blue"/>
            <text x="790" y="397" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Disk</text>

            <line x1="260" y1="230" x2="700" y2="230" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="230" x2="700" y2="310" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="310" x2="700" y2="230" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="310" x2="700" y2="390" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="390" x2="700" y2="310" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>
            <line x1="260" y1="390" x2="700" y2="390" stroke="#C30B0A" stroke-width="1.4" stroke-dasharray="5 3"/>

            <text x="480" y="335" text-anchor="middle" font-size="56" font-weight="800" fill="#C30B0A">?</text>

            <text x="480" y="500" text-anchor="middle" class="text">Who will settle conflicts and decide who gets what?</text>
          `
        },
        {
          title: "Step 3. The solution: the OS as a universal interface",
          subtitle: "The OS stands between hardware, programs, and the user",
          scene: `
            <rect x="380" y="150" width="200" height="80" class="box-blue"/>
            <text x="480" y="197" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Hardware</text>

            <rect x="360" y="300" width="240" height="100" class="box-yellow"/>
            <text x="480" y="340" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Operating</text>
            <text x="480" y="368" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">system</text>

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

            <text x="480" y="585" text-anchor="middle" class="small">Everyone communicates through the OS, not directly with each other</text>
          `
        },
        {
          title: "Step 4. What exactly the OS does",
          subtitle: "Its main job: managing the computer's resources",
          scene: `
            <rect x="380" y="280" width="200" height="120" class="box-yellow"/>
            <text x="480" y="328" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#C29E08">OS</text>
            <text x="480" y="360" text-anchor="middle" class="small">manager</text>
            <text x="480" y="378" text-anchor="middle" class="small">of all resources</text>

            <rect x="60" y="160" width="260" height="90" class="box-yellow"/>
            <text x="190" y="198" text-anchor="middle" class="text" font-weight="700">Process management</text>
            <text x="190" y="223" text-anchor="middle" class="small">start, stop, switch</text>

            <rect x="640" y="160" width="260" height="90" class="box-yellow"/>
            <text x="770" y="198" text-anchor="middle" class="text" font-weight="700">Memory management</text>
            <text x="770" y="223" text-anchor="middle" class="small">who gets RAM and how much</text>

            <rect x="60" y="430" width="260" height="90" class="box-yellow"/>
            <text x="190" y="468" text-anchor="middle" class="text" font-weight="700">File system</text>
            <text x="190" y="493" text-anchor="middle" class="small">reading and writing to disk</text>

            <rect x="640" y="430" width="260" height="90" class="box-yellow"/>
            <text x="770" y="468" text-anchor="middle" class="text" font-weight="700">Devices (I/O)</text>
            <text x="770" y="493" text-anchor="middle" class="small">drivers, screen, network, keyboard</text>

            <line x1="380" y1="305" x2="320" y2="225" stroke="#5E5850" stroke-width="1.3"/>
            <line x1="580" y1="305" x2="640" y2="225" stroke="#5E5850" stroke-width="1.3"/>
            <line x1="380" y1="375" x2="320" y2="455" stroke="#5E5850" stroke-width="1.3"/>
            <line x1="580" y1="375" x2="640" y2="455" stroke="#5E5850" stroke-width="1.3"/>

            <text x="480" y="580" text-anchor="middle" class="small">Plus security, networking, time, users…</text>
          `
        },
        {
          title: "Step 5. Multitasking: the illusion of simultaneity",
          subtitle: "The OS switches between programs very quickly, and they seem to run in parallel",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">One CPU core, several programs</text>

            <line x1="60" y1="330" x2="900" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#os1-arrowGray)"/>
            <text x="895" y="357" class="small" text-anchor="end">time</text>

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

            <text x="480" y="400" text-anchor="middle" class="small">each strip lasts a few milliseconds</text>

            <rect x="280" y="440" width="20" height="20" class="box-yellow"/>
            <text x="312" y="456" class="small">Program A</text>
            <rect x="430" y="440" width="20" height="20" class="box-green"/>
            <text x="462" y="456" class="small">Program B</text>
            <rect x="580" y="440" width="20" height="20" class="box-blue"/>
            <text x="612" y="456" class="small">Program C</text>

            <text x="480" y="525" text-anchor="middle" class="text">The eye does not notice: to us, everything runs at the same time</text>
          `
        },
        {
          title: "Step 6. The OS as the go-between for everyone",
          subtitle: "Programs, users, and devices talk to each other through the OS",
          scene: `
            <rect x="320" y="260" width="320" height="180" class="box-yellow"/>
            <text x="480" y="325" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#C29E08">Operating</text>
            <text x="480" y="358" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#C29E08">system</text>
            <text x="480" y="395" text-anchor="middle" class="small">a single interface</text>

            <rect x="360" y="140" width="240" height="60" class="box-blue"/>
            <text x="480" y="178" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Hardware</text>
            <line x1="475" y1="200" x2="475" y2="260" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="485" y1="260" x2="485" y2="200" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <rect x="60" y="320" width="200" height="60" class="box-green"/>
            <text x="160" y="358" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Programs</text>
            <line x1="260" y1="345" x2="320" y2="345" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="320" y1="355" x2="260" y2="355" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <rect x="700" y="320" width="200" height="60" class="box-green"/>
            <text x="800" y="358" text-anchor="middle" class="text" font-weight="700" fill="#73B222">User</text>
            <line x1="640" y1="345" x2="700" y2="345" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>
            <line x1="700" y1="355" x2="640" y2="355" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os1-arrowGray)"/>

            <rect x="360" y="500" width="240" height="60" class="box-red"/>
            <text x="480" y="538" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Device drivers</text>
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
        $("os1-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("os1-scene").innerHTML = step.scene;
        $("os1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("os1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

What exactly happens when you click a program's icon?

<figure class="embedded-interactive" id="section-viz-os2">
  <div class="interactive-meta">Interactive 15</div>
  <h3>What the OS does when a program starts</h3>
  <p class="interactive-desc">7 steps: the program on disk → the OS creates a process in RAM → the code turns into instructions → the CPU reads them → the inside of the CPU → the OS allocates resources → the program runs</p>
  <div class="interactive-svg-wrap">
<svg id="viz-os2" viewBox="0 0 960 680" width="100%" role="img" aria-label="What the OS does when a program starts">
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
    <text id="os2-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. You have a program",
          subtitle: "A simple example: assign a value and print it",
          scene: `
            <rect x="280" y="220" width="400" height="200" class="box-blue"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">Program</text>
            <line x1="320" y1="285" x2="640" y2="285" stroke="#e0e0e0" stroke-width="1"/>
            <text x="320" y="320" class="mono">x = 5</text>
            <text x="320" y="350" class="mono">print(x)</text>

            <text x="480" y="485" text-anchor="middle" class="text">You pressed “run”: what should the OS do?</text>
            <text x="480" y="515" text-anchor="middle" class="small">The CPU does not understand the program text directly</text>
          `
        },
        {
          title: "Step 2. The OS creates a process in memory",
          subtitle: "The program is copied from disk to RAM and becomes a process",
          scene: `
            <rect x="60" y="230" width="240" height="200" class="box-gray"/>
            <text x="80" y="260" class="small" fill="#5E5850">Disk (HDD / SSD)</text>
            <rect x="100" y="280" width="160" height="120" class="box-blue"/>
            <text x="180" y="325" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">program</text>
            <text x="180" y="355" text-anchor="middle" class="mono">x=5; print(x)</text>

            <line x1="310" y1="330" x2="540" y2="330" stroke="#5E5850" stroke-width="2.5" marker-end="url(#os2-arrowGray)"/>
            <text x="425" y="315" text-anchor="middle" class="small">The OS loads it</text>

            <rect x="550" y="230" width="350" height="200" class="box-yellow"/>
            <text x="570" y="260" class="small" fill="#C29E08">RAM</text>
            <rect x="600" y="280" width="270" height="120" class="box-green"/>
            <text x="735" y="325" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Process</text>
            <text x="735" y="355" text-anchor="middle" class="small">copy of the program + state</text>

            <text x="480" y="490" text-anchor="middle" class="text">A process: a running instance of a program in RAM</text>
          `
        },
        {
          title: "Step 3. The program turns into instructions",
          subtitle: "The program text is for people; the CPU needs binary instructions",
          scene: `
            <rect x="60" y="270" width="200" height="120" class="box-blue"/>
            <text x="160" y="315" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Program</text>
            <text x="160" y="345" text-anchor="middle" class="mono">x = 5</text>
            <text x="160" y="370" text-anchor="middle" class="mono">print(x)</text>

            <line x1="270" y1="330" x2="360" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#os2-arrowGray)"/>

            <rect x="370" y="270" width="220" height="120" class="box-yellow"/>
            <text x="480" y="315" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Instructions</text>
            <text x="480" y="345" text-anchor="middle" class="mono">01010010…</text>
            <text x="480" y="370" text-anchor="middle" class="mono">11010011…</text>

            <line x1="600" y1="330" x2="690" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#os2-arrowGray)"/>

            <rect x="700" y="270" width="200" height="120" class="box-yellow"/>
            <text x="800" y="315" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">RAM</text>
            <text x="800" y="345" text-anchor="middle" class="mono">01010010…</text>
            <text x="800" y="370" text-anchor="middle" class="mono">11010011…</text>

            <text x="480" y="450" text-anchor="middle" class="text">The finished instructions are in RAM,</text>
            <text x="480" y="475" text-anchor="middle" class="text">and now the CPU can execute them</text>
          `
        },
        {
          title: "Step 4. The CPU reads instructions from RAM",
          subtitle: "The processor sends an address, RAM returns the instruction",
          scene: `
            <rect x="180" y="280" width="240" height="140" class="box-yellow"/>
            <text x="300" y="335" text-anchor="middle" class="text" font-size="20" font-weight="700" fill="#C29E08">RAM</text>
            <text x="300" y="365" text-anchor="middle" class="mono">01010010…</text>
            <text x="300" y="390" text-anchor="middle" class="mono">11010011…</text>

            <line x1="420" y1="320" x2="540" y2="320" stroke="#3576C0" stroke-width="2.5" marker-end="url(#os2-arrowBlue)"/>
            <text x="480" y="307" text-anchor="middle" class="small" fill="#3576C0">address</text>

            <line x1="540" y1="370" x2="420" y2="370" stroke="#C29E08" stroke-width="2.5" marker-end="url(#os2-arrowYellow)"/>
            <text x="480" y="395" text-anchor="middle" class="small" fill="#C29E08">instruction</text>

            <rect x="540" y="280" width="240" height="140" class="box-blue"/>
            <text x="660" y="355" text-anchor="middle" class="text" font-size="22" font-weight="800" fill="#3576C0">CPU</text>

            <text x="480" y="490" text-anchor="middle" class="text">Billions of times a second, instruction after instruction</text>
          `
        },
        {
          title: "Step 5. What is inside the CPU",
          subtitle: "The processor consists of several connected units",
          scene: `
            <rect x="160" y="160" width="640" height="380" class="box-blue"/>
            <text x="185" y="190" class="text" font-size="18" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="230" y="230" width="240" height="130" class="box-blue"/>
            <text x="350" y="278" text-anchor="middle" class="text" font-weight="700">ALU</text>
            <text x="350" y="305" text-anchor="middle" class="small">arithmetic logic</text>
            <text x="350" y="325" text-anchor="middle" class="small">unit</text>
            <text x="350" y="345" text-anchor="middle" class="small">(addition, comparison)</text>

            <rect x="490" y="230" width="280" height="130" class="box-blue"/>
            <text x="630" y="278" text-anchor="middle" class="text" font-weight="700">Registers</text>
            <text x="630" y="305" text-anchor="middle" class="small">ultra-fast memory</text>
            <text x="630" y="325" text-anchor="middle" class="small">for current data</text>
            <text x="630" y="345" text-anchor="middle" class="small">and addresses</text>

            <rect x="230" y="390" width="540" height="120" class="box-blue"/>
            <text x="500" y="432" text-anchor="middle" class="text" font-weight="700">CU: Control Unit</text>
            <text x="500" y="460" text-anchor="middle" class="small">reads an instruction from RAM, decodes it,</text>
            <text x="500" y="480" text-anchor="middle" class="small">and tells the ALU and registers what to do</text>

            <line x1="350" y1="390" x2="350" y2="360" stroke="#3576C0" stroke-width="1.5" marker-end="url(#os2-arrowBlue)"/>
            <line x1="630" y1="390" x2="630" y2="360" stroke="#3576C0" stroke-width="1.5" marker-end="url(#os2-arrowBlue)"/>
          `
        },
        {
          title: "Step 6. The OS allocates resources",
          subtitle: "Programs get access to the CPU, RAM, and devices only through the OS",
          scene: `
            <rect x="60" y="200" width="180" height="50" class="box-green"/>
            <text x="150" y="232" text-anchor="middle" class="text" fill="#73B222">Program A</text>
            <rect x="60" y="270" width="180" height="50" class="box-green"/>
            <text x="150" y="302" text-anchor="middle" class="text" fill="#73B222">Program B</text>
            <rect x="60" y="340" width="180" height="50" class="box-green"/>
            <text x="150" y="372" text-anchor="middle" class="text" fill="#73B222">Program C</text>

            <rect x="360" y="220" width="240" height="180" class="box-yellow"/>
            <text x="480" y="265" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">OS</text>
            <text x="480" y="305" text-anchor="middle" class="small">allocates:</text>
            <text x="480" y="330" text-anchor="middle" class="small">• CPU time</text>
            <text x="480" y="352" text-anchor="middle" class="small">• memory (RAM)</text>
            <text x="480" y="374" text-anchor="middle" class="small">• access to devices</text>

            <line x1="240" y1="225" x2="358" y2="290" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="240" y1="295" x2="358" y2="310" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="240" y1="365" x2="358" y2="330" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>

            <rect x="720" y="200" width="180" height="50" class="box-blue"/>
            <text x="810" y="232" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <rect x="720" y="270" width="180" height="50" class="box-blue"/>
            <text x="810" y="302" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">RAM</text>
            <rect x="720" y="340" width="180" height="50" class="box-blue"/>
            <text x="810" y="372" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Devices</text>

            <line x1="602" y1="290" x2="720" y2="225" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="602" y1="310" x2="720" y2="295" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>
            <line x1="602" y1="330" x2="720" y2="365" stroke="#5E5850" stroke-width="1.5" marker-end="url(#os2-arrowGray)"/>

            <text x="480" y="490" text-anchor="middle" class="text">No program goes to the hardware directly, only through the OS</text>
          `
        },
        {
          title: "Step 7. The program runs, the OS keeps watch",
          subtitle: "The program runs, and the OS quietly keeps everything under control",
          scene: `
            <rect x="120" y="140" width="720" height="400" class="box-blue"/>
            <text x="140" y="170" class="small" fill="#3576C0">Hardware (CPU, RAM, devices)</text>

            <rect x="180" y="200" width="600" height="300" class="box-yellow"/>
            <text x="200" y="230" class="small" fill="#C29E08">The OS manages, protects, switches</text>

            <rect x="240" y="260" width="240" height="200" class="box-green"/>
            <text x="260" y="290" class="small" fill="#73B222">Program A</text>
            <text x="360" y="370" text-anchor="middle" class="text" font-weight="700">running</text>
            <text x="360" y="395" text-anchor="middle" class="mono">x = 5; print(x)</text>

            <rect x="500" y="260" width="240" height="200" class="box-green"/>
            <text x="520" y="290" class="small" fill="#73B222">Program B</text>
            <text x="620" y="370" text-anchor="middle" class="text" font-weight="700">running</text>
            <text x="620" y="395" text-anchor="middle" class="mono">y = input()</text>

            <text x="480" y="585" text-anchor="middle" class="small">The OS manages all programs at once</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("os2-title").textContent = step.title;
        $("os2-subtitle").textContent = step.subtitle;
        $("os2-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("os2-scene").innerHTML = step.scene;
        $("os2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("os2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

The last question about the OS: how do dozens of programs run at the same time when a processor has only a few cores?

<figure class="embedded-interactive" id="section-viz-os3">
  <div class="interactive-meta">Interactive 16</div>
  <h3>Processes, threads, and the scheduler</h3>
  <p class="interactive-desc">7 steps: process = a running program → what a process stores → one thread → many threads in a process → the browser example → many processes → the scheduler switches context</p>
  <div class="interactive-svg-wrap">
<svg id="viz-os3" viewBox="0 0 960 680" width="100%" role="img" aria-label="Processes, threads, and the OS scheduler">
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
    <text id="os3-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. A process: a running program",
          subtitle: "A file on disk and a running program are different things",
          scene: `
            <rect x="80" y="240" width="320" height="180" class="box-blue"/>
            <text x="240" y="290" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Program</text>
            <text x="240" y="320" text-anchor="middle" class="small">file on disk</text>
            <text x="240" y="360" text-anchor="middle" class="mono">program.exe</text>
            <text x="240" y="390" text-anchor="middle" class="small">just sits there</text>

            <text x="480" y="335" text-anchor="middle" font-size="36" font-weight="800" fill="#5E5850">→</text>

            <rect x="560" y="240" width="320" height="180" class="box-yellow"/>
            <text x="720" y="290" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Process</text>
            <text x="720" y="320" text-anchor="middle" class="small">running instance in RAM</text>
            <text x="720" y="360" text-anchor="middle" class="mono">PID: 4521</text>
            <text x="720" y="390" text-anchor="middle" class="small">working right now</text>

            <text x="480" y="495" text-anchor="middle" class="text">One program file can be started many times:</text>
            <text x="480" y="520" text-anchor="middle" class="text">each time there is a new process</text>
          `
        },
        {
          title: "Step 2. What a process stores",
          subtitle: "A process stores the code and its entire current state",
          scene: `
            <rect x="180" y="160" width="600" height="400" class="box-yellow"/>
            <text x="200" y="190" class="text" font-size="18" font-weight="700" fill="#C29E08">Process</text>

            <rect x="230" y="220" width="240" height="90" class="box-yellow"/>
            <text x="350" y="255" text-anchor="middle" class="text" font-weight="700">Code</text>
            <text x="350" y="280" text-anchor="middle" class="small">program instructions</text>

            <rect x="490" y="220" width="260" height="90" class="box-yellow"/>
            <text x="620" y="255" text-anchor="middle" class="text" font-weight="700">Data</text>
            <text x="620" y="280" text-anchor="middle" class="small">variables, state</text>

            <rect x="230" y="330" width="240" height="90" class="box-yellow"/>
            <text x="350" y="365" text-anchor="middle" class="text" font-weight="700">Stack</text>
            <text x="350" y="390" text-anchor="middle" class="small">function calls</text>

            <rect x="490" y="330" width="260" height="90" class="box-yellow"/>
            <text x="620" y="365" text-anchor="middle" class="text" font-weight="700">Resources</text>
            <text x="620" y="390" text-anchor="middle" class="small">files, network, memory</text>

            <rect x="350" y="440" width="260" height="90" class="box-yellow"/>
            <text x="480" y="475" text-anchor="middle" class="text" font-weight="700">CPU registers</text>
            <text x="480" y="500" text-anchor="middle" class="small">“where I am in the code now”</text>
          `
        },
        {
          title: "Step 3. One thread: sequential execution",
          subtitle: "A thread is a line of execution inside a process that goes step by step",
          scene: `
            <rect x="200" y="170" width="560" height="200" class="box-yellow"/>
            <text x="220" y="200" class="small" fill="#C29E08">Process</text>

            <rect x="280" y="220" width="400" height="130" class="box-green"/>
            <text x="480" y="255" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Thread</text>
            <text x="480" y="290" text-anchor="middle" class="mono">x = 5</text>
            <text x="480" y="313" text-anchor="middle" class="mono">y = x + 1</text>
            <text x="480" y="336" text-anchor="middle" class="mono">print(y)</text>

            <line x1="80" y1="450" x2="880" y2="450" stroke="#5E5850" stroke-width="2" marker-end="url(#os3-arrowGray)"/>
            <text x="875" y="475" class="small" text-anchor="end">time</text>

            <rect x="80" y="420" width="160" height="40" class="box-green"/>
            <text x="160" y="445" text-anchor="middle" class="small">x = 5</text>
            <rect x="260" y="420" width="220" height="40" class="box-green"/>
            <text x="370" y="445" text-anchor="middle" class="small">y = x + 1</text>
            <rect x="500" y="420" width="200" height="40" class="box-green"/>
            <text x="600" y="445" text-anchor="middle" class="small">print(y)</text>

            <text x="480" y="525" text-anchor="middle" class="text">One thread executes commands in turn, with no parallelism</text>
          `
        },
        {
          title: "Step 4. Several threads in one process",
          subtitle: "You can start several independent threads inside one process",
          scene: `
            <rect x="100" y="150" width="760" height="380" class="box-yellow"/>
            <text x="120" y="180" class="text" font-size="18" font-weight="700" fill="#C29E08">Process</text>

            <rect x="160" y="220" width="220" height="140" class="box-green"/>
            <text x="270" y="252" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Thread 1</text>
            <text x="270" y="290" text-anchor="middle" class="mono">x = 5</text>
            <text x="270" y="315" text-anchor="middle" class="mono">print(x)</text>

            <rect x="410" y="220" width="220" height="140" class="box-green"/>
            <text x="520" y="252" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Thread 2</text>
            <text x="520" y="290" text-anchor="middle" class="mono">y = input()</text>
            <text x="520" y="315" text-anchor="middle" class="mono">print(y)</text>

            <rect x="660" y="220" width="180" height="140" class="box-green"/>
            <text x="750" y="252" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Thread 3</text>
            <text x="750" y="290" text-anchor="middle" class="mono">z = int(input())</text>
            <text x="750" y="315" text-anchor="middle" class="mono">print(y + z)</text>

            <text x="480" y="400" text-anchor="middle" class="text">All threads live in one process and share its memory</text>
            <text x="480" y="425" text-anchor="middle" class="small">but run as if independently: each does its own job</text>

            <text x="480" y="500" text-anchor="middle" class="small">This is needed when a program has to do several things at once</text>
          `
        },
        {
          title: "Step 5. Example: a browser, one process, many threads",
          subtitle: "A browser does not “freeze” while a video loads because it has many threads",
          scene: `
            <rect x="100" y="140" width="760" height="420" class="box-yellow"/>
            <text x="120" y="170" class="text" font-size="18" font-weight="700" fill="#C29E08">Browser (one process)</text>

            <rect x="140" y="200" width="220" height="100" class="box-green"/>
            <text x="250" y="232" text-anchor="middle" class="text" font-weight="700" fill="#73B222">UI thread</text>
            <text x="250" y="262" text-anchor="middle" class="small">buttons, scrolling,</text>
            <text x="250" y="282" text-anchor="middle" class="small">reacting to clicks</text>

            <rect x="380" y="200" width="220" height="100" class="box-green"/>
            <text x="490" y="232" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Network thread</text>
            <text x="490" y="262" text-anchor="middle" class="small">downloads the page,</text>
            <text x="490" y="282" text-anchor="middle" class="small">pictures, video</text>

            <rect x="620" y="200" width="220" height="100" class="box-green"/>
            <text x="730" y="232" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Render thread</text>
            <text x="730" y="262" text-anchor="middle" class="small">draws pixels</text>
            <text x="730" y="282" text-anchor="middle" class="small">on the screen</text>

            <rect x="260" y="330" width="220" height="100" class="box-green"/>
            <text x="370" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">JS thread</text>
            <text x="370" y="392" text-anchor="middle" class="small">runs the page's</text>
            <text x="370" y="412" text-anchor="middle" class="small">scripts</text>

            <rect x="500" y="330" width="220" height="100" class="box-green"/>
            <text x="610" y="362" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Video thread</text>
            <text x="610" y="392" text-anchor="middle" class="small">decodes frames</text>
            <text x="610" y="412" text-anchor="middle" class="small">YouTube</text>

            <text x="480" y="500" text-anchor="middle" class="small">While one thread waits for the network, another already draws what has arrived</text>
          `
        },
        {
          title: "Step 6. Multitasking: many processes at once",
          subtitle: "Every running application works as a separate process",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">Several programs, several processes</text>

            <rect x="60" y="195" width="200" height="125" class="box-yellow"/>
            <text x="160" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Browser</text>
            <text x="160" y="265" text-anchor="middle" class="small">process #1234</text>
            <text x="160" y="290" text-anchor="middle" class="small">5 threads</text>

            <rect x="280" y="195" width="200" height="125" class="box-yellow"/>
            <text x="380" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">VS Code</text>
            <text x="380" y="265" text-anchor="middle" class="small">process #5678</text>
            <text x="380" y="290" text-anchor="middle" class="small">12 threads</text>

            <rect x="500" y="195" width="200" height="125" class="box-yellow"/>
            <text x="600" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Spotify</text>
            <text x="600" y="265" text-anchor="middle" class="small">process #9012</text>
            <text x="600" y="290" text-anchor="middle" class="small">8 threads</text>

            <rect x="720" y="195" width="180" height="125" class="box-yellow"/>
            <text x="810" y="230" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Telegram</text>
            <text x="810" y="265" text-anchor="middle" class="small">process #3456</text>
            <text x="810" y="290" text-anchor="middle" class="small">6 threads</text>

            <line x1="160" y1="320" x2="430" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>
            <line x1="380" y1="320" x2="460" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>
            <line x1="600" y1="320" x2="500" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>
            <line x1="810" y1="320" x2="530" y2="400" stroke="#5E5850" stroke-width="1.4" marker-end="url(#os3-arrowGray)"/>

            <rect x="370" y="410" width="220" height="80" class="box-blue"/>
            <text x="480" y="448" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">CPU</text>
            <text x="480" y="473" text-anchor="middle" class="small">one (or several) cores</text>

            <text x="480" y="545" text-anchor="middle" class="small">All processes want the CPU at the same time. Who decides who gets it and when?</text>
          `
        },
        {
          title: "Step 7. The OS scheduler switches context",
          subtitle: "The OS divides CPU time between processes: each gets its own “slice”",
          scene: `
            <text x="480" y="150" text-anchor="middle" class="text" font-weight="700">The CPU runs processes in turn, a few milliseconds each</text>

            <line x1="60" y1="320" x2="900" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#os3-arrowGray)"/>
            <text x="895" y="347" class="small" text-anchor="end">time</text>

            <rect x="60" y="200" width="90" height="50" class="box-yellow"/>
            <text x="105" y="231" text-anchor="middle" class="small" fill="#C29E08">Browser</text>
            <rect x="160" y="200" width="105" height="50" class="box-yellow"/>
            <text x="212" y="231" text-anchor="middle" class="small" fill="#C29E08">VS Code</text>
            <rect x="275" y="200" width="85" height="50" class="box-yellow"/>
            <text x="317" y="231" text-anchor="middle" class="small" fill="#C29E08">Spotify</text>
            <rect x="370" y="200" width="90" height="50" class="box-yellow"/>
            <text x="415" y="231" text-anchor="middle" class="small" fill="#C29E08">Browser</text>
            <rect x="470" y="200" width="105" height="50" class="box-yellow"/>
            <text x="522" y="231" text-anchor="middle" class="small" fill="#C29E08">Telegram</text>
            <rect x="585" y="200" width="90" height="50" class="box-yellow"/>
            <text x="630" y="231" text-anchor="middle" class="small" fill="#C29E08">Browser</text>
            <rect x="685" y="200" width="105" height="50" class="box-yellow"/>
            <text x="737" y="231" text-anchor="middle" class="small" fill="#C29E08">VS Code</text>
            <rect x="800" y="200" width="60" height="50" fill="none" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="3 3" rx="14"/>
            <text x="830" y="231" text-anchor="middle" class="small" fill="#5E5850">…</text>

            <text x="480" y="290" text-anchor="middle" class="small">switching between processes happens hundreds of times a second</text>

            <rect x="280" y="380" width="400" height="120" class="box-red"/>
            <text x="480" y="418" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">OS scheduler</text>
            <text x="480" y="448" text-anchor="middle" class="small">decides which process gets the CPU next</text>
            <text x="480" y="470" text-anchor="middle" class="small">and saves/restores “where we stopped”</text>

            <text x="480" y="555" text-anchor="middle" class="text">“At the same time” = “in turn, but very fast”</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("os3-title").textContent = step.title;
        $("os3-subtitle").textContent = step.subtitle;
        $("os3-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("os3-scene").innerHTML = step.scene;
        $("os3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("os3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

When it seems that your browser, music, and editor run “at the same time”, the OS scheduler is actually switching between them hundreds of times a second. It happens so fast that you do not notice the switches.

---

## Part 12. What is inside the processor

We already know that a CPU is built from transistors and gates. Now let's look at it through a programmer's eyes: what blocks it has and how they are connected.

<figure class="embedded-interactive" id="section-viz-exec1">
  <div class="interactive-meta">Interactive 17</div>
  <h3>What is inside the processor</h3>
  <p class="interactive-desc">6 steps: the three parts of a CPU → the ALU computes → the registers hold data → the CU controls → the ISA as the processor's language → different ISAs for different architectures</p>
  <div class="interactive-svg-wrap">
<svg id="viz-exec1" viewBox="0 0 960 680" width="100%" role="img" aria-label="The inside of a processor">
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
    <text id="e1-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. The CPU consists of three parts",
          subtitle: "Inside the processor there are three key units, each with its own role",
          scene: `
            <rect x="180" y="160" width="600" height="380" class="box-blue"/>
            <text x="200" y="190" class="text" font-size="18" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="220" y="220" width="260" height="120" class="box-blue"/>
            <text x="350" y="265" text-anchor="middle" class="text" font-weight="700">ALU</text>
            <text x="350" y="290" text-anchor="middle" class="small">arithmetic logic</text>
            <text x="350" y="310" text-anchor="middle" class="small">unit</text>

            <rect x="500" y="220" width="260" height="120" class="box-blue"/>
            <text x="630" y="265" text-anchor="middle" class="text" font-weight="700">Registers</text>
            <text x="630" y="290" text-anchor="middle" class="small">ultra-fast memory</text>
            <text x="630" y="310" text-anchor="middle" class="small">inside the CPU</text>

            <rect x="220" y="370" width="540" height="140" class="box-blue"/>
            <text x="490" y="415" text-anchor="middle" class="text" font-weight="700">CU — Control Unit</text>
            <text x="490" y="440" text-anchor="middle" class="small">the control unit, the “conductor”</text>
            <text x="490" y="465" text-anchor="middle" class="small">tells the ALU and registers what to do</text>

            <text x="480" y="585" text-anchor="middle" class="small">Let's look at each part separately</text>
          `
        },
        {
          title: "Step 2. ALU: arithmetic and logic",
          subtitle: "All of the processor's calculations happen here",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-blue" stroke-dasharray="3 3"/>
            <text x="200" y="200" class="text" font-size="16" fill="#5E5850">CPU</text>

            <rect x="220" y="220" width="260" height="120" class="box-blue" stroke-width="2.5"/>
            <text x="350" y="270" text-anchor="middle" class="text" font-size="20" font-weight="800" fill="#3576C0">ALU</text>
            <text x="350" y="298" text-anchor="middle" class="small">the math happens here</text>

            <rect x="500" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="630" y="285" text-anchor="middle" class="small" fill="#cccccc">Registers</text>

            <rect x="220" y="370" width="540" height="140" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="490" y="440" text-anchor="middle" class="small" fill="#cccccc">CU</text>

            <text x="120" y="595" class="text" font-weight="700">The ALU can do:</text>
            <text x="270" y="595" class="small">+ − × ÷ · comparisons · AND/OR/NOT · bit shifts</text>
            <text x="120" y="620" class="small">For example: it takes 7 and 5 as input and returns 12</text>
          `
        },
        {
          title: "Step 3. Registers: the fastest memory",
          subtitle: "A few cells right inside the CPU for current numbers and addresses",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-blue" stroke-dasharray="3 3"/>
            <text x="200" y="200" class="text" font-size="16" fill="#5E5850">CPU</text>

            <rect x="220" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="350" y="285" text-anchor="middle" class="small" fill="#cccccc">ALU</text>

            <rect x="500" y="220" width="260" height="120" class="box-blue" stroke-width="2.5"/>
            <text x="630" y="255" text-anchor="middle" class="text" font-size="18" font-weight="800" fill="#3576C0">Registers</text>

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

            <text x="480" y="590" text-anchor="middle" class="small">RAM is far and slow, registers are right in the CPU (tens of times faster)</text>
          `
        },
        {
          title: "Step 4. CU: the control unit",
          subtitle: "The conductor of the orchestra: it reads an instruction and tells the others what to do",
          scene: `
            <rect x="180" y="170" width="600" height="380" class="box-blue" stroke-dasharray="3 3"/>
            <text x="200" y="200" class="text" font-size="16" fill="#5E5850">CPU</text>

            <rect x="220" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="350" y="285" text-anchor="middle" class="small" fill="#cccccc">ALU</text>

            <rect x="500" y="220" width="260" height="120" fill="none" stroke="#cccccc" stroke-width="1" stroke-dasharray="3 3" rx="14"/>
            <text x="630" y="285" text-anchor="middle" class="small" fill="#cccccc">Registers</text>

            <rect x="220" y="370" width="540" height="140" class="box-blue" stroke-width="2.5"/>
            <text x="490" y="410" text-anchor="middle" class="text" font-size="18" font-weight="800" fill="#3576C0">CU</text>
            <text x="490" y="438" text-anchor="middle" class="small">reads instructions from memory,</text>
            <text x="490" y="460" text-anchor="middle" class="small">decodes them</text>
            <text x="490" y="482" text-anchor="middle" class="small">and controls the ALU and registers</text>

            <line x1="350" y1="370" x2="350" y2="340" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e1-arrowBlue)"/>
            <line x1="630" y1="370" x2="630" y2="340" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e1-arrowBlue)"/>

            <text x="480" y="595" text-anchor="middle" class="small">The CU itself computes nothing, it only coordinates the work of the others</text>
          `
        },
        {
          title: "Step 5. ISA: the processor's vocabulary",
          subtitle: "Instruction Set Architecture: the list of instructions a CPU can execute",
          scene: `
            <rect x="280" y="140" width="400" height="80" class="box-yellow"/>
            <text x="480" y="175" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#C29E08">ISA</text>
            <text x="480" y="200" text-anchor="middle" class="small">Instruction Set Architecture</text>

            <rect x="120" y="260" width="720" height="240" class="box-blue"/>
            <text x="480" y="290" text-anchor="middle" class="small" fill="#3576C0">examples of x86 ISA instructions:</text>

            <rect x="150" y="310" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="170" y="335" class="mono">MOV EAX, 7</text>
            <text x="320" y="335" class="small">→ put 7 into register EAX</text>

            <rect x="490" y="310" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="510" y="335" class="mono">ADD EAX, EBX</text>
            <text x="670" y="335" class="small">→ add EAX and EBX</text>

            <rect x="150" y="360" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="170" y="385" class="mono">CMP EAX, 10</text>
            <text x="320" y="385" class="small">→ compare EAX and 10</text>

            <rect x="490" y="360" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="510" y="385" class="mono">JMP 0xF4</text>
            <text x="660" y="385" class="small">→ jump to address 0xF4</text>

            <rect x="150" y="410" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="170" y="435" class="mono">PUSH EAX</text>
            <text x="320" y="435" class="small">→ push EAX to stack</text>

            <rect x="490" y="410" width="320" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="510" y="435" class="mono">RET</text>
            <text x="600" y="435" class="small">→ return from a function</text>

            <text x="480" y="475" text-anchor="middle" class="small">…and several hundred more commands like these</text>

            <text x="480" y="570" text-anchor="middle" class="text">ISA: the processor's “language” that programs use to talk to it</text>
          `
        },
        {
          title: "Step 6. Different processors, different ISAs",
          subtitle: "x86, ARM, RISC-V: each architecture has its own instruction set",
          scene: `
            <rect x="40" y="170" width="280" height="200" class="box-blue"/>
            <text x="180" y="210" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">x86 / x64</text>
            <text x="180" y="240" text-anchor="middle" class="small">Intel, AMD</text>
            <line x1="60" y1="255" x2="300" y2="255" stroke="#e0e0e0" stroke-width="1"/>
            <text x="180" y="285" text-anchor="middle" class="mono">MOV EAX, 7</text>
            <text x="180" y="310" text-anchor="middle" class="mono">ADD EAX, EBX</text>
            <text x="180" y="340" text-anchor="middle" class="small">~1500 instructions</text>

            <rect x="340" y="170" width="280" height="200" class="box-blue"/>
            <text x="480" y="210" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">ARM</text>
            <text x="480" y="240" text-anchor="middle" class="small">Apple, phones, IoT</text>
            <line x1="360" y1="255" x2="600" y2="255" stroke="#e0e0e0" stroke-width="1"/>
            <text x="480" y="285" text-anchor="middle" class="mono">MOV R0, #7</text>
            <text x="480" y="310" text-anchor="middle" class="mono">ADD R0, R0, R1</text>
            <text x="480" y="340" text-anchor="middle" class="small">~400 instructions</text>

            <rect x="640" y="170" width="280" height="200" class="box-blue"/>
            <text x="780" y="210" text-anchor="middle" class="text" font-size="18" font-weight="700" fill="#3576C0">RISC-V</text>
            <text x="780" y="240" text-anchor="middle" class="small">open architecture</text>
            <line x1="660" y1="255" x2="900" y2="255" stroke="#e0e0e0" stroke-width="1"/>
            <text x="780" y="285" text-anchor="middle" class="mono">li x5, 7</text>
            <text x="780" y="310" text-anchor="middle" class="mono">add x5, x5, x6</text>
            <text x="780" y="340" text-anchor="middle" class="small">~50 basic ones</text>

            <text x="480" y="430" text-anchor="middle" class="text">The same operation, “put 7 into a register and add another one”,</text>
            <text x="480" y="460" text-anchor="middle" class="text">is written differently in different ISAs</text>

            <text x="480" y="525" text-anchor="middle" class="small">So program files for x86 will not run on ARM: they must be recompiled</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("e1-title").textContent = step.title;
        $("e1-subtitle").textContent = step.subtitle;
        $("e1-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("e1-scene").innerHTML = step.scene;
        $("e1-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("e1-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

Every processor has its own “vocabulary”: the set of commands it understands. It is called the ISA (Instruction Set Architecture). Intel has its own, ARM has its own, RISC-V has its own. That is why a program compiled for Intel will not run on an iPhone: it has a different ISA.

---

## Part 13. How the processor executes instructions

Every instruction goes through the same cycle of four phases. It repeats billions of times a second, and all your apps, games, and TikToks run on it.

<figure class="embedded-interactive" id="section-viz-exec2">
  <div class="interactive-meta">Interactive 18</div>
  <h3>The execution cycle: Fetch → Decode → Execute → Writeback</h3>
  <p class="interactive-desc">7 steps: overview of the four phases → Fetch (get the instruction) → Decode (work out what it means) → Execute (do it) → Writeback (save the result) → the IP moves on → clock cycles and the pipeline</p>
  <div class="interactive-svg-wrap">
<svg id="viz-exec2" viewBox="0 0 960 680" width="100%" role="img" aria-label="The instruction execution cycle">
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
    <text id="e2-nextText" x="810" y="627" class="btn-text">Next</text>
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
          title: "Step 1. Every instruction goes through four phases",
          subtitle: "The CPU runs the same cycle again and again, for every instruction",
          scene: `
            <rect x="60" y="280" width="180" height="100" class="box-blue"/>
            <text x="150" y="320" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Fetch</text>
            <text x="150" y="345" text-anchor="middle" class="small">get the command</text>

            <line x1="240" y1="330" x2="290" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="290" y="280" width="180" height="100" class="box-yellow"/>
            <text x="380" y="320" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Decode</text>
            <text x="380" y="345" text-anchor="middle" class="small">decode it</text>

            <line x1="470" y1="330" x2="520" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="520" y="280" width="180" height="100" class="box-yellow"/>
            <text x="610" y="320" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Execute</text>
            <text x="610" y="345" text-anchor="middle" class="small">execute it</text>

            <line x1="700" y1="330" x2="750" y2="330" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="750" y="280" width="180" height="100" class="box-green"/>
            <text x="840" y="320" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Writeback</text>
            <text x="840" y="345" text-anchor="middle" class="small">save it</text>

            <path d="M 840,380 Q 840,460 480,460 Q 150,460 150,380" fill="none" stroke="#5E5850" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#e2-arrowGray)"/>
            <text x="480" y="485" text-anchor="middle" class="small">after Writeback, Fetch the next instruction</text>

            <text x="480" y="555" text-anchor="middle" class="text">This cycle repeats billions of times a second</text>
          `
        },
        {
          title: "Step 2. FETCH: get the instruction from memory",
          subtitle: "The Instruction Pointer (IP) shows which instruction is next",
          scene: `
            <rect x="80" y="170" width="320" height="280" class="box-blue"/>
            <text x="100" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <text x="240" y="230" text-anchor="middle" class="small">the IP register (Instruction Pointer)</text>
            <rect x="120" y="245" width="240" height="50" class="box-blue" stroke-width="2.5"/>
            <text x="240" y="278" text-anchor="middle" class="mono" font-size="18">IP = 0xF1</text>

            <text x="240" y="335" text-anchor="middle" class="small">holds the address of the next</text>
            <text x="240" y="355" text-anchor="middle" class="small">instruction to execute</text>

            <line x1="400" y1="300" x2="560" y2="300" stroke="#3576C0" stroke-width="2.5" marker-end="url(#e2-arrowBlue)"/>
            <text x="480" y="285" text-anchor="middle" class="small" fill="#3576C0">give me the instruction</text>
            <text x="480" y="320" text-anchor="middle" class="small" fill="#3576C0">at address 0xF1</text>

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

            <text x="480" y="510" text-anchor="middle" class="text">The CPU sends an address → RAM returns the instruction at that address</text>
          `
        },
        {
          title: "Step 3. DECODE: work out the command",
          subtitle: "Raw bytes turn into a clear instruction + its arguments",
          scene: `
            <rect x="80" y="180" width="320" height="160" class="box-blue"/>
            <text x="240" y="220" text-anchor="middle" class="small">came from RAM:</text>
            <text x="240" y="260" text-anchor="middle" class="mono" font-size="18">10111000 00000111</text>
            <text x="240" y="295" text-anchor="middle" class="small">just 16 bits, they mean nothing yet</text>

            <line x1="400" y1="260" x2="560" y2="260" stroke="#C29E08" stroke-width="2.5" marker-end="url(#e2-arrowYellow)"/>
            <text x="480" y="245" text-anchor="middle" class="small" fill="#C29E08">The CU decodes</text>

            <rect x="560" y="180" width="320" height="160" class="box-yellow"/>
            <text x="720" y="220" text-anchor="middle" class="small">The CU recognized:</text>
            <text x="720" y="252" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">this is MOV</text>
            <text x="720" y="280" text-anchor="middle" class="small">destination register: EAX</text>
            <text x="720" y="302" text-anchor="middle" class="small">value: 7</text>

            <rect x="200" y="400" width="560" height="120" class="box-yellow"/>
            <text x="480" y="438" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">The CU now knows three things:</text>
            <text x="480" y="468" text-anchor="middle" class="small">which operation to do (MOV) · where to get the data (the number 7)</text>
            <text x="480" y="490" text-anchor="middle" class="small">where to put the result (register EAX)</text>

            <text x="480" y="575" text-anchor="middle" class="small">Different ISAs have different formats, so ARM bits are decoded differently</text>
          `
        },
        {
          title: "Step 4. EXECUTE: do the operation",
          subtitle: "The CU sends the command to the ALU or directly to the registers",
          scene: `
            <rect x="80" y="170" width="800" height="350" class="box-blue"/>
            <text x="100" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <rect x="140" y="230" width="240" height="100" class="box-blue"/>
            <text x="260" y="270" text-anchor="middle" class="text" font-weight="700">ALU</text>
            <text x="260" y="295" text-anchor="middle" class="small">7 + 5</text>
            <text x="260" y="315" text-anchor="middle" class="mono">= 12</text>

            <line x1="380" y1="280" x2="450" y2="280" stroke="#3576C0" stroke-width="2.5" marker-end="url(#e2-arrowBlue)"/>

            <rect x="450" y="230" width="240" height="100" class="box-blue"/>
            <text x="570" y="270" text-anchor="middle" class="text" font-weight="700">Registers</text>
            <text x="570" y="295" text-anchor="middle" class="small">temporarily hold</text>
            <text x="570" y="315" text-anchor="middle" class="small">the result</text>

            <rect x="140" y="370" width="650" height="120" class="box-blue"/>
            <text x="465" y="410" text-anchor="middle" class="text" font-weight="700">The CU gave an order</text>
            <text x="465" y="438" text-anchor="middle" class="small">“ALU, add EAX and EBX”</text>
            <text x="465" y="462" text-anchor="middle" class="small">and waited for the result</text>

            <line x1="260" y1="370" x2="260" y2="330" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e2-arrowBlue)"/>
            <line x1="570" y1="370" x2="570" y2="330" stroke="#3576C0" stroke-width="1.5" marker-end="url(#e2-arrowBlue)"/>

            <text x="480" y="580" text-anchor="middle" class="small">Simple instructions (MOV) do without the ALU; arithmetic and logic always go through it</text>
          `
        },
        {
          title: "Step 5. WRITEBACK: write the result",
          subtitle: "The result is saved back to a register or to RAM",
          scene: `
            <rect x="80" y="170" width="320" height="280" class="box-blue"/>
            <text x="100" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">CPU</text>

            <text x="240" y="240" text-anchor="middle" class="small">The ALU computed:</text>
            <rect x="120" y="255" width="240" height="50" class="box-green"/>
            <text x="240" y="288" text-anchor="middle" class="mono" font-size="18" fill="#73B222">result = 12</text>

            <text x="240" y="345" text-anchor="middle" class="small">it has to be put somewhere</text>

            <line x1="400" y1="280" x2="560" y2="280" stroke="#73B222" stroke-width="2.5" marker-end="url(#e2-arrowGreen)"/>
            <text x="480" y="265" text-anchor="middle" class="small" fill="#73B222">write to EAX</text>

            <rect x="560" y="170" width="320" height="280" class="box-blue"/>
            <text x="580" y="200" class="text" font-size="16" font-weight="700" fill="#3576C0">Registers</text>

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

            <text x="480" y="505" text-anchor="middle" class="text">The result is written, the CPU state is updated</text>
          `
        },
        {
          title: "Step 6. The IP moves on → the next cycle",
          subtitle: "After Writeback the CU updates the Instruction Pointer and starts Fetch again",
          scene: `
            <rect x="120" y="170" width="720" height="120" class="box-blue"/>
            <text x="140" y="200" class="small" fill="#3576C0">after executing the instruction at 0xF1:</text>

            <rect x="160" y="220" width="280" height="50" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
            <text x="180" y="252" class="mono">IP was: 0xF1</text>

            <line x1="450" y1="245" x2="510" y2="245" stroke="#3576C0" stroke-width="2.5" marker-end="url(#e2-arrowBlue)"/>

            <rect x="520" y="220" width="280" height="50" class="box-blue" stroke-width="2.5"/>
            <text x="540" y="252" class="mono" font-weight="700">IP is now: 0xF2</text>

            <line x1="480" y1="290" x2="480" y2="320" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="120" y="335" width="160" height="80" class="box-blue"/>
            <text x="200" y="370" text-anchor="middle" class="text" font-weight="700" fill="#3576C0">Fetch</text>
            <text x="200" y="395" text-anchor="middle" class="small">at 0xF2</text>

            <line x1="280" y1="375" x2="320" y2="375" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="320" y="335" width="160" height="80" class="box-yellow"/>
            <text x="400" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Decode</text>

            <line x1="480" y1="375" x2="520" y2="375" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="520" y="335" width="160" height="80" class="box-yellow"/>
            <text x="600" y="370" text-anchor="middle" class="text" font-weight="700" fill="#C29E08">Execute</text>

            <line x1="680" y1="375" x2="720" y2="375" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>

            <rect x="720" y="335" width="160" height="80" class="box-green"/>
            <text x="800" y="370" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Writeback</text>

            <text x="480" y="490" text-anchor="middle" class="text">The cycle starts over, and so on until the program ends</text>
          `
        },
        {
          title: "Step 7. Inside one CPU clock cycle",
          subtitle: "At 3 GHz a processor makes 3 billion of these cycles a second",
          scene: `
            <text x="480" y="155" text-anchor="middle" class="text" font-weight="700">CPU clock rate 3 GHz = 3 000 000 000 cycles per second</text>

            <line x1="60" y1="280" x2="900" y2="280" stroke="#5E5850" stroke-width="2" marker-end="url(#e2-arrowGray)"/>
            <text x="895" y="307" class="small" text-anchor="end">time</text>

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

            <text x="480" y="335" text-anchor="middle" class="small">one such cycle takes about 0.3 nanoseconds</text>

            <rect x="180" y="380" width="600" height="120" class="box-red"/>
            <text x="480" y="418" text-anchor="middle" class="text" font-weight="700" fill="#C30B0A">Pipeline</text>
            <text x="480" y="448" text-anchor="middle" class="small">real CPUs execute several instructions at the same time (pipeline)</text>
            <text x="480" y="472" text-anchor="middle" class="small">while one is in Execute, the next is in Decode, and one more is in Fetch</text>

            <text x="480" y="580" text-anchor="middle" class="small">So the speed ≫ the simple formula “clock rate × 1 instruction per cycle”</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("e2-title").textContent = step.title;
        $("e2-subtitle").textContent = step.subtitle;
        $("e2-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("e2-scene").innerHTML = step.scene;
        $("e2-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("e2-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

Let's watch a small four-line program go through the CPU, cycle by cycle.

<figure class="embedded-interactive" id="section-viz-exec3">
  <div class="interactive-meta">Interactive 19</div>
  <h3>Running a program step by step</h3>
  <p class="interactive-desc">7 steps: the program is loaded → cycle 1 (a=7) → cycle 2 (b=5) → cycle 3 (c=a+b, using the ALU) → cycle 4 (print) → the state after the program → the whole path from Python to execution</p>
  <div class="interactive-svg-wrap">
<svg id="viz-exec3" viewBox="0 0 960 680" width="100%" role="img" aria-label="Step-by-step program execution">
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
    <text id="e3-nextText" x="810" y="627" class="btn-text">Next</text>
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

          <text x="100" y="260" class="small">Registers:</text>
          <rect x="100" y="275" width="170" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
          <text x="115" y="300" class="mono">EAX (a):</text>
          <text x="255" y="300" text-anchor="end" class="mono">${eax}</text>

          <rect x="290" y="275" width="170" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
          <text x="305" y="300" class="mono">EBX (b):</text>
          <text x="445" y="300" text-anchor="end" class="mono">${ebx}</text>

          <rect x="100" y="320" width="170" height="40" fill="#ffffff" stroke="#3576C0" stroke-width="1" rx="6"/>
          <text x="115" y="345" class="mono">ECX (c):</text>
          <text x="255" y="345" text-anchor="end" class="mono">${ecx}</text>

          <text x="100" y="395" class="small">Program output:</text>
          <rect x="100" y="410" width="360" height="100" class="box-green"/>
          <text x="120" y="445" class="mono" fill="#73B222">${out}</text>

          <rect x="520" y="120" width="380" height="420" class="box-yellow"/>
          <text x="540" y="150" class="text" font-size="16" font-weight="700" fill="#C29E08">RAM (program)</text>

          ${ramRow("0xF1", "MOV EAX, 7",   "// a = 7",      180)}
          ${ramRow("0xF2", "MOV EBX, 5",   "// b = 5",      225)}
          ${ramRow("0xF3", "ADD EAX, EBX", "// c = a+b",    270)}
          ${ramRow("0xF4", "PRINT EAX",    "// print(c)",   315)}

          <text x="480" y="595" text-anchor="middle" class="text">${note}</text>
        `;
      }

      const steps = [
        {
          title: "Step 1. The program is loaded into memory",
          subtitle: "Each line of code became an instruction at a specific RAM address",
          scene: layout({
            ip: "0xF1",
            eax: "—", ebx: "—", ecx: "—",
            out: "",
            highlight: null,
            note: "The registers are empty, the IP points to the first instruction: ready to start"
          })
        },
        {
          title: "Step 2. Cycle 1: executing a = 7  (address 0xF1)",
          subtitle: "Fetch 0xF1 → Decode MOV EAX,7 → Execute (just a value) → Writeback to EAX",
          scene: layout({
            ip: "0xF1 → 0xF2",
            eax: "7", ebx: "—", ecx: "—",
            out: "",
            highlight: "0xF1",
            note: "EAX = 7. The IP moves to 0xF2: the next instruction is ready"
          })
        },
        {
          title: "Step 3. Cycle 2: executing b = 5  (address 0xF2)",
          subtitle: "The same cycle of 4 phases, but another instruction and another register",
          scene: layout({
            ip: "0xF2 → 0xF3",
            eax: "7", ebx: "5", ecx: "—",
            out: "",
            highlight: "0xF2",
            note: "EBX = 5. EAX is untouched, it is still 7"
          })
        },
        {
          title: "Step 4. Cycle 3: computing c = a + b  (address 0xF3)",
          subtitle: "ADD: the ALU gets to work for the first time",
          scene: layout({
            ip: "0xF3 → 0xF4",
            eax: "12", ebx: "5", ecx: "—",
            out: "",
            highlight: "0xF3",
            note: "The ALU is active: it added EAX(7) and EBX(5), the result 12 went back to EAX"
          }) + `
            <rect x="290" y="320" width="170" height="40" class="box-yellow" stroke-width="2.5"/>
            <text x="375" y="346" text-anchor="middle" class="mono" font-weight="700" fill="#C29E08">ALU: 7+5</text>
          `
        },
        {
          title: "Step 5. Cycle 4: printing the result  (address 0xF4)",
          subtitle: "PRINT EAX: the CPU sends the value from EAX to the output device",
          scene: layout({
            ip: "0xF4 → end",
            eax: "12", ebx: "5", ecx: "—",
            out: "12",
            highlight: "0xF4",
            note: "12 appeared on the screen (or in the console). The program has finished"
          })
        },
        {
          title: "Step 6. What is left after the program",
          subtitle: "The registers still hold the last values, but the program has finished",
          scene: layout({
            ip: "end of program",
            eax: "12", ebx: "5", ecx: "—",
            out: "12",
            highlight: null,
            note: "The variable c is not in the registers: the compiler optimized it into EAX"
          })
        },
        {
          title: "Step 7. What we have just seen",
          subtitle: "Four lines of Python turned into 4 Fetch-Decode-Execute-Writeback cycles",
          scene: `
            <text x="480" y="125" text-anchor="middle" class="text" font-weight="700">A program of 4 lines</text>

            <rect x="80" y="150" width="400" height="180" class="box-blue"/>
            <text x="100" y="180" class="small" fill="#3576C0">Python (what a person wrote)</text>
            <text x="110" y="215" class="mono">a = 7</text>
            <text x="110" y="240" class="mono">b = 5</text>
            <text x="110" y="265" class="mono">c = a + b</text>
            <text x="110" y="290" class="mono">print(c)</text>

            <line x1="480" y1="240" x2="540" y2="240" stroke="#5E5850" stroke-width="2" marker-end="url(#e3-arrowGray)"/>

            <rect x="540" y="150" width="380" height="180" class="box-yellow"/>
            <text x="560" y="180" class="small" fill="#C29E08">machine code (what the CPU executed)</text>
            <text x="570" y="215" class="mono">0xF1: MOV EAX, 7</text>
            <text x="570" y="240" class="mono">0xF2: MOV EBX, 5</text>
            <text x="570" y="265" class="mono">0xF3: ADD EAX, EBX</text>
            <text x="570" y="290" class="mono">0xF4: PRINT EAX</text>

            <rect x="180" y="370" width="600" height="160" class="box-green"/>
            <text x="480" y="405" text-anchor="middle" class="text" font-weight="700" fill="#73B222">Summary</text>
            <text x="480" y="435" text-anchor="middle" class="small">The CPU ran the Fetch-Decode-Execute-Writeback cycle four times</text>
            <text x="480" y="460" text-anchor="middle" class="small">The IP moved: 0xF1 → 0xF2 → 0xF3 → 0xF4</text>
            <text x="480" y="490" text-anchor="middle" class="small">A real program makes millions of these cycles for a single mouse click</text>
          `
        }
      ];

      let currentStep = 0;

      function renderStep() {
        const step = steps[currentStep];
        $("e3-title").textContent = step.title;
        $("e3-subtitle").textContent = step.subtitle;
        $("e3-counter").textContent = (currentStep + 1) + " of " + steps.length;
        $("e3-scene").innerHTML = step.scene;
        $("e3-prevGroup").style.display = currentStep === 0 ? "none" : "block";
        $("e3-nextText").textContent = currentStep === steps.length - 1 ? "↻" : "Next";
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

The program <code>a=7; b=5; c=a+b; print(c)</code> went through four Fetch-Decode-Execute-Writeback cycles. The CPU read the instructions, the ALU added the numbers, the registers held the intermediate values, and the result appeared on the screen. All this work was done by electrons running through transistors.

---

## Conclusion: the whole picture

Let's put together everything we have covered:

- At the bottom are <strong>electrons</strong>: tiny particles with a negative charge that can move through wires.
- Their movement is called <strong>electric current</strong>. We have learned to turn current on and off.
- The simplest controllable current switch is the <strong>transistor</strong>, a small part with three legs.
- By connecting transistors in particular ways, we get <strong>logic gates</strong>: NOT, AND, OR. They can already make decisions about zeros and ones.
- These zeros and ones form numbers by the rules of the <strong>binary system</strong>. Several transistors side by side store a number.
- Any data (text, pictures, sound) can be <strong>encoded as numbers</strong>. Every letter, every pixel, every sound has its own numeric code.
- Gates are assembled into more complex blocks: <strong>adders, flip-flops, multiplexers</strong>. They provide arithmetic and memory.
- These blocks form the <strong>functional units of the CPU</strong>: the ALU (computes), the registers (hold data), the CU (controls).
- Together the units form a <strong>processor</strong> that can execute instructions from its “vocabulary”, the ISA.
- The processor works with <strong>memory</strong> (RAM, ROM) and with <strong>input/output devices</strong> through drivers.
- All of this is managed by the <strong>operating system</strong>: it allocates resources, runs programs, and switches context.
- Programs are written in <strong>programming languages</strong>: their code is translated into machine code either in advance (compiler) or on the fly (interpreter).
- A running program is called a <strong>process</strong>, and it can have many <strong>threads</strong> of execution.
- When the CPU is working, it runs the <strong>Fetch-Decode-Execute-Writeback</strong> cycle billions of times a second.

When you write an ordinary <code>print('Hello world')</code> in Python, this whole chain goes into action. The interpreter translates your line into bytecode, then into machine instructions. The OS loads the process into memory. The CPU reads the instructions one after another, the ALU and the registers exchange data, and millions of transistors open and close. And letters appear on your screen.

The work of a computer comes down to <strong>a flow of electrons through billions of tiny doors</strong>, and now you know every level between them and your program.

---

## Further reading

- <a href="https://thecode.media/gumanitarniy-tok/">Maxim Ilyakhov's article about current</a> (in Russian): a plain-language explanation of electricity that the second interactive is based on.
- <a href="https://www.youtube.com/watch?v=oI_X2cMHNe0">Veritasium's video on how current really moves</a>: for those who want to know what the “electrons flow like water” analogy simplifies.
- <a href="https://www.felixcloutier.com/x86/index.html">Felix Cloutier's x86 instruction reference</a>: a reference of all Intel x86 ISA instructions, if you want to look at a processor's real “language”.
