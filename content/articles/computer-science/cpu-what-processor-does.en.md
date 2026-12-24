



<p class="lead">
  A processor works in a loop: it pulls one byte at a time from memory, reads the instruction in the first byte and its arguments in the next ones, and updates a single counter. Everything else in the x86 architecture, from the nested RAX register to the pipeline and the branch predictor, is built on top of these two actions.
</p>

<p>
  We will take one tiny C program, build it into a real twenty bytes of machine code, put them in memory at address <code>1000h</code>, and follow the whole path: how a byte travels over the bus, how it becomes an instruction, what changes in the registers, and how many cycles it takes. At the end we will compare this with how a processor that was not released in 1978 does the same thing.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Before you start</span> <strong>Bits, bytes, and hexadecimal notation</strong>
    <p>It is enough to remember that 1 byte is 8 bits and that <code>B8h</code> is just the number 184.</p>
  </div>
  <div class="contract-card">
    <span>Running example</span> <strong>A program of seven instructions</strong>
    <p>20 bytes at addresses 1000h–1013h. The same bytes in all eight scenes.</p>
  </div>
  <div class="contract-card">
    <span>What you will get</span> <strong>You will calculate the running time of a program</strong>
    <p>From the machine code you will be able to tell what ends up in AX and how many cycles it takes.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Color key of the article">
  <span><i style="background:#3576C0"></i>data, bytes, memory</span> <span><i style="background:#C29E08"></i>processor operation and cycles</span> <span><i style="background:#73B222"></i>result</span> <span><i style="background:#C30B0A"></i>what is not executed or breaks</span>
</div>


<div class="callout-blue">
  <strong>How to use the interactives:</strong> press “Next” and look only at the bright part of the diagram. The objects stay in place, and only the highlighted spot changes from step to step. The arrow keys work when the scene is in focus.
</div>

## Part 1. Registers: all of the processor's fast memory

<p>
  <strong>A processor architecture</strong> is the set of rules by which a processor executes instructions and manages data. A program built for x86 will not run on an ARM smartphone, and the reason is not a lack of power: a different architecture has a different instruction set, different registers, and different rules for encoding them. We will talk about x86, the line that began with the 16-bit Intel 8086 in 1978 and lives on in today's x86-64.
</p>

<p>
  <strong>The word size</strong> of a processor is the size of the piece of data it handles at once: 2 bytes for a 16-bit processor, 4 for a 32-bit one, 8 for a 64-bit one. It keeps these pieces in <strong>registers</strong>, memory cells right on the chip. There are few of them, and they are tiny: the 8086 has only eight general-purpose registers of 16 bits each, that is, <em>sixteen bytes</em> for all of the processor's fastest memory. In return, accessing a register costs one cycle, while accessing main memory costs two to three hundred.
</p>

<p>
  Each register is split in half: the high byte <code>AH</code> and the low byte <code>AL</code>. When 32-bit processors appeared, old programs had to keep working, so <code>AX</code> was not thrown away but placed inside the new 32-bit <code>EAX</code>. Later <code>EAX</code> was placed inside the 64-bit <code>RAX</code>. The result is a nesting doll in which all four names point to different pieces of the same place.
</p>

<div class="stage" id="stageReg" tabindex="0">
  <div class="stage-figure">
<svg id="rg" viewBox="0 0 960 584" role="img" aria-label="Nested x86 registers: RAX contains EAX, EAX contains AX, AX consists of AH and AL; below are the eight general-purpose registers and the special-purpose registers">
  <style>
    #rg { font-family: Helvetica, Arial, sans-serif; }
    #rg .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #rg .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #rg .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #rg .cell{ fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.3; }
    #rg .lbl { font-size: 15px; fill: #111111; }
    #rg .nm  { font-size: 16px; fill: #111111; font-weight: 700; }
    #rg .cap { font-size: 13px; fill: #5E5850; }
    #rg .sm  { font-size: 12px; fill: #5E5850; }
    #rg .hex { font-size: 15px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #rg .dash{ stroke: #5E5850; stroke-width: 1.2; stroke-dasharray: 4 4; fill: none; }
    #rg .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #rg .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #rg .pt  { font-size: 15px; fill: #111111; }
    #rg .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">A REGISTER: A MEMORY CELL INSIDE THE PROCESSOR ITSELF</text>

  <g data-key="rax">
    <text x="288" y="118" class="nm" text-anchor="end">RAX · 64 bits</text>
    <rect x="300" y="88" width="75" height="48" class="cell"/>
    <rect x="375" y="88" width="75" height="48" class="cell"/>
    <rect x="450" y="88" width="75" height="48" class="cell"/>
    <rect x="525" y="88" width="75" height="48" class="cell"/>
    <rect x="600" y="88" width="75" height="48" class="cell"/>
    <rect x="675" y="88" width="75" height="48" class="cell"/>
    <rect x="750" y="88" width="75" height="48" class="cell"/>
    <rect x="825" y="88" width="75" height="48" class="cell"/>
    <path d="M600 136 V166" class="dash"/>
    <path d="M900 136 V166" class="dash"/>
  </g>

  <g data-key="eax">
    <text x="588" y="196" class="nm" text-anchor="end">EAX · 32 bits</text>
    <rect x="600" y="166" width="75" height="48" class="cell"/>
    <rect x="675" y="166" width="75" height="48" class="cell"/>
    <rect x="750" y="166" width="75" height="48" class="cell"/>
    <rect x="825" y="166" width="75" height="48" class="cell"/>
    <path d="M750 214 V244" class="dash"/>
    <path d="M900 214 V244" class="dash"/>
  </g>

  <g data-key="ax16">
    <text x="738" y="274" class="nm" text-anchor="end">AX · 16 bits</text>
    <rect x="750" y="244" width="75" height="48" class="cell"/>
    <rect x="825" y="244" width="75" height="48" class="cell"/>
  </g>

  <g data-key="ahal">
    <text x="781" y="312" class="cap" text-anchor="middle">AH: high</text>
    <text x="868" y="312" class="cap" text-anchor="middle">AL: low</text>
  </g>

  <g data-key="vals">
    <text x="337" y="119" class="hex" text-anchor="middle">00</text>
    <text x="412" y="119" class="hex" text-anchor="middle">00</text>
    <text x="487" y="119" class="hex" text-anchor="middle">00</text>
    <text x="562" y="119" class="hex" text-anchor="middle">00</text>
    <text x="637" y="119" class="hex" text-anchor="middle">00</text>
    <text x="712" y="119" class="hex" text-anchor="middle">00</text>
    <text x="787" y="119" class="hex" text-anchor="middle">00</text>
    <text x="862" y="119" class="hex" text-anchor="middle">0A</text>
    <text x="637" y="197" class="hex" text-anchor="middle">00</text>
    <text x="712" y="197" class="hex" text-anchor="middle">00</text>
    <text x="787" y="197" class="hex" text-anchor="middle">00</text>
    <text x="862" y="197" class="hex" text-anchor="middle">0A</text>
    <text x="787" y="275" class="hex" text-anchor="middle">00</text>
    <text x="862" y="275" class="hex" text-anchor="middle">0A</text>
  </g>

  <g data-key="gp">
    <text x="60" y="348" class="cap">8 general-purpose registers of 16 bits: all the fast memory of the 8086</text>
    <rect x="60"  y="360" width="96" height="42" class="bx"/>
    <rect x="166" y="360" width="96" height="42" class="bx"/>
    <rect x="272" y="360" width="96" height="42" class="bx"/>
    <rect x="378" y="360" width="96" height="42" class="bx"/>
    <rect x="484" y="360" width="96" height="42" class="bx"/>
    <rect x="590" y="360" width="96" height="42" class="bx"/>
    <rect x="696" y="360" width="96" height="42" class="bx"/>
    <rect x="802" y="360" width="96" height="42" class="bx"/>
    <text x="108" y="387" class="nm" text-anchor="middle">AX</text>
    <text x="214" y="387" class="nm" text-anchor="middle">BX</text>
    <text x="320" y="387" class="nm" text-anchor="middle">CX</text>
    <text x="426" y="387" class="nm" text-anchor="middle">DX</text>
    <text x="532" y="387" class="nm" text-anchor="middle">SI</text>
    <text x="638" y="387" class="nm" text-anchor="middle">DI</text>
    <text x="744" y="387" class="nm" text-anchor="middle">BP</text>
    <text x="850" y="387" class="nm" text-anchor="middle">SP</text>
  </g>

  <g data-key="spec">
    <text x="60" y="430" class="cap">special-purpose registers: not for data but for control</text>
    <rect x="60"  y="442" width="198" height="46" class="by"/>
    <rect x="274" y="442" width="198" height="46" class="by"/>
    <rect x="488" y="442" width="198" height="46" class="by"/>
    <rect x="702" y="442" width="198" height="46" class="by"/>
    <text x="159" y="464" class="nm" text-anchor="middle">IP</text>
    <text x="373" y="464" class="nm" text-anchor="middle">FLAGS</text>
    <text x="587" y="464" class="nm" text-anchor="middle">CS · DS · SS</text>
    <text x="801" y="464" class="nm" text-anchor="middle">IR</text>
    <text x="159" y="481" class="sm" text-anchor="middle">next instruction address</text>
    <text x="373" y="481" class="sm" text-anchor="middle">comparison result</text>
    <text x="587" y="481" class="sm" text-anchor="middle">memory regions</text>
    <text x="801" y="481" class="sm" text-anchor="middle">current instruction</text>
  </g>

  <rect x="40" y="500" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="531" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="531" class="pt">8 registers × 16 bits = 16 bytes: the data the processor keeps at hand</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="531" class="pt">AX = 16 bits = 2 bytes, values from 0 to 65 535</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="531" class="pt">AX = AH · 256 + AL: two names for two halves of one place</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="531" class="pt">the low 16 bits of EAX are AX itself, it has no separate cell</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="531" class="pt">RAX ⊃ EAX ⊃ AX ⊃ AL: four names, one piece of silicon</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="531" class="pt">after mov ax, 10: AL = 0Ah, AH = 00h, AX = 000Ah = 10</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="531" class="pt">IP = 1000h: the address of the next instruction the processor will take</text></g>

  <text x="40" y="570" class="legend">blue: data and data registers · yellow: processor control</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="gp n1" data-focus="gp">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>Eight registers were enough for everything</h4>
      <p>The 8086 has eight general-purpose registers of 16 bits each. The small number has little to do with the era: registers are expensive and sit on the chip right next to the compute units, so there are always a handful of them, never thousands.</p>
      <p>x86-64 has sixteen registers. In half a century their number has doubled, while the amount of main memory has grown about a million times.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 n2" data-focus="ax16">
      <div class="step-kicker">Step 2 · size</div>
      <h4>AX takes two bytes, and that is the whole word size of the 8086</h4>
      <p>Sixteen bits hold numbers from 0 to 65 535. This is the size called the processor's word size: how much data it can take into work in one go.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal n3" data-focus="ahal">
      <div class="step-kicker">Step 3 · halves</div>
      <h4>The halves AH and AL are the same AX</h4>
      <p>A register can be addressed as a whole or byte by byte: <code>AH</code> is the high byte, <code>AL</code> is the low byte. They have no memory of their own, they are two windows onto the same pair of bytes. Write to <code>AL</code>, and the low half of <code>AX</code> changes.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax n4" data-focus="eax">
      <div class="step-kicker">Step 4 · extension</div>
      <h4>32 bits: AX was not thrown away but nested</h4>
      <p>When 32-bit processors appeared, old programs had to keep working. So the new register <code>EAX</code> was made an extension: its low 16 bits are literally <code>AX</code>, which an old program accesses by the old name and gets what it expects.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax rax n5" data-focus="rax">
      <div class="step-kicker">Step 5 · nesting doll</div>
      <h4>64 bits: the same operation once more</h4>
      <p>The trick was repeated with <code>RAX</code>: 64 bits, the low 32 of which are <code>EAX</code>. Four names describe nested pieces of one place, and x86 compatibility rests on this: code from 1978 can formally still run on a 2026 processor.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax rax vals n6" data-focus="vals">
      <div class="step-kicker">Step 6 · our numbers</div>
      <h4>The first instruction of the program puts 10 here</h4>
      <p>Our program begins with <code>mov ax, 10</code>. Ten in hexadecimal is <code>0Ah</code>. It fits in one byte, so it goes into <code>AL</code>, and <code>AH</code> stays zero. All the high bytes of <code>EAX</code> and <code>RAX</code> are zeros too, and exactly one cell changes in the whole diagram.</p>
    </div>
    <div class="step-panel" data-on="gp ax16 ahal eax rax vals spec n7" data-focus="spec">
      <div class="step-kicker">Step 7 · control</div>
      <h4>Separate registers that hold state instead of data</h4>
      <p>General-purpose registers store numbers. But the processor also has to remember which instruction to execute next (<code>IP</code>), how the last comparison ended (<code>FLAGS</code>), and which instruction it is decoding right now (<code>IR</code>). We will watch <code>IP</code> throughout the article: the way this one number changes shows which instructions the processor executes and in what order.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

<div class="callout-red">
  <strong>Careful with the phrase “word size sets the amount of memory”:</strong> people often write that “a processor can access addresses from 0 to 2<sup>word size</sup>”, but that is not so. The word size sets the width of the registers and data, while the amount of addressable memory depends on the number of address bus lines, and the two do not have to match. The 8086 has 16-bit registers but twenty address lines: 2<sup>20</sup> = 1 MB, not 64 KB. This mismatch is exactly why the 8086 got segment registers.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a processor has only tens of bytes of its own memory, and from here on we will look at how fast it can move data into these bytes and back.
</div>

---

## Part 2. The read cycle: how a byte travels over the bus

<p>
  We have filled the registers. Now we will see where their numbers come from. They come from memory. Main memory, ROM, and disk are all organized the same way: a set of numbered cells, each holding exactly one byte. This is <strong>byte addressing</strong>, and it has survived to this day unchanged.
</p>

<p>
  The processor and memory are connected by the <strong>system bus</strong>: a bundle of physical wires split into three groups. On the <strong>address bus</strong> the processor says which cell it wants; on the <strong>control bus</strong> it says what to do with that cell; on the <strong>data bus</strong> the answer arrives. The number of address bus lines sets how much memory the processor can reach:
</p>

<div class="math-display" data-tex="2^{16} = 64\ \text{KB}, \qquad 2^{20} = 1\ \text{MB}, \qquad 2^{32} = 4\ \text{GB}"></div>

<p>
  We use sixteen address lines in the example: it is simpler, and the original handbook section does the same. The real 8086 had twenty of them (hence the megabyte of memory), and on the 8088 some of the lines even took turns carrying the address and the data: multiplexing made the chip package cheaper. Modern buses are not multiplexed: address and data travel in parallel, because speed now matters more than price.
</p>

<p>
  The next detail trips up almost everyone. The lines are numbered from the lowest bit to the highest: <code>A0</code> is the lowest, <code>A15</code> is the highest. If you draw the wires from left to right in order of their numbers, the usual notation of a number comes out mirrored. The address <code>1000h</code> in binary is <code>0001 0000 0000 0000</code>, but on the lines <code>A0…A15</code> it looks like <code>0000 0000 0000 1000</code>. The number has not changed, only the order in which we look at it.
</p>

<div class="callout-blue">
  <strong>Active low.</strong> On the control bus the logic is inverted: a signal is <em>working</em> when it equals zero. The reason is the physics of the seventies: back then it was simpler and cheaper to switch a transistor circuit on with a low level than with a high one. So “reading” is written as <code>RD = 0, WR = 1</code>, and such signals are usually marked with a bar on top.
</div>

<p>
  Here is what happens on the wires, step by step, when the processor wants the byte at address <code>1000h</code>. This is the first byte of our program, and it will turn out to be <code>B8h</code>.
</p>

<div class="stage" id="stageBus" tabindex="0">
  <div class="stage-figure">
<svg id="bs" viewBox="0 0 960 572" role="img" aria-label="Timing diagram of a memory read cycle: clock signal, address bus, RD and WR signals, CE and OE responses, data bus">
  <style>
    #bs { font-family: Helvetica, Arial, sans-serif; }
    #bs .wave { stroke: #C29E08; stroke-width: 2; fill: none; }
    #bs .wctl { stroke: #5E5850; stroke-width: 2; fill: none; }
    #bs .busb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #bs .busg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #bs .idle { stroke: #B8B3A8; stroke-width: 1.4; stroke-dasharray: 5 5; fill: none; }
    #bs .tick { stroke: #E0DDD3; stroke-width: 1; stroke-dasharray: 3 4; }
    #bs .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bs .lbl { font-size: 14px; fill: #111111; }
    #bs .cap { font-size: 13px; fill: #5E5850; }
    #bs .sm  { font-size: 12px; fill: #5E5850; }
    #bs .red { font-size: 12px; fill: #C30B0A; }
    #bs .brace { stroke: #C29E08; stroke-width: 1.6; fill: none; }
    #bs .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #bs .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #bs .pt  { font-size: 15px; fill: #111111; }
    #bs .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">MEMORY READ CYCLE · WHAT HAPPENS ON THE WIRES</text>

  <g data-key="clk">
    <line x1="200" y1="70" x2="200" y2="430" class="tick"/>
    <line x1="375" y1="70" x2="375" y2="430" class="tick"/>
    <line x1="550" y1="70" x2="550" y2="430" class="tick"/>
    <line x1="725" y1="70" x2="725" y2="430" class="tick"/>
    <line x1="900" y1="70" x2="900" y2="430" class="tick"/>
    <text x="287" y="62" class="cap" text-anchor="middle">cycle 1</text>
    <text x="462" y="62" class="cap" text-anchor="middle">cycle 2</text>
    <text x="637" y="62" class="cap" text-anchor="middle">cycle 3</text>
    <text x="812" y="62" class="cap" text-anchor="middle">cycle 4</text>
    <text x="186" y="99" class="nm" text-anchor="end">CLK</text>
    <path d="M200 80 H287 V108 H375 V80 H462 V108 H550 V80 H637 V108 H725 V80 H812 V108 H900" class="wave"/>
  </g>

  <g data-key="addr">
    <text x="186" y="151" class="nm" text-anchor="end">A0…A15</text>
    <rect x="200" y="132" width="700" height="28" rx="4" class="busb"/>
    <text x="550" y="151" class="lbl" text-anchor="middle">1000h = 0000 0000 0000 1000 in line order A0 → A15</text>
  </g>

  <g data-key="ctrl">
    <text x="186" y="203" class="nm" text-anchor="end">RD</text>
    <path d="M200 184 H375 V212 H875 V184 H900" class="wctl"/>
    <text x="625" y="228" class="sm" text-anchor="middle">RD = 0: active, the processor is reading</text>
    <text x="186" y="255" class="nm" text-anchor="end">WR</text>
    <path d="M200 236 H900" class="wctl"/>
    <text x="625" y="280" class="sm" text-anchor="middle">WR = 1: inactive, no write is requested</text>
  </g>

  <g data-key="chip">
    <text x="186" y="307" class="nm" text-anchor="end">CE</text>
    <path d="M200 288 H270 V316 H880 V288 H900" class="wctl"/>
    <text x="186" y="359" class="nm" text-anchor="end">OE</text>
    <path d="M200 340 H430 V368 H870 V340 H900" class="wctl"/>
    <text x="625" y="332" class="sm" text-anchor="middle">CE = 0: the right memory chip is selected</text>
    <text x="625" y="384" class="sm" text-anchor="middle">OE = 0: memory puts the data on the bus</text>
  </g>

  <g data-key="data">
    <text x="186" y="411" class="nm" text-anchor="end">D0…D7</text>
    <path d="M200 406 H725" class="idle"/>
    <path d="M875 406 H900" class="idle"/>
    <rect x="725" y="392" width="150" height="28" rx="4" class="busg"/>
    <text x="800" y="411" class="lbl" text-anchor="middle">B8h</text>
  </g>

  <g data-key="rel" data-only="1">
    <circle cx="875" cy="184" r="5" fill="#C30B0A"/>
    <text x="900" y="176" class="red" text-anchor="end">RD released, the bus is free</text>
  </g>

  <g data-key="tally" data-only="1">
    <path d="M200 440 V450 H900 V440" class="brace"/>
    <text x="550" y="470" class="lbl" text-anchor="middle">one read cycle = 4 clock cycles = exactly 1 byte</text>
  </g>

  <rect x="40" y="490" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="521" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="521" class="pt">a clock cycle is the smallest unit of time; at 5 MHz (8086) one cycle = 200 ns</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="521" class="pt">address 1000h → on lines A0…A15: 0000 0000 0000 1000</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="521" class="pt">RD = 0 and WR = 1: “read, don't write”; zero here means “active”</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="521" class="pt">CE = 0 and OE = 0: memory's answer, chip selected, output open</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="521" class="pt">B8h = 1011 1000 → on lines D0…D7: 0001 1101</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="521" class="pt">RD is 1 again: the cycle is closed, cell 1000h has been read</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="521" class="pt">4 cycles × 3 bytes of the first instruction = 12 cycles just to read it</text></g>

  <text x="40" y="560" class="legend">yellow: cycles · blue: address · green: data that arrived · gray: control lines</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="clk n1" data-focus="clk">
      <div class="step-kicker">Step 1 · metronome</div>
      <h4>Everything that follows happens on the clock</h4>
      <p><strong>A clock cycle</strong> is one pulse of the clock generator and the smallest unit of time in a processor. All the units switch at the same moment, on the edge of this pulse: that is how each part of the circuit knows when it may change its state.</p>
      <p>The whole read cycle takes four clock cycles. This bus cannot read a byte any faster.</p>
    </div>
    <div class="step-panel" data-on="clk addr n2" data-focus="addr">
      <div class="step-kicker">Step 2 · address bus</div>
      <h4>The processor puts out the cell number</h4>
      <p>Sixteen lines, each carrying a zero or a one, together give the address in binary. We request <code>1000h</code>, and the matching combination appears on the wires. The address stays on the lines for the whole cycle: memory needs time to read it.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl n3" data-focus="ctrl">
      <div class="step-kicker">Step 3 · control bus</div>
      <h4>Two wires decide whether we read or write</h4>
      <p>The address alone is not enough: we also have to say what to do with the cell. <code>RD</code> goes to zero (active), <code>WR</code> stays at one. We are accessing ROM, which by definition cannot be written to, so <code>WR</code> could never become zero here.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip n4" data-focus="chip">
      <div class="step-kicker">Step 4 · memory's answer</div>
      <h4>The chip confirms that it is ready</h4>
      <p>Memory answers with its own signals: <code>CE</code> (Chip Enable) selects the right chip, because the board has several and the address bus is shared. <code>OE</code> (Output Enable) opens the chip's output onto the data bus. Both are also active at zero.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip data n5" data-focus="data">
      <div class="step-kicker">Step 5 · data bus</div>
      <h4>The byte appears on the lines only in the fourth cycle</h4>
      <p>The eight lines <code>D0…D7</code> bring the contents of the cell: <code>B8h</code>, that is, <code>1011 1000</code>. The line order is mirrored in the same way as for the address. The 8086 data bus is usually 8-bit: exactly one byte passes per cycle.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip data rel n6" data-focus="rel">
      <div class="step-kicker">Step 6 · release</div>
      <h4>RD returns to one, and the bus is free</h4>
      <p>While the <code>RD</code> signal is active, the bus is busy, and nobody else can access memory. That is why the cycle must be closed. Then everything starts over with a new address.</p>
    </div>
    <div class="step-panel" data-on="clk addr ctrl chip data tally n7" data-focus="tally">
      <div class="step-kicker">Step 7 · price</div>
      <h4>One byte costs four cycles</h4>
      <p>Remember this number, it will come up until the end of the article. The instruction <code>mov ax, 10</code> takes three bytes, so just reading it takes three read cycles, twelve clock cycles, before the processor starts doing anything.</p>
      <p>Wide buses, caches, and the prefetch queue were later invented to cut this time.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> every memory access follows a protocol and takes four cycles, and this duration determines almost all of the remaining performance.
</div>

---

## Part 3. From C to machine code

<p>
  A processor understands neither Python nor C++. It understands only bytes, each of which means something to it. The path from the program text to these bytes goes through two different things with similar names, and it is worth telling them apart right away:
</p>

<ul>
  <li><strong>Assembly language</strong>: a programming language in which one line corresponds almost one to one to one machine instruction.</li>
  <li><strong>Assembler</strong>: a translator program that turns assembly language text into machine code.</li>
</ul>

<p>
  A C compiler first brings the program down to assembly language, then the assembler turns it into bytes. Each architecture has its own assembly language and its own instruction set, so the same line of C gives different bytes for x86 and ARM.
</p>

<p>
  Here is the program we will work with until the end of the article. It is boring on purpose, but it fits entirely into twenty bytes:
</p>

<pre><code>int a = 10;
int b = 5;
int c = a + b;
if (c &gt; 20) c = 100;
c = c + 5;
return c;</code></pre>

<div class="callout-blue">
  <strong>Why you see no variables in assembly.</strong> C has <code>a</code>, <code>b</code>, <code>c</code>; machine code has no variables at all. The compiler assigns them to registers: <code>a</code> lives in <code>AX</code>, <code>b</code> in <code>BX</code>, and <code>c</code> is written right over <code>AX</code>, because the processor can add only the contents of registers, not “variables”.
</div>

<div class="stage" id="stageTrans" tabindex="0">
  <div class="stage-figure">
<svg id="tr" viewBox="0 0 960 616" role="img" aria-label="Three columns: the program in C, the same code in assembly language, and the machine code in hexadecimal with the length of each instruction">
  <style>
    #tr { font-family: Helvetica, Arial, sans-serif; }
    #tr .bc  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #tr .ba  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #tr .bm  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #tr .mono{ font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #tr .hd  { font-size: 14px; fill: #111111; font-weight: 700; }
    #tr .cap { font-size: 13px; fill: #5E5850; }
    #tr .sm  { font-size: 12px; fill: #5E5850; }
    #tr .red { font-size: 12px; fill: #C30B0A; }
    #tr .rule{ stroke: #E0DDD3; stroke-width: 1.4; }
    #tr .edge{ stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #tr .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #tr .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #tr .pt  { font-size: 15px; fill: #111111; }
    #tr .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="tr-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="30" class="cap">ONE PROGRAM WRITTEN THREE WAYS</text>

  <g data-key="src">
    <text x="165" y="52" class="hd" text-anchor="middle">C source</text>
    <line x1="40" y1="60" x2="290" y2="60" class="rule"/>
    <rect x="40" y="78"  width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="132" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="186" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="240" width="250" height="100" rx="6" class="bc"/>
    <rect x="40" y="348" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="402" width="250" height="46" rx="6" class="bc"/>
    <rect x="40" y="456" width="250" height="46" rx="6" class="bc"/>
    <text x="54" y="107" class="mono">int a = 10;</text>
    <text x="54" y="161" class="mono">int b = 5;</text>
    <text x="54" y="215" class="mono">int c = a + b;</text>
    <text x="54" y="269" class="mono">if (c &gt; 20)</text>
    <text x="54" y="377" class="mono">  c = 100;</text>
    <text x="54" y="431" class="mono">c = c + 5;</text>
    <text x="54" y="485" class="mono">return c;</text>
  </g>

  <g data-key="a1">
    <text x="460" y="52" class="hd" text-anchor="middle">assembly language</text>
    <line x1="320" y1="60" x2="600" y2="60" class="rule"/>
    <line x1="294" y1="290" x2="316" y2="290" class="edge" marker-end="url(#tr-arw)"/>
    <rect x="320" y="78"  width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="132" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="107" class="mono">mov ax, 10</text>
    <text x="334" y="161" class="mono">mov bx, 5</text>
  </g>

  <g data-key="a2">
    <rect x="320" y="186" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="215" class="mono">add ax, bx</text>
  </g>

  <g data-key="a3">
    <rect x="320" y="240" width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="294" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="269" class="mono">cmp ax, 20</text>
    <text x="334" y="323" class="mono">jle L1</text>
  </g>

  <g data-key="a4">
    <rect x="320" y="348" width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="402" width="280" height="46" rx="6" class="ba"/>
    <rect x="320" y="456" width="280" height="46" rx="6" class="ba"/>
    <text x="334" y="377" class="mono">mov ax, 100</text>
    <text x="334" y="431" class="mono">L1: add ax, 5</text>
    <text x="334" y="485" class="mono">hlt</text>
  </g>

  <g data-key="inv" data-only="1">
    <text x="54" y="302" class="red">the condition is flipped:</text>
    <text x="54" y="320" class="red">jle jumps when c ≤ 20</text>
  </g>

  <g data-key="mc">
    <text x="765" y="52" class="hd" text-anchor="middle">machine code</text>
    <line x1="630" y1="60" x2="900" y2="60" class="rule"/>
    <line x1="604" y1="290" x2="626" y2="290" class="edge" marker-end="url(#tr-arw)"/>
    <rect x="630" y="78"  width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="132" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="186" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="240" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="294" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="348" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="402" width="270" height="46" rx="6" class="bm"/>
    <rect x="630" y="456" width="270" height="46" rx="6" class="bm"/>
    <text x="644" y="107" class="mono">B8 0A 00</text>
    <text x="644" y="161" class="mono">BB 05 00</text>
    <text x="644" y="215" class="mono">01 D8</text>
    <text x="644" y="269" class="mono">3D 14 00</text>
    <text x="644" y="323" class="mono">7E 03</text>
    <text x="644" y="377" class="mono">B8 64 00</text>
    <text x="644" y="431" class="mono">05 05 00</text>
    <text x="644" y="485" class="mono">F4</text>
  </g>

  <g data-key="sizes">
    <text x="886" y="107" class="sm" text-anchor="end">3 bytes</text>
    <text x="886" y="161" class="sm" text-anchor="end">3 bytes</text>
    <text x="886" y="215" class="sm" text-anchor="end">2 bytes</text>
    <text x="886" y="269" class="sm" text-anchor="end">3 bytes</text>
    <text x="886" y="323" class="sm" text-anchor="end">2 bytes</text>
    <text x="886" y="377" class="sm" text-anchor="end">3 bytes</text>
    <text x="886" y="431" class="sm" text-anchor="end">3 bytes</text>
    <text x="886" y="485" class="sm" text-anchor="end">1 byte</text>
  </g>

  <rect x="40" y="530" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="561" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="561" class="pt">six lines of C: variables a, b, c and one condition</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="561" class="pt">a → register AX, b → register BX; mov puts a number in a register</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="561" class="pt">c = a + b becomes add ax, bx, the result stays in AX</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="561" class="pt">one if = two instructions: cmp compares, jle decides whether to jump</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="561" class="pt">the label L1 is not an instruction but the name of an address; it gets no bytes</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="561" class="pt">each line became a number: B8 = mov into AX, 0A 00 = the value 10 itself</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="561" class="pt">3 + 3 + 2 + 3 + 2 + 3 + 3 + 1 = 20 bytes for the whole program</text></g>

  <text x="40" y="602" class="legend">blue: source · yellow: instructions · green: the bytes the processor will get</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="src n1" data-focus="src">
      <div class="step-kicker">Step 1 · source</div>
      <h4>Six lines that hide seven instructions</h4>
      <p>The program puts ten into <code>a</code> and five into <code>b</code>, adds them, replaces the result with one hundred if it is large, and adds five at the end. There is no need to work out the result in your head yet: we will get it from the machine code.</p>
    </div>
    <div class="step-panel" data-on="src a1 n2" data-focus="a1">
      <div class="step-kicker">Step 2 · assignments</div>
      <h4>The variables disappear, the registers remain</h4>
      <p><code>mov ax, 10</code> reads as “put 10 into AX”. There is no “variable declaration” here: the compiler simply decided that <code>a</code> will live in <code>AX</code> and <code>b</code> in <code>BX</code>, and from then on it speaks in register names.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 n3" data-focus="a2">
      <div class="step-kicker">Step 3 · arithmetic</div>
      <h4>Addition overwrites the first operand</h4>
      <p><code>add ax, bx</code> means <code>AX = AX + BX</code>. The processor has no separate place for the result, so it goes on top of the first operand. That is why the variable <code>c</code> ended up in the same <code>AX</code> where <code>a</code> was: the program no longer needs <code>a</code> after this line.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 inv n4" data-focus="a3">
      <div class="step-kicker">Step 4 · branching</div>
      <h4>One if becomes a comparison and a jump, and the condition flips</h4>
      <p><code>cmp ax, 20</code> subtracts 20 from <code>AX</code>, discards the result, but leaves the flags in <code>FLAGS</code>. <code>jle L1</code> (jump if less or equal) looks at these flags and jumps forward if <code>AX ≤ 20</code>.</p>
      <p>The condition here is flipped. The C code says <code>if (c &gt; 20)</code>, while the assembly says “jump if <code>≤ 20</code>”. This is how it should be: the jump here <em>skips over</em> the body of the condition, so it must fire exactly when the condition is false.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 a4 n5" data-focus="a4">
      <div class="step-kicker">Step 5 · the rest</div>
      <h4>A label names an address and does not become an instruction</h4>
      <p><code>L1</code> will not turn into a single byte. It is a hint to the assembler: “there will be a jump to here, work out the distance yourself”. In the machine code only a number inside the jump instruction is left of it.</p>
      <p><code>hlt</code> stops the processor, and our program ends there.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 a4 mc n6" data-focus="mc">
      <div class="step-kicker">Step 6 · bytes</div>
      <h4>The assembler turns each line into numbers</h4>
      <p>The hexadecimal notation is here only to make reading easier: <code>B8 0A 00</code> is the same 24 bits <code>10111000 00001010 00000000</code>. The first byte encodes the operation itself, the rest encode what it works on.</p>
    </div>
    <div class="step-panel" data-on="src a1 a2 a3 a4 mc sizes n7" data-focus="sizes">
      <div class="step-kicker">Step 7 · length</div>
      <h4>Instructions have different lengths</h4>
      <p>From one byte for <code>hlt</code> to three for <code>mov</code>. x86 instructions have variable length, and the only way to tell where one ends and the next begins is to decode the first byte. The processor cannot “look ahead” and split the stream into instructions in advance: it finds the boundary while decoding.</p>
      <p>Twenty bytes in total. We will start the next part with them.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

<div class="callout-yellow">
  <strong>An inaccuracy in the original section.</strong> The Handbook says that “<code>mov ax, 5</code> became <code>B8 0A 00</code>”. The bytes are right, but the mnemonic is not: <code>0A</code> is ten, so <code>B8 0A 00</code> encodes <code>mov ax, 10</code>, the first line of the program. For <code>mov ax, 5</code> the bytes would be <code>B8 05 00</code>. Later in the section the same notation carries over into the execution time calculation. We count <code>mov ax, 10</code>.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the compiler assigns variables to registers and turns control structures into comparisons and jumps, and the assembler writes each instruction as bytes.
</div>

---

## Part 4. How a program sits in memory

<p>
  After launch, the machine code goes into main memory. Suppose our twenty bytes were placed one after another starting at address <code>1000h</code>. The letter <code>h</code> just says that the number is hexadecimal. Then the last byte of the program is at address <code>1013h</code>.
</p>

<p>
  Look at what is <em>not</em> in memory. There are no spaces between instructions, no marks saying “an instruction starts here”, no split into code and data. It is just twenty numbered bytes. Only the decoder determines the instruction boundaries: after reading the first byte it knows the instruction, and from that it knows how many more bytes to read.
</p>

<p>
  An instruction itself has two parts. <strong>Opcode</strong>: one or more bytes that encode which operation to perform and where to put the result. <strong>Operands</strong>: what the operation works on, that is, a constant, a register number, or an address.
</p>

<div class="stage" id="stageMem" tabindex="0">
  <div class="stage-figure">
<svg id="mm" viewBox="0 0 960 562" role="img" aria-label="The twenty bytes of the program in memory with addresses from 1000h to 1013h, instruction boundaries, and the first instruction split into opcode and operand">
  <style>
    #mm { font-family: Helvetica, Arial, sans-serif; }
    #mm .cell{ fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.2; }
    #mm .brk { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.4; }
    #mm .big { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.5; }
    #mm .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #mm .hlY { fill: none; stroke: #C29E08; stroke-width: 3; }
    #mm .hlB { fill: none; stroke: #3576C0; stroke-width: 3; }
    #mm .hex { font-size: 13px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #mm .huge{ font-size: 30px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #mm .adr { font-size: 12px; fill: #5E5850; font-family: "Courier New", Courier, monospace; }
    #mm .lbl { font-size: 16px; fill: #111111; }
    #mm .cap { font-size: 13px; fill: #5E5850; }
    #mm .sm  { font-size: 12px; fill: #111111; }
    #mm .dash{ stroke: #B8B3A8; stroke-width: 1.2; stroke-dasharray: 5 4; fill: none; }
    #mm .edge{ stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #mm .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #mm .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #mm .pt  { font-size: 15px; fill: #111111; }
    #mm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="30" class="cap">THE PROGRAM IN MEMORY: 20 BYTES IN A ROW, NO MARKUP AT ALL</text>

  <g data-key="instr">
    <rect x="60"  y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="186" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="312" y="124" width="84"  height="22" rx="4" class="brk"/>
    <rect x="396" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="522" y="124" width="84"  height="22" rx="4" class="brk"/>
    <rect x="606" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="732" y="124" width="126" height="22" rx="4" class="brk"/>
    <rect x="858" y="124" width="42"  height="22" rx="4" class="brk"/>
    <text x="123" y="140" class="sm" text-anchor="middle">mov ax, 10</text>
    <text x="249" y="140" class="sm" text-anchor="middle">mov bx, 5</text>
    <text x="354" y="140" class="sm" text-anchor="middle">add ax, bx</text>
    <text x="459" y="140" class="sm" text-anchor="middle">cmp ax, 20</text>
    <text x="564" y="140" class="sm" text-anchor="middle">jle L1</text>
    <text x="669" y="140" class="sm" text-anchor="middle">mov ax, 100</text>
    <text x="795" y="140" class="sm" text-anchor="middle">add ax, 5</text>
    <text x="879" y="140" class="sm" text-anchor="middle">hlt</text>
  </g>

  <g data-key="bytes">
    <rect x="60"  y="150" width="42" height="50" class="cell"/>
    <rect x="102" y="150" width="42" height="50" class="cell"/>
    <rect x="144" y="150" width="42" height="50" class="cell"/>
    <rect x="186" y="150" width="42" height="50" class="cell"/>
    <rect x="228" y="150" width="42" height="50" class="cell"/>
    <rect x="270" y="150" width="42" height="50" class="cell"/>
    <rect x="312" y="150" width="42" height="50" class="cell"/>
    <rect x="354" y="150" width="42" height="50" class="cell"/>
    <rect x="396" y="150" width="42" height="50" class="cell"/>
    <rect x="438" y="150" width="42" height="50" class="cell"/>
    <rect x="480" y="150" width="42" height="50" class="cell"/>
    <rect x="522" y="150" width="42" height="50" class="cell"/>
    <rect x="564" y="150" width="42" height="50" class="cell"/>
    <rect x="606" y="150" width="42" height="50" class="cell"/>
    <rect x="648" y="150" width="42" height="50" class="cell"/>
    <rect x="690" y="150" width="42" height="50" class="cell"/>
    <rect x="732" y="150" width="42" height="50" class="cell"/>
    <rect x="774" y="150" width="42" height="50" class="cell"/>
    <rect x="816" y="150" width="42" height="50" class="cell"/>
    <rect x="858" y="150" width="42" height="50" class="cell"/>
    <text x="81"  y="181" class="hex" text-anchor="middle">B8</text>
    <text x="123" y="181" class="hex" text-anchor="middle">0A</text>
    <text x="165" y="181" class="hex" text-anchor="middle">00</text>
    <text x="207" y="181" class="hex" text-anchor="middle">BB</text>
    <text x="249" y="181" class="hex" text-anchor="middle">05</text>
    <text x="291" y="181" class="hex" text-anchor="middle">00</text>
    <text x="333" y="181" class="hex" text-anchor="middle">01</text>
    <text x="375" y="181" class="hex" text-anchor="middle">D8</text>
    <text x="417" y="181" class="hex" text-anchor="middle">3D</text>
    <text x="459" y="181" class="hex" text-anchor="middle">14</text>
    <text x="501" y="181" class="hex" text-anchor="middle">00</text>
    <text x="543" y="181" class="hex" text-anchor="middle">7E</text>
    <text x="585" y="181" class="hex" text-anchor="middle">03</text>
    <text x="627" y="181" class="hex" text-anchor="middle">B8</text>
    <text x="669" y="181" class="hex" text-anchor="middle">64</text>
    <text x="711" y="181" class="hex" text-anchor="middle">00</text>
    <text x="753" y="181" class="hex" text-anchor="middle">05</text>
    <text x="795" y="181" class="hex" text-anchor="middle">05</text>
    <text x="837" y="181" class="hex" text-anchor="middle">00</text>
    <text x="879" y="181" class="hex" text-anchor="middle">F4</text>
  </g>

  <g data-key="addrs">
    <text x="123" y="218" class="adr" text-anchor="middle">1000h</text>
    <text x="249" y="218" class="adr" text-anchor="middle">1003h</text>
    <text x="354" y="218" class="adr" text-anchor="middle">1006h</text>
    <text x="459" y="218" class="adr" text-anchor="middle">1008h</text>
    <text x="564" y="218" class="adr" text-anchor="middle">100Bh</text>
    <text x="669" y="218" class="adr" text-anchor="middle">100Dh</text>
    <text x="795" y="218" class="adr" text-anchor="middle">1010h</text>
    <text x="879" y="218" class="adr" text-anchor="middle">1013h</text>
    <text x="40" y="240" class="cap">every byte has its own address; only the first byte of each instruction is labeled</text>
  </g>

  <g data-key="zoom">
    <path d="M60 202 L200 278" class="dash"/>
    <path d="M186 202 L800 278" class="dash"/>
    <rect x="200" y="280" width="200" height="80" class="big"/>
    <rect x="400" y="280" width="200" height="80" class="big"/>
    <rect x="600" y="280" width="200" height="80" class="big"/>
    <text x="300" y="328" class="huge" text-anchor="middle">B8</text>
    <text x="500" y="328" class="huge" text-anchor="middle">0A</text>
    <text x="700" y="328" class="huge" text-anchor="middle">00</text>
    <text x="300" y="384" class="adr" text-anchor="middle">1000h</text>
    <text x="500" y="384" class="adr" text-anchor="middle">1001h</text>
    <text x="700" y="384" class="adr" text-anchor="middle">1002h</text>
  </g>

  <g data-key="op">
    <rect x="200" y="280" width="200" height="80" class="hlY"/>
    <text x="300" y="272" class="cap" text-anchor="middle">opcode</text>
  </g>

  <g data-key="imm">
    <rect x="400" y="280" width="400" height="80" class="hlB"/>
    <text x="500" y="272" class="cap" text-anchor="middle">operand · low byte</text>
    <text x="700" y="272" class="cap" text-anchor="middle">operand · high byte</text>
  </g>

  <g data-key="le">
    <path d="M600 366 V390 H648 V400" class="edge" marker-end="url(#mm-arw)"/>
    <text x="540" y="429" class="cap" text-anchor="end">the low byte comes first</text>
    <rect x="560" y="404" width="240" height="40" rx="8" class="bg"/>
    <text x="680" y="429" class="lbl" text-anchor="middle">AX = 000Ah = 10</text>
  </g>

  <rect x="40" y="470" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="501" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="501" class="pt">20 bytes in a row: B8 0A 00 BB 05 00 01 D8 3D 14 00 7E 03 B8 64 00 05 05 00 F4</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="501" class="pt">byte addressing: 1000h + 20 bytes = the last byte is at address 1013h</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="501" class="pt">lengths 3, 3, 2, 3, 2, 3, 3, 1: nothing in the bytes marks these boundaries</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="501" class="pt">we take apart the first three bytes at addresses 1000h, 1001h, 1002h</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="501" class="pt">B8 = MOV r16, imm16: “put the next two bytes into AX”</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="501" class="pt">0A 00: two bytes of the immediate value</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="501" class="pt">little-endian: 0A 00 reads as 000Ah = 10, not as 0A00h = 2560</text></g>

  <text x="40" y="548" class="legend">blue: bytes and data · yellow: operation code · green: assembled value</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="bytes n1" data-focus="bytes">
      <div class="step-kicker">Step 1 · what it really looks like</div>
      <h4>Twenty numbers in a row</h4>
      <p>This is what the whole program looks like in memory. No names, no lines, no indentation, only bytes. This exact sequence is what the processor will decode.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs n2" data-focus="addrs">
      <div class="step-kicker">Step 2 · addressing</div>
      <h4>Every byte has its own number</h4>
      <p>The first byte is at address <code>1000h</code>, the second at <code>1001h</code>, and so on. Any of them can be accessed separately: this is byte addressing, the same for ROM, main memory, and disks.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr n3" data-focus="instr">
      <div class="step-kicker">Step 3 · boundaries</div>
      <h4>Instruction boundaries are not written anywhere</h4>
      <p>The eight instructions take 3, 3, 2, 3, 2, 3, and 3 bytes plus one byte for <code>hlt</code>. But nothing in memory separates them. If you start reading the program at <code>1001h</code> instead of <code>1000h</code>, the processor will dutifully decode the resulting nonsense and execute it: it has no way to know it went off track.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom n4" data-focus="zoom">
      <div class="step-kicker">Step 4 · zooming in</div>
      <h4>We take the three bytes of the first instruction</h4>
      <p><code>B8 0A 00</code>. Now the question is how the processor knows that this is one unit, and which part is the instruction and which is the number.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom op n5" data-focus="op">
      <div class="step-kicker">Step 5 · opcode</div>
      <h4>The first byte says both what to do and where</h4>
      <p><code>B8</code> is the opcode <code>MOV r16, imm16</code> with the register number already built in: here it is <code>AX</code>. Its neighbor <code>BB</code> differs in the low four bits: it is the same <code>MOV</code>, but into <code>BX</code>. That is why <code>mov bx, 5</code> starts with <code>BB</code>.</p>
      <p>The opcode also gives the length of the instruction: since the value is immediate and 16-bit, two more bytes have to be read.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom op imm n6" data-focus="imm">
      <div class="step-kicker">Step 6 · operand</div>
      <h4>The next two bytes hold the number itself</h4>
      <p>They are called an immediate value: it sits right in the instruction stream, not somewhere in memory at an address. Such a value does not have to be loaded separately, it arrives together with the instruction.</p>
    </div>
    <div class="step-panel" data-on="bytes addrs instr zoom op imm le n7" data-focus="le">
      <div class="step-kicker">Step 7 · byte order</div>
      <h4>The low byte is at the lower address</h4>
      <p>The bytes go <code>0A 00</code>, and the number is <code>000Ah</code>, that is, ten. This is <strong>little-endian</strong>, and it also explains why one hundred in the sixth instruction is written as <code>64 00</code>, and twenty in the comparison as <code>14 00</code>.</p>
      <p>The most common mistake when reading memory dumps is to read <code>0A 00</code> from left to right as <code>0A00h</code> = 2560.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> memory holds only numbered bytes, and where the instructions are in them depends on the address the processor started reading from.
</div>

---

## Part 5. Fetch → Decode → Execute → Store

<p>
  Now we put everything together. The bytes are in memory, the bus can fetch them, the registers are ready to take numbers. What remains is to see what the processor does with each instruction. It always repeats the same four steps in a loop, from power-on to power-off:
</p>

<ol>
  <li><strong>Fetch</strong>: get the instruction from memory at the address in <code>IP</code>.</li>
  <li><strong>Decode</strong>: decode the opcode and read the remaining operands.</li>
  <li><strong>Execute</strong>: carry it out, that is, calculate in the ALU, move data, jump.</li>
  <li><strong>Store</strong>: write the result, if there is somewhere to write it.</li>
</ol>

<p>
  Two registers from Part 1 meet here. <code>IP</code> (Instruction Pointer) holds the address of the next instruction, and it is what turns a set of bytes into a sequence. <code>IR</code> (Instruction Register) holds the instruction the processor is decoding right now.
</p>

<p>
  We will go through the whole cycle on the first instruction of our program: <code>mov ax, 10</code> at address <code>1000h</code>.
</p>

<div class="stage" id="stageCycle" tabindex="0">
  <div class="stage-figure">
<svg id="fd" viewBox="0 0 960 570" role="img" aria-label="The path of an instruction: from memory over the bus to the instruction register, from there to the decoder, then to the registers; below is how the cycles split between the steps">
  <style>
    #fd { font-family: Helvetica, Arial, sans-serif; }
    #fd .box { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.5; }
    #fd .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #fd .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #fd .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #fd .band{ fill: #F4F2EC; stroke: #B8B3A8; stroke-width: 1.3; }
    #fd .frame{ fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 6 5; }
    #fd .hl  { fill: none; stroke: #C29E08; stroke-width: 3; }
    #fd .no  { fill: none; stroke: #C30B0A; stroke-width: 2; stroke-dasharray: 5 4; }
    #fd .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #fd .nm  { font-size: 13px; fill: #5E5850; }
    #fd .lbl { font-size: 16px; fill: #111111; }
    #fd .mono{ font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #fd .cap { font-size: 13px; fill: #5E5850; }
    #fd .red { font-size: 13px; fill: #C30B0A; }
    #fd .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #fd .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #fd .pt  { font-size: 15px; fill: #111111; }
    #fd .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="125" y="82" class="cap" text-anchor="middle">memory</text>
  <text x="262" y="82" class="cap" text-anchor="middle">system bus</text>
  <text x="330" y="62" class="cap">processor</text>

  <rect x="40" y="90" width="170" height="210" rx="8" class="box"/>
  <rect x="56" y="110" width="138" height="40" rx="5" class="bx"/>
  <rect x="56" y="160" width="138" height="40" rx="5" class="bx"/>
  <rect x="56" y="210" width="138" height="40" rx="5" class="bx"/>
  <text x="125" y="135" class="mono" text-anchor="middle">1000h  B8</text>
  <text x="125" y="185" class="mono" text-anchor="middle">1001h  0A</text>
  <text x="125" y="235" class="mono" text-anchor="middle">1002h  00</text>

  <rect x="232" y="90" width="60" height="210" rx="8" class="band"/>
  <text x="262" y="144" class="nm" text-anchor="middle">address</text>
  <text x="262" y="184" class="nm" text-anchor="middle">ctrl</text>
  <text x="262" y="224" class="nm" text-anchor="middle">data</text>

  <rect x="320" y="70" width="600" height="250" rx="10" class="frame"/>

  <rect x="350" y="110" width="150" height="50" rx="6" class="box"/>
  <text x="360" y="128" class="nm">IR</text>
  <rect x="350" y="190" width="150" height="60" rx="6" class="box"/>
  <text x="360" y="208" class="nm">decoder</text>
  <rect x="750" y="110" width="150" height="140" rx="6" class="box"/>
  <text x="825" y="128" class="nm" text-anchor="middle">registers</text>
  <rect x="766" y="138" width="118" height="38" rx="5" class="bx"/>
  <rect x="766" y="186" width="118" height="38" rx="5" class="bx"/>
  <text x="780" y="162" class="mono">AX</text>
  <text x="780" y="210" class="mono">BX</text>

  <g data-key="ip">
    <rect x="560" y="110" width="140" height="50" rx="6" class="by"/>
    <text x="570" y="128" class="nm">IP</text>
    <text x="630" y="150" class="mono" text-anchor="middle">1000h</text>
  </g>

  <g data-key="alu">
    <rect x="560" y="190" width="140" height="60" rx="6" class="by"/>
    <text x="570" y="208" class="nm">ALU</text>
    <text x="630" y="232" class="nm" text-anchor="middle">add, compare</text>
  </g>

  <g data-key="fetch">
    <path d="M630 160 V176 H298" class="edge" marker-end="url(#fd-arw)"/>
    <path d="M194 130 H228" class="edge" marker-end="url(#fd-arw)"/>
    <path d="M292 135 H346" class="edge" marker-end="url(#fd-arw)"/>
    <rect x="56" y="110" width="138" height="40" rx="5" class="hl"/>
    <text x="425" y="150" class="mono" text-anchor="middle">B8</text>
  </g>

  <g data-key="fetch2">
    <rect x="56" y="160" width="138" height="40" rx="5" class="hl"/>
    <rect x="56" y="210" width="138" height="40" rx="5" class="hl"/>
    <text x="40" y="320" class="cap">two more requests: 1001h and 1002h</text>
  </g>

  <g data-key="decode">
    <path d="M425 160 V186" class="edge" marker-end="url(#fd-arw)"/>
    <text x="425" y="232" class="nm" text-anchor="middle">MOV r16, imm16</text>
  </g>

  <g data-key="exec">
    <path d="M500 245 V278 H730 V152 H746" class="edge" marker-end="url(#fd-arw)"/>
    <text x="870" y="162" class="mono" text-anchor="end">000Ah</text>
  </g>

  <g data-key="noalu" data-only="1">
    <rect x="560" y="190" width="140" height="60" rx="6" class="no"/>
    <text x="40" y="344" class="red">mov computes nothing, so the ALU is idle for this instruction</text>
  </g>

  <g data-key="store" data-only="1">
    <rect x="40" y="90" width="170" height="210" rx="8" class="no"/>
    <text x="40" y="368" class="red">Store: nothing to write to memory, the result is already in a register</text>
  </g>

  <g data-key="ipn" data-only="1">
    <text x="630" y="102" class="mono" text-anchor="middle">IP += 3 → 1003h</text>
  </g>

  <g data-key="tl">
    <rect x="60" y="400" width="630" height="40" rx="6" class="bx"/>
    <rect x="690" y="400" width="210" height="40" rx="6" class="by"/>
    <text x="375" y="425" class="lbl" text-anchor="middle">Fetch · 12 cycles</text>
    <text x="795" y="425" class="lbl" text-anchor="middle">Execute · 4</text>
    <text x="60" y="462" class="cap">Decode is almost free, Store is empty: 16 cycles in total for one instruction</text>
  </g>

  <rect x="40" y="480" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="511" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="511" class="pt">IP = 1000h: the only thing that ties the bytes into a program</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="511" class="pt">Fetch: request at address 1000h → B8 arrives in IR (4 cycles)</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="511" class="pt">3 bytes = 3 bus cycles = 4 × 3 = 12 clock cycles for the fetch alone</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="511" class="pt">Decode: B8 → MOV r16, imm16, destination AX, instruction length 3 bytes</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="511" class="pt">Execute: 0A 00 is assembled into 000Ah and goes to AX (4 cycles)</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="511" class="pt">the ALU will switch on only for add ax, bx and cmp ax, 20</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="511" class="pt">Store is skipped; IP += 3 → 1003h, the address of the next instruction</text></g>
  <g data-key="n8" data-only="1"><text x="180" y="511" class="pt">12 + 0 + 4 + 0 = 16 cycles, 12 of them spent waiting for memory</text></g>

  <text x="40" y="556" class="legend">blue: data and bytes · yellow: control and cycles · red: what is not executed</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="ip alu n1" data-focus="ip">
      <div class="step-kicker">Step 1 · where it all starts</div>
      <h4>The processor starts from the address in IP</h4>
      <p>Before the start, <code>IP</code> holds <code>1000h</code>: the address of the first byte. The processor knows neither the name of the program nor its length. It knows one address and takes a byte from there.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch n2" data-focus="fetch">
      <div class="step-kicker">Step 2 · Fetch</div>
      <h4>The address goes onto the bus, a byte arrives in IR</h4>
      <p>This is exactly the read cycle from Part 2: the address on <code>A0…A15</code>, <code>RD = 0</code>, and four cycles later <code>B8</code> appears on <code>D0…D7</code>. It goes into <code>IR</code>.</p>
      <p>At this point the processor does not yet know what instruction this is. <code>IR</code> holds just the number 184.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 n3" data-focus="fetch2">
      <div class="step-kicker">Step 3 · a fetch longer than one byte</div>
      <h4>One bus cycle is not enough</h4>
      <p>The instruction takes three bytes, and the bus brings one per bus cycle. So two more accesses are needed, to <code>1001h</code> and <code>1002h</code>. Twelve clock cycles go just to get the whole instruction.</p>
      <p>Wide buses, the instruction cache, and the prefetch queue will appear in order to cut these cycles.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode n4" data-focus="decode">
      <div class="step-kicker">Step 4 · Decode</div>
      <h4>The decoder identifies the instruction and its length</h4>
      <p>The control unit looks at <code>B8</code> and understands: this is a <code>MOV</code> with an immediate 16-bit value, and the destination is <code>AX</code>. The opcode also tells it that the operand takes two bytes and the whole instruction takes three.</p>
      <p>On the 8086, decoding cost almost nothing: a few logic gates, less than a cycle.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec n5" data-focus="exec">
      <div class="step-kicker">Step 5 · Execute</div>
      <h4>The value moves into the register</h4>
      <p>The bytes <code>0A 00</code> are assembled into the number <code>000Ah</code> in little-endian order and written to <code>AX</code>. The instruction is executed in four cycles.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec noalu n6" data-focus="alu noalu">
      <div class="step-kicker">Step 6 · what did not happen</div>
      <h4>The ALU takes no part in this instruction</h4>
      <p>The arithmetic logic unit calculates: addition, subtraction, comparison, shifts, logical operations. <code>mov</code> calculates nothing, it only moves data, so the ALU is idle.</p>
      <p>In our program the ALU will switch on twice: for <code>add ax, bx</code> and for <code>cmp ax, 20</code>. The other five instructions bypass it.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec noalu store ipn n7" data-focus="store ipn">
      <div class="step-kicker">Step 7 · Store and moving on to the next one</div>
      <h4>There is nothing to write, we just move IP</h4>
      <p>The <code>Store</code> step is needed when the result has to go back to memory. Ours stayed in a register, so the step is empty.</p>
      <p>Then <code>IP</code> grows by the length of the executed instruction, by three, and becomes <code>1003h</code>. The cycle starts again from this address. The processor has no separate action “go to the next line”, it only adds the length to one number.</p>
    </div>
    <div class="step-panel" data-on="ip alu fetch fetch2 decode exec noalu store ipn tl n8" data-focus="tl">
      <div class="step-kicker">Step 8 · the price of the cycle</div>
      <h4>Sixteen cycles, twelve of which are waiting</h4>
      <p>Add it up: fetch 12, decode about zero, execute 4, store 0. That makes 16 cycles for an instruction that only puts a number into a register.</p>
      <p>For three quarters of this time the processor waits for memory. Remember this proportion: at the end of the article we will see that this is exactly what modern processors improved.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> on each round the processor reads the instruction at the address in <code>IP</code>, executes it, and adds its length to that address.
</div>

---

## Part 6. Running the whole program

<p>
  We have gone through one cycle. Now we will run all seven instructions and watch what happens to the registers. After this scene you can take any piece of machine code and work out by hand how it ends.
</p>

<p>
  We will need flags. <code>cmp ax, 20</code> subtracts 20 from <code>AX</code>, discards the result, but leaves traces in the <code>FLAGS</code> register: two bits are enough for us.
</p>

<table class="shape-table">
  <tr><th>Flag</th><th>What it means</th><th>After cmp ax, 20 with AX = 15</th></tr>
  <tr><td><code>ZF</code></td><td>the result of the subtraction is zero, that is, the operands are equal</td><td>0: the numbers are not equal</td></tr>
  <tr><td><code>SF</code></td><td>the result is negative</td><td>1: 15 − 20 = −5</td></tr>
</table>

<p>
  The condition <code>jle</code> (jump if less or equal) reads exactly these bits: the jump is taken if <code>ZF = 1</code> (equal) or if <code>SF</code> says the result is negative (less).
</p>

<div class="stage" id="stageRun" tabindex="0">
  <div class="stage-figure">
<svg id="rn" viewBox="0 0 960 652" role="img" aria-label="Program trace table: for each instruction, its address, the contents of AX and BX, the flags, the next address, and the number of cycles">
  <style>
    #rn { font-family: Helvetica, Arial, sans-serif; }
    #rn .row { fill: #FFFFFF; }
    #rn .rowr{ fill: #FFF2F2; }
    #rn .hdr { fill: #F4F8FD; stroke: #E0DDD3; stroke-width: 1.2; }
    #rn .grid{ stroke: #E0DDD3; stroke-width: 1.1; }
    #rn .out { fill: none; stroke: #C9C4B8; stroke-width: 1.5; }
    #rn .hd  { font-size: 13px; fill: #244f81; font-weight: 700; }
    #rn .mono{ font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #rn .monr{ font-size: 14px; fill: #C30B0A; font-family: "Courier New", Courier, monospace; }
    #rn .cap { font-size: 13px; fill: #5E5850; }
    #rn .red { font-size: 13px; fill: #C30B0A; }
    #rn .lbl { font-size: 15px; fill: #111111; }
    #rn .okc { fill: #E4F5D6; }
    #rn .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #rn .arw { stroke: #73B222; stroke-width: 2.2; fill: none; }
    #rn .strike { stroke: #C30B0A; stroke-width: 1.6; }
    #rn .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #rn .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #rn .pt  { font-size: 15px; fill: #111111; }
    #rn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="rn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <text x="40" y="30" class="cap">WHAT THE REGISTERS HOLD AFTER EACH INSTRUCTION</text>

  <g data-key="r1">
    <rect x="40" y="104" width="860" height="48" class="row"/>
    <text x="85"  y="134" class="mono" text-anchor="middle">1000h</text>
    <text x="144" y="134" class="mono">mov ax, 10</text>
    <text x="350" y="134" class="mono" text-anchor="middle">000Ah</text>
    <text x="450" y="134" class="mono" text-anchor="middle">0000h</text>
    <text x="535" y="134" class="mono" text-anchor="middle">—</text>
    <text x="605" y="134" class="mono" text-anchor="middle">—</text>
    <text x="700" y="134" class="mono" text-anchor="middle">1003h</text>
    <text x="830" y="134" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r2">
    <rect x="40" y="152" width="860" height="48" class="row"/>
    <text x="85"  y="182" class="mono" text-anchor="middle">1003h</text>
    <text x="144" y="182" class="mono">mov bx, 5</text>
    <text x="350" y="182" class="mono" text-anchor="middle">000Ah</text>
    <text x="450" y="182" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="182" class="mono" text-anchor="middle">—</text>
    <text x="605" y="182" class="mono" text-anchor="middle">—</text>
    <text x="700" y="182" class="mono" text-anchor="middle">1006h</text>
    <text x="830" y="182" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r3">
    <rect x="40" y="200" width="860" height="48" class="row"/>
    <text x="85"  y="230" class="mono" text-anchor="middle">1006h</text>
    <text x="144" y="230" class="mono">add ax, bx</text>
    <text x="350" y="230" class="mono" text-anchor="middle">000Fh</text>
    <text x="450" y="230" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="230" class="mono" text-anchor="middle">0</text>
    <text x="605" y="230" class="mono" text-anchor="middle">0</text>
    <text x="700" y="230" class="mono" text-anchor="middle">1008h</text>
    <text x="830" y="230" class="mono" text-anchor="middle">11</text>
  </g>

  <g data-key="r4">
    <rect x="40" y="248" width="860" height="48" class="row"/>
    <text x="85"  y="278" class="mono" text-anchor="middle">1008h</text>
    <text x="144" y="278" class="mono">cmp ax, 20</text>
    <text x="350" y="278" class="mono" text-anchor="middle">000Fh</text>
    <text x="450" y="278" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="278" class="mono" text-anchor="middle">0</text>
    <text x="605" y="278" class="mono" text-anchor="middle">1</text>
    <text x="700" y="278" class="mono" text-anchor="middle">100Bh</text>
    <text x="830" y="278" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r5">
    <rect x="40" y="296" width="860" height="48" class="row"/>
    <text x="85"  y="326" class="mono" text-anchor="middle">100Bh</text>
    <text x="144" y="326" class="mono">jle L1</text>
    <text x="350" y="326" class="mono" text-anchor="middle">000Fh</text>
    <text x="450" y="326" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="326" class="mono" text-anchor="middle">0</text>
    <text x="605" y="326" class="mono" text-anchor="middle">1</text>
    <text x="700" y="326" class="mono" text-anchor="middle">1010h</text>
    <text x="830" y="326" class="mono" text-anchor="middle">24</text>
    <path d="M34 320 H20 V416 H34" class="arw" marker-end="url(#rn-arw)"/>
  </g>

  <g data-key="skip">
    <rect x="40" y="344" width="860" height="48" class="rowr"/>
    <text x="85"  y="374" class="monr" text-anchor="middle">100Dh</text>
    <text x="144" y="374" class="monr">mov ax, 100</text>
    <text x="350" y="374" class="monr" text-anchor="middle">—</text>
    <text x="450" y="374" class="monr" text-anchor="middle">—</text>
    <text x="535" y="374" class="monr" text-anchor="middle">—</text>
    <text x="605" y="374" class="monr" text-anchor="middle">—</text>
    <text x="700" y="374" class="monr" text-anchor="middle">—</text>
    <text x="830" y="374" class="monr" text-anchor="middle">0</text>
    <line x1="136" y1="369" x2="296" y2="369" class="strike"/>
    <text x="40" y="552" class="red">the three bytes B8 64 00 at address 100Dh are in memory but never execute</text>
  </g>

  <g data-key="r7">
    <rect x="40" y="392" width="860" height="48" class="row"/>
    <text x="85"  y="422" class="mono" text-anchor="middle">1010h</text>
    <text x="144" y="422" class="mono">add ax, 5</text>
    <text x="350" y="422" class="mono" text-anchor="middle">0014h</text>
    <text x="450" y="422" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="422" class="mono" text-anchor="middle">0</text>
    <text x="605" y="422" class="mono" text-anchor="middle">1</text>
    <text x="700" y="422" class="mono" text-anchor="middle">1013h</text>
    <text x="830" y="422" class="mono" text-anchor="middle">16</text>
  </g>

  <g data-key="r8">
    <rect x="40" y="440" width="860" height="48" class="row"/>
    <rect x="300" y="440" width="100" height="48" class="okc"/>
    <text x="85"  y="470" class="mono" text-anchor="middle">1013h</text>
    <text x="144" y="470" class="mono">hlt</text>
    <text x="350" y="470" class="mono" text-anchor="middle">0014h</text>
    <text x="450" y="470" class="mono" text-anchor="middle">0005h</text>
    <text x="535" y="470" class="mono" text-anchor="middle">0</text>
    <text x="605" y="470" class="mono" text-anchor="middle">1</text>
    <text x="700" y="470" class="mono" text-anchor="middle">—</text>
    <text x="830" y="470" class="mono" text-anchor="middle">6</text>
  </g>

  <g data-key="tot">
    <rect x="640" y="500" width="260" height="40" rx="8" class="bg"/>
    <text x="770" y="525" class="lbl" text-anchor="middle">105 cycles in total</text>
  </g>

  <rect x="40" y="70" width="860" height="34" class="hdr"/>
  <text x="85"  y="92" class="hd" text-anchor="middle">IP</text>
  <text x="215" y="92" class="hd" text-anchor="middle">instruction</text>
  <text x="350" y="92" class="hd" text-anchor="middle">AX</text>
  <text x="450" y="92" class="hd" text-anchor="middle">BX</text>
  <text x="535" y="92" class="hd" text-anchor="middle">ZF</text>
  <text x="605" y="92" class="hd" text-anchor="middle">SF</text>
  <text x="700" y="92" class="hd" text-anchor="middle">IP after</text>
  <text x="830" y="92" class="hd" text-anchor="middle">cycles</text>
  <line x1="40" y1="152" x2="900" y2="152" class="grid"/>
  <line x1="40" y1="200" x2="900" y2="200" class="grid"/>
  <line x1="40" y1="248" x2="900" y2="248" class="grid"/>
  <line x1="40" y1="296" x2="900" y2="296" class="grid"/>
  <line x1="40" y1="344" x2="900" y2="344" class="grid"/>
  <line x1="40" y1="392" x2="900" y2="392" class="grid"/>
  <line x1="40" y1="440" x2="900" y2="440" class="grid"/>
  <line x1="130" y1="70" x2="130" y2="488" class="grid"/>
  <line x1="300" y1="70" x2="300" y2="488" class="grid"/>
  <line x1="400" y1="70" x2="400" y2="488" class="grid"/>
  <line x1="500" y1="70" x2="500" y2="488" class="grid"/>
  <line x1="570" y1="70" x2="570" y2="488" class="grid"/>
  <line x1="640" y1="70" x2="640" y2="488" class="grid"/>
  <line x1="760" y1="70" x2="760" y2="488" class="grid"/>
  <rect x="40" y="70" width="860" height="418" class="out"/>

  <rect x="40" y="560" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="591" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="591" class="pt">AX = 000Ah = 10; flags untouched: mov does not change them</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="591" class="pt">BX = 0005h = 5; variables a and b now sit in two registers</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="591" class="pt">AX = 10 + 5 = 15 = 000Fh; the result went on top of the first operand</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="591" class="pt">15 − 20 = −5 → ZF = 0, SF = 1; AX itself did not change</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="591" class="pt">SF = 1 → the condition “less or equal” is true → IP = 100Bh + 2 + 3 = 1010h</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="591" class="pt">100Dh is skipped: if (c &gt; 20) was false, since c = 15</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="591" class="pt">AX = 15 + 5 = 20 = 0014h</text></g>
  <g data-key="n8" data-only="1"><text x="180" y="591" class="pt">16 + 16 + 11 + 16 + 24 + 16 + 6 = 105 cycles, the program's answer is AX = 20</text></g>

  <text x="40" y="638" class="legend">green: final answer · red: the instruction that was not executed</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r1 n1" data-focus="r1">
      <div class="step-kicker">Step 1 · instruction 1</div>
      <h4>mov ax, 10: we have already gone through it cycle by cycle</h4>
      <p><code>AX</code> now holds <code>000Ah</code>. The flags stay as they were: move instructions do not touch them. This is needed because a comparison and its conditional jump are sometimes separated by several <code>mov</code> instructions.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 n2" data-focus="r2">
      <div class="step-kicker">Step 2 · instruction 2</div>
      <h4>The second assignment, the second register</h4>
      <p>The opcode is different (<code>BB</code> instead of <code>B8</code>), because the destination is now <code>BX</code>. Everything else is identical: three bytes, three bus cycles, 16 clock cycles.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 n3" data-focus="r3">
      <div class="step-kicker">Step 3 · instruction 3</div>
      <h4>The first real calculation</h4>
      <p><code>add ax, bx</code> sends both numbers to the ALU and puts the sum back into <code>AX</code>: <code>000Fh</code>, that is, 15. The instruction takes only two bytes: the operands here are registers, and their numbers fit into one byte together with the opcode. Hence 11 cycles instead of 16.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 n4" data-focus="r4">
      <div class="step-kicker">Step 4 · instruction 4</div>
      <h4>The comparison changes only the flags</h4>
      <p><code>cmp</code> does the same subtraction, but the result is discarded. 15 − 20 = −5, so <code>ZF = 0</code> (not equal) and <code>SF = 1</code> (negative). <code>AX</code> is still <code>000Fh</code>.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 n5" data-focus="r5">
      <div class="step-kicker">Step 5 · instruction 5</div>
      <h4>The jump is taken, and IP leaps forward</h4>
      <p><code>SF = 1</code>, so “less or equal” is true, so we jump. The bytes of the instruction are <code>7E 03</code>, where <code>03</code> is the offset <em>relative to the next instruction</em>: <code>100Dh + 3 = 1010h</code>.</p>
      <p>A jump is expensive: 24 cycles against 16 for an ordinary move. The processor has to throw away what it has already started preparing and begin at a new address.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 skip n6" data-focus="skip">
      <div class="step-kicker">Step 6 · what did not happen</div>
      <h4>Three bytes that will never execute</h4>
      <p>The condition <code>if (c &gt; 20)</code> was false: <code>c</code> is 15. The instruction <code>mov ax, 100</code> is in memory at address <code>100Dh</code>, and its bytes <code>B8 64 00</code> take up space, but <code>IP</code> jumped over them, and the processor will not even read them.</p>
      <p>The program contains this instruction, but the processor does not execute it. Memory holds all of the code, including the branches that this run will not need.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 skip r7 n7" data-focus="r7">
      <div class="step-kicker">Step 7 · instruction 6</div>
      <h4>We landed exactly on the label L1</h4>
      <p><code>add ax, 5</code> at address <code>1010h</code> is <code>L1</code>. <code>AX</code> becomes <code>0014h</code>, that is, 20.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5 skip r7 r8 tot n8" data-focus="r8 tot">
      <div class="step-kicker">Step 8 · result</div>
      <h4>AX = 20, and it took 105 cycles</h4>
      <p><code>hlt</code> stops the processor. The program's answer is in <code>AX</code>: <code>0014h</code> = 20. Check against the source: <code>c = 10 + 5 = 15</code>, the condition is false, <code>c = 15 + 5 = 20</code>. It matches.</p>
      <p>The seven executed instructions cost 105 cycles. In the next part we will work out how much that is in seconds.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

<div class="callout-blue">
  <strong>Why the jump offset is counted from the next instruction.</strong> In the bytes <code>7E 03</code> the three means “add 3 to <code>IP</code>”. But by the time of execution <code>IP</code> already points to <code>100Dh</code>: the processor increased it right after the fetch. So <code>100Dh + 3 = 1010h</code>. This addressing is called relative, and thanks to it the code can be loaded into memory at any address without rewriting anything in it.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the execution of the program fits into eight rows of a table, and each row can be worked out by hand if you know only the bytes and the decoding rules.
</div>

---

## Part 7. How much this is in cycles and nanoseconds

<p>
  We counted 105 cycles. To convert them to time we need the clock rate. For the Intel 8086 it was 5 MHz, that is, five million cycles per second, so the length of one cycle is:
</p>

<div class="math-display" data-tex="t_{\text{cycle}} = \frac{1}{f} = \frac{1}{5 \cdot 10^{6}\ \text{Hz}} = 200\ \text{ns}"></div>

<p>
  In one cycle the processor manages exactly one elementary action: put out an address, pass a byte over the internal bus, update a register, do part of an operation in the ALU. So there are as many cycles as elementary actions, and the time equals the number of cycles times the length of one cycle.
</p>

<p>
  The number of cycles each instruction takes to execute comes from the timing tables of the specific processor: they are published both for the 8086 and for its descendants. Add the cost of the fetch (4 cycles per byte) and the cost of execution:
</p>

<div class="stage" id="stageTicks" tabindex="0">
  <div class="stage-figure">
<svg id="tk" viewBox="0 0 960 642" role="img" aria-label="Chart of instruction cost in cycles: for each instruction the blue part shows the fetch from memory and the yellow part shows execution">
  <style>
    #tk { font-family: Helvetica, Arial, sans-serif; }
    #tk .bf  { fill: #CFE0F2; stroke: #3576C0; stroke-width: 1.3; }
    #tk .be  { fill: #FBEFC0; stroke: #C29E08; stroke-width: 1.3; }
    #tk .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #tk .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.8; }
    #tk .ring{ fill: none; stroke: #5E5850; stroke-width: 2; stroke-dasharray: 5 4; }
    #tk .grid{ stroke: #E8E5DC; stroke-width: 1; stroke-dasharray: 3 4; }
    #tk .mono{ font-size: 13px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #tk .num { font-size: 13px; fill: #111111; font-weight: 700; }
    #tk .cap { font-size: 13px; fill: #5E5850; }
    #tk .lbl { font-size: 15px; fill: #111111; }
    #tk .inb { font-size: 13px; fill: #111111; }
    #tk .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #tk .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #tk .pt  { font-size: 15px; fill: #111111; }
    #tk .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">THE COST OF EACH INSTRUCTION IN CYCLES</text>
  <text x="900" y="60" class="cap" text-anchor="end">cycles</text>
  <line x1="200" y1="84" x2="200" y2="402" class="grid"/>
  <line x1="340" y1="84" x2="340" y2="402" class="grid"/>
  <line x1="480" y1="84" x2="480" y2="402" class="grid"/>
  <line x1="620" y1="84" x2="620" y2="402" class="grid"/>
  <line x1="760" y1="84" x2="760" y2="402" class="grid"/>
  <line x1="900" y1="84" x2="900" y2="402" class="grid"/>
  <text x="200" y="76" class="cap" text-anchor="middle">0</text>
  <text x="340" y="76" class="cap" text-anchor="middle">5</text>
  <text x="480" y="76" class="cap" text-anchor="middle">10</text>
  <text x="620" y="76" class="cap" text-anchor="middle">15</text>
  <text x="760" y="76" class="cap" text-anchor="middle">20</text>
  <text x="900" y="76" class="cap" text-anchor="middle">25</text>

  <g data-key="bars">
    <text x="190" y="111" class="mono" text-anchor="end">mov ax, 10</text>
    <rect x="200" y="90" width="336" height="32" class="bf"/>
    <rect x="536" y="90" width="112" height="32" class="be"/>
    <text x="658" y="111" class="num">16</text>
    <text x="190" y="157" class="mono" text-anchor="end">mov bx, 5</text>
    <rect x="200" y="136" width="336" height="32" class="bf"/>
    <rect x="536" y="136" width="112" height="32" class="be"/>
    <text x="658" y="157" class="num">16</text>
    <text x="190" y="203" class="mono" text-anchor="end">add ax, bx</text>
    <rect x="200" y="182" width="224" height="32" class="bf"/>
    <rect x="424" y="182" width="84" height="32" class="be"/>
    <text x="518" y="203" class="num">11</text>
    <text x="190" y="249" class="mono" text-anchor="end">cmp ax, 20</text>
    <rect x="200" y="228" width="336" height="32" class="bf"/>
    <rect x="536" y="228" width="112" height="32" class="be"/>
    <text x="658" y="249" class="num">16</text>
    <text x="190" y="295" class="mono" text-anchor="end">jle L1</text>
    <rect x="200" y="274" width="224" height="32" class="bf"/>
    <rect x="424" y="274" width="448" height="32" class="be"/>
    <text x="882" y="295" class="num">24</text>
    <text x="190" y="341" class="mono" text-anchor="end">add ax, 5</text>
    <rect x="200" y="320" width="336" height="32" class="bf"/>
    <rect x="536" y="320" width="112" height="32" class="be"/>
    <text x="658" y="341" class="num">16</text>
    <text x="190" y="387" class="mono" text-anchor="end">hlt</text>
    <rect x="200" y="366" width="112" height="32" class="bf"/>
    <rect x="312" y="366" width="56" height="32" class="be"/>
    <text x="378" y="387" class="num">6</text>
  </g>

  <g data-key="first" data-only="1">
    <rect x="197" y="87" width="454" height="38" rx="4" class="ring"/>
  </g>
  <g data-key="sml" data-only="1">
    <rect x="197" y="179" width="314" height="38" rx="4" class="ring"/>
  </g>
  <g data-key="jmp" data-only="1">
    <rect x="197" y="271" width="678" height="38" rx="4" class="ring"/>
  </g>

  <g data-key="tot">
    <rect x="200" y="430" width="360" height="42" rx="8" class="by"/>
    <text x="380" y="456" class="lbl" text-anchor="middle">105 cycles for the whole program</text>
  </g>

  <g data-key="time">
    <rect x="580" y="430" width="320" height="42" rx="8" class="bg"/>
    <text x="740" y="456" class="lbl" text-anchor="middle">105 × 200 ns = 21 µs</text>
  </g>

  <g data-key="share">
    <text x="200" y="492" class="cap">where these 105 cycles went</text>
    <rect x="200" y="500" width="453" height="32" class="bf"/>
    <rect x="653" y="500" width="247" height="32" class="be"/>
    <text x="426" y="521" class="inb" text-anchor="middle">waiting for memory · 68 cycles</text>
    <text x="776" y="521" class="inb" text-anchor="middle">work · 37</text>
  </g>

  <rect x="40" y="550" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="581" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="581" class="pt">bar length = 4 × (number of bytes) + execution cycles</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="581" class="pt">mov ax, 10: 4 × 3 + 4 = 16 cycles = 3.2 µs at 5 MHz</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="581" class="pt">add ax, bx: 4 × 2 + 3 = 11 cycles, both reading and execution are cheaper</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="581" class="pt">jle: 4 × 2 + 16 = 24 cycles; the jump itself costs 16</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="581" class="pt">16 + 16 + 11 + 16 + 24 + 16 + 6 = 105 cycles</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="581" class="pt">105 × 200 ns = 21 000 ns = 21 µs; one second fits 47 thousand such programs</text></g>
  <g data-key="n7" data-only="1"><text x="180" y="581" class="pt">68 of 105 cycles (65%) are spent waiting for bytes from memory</text></g>

  <text x="40" y="628" class="legend">blue: fetching bytes from memory · yellow: execution itself</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="bars n1" data-focus="bars">
      <div class="step-kicker">Step 1 · how to read it</div>
      <h4>Each bar has two parts</h4>
      <p>The blue part shows how many cycles it took to pull the instruction's bytes from memory: four cycles per byte. The yellow part shows how long the execution itself took according to the 8086 timing table.
      The length of the whole bar equals the price of the instruction.</p>
    </div>
    <div class="step-panel" data-on="bars first n2" data-focus="first">
      <div class="step-kicker">Step 2 · the base price</div>
      <h4>Sixteen cycles to move a number into a register</h4>
      <p>Three bytes of fetch make twelve cycles, execution adds four more. At 5 MHz this is <code>16 × 200 ns = 3.2 µs</code>. The three <code>mov</code> instructions in the program cost the same: they have the same length and do the same work.</p>
    </div>
    <div class="step-panel" data-on="bars sml n3" data-focus="sml">
      <div class="step-kicker">Step 3 · a short instruction</div>
      <h4>Saving on length matters more than saving on work</h4>
      <p><code>add ax, bx</code> takes two bytes instead of three and executes in three cycles instead of four. That makes 11 cycles. Most of the gain came not from faster work in the ALU but from having one byte less to read.</p>
    </div>
    <div class="step-panel" data-on="bars jmp n4" data-focus="jmp">
      <div class="step-kicker">Step 4 · an expensive instruction</div>
      <h4>The jump: the most expensive instruction in the program</h4>
      <p>Only two bytes, but 24 cycles. The jump itself takes sixteen of them: the processor has to recalculate <code>IP</code> and throw away everything it has already prepared for the next address in order.</p>
      <p>Branches are expensive today too, but for a different reason: now it is not a couple of bytes that has to be thrown away but half the pipeline.</p>
    </div>
    <div class="step-panel" data-on="bars tot n5" data-focus="tot">
      <div class="step-kicker">Step 5 · the sum</div>
      <h4>The whole program costs 105 cycles</h4>
      <p>Seven executed instructions. The skipped <code>mov ax, 100</code> costs nothing: its bytes were not read, because <code>IP</code> jumped over them.</p>
    </div>
    <div class="step-panel" data-on="bars tot time n6" data-focus="time">
      <div class="step-kicker">Step 6 · in time</div>
      <h4>Twenty-one microseconds</h4>
      <p><code>105 × 200 ns = 21 µs</code>. In one second an 8086 could run such a program about 47 thousand times. A modern 4 GHz core with a pipeline handles seven such instructions in a few nanoseconds, a gap of about four orders of magnitude.</p>
    </div>
    <div class="step-panel" data-on="bars tot time share n7" data-focus="share">
      <div class="step-kicker">Step 7 · the main conclusion</div>
      <h4>Two thirds of the time the processor waits for memory</h4>
      <p>Add up the blue parts: 12 + 12 + 8 + 12 + 8 + 12 + 4 = 68 cycles. The yellow ones give 37. So 65% of the time the processor is not calculating but waiting for bytes to arrive over the eight-bit bus.</p>
      <p>Wide buses, caches, the prefetch queue, and the pipeline all appeared because of these waiting cycles. Each solves the same problem in its own way: make the blue part smaller.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

<div class="callout-red">
  <strong>A caveat about the model.</strong> We used the simplified scheme “fetch, then execute”, as in the original section. The real 8086 was a bit more clever: it had a 6-byte prefetch queue, and the bus unit kept reading the next instructions while the execution unit worked on the current one. So on this program it would have spent fewer than 105 cycles: part of the fetch was hidden behind execution. Our model is correct as an <em>upper bound</em> and as a way to see the proportion, but not as an exact timing.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the running time of our program is determined first of all by the number of memory accesses, not by the complexity of the calculations, so from then on architecture developed around memory, not around arithmetic.
</div>

---

## Part 8. What has changed in fifty years

<p>
  The <code>Fetch → Decode → Execute → Store</code> cycle has not gone anywhere: a modern core does exactly the same. Everything around it has changed, and almost every change shrinks that same blue part of the chart, the 65% of the time spent waiting for memory.
</p>

### Widen everything that can be widened

<p>
  Registers grew to 64 bits, there are now sixteen of them instead of eight, and the address space grew to <code>2<sup>64</sup></code>. But something else matters more for our example: the data bus also became 64-bit. Where the 8086 dragged the instruction <code>B8 0A 00</code> in three bus cycles of four clock cycles each, a modern processor takes eight bytes per access, that is, our whole program in three requests instead of twenty. And there is no single system bus anymore: each unit has its own channel, and they do not get in each other's way.
</p>

### Pipeline

<p>
  The second trick is not to wait for an instruction to finish. While the first instruction is being decoded, the second can already be fetched: the stages <code>F</code>, <code>D</code>, <code>E</code>, <code>S</code> are done by different units on the chip, and there is no reason to keep three of them idle.
</p>

<div class="stage" id="stageMod" tabindex="0">
  <div class="stage-figure">
<svg id="md" viewBox="0 0 960 644" role="img" aria-label="Sequential execution compared with a pipeline: the same seven instructions take 28 cycles sequentially and 10 cycles on the pipeline">
  <style>
    #md { font-family: Helvetica, Arial, sans-serif; }
    #md .sF { fill: #CFE0F2; stroke: #3576C0; stroke-width: 1; }
    #md .sD { fill: #EDF4FB; stroke: #3576C0; stroke-width: 1; }
    #md .sE { fill: #FBEFC0; stroke: #C29E08; stroke-width: 1; }
    #md .sS { fill: #E4F5D6; stroke: #73B222; stroke-width: 1; }
    #md .stg { font-size: 12px; fill: #111111; }
    #md .mono{ font-size: 12px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #md .grid{ stroke: #E8E5DC; stroke-width: 1; stroke-dasharray: 3 4; }
    #md .cap { font-size: 13px; fill: #5E5850; }
    #md .hd  { font-size: 14px; fill: #111111; font-weight: 700; }
    #md .num { font-size: 14px; fill: #111111; font-weight: 700; }
    #md .red { font-size: 12px; fill: #C30B0A; }
    #md .grn { font-size: 12px; fill: #5A8C1C; }
    #md .ringr { fill: none; stroke: #C30B0A; stroke-width: 2.2; }
    #md .ringg { fill: none; stroke: #73B222; stroke-width: 2.2; }
    #md .pan { fill: #F7F6F1; stroke: #E0DDD3; stroke-width: 1.2; }
    #md .pl  { font-size: 12px; fill: #5E5850; letter-spacing: .06em; }
    #md .pt  { font-size: 15px; fill: #111111; }
    #md .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="40" y="30" class="cap">THE SAME SEVEN INSTRUCTIONS, TWO WAYS TO RUN THEM</text>
  <line x1="200" y1="72" x2="200" y2="508" class="grid"/>
  <line x1="300" y1="72" x2="300" y2="508" class="grid"/>
  <line x1="400" y1="72" x2="400" y2="508" class="grid"/>
  <line x1="500" y1="72" x2="500" y2="508" class="grid"/>
  <line x1="600" y1="72" x2="600" y2="508" class="grid"/>
  <line x1="700" y1="72" x2="700" y2="508" class="grid"/>
  <line x1="800" y1="72" x2="800" y2="508" class="grid"/>
  <line x1="900" y1="72" x2="900" y2="508" class="grid"/>
  <text x="200" y="64" class="cap" text-anchor="middle">0</text>
  <text x="300" y="64" class="cap" text-anchor="middle">4</text>
  <text x="400" y="64" class="cap" text-anchor="middle">8</text>
  <text x="500" y="64" class="cap" text-anchor="middle">12</text>
  <text x="600" y="64" class="cap" text-anchor="middle">16</text>
  <text x="700" y="64" class="cap" text-anchor="middle">20</text>
  <text x="800" y="64" class="cap" text-anchor="middle">24</text>
  <text x="900" y="64" class="cap" text-anchor="middle">28</text>
  <text x="40" y="64" class="hd">cycles →</text>

  <g data-key="seq">
    <text x="190" y="100" class="mono" text-anchor="end">mov ax, 10</text>
    <rect x="200" y="84" width="25" height="22" class="sF"/>
    <text x="212" y="100" class="stg" text-anchor="middle">F</text>
    <rect x="225" y="84" width="25" height="22" class="sD"/>
    <text x="237" y="100" class="stg" text-anchor="middle">D</text>
    <rect x="250" y="84" width="25" height="22" class="sE"/>
    <text x="262" y="100" class="stg" text-anchor="middle">E</text>
    <rect x="275" y="84" width="25" height="22" class="sS"/>
    <text x="287" y="100" class="stg" text-anchor="middle">S</text>
    <text x="190" y="126" class="mono" text-anchor="end">mov bx, 5</text>
    <rect x="300" y="110" width="25" height="22" class="sF"/>
    <text x="312" y="126" class="stg" text-anchor="middle">F</text>
    <rect x="325" y="110" width="25" height="22" class="sD"/>
    <text x="337" y="126" class="stg" text-anchor="middle">D</text>
    <rect x="350" y="110" width="25" height="22" class="sE"/>
    <text x="362" y="126" class="stg" text-anchor="middle">E</text>
    <rect x="375" y="110" width="25" height="22" class="sS"/>
    <text x="387" y="126" class="stg" text-anchor="middle">S</text>
    <text x="190" y="152" class="mono" text-anchor="end">add ax, bx</text>
    <rect x="400" y="136" width="25" height="22" class="sF"/>
    <text x="412" y="152" class="stg" text-anchor="middle">F</text>
    <rect x="425" y="136" width="25" height="22" class="sD"/>
    <text x="437" y="152" class="stg" text-anchor="middle">D</text>
    <rect x="450" y="136" width="25" height="22" class="sE"/>
    <text x="462" y="152" class="stg" text-anchor="middle">E</text>
    <rect x="475" y="136" width="25" height="22" class="sS"/>
    <text x="487" y="152" class="stg" text-anchor="middle">S</text>
    <text x="190" y="178" class="mono" text-anchor="end">cmp ax, 20</text>
    <rect x="500" y="162" width="25" height="22" class="sF"/>
    <text x="512" y="178" class="stg" text-anchor="middle">F</text>
    <rect x="525" y="162" width="25" height="22" class="sD"/>
    <text x="537" y="178" class="stg" text-anchor="middle">D</text>
    <rect x="550" y="162" width="25" height="22" class="sE"/>
    <text x="562" y="178" class="stg" text-anchor="middle">E</text>
    <rect x="575" y="162" width="25" height="22" class="sS"/>
    <text x="587" y="178" class="stg" text-anchor="middle">S</text>
    <text x="190" y="204" class="mono" text-anchor="end">jle L1</text>
    <rect x="600" y="188" width="25" height="22" class="sF"/>
    <text x="612" y="204" class="stg" text-anchor="middle">F</text>
    <rect x="625" y="188" width="25" height="22" class="sD"/>
    <text x="637" y="204" class="stg" text-anchor="middle">D</text>
    <rect x="650" y="188" width="25" height="22" class="sE"/>
    <text x="662" y="204" class="stg" text-anchor="middle">E</text>
    <rect x="675" y="188" width="25" height="22" class="sS"/>
    <text x="687" y="204" class="stg" text-anchor="middle">S</text>
    <text x="190" y="230" class="mono" text-anchor="end">add ax, 5</text>
    <rect x="700" y="214" width="25" height="22" class="sF"/>
    <text x="712" y="230" class="stg" text-anchor="middle">F</text>
    <rect x="725" y="214" width="25" height="22" class="sD"/>
    <text x="737" y="230" class="stg" text-anchor="middle">D</text>
    <rect x="750" y="214" width="25" height="22" class="sE"/>
    <text x="762" y="230" class="stg" text-anchor="middle">E</text>
    <rect x="775" y="214" width="25" height="22" class="sS"/>
    <text x="787" y="230" class="stg" text-anchor="middle">S</text>
    <text x="190" y="256" class="mono" text-anchor="end">hlt</text>
    <rect x="800" y="240" width="25" height="22" class="sF"/>
    <text x="812" y="256" class="stg" text-anchor="middle">F</text>
    <rect x="825" y="240" width="25" height="22" class="sD"/>
    <text x="837" y="256" class="stg" text-anchor="middle">D</text>
    <rect x="850" y="240" width="25" height="22" class="sE"/>
    <text x="862" y="256" class="stg" text-anchor="middle">E</text>
    <rect x="875" y="240" width="25" height="22" class="sS"/>
    <text x="887" y="256" class="stg" text-anchor="middle">S</text>
    <text x="900" y="282" class="num" text-anchor="end">28 cycles</text>
  </g>

  <g data-key="pipe">
    <text x="40" y="322" class="cap">on a pipeline, stages of different instructions work at the same time</text>
    <text x="190" y="346" class="mono" text-anchor="end">mov ax, 10</text>
    <rect x="200" y="330" width="25" height="22" class="sF"/>
    <text x="212" y="346" class="stg" text-anchor="middle">F</text>
    <rect x="225" y="330" width="25" height="22" class="sD"/>
    <text x="237" y="346" class="stg" text-anchor="middle">D</text>
    <rect x="250" y="330" width="25" height="22" class="sE"/>
    <text x="262" y="346" class="stg" text-anchor="middle">E</text>
    <rect x="275" y="330" width="25" height="22" class="sS"/>
    <text x="287" y="346" class="stg" text-anchor="middle">S</text>
    <text x="190" y="372" class="mono" text-anchor="end">mov bx, 5</text>
    <rect x="225" y="356" width="25" height="22" class="sF"/>
    <text x="237" y="372" class="stg" text-anchor="middle">F</text>
    <rect x="250" y="356" width="25" height="22" class="sD"/>
    <text x="262" y="372" class="stg" text-anchor="middle">D</text>
    <rect x="275" y="356" width="25" height="22" class="sE"/>
    <text x="287" y="372" class="stg" text-anchor="middle">E</text>
    <rect x="300" y="356" width="25" height="22" class="sS"/>
    <text x="312" y="372" class="stg" text-anchor="middle">S</text>
    <text x="190" y="398" class="mono" text-anchor="end">add ax, bx</text>
    <rect x="250" y="382" width="25" height="22" class="sF"/>
    <text x="262" y="398" class="stg" text-anchor="middle">F</text>
    <rect x="275" y="382" width="25" height="22" class="sD"/>
    <text x="287" y="398" class="stg" text-anchor="middle">D</text>
    <rect x="300" y="382" width="25" height="22" class="sE"/>
    <text x="312" y="398" class="stg" text-anchor="middle">E</text>
    <rect x="325" y="382" width="25" height="22" class="sS"/>
    <text x="337" y="398" class="stg" text-anchor="middle">S</text>
    <text x="190" y="424" class="mono" text-anchor="end">cmp ax, 20</text>
    <rect x="275" y="408" width="25" height="22" class="sF"/>
    <text x="287" y="424" class="stg" text-anchor="middle">F</text>
    <rect x="300" y="408" width="25" height="22" class="sD"/>
    <text x="312" y="424" class="stg" text-anchor="middle">D</text>
    <rect x="325" y="408" width="25" height="22" class="sE"/>
    <text x="337" y="424" class="stg" text-anchor="middle">E</text>
    <rect x="350" y="408" width="25" height="22" class="sS"/>
    <text x="362" y="424" class="stg" text-anchor="middle">S</text>
    <text x="190" y="450" class="mono" text-anchor="end">jle L1</text>
    <rect x="300" y="434" width="25" height="22" class="sF"/>
    <text x="312" y="450" class="stg" text-anchor="middle">F</text>
    <rect x="325" y="434" width="25" height="22" class="sD"/>
    <text x="337" y="450" class="stg" text-anchor="middle">D</text>
    <rect x="350" y="434" width="25" height="22" class="sE"/>
    <text x="362" y="450" class="stg" text-anchor="middle">E</text>
    <rect x="375" y="434" width="25" height="22" class="sS"/>
    <text x="387" y="450" class="stg" text-anchor="middle">S</text>
    <text x="190" y="476" class="mono" text-anchor="end">add ax, 5</text>
    <rect x="325" y="460" width="25" height="22" class="sF"/>
    <text x="337" y="476" class="stg" text-anchor="middle">F</text>
    <rect x="350" y="460" width="25" height="22" class="sD"/>
    <text x="362" y="476" class="stg" text-anchor="middle">D</text>
    <rect x="375" y="460" width="25" height="22" class="sE"/>
    <text x="387" y="476" class="stg" text-anchor="middle">E</text>
    <rect x="400" y="460" width="25" height="22" class="sS"/>
    <text x="412" y="476" class="stg" text-anchor="middle">S</text>
    <text x="190" y="502" class="mono" text-anchor="end">hlt</text>
    <rect x="350" y="486" width="25" height="22" class="sF"/>
    <text x="362" y="502" class="stg" text-anchor="middle">F</text>
    <rect x="375" y="486" width="25" height="22" class="sD"/>
    <text x="387" y="502" class="stg" text-anchor="middle">D</text>
    <rect x="400" y="486" width="25" height="22" class="sE"/>
    <text x="412" y="502" class="stg" text-anchor="middle">E</text>
    <rect x="425" y="486" width="25" height="22" class="sS"/>
    <text x="437" y="502" class="stg" text-anchor="middle">S</text>
    <text x="470" y="502" class="num">10 cycles</text>
  </g>

  <g data-key="gain" data-only="1">
    <text x="40" y="282" class="cap">2.8 times faster; the limit for four stages: 4 times</text>
  </g>

  <g data-key="stall" data-only="1">
    <rect x="298" y="432" width="104" height="26" rx="3" class="ringr"/>
    <text x="412" y="449" class="red">jle cannot start until cmp has computed the flags</text>
  </g>

  <g data-key="pred" data-only="1">
    <rect x="298" y="432" width="104" height="26" rx="3" class="ringg"/>
    <text x="440" y="475" class="grn">the predictor bets on “we jump” and does not wait for the result</text>
  </g>

  <g data-key="math" data-only="1">
    <text x="600" y="530" class="cap">stalls: 150 → 15 cycles per 100 instructions</text>
  </g>

  <rect x="40" y="552" width="880" height="54" rx="10" class="pan"/>
  <text x="56" y="583" class="pl">IN THIS STEP</text>
  <g data-key="n1" data-only="1"><text x="180" y="583" class="pt">sequentially: instruction 2 starts only after instruction 1 has finished</text></g>
  <g data-key="n2" data-only="1"><text x="180" y="583" class="pt">on a pipeline, instruction 2 starts when instruction 1 leaves the fetch stage</text></g>
  <g data-key="n3" data-only="1"><text x="180" y="583" class="pt">7 × 4 = 28 cycles against 4 + 6 = 10; a gain of 2.8 times, limit for 4 stages: 4 times</text></g>
  <g data-key="n4" data-only="1"><text x="180" y="583" class="pt">jle depends on the result of cmp: the pipeline stalls until the flags are ready</text></g>
  <g data-key="n5" data-only="1"><text x="180" y="583" class="pt">the predictor guesses the branch direction and fills the pipeline in advance</text></g>
  <g data-key="n6" data-only="1"><text x="180" y="583" class="pt">without a predictor 15 × 10 = 150 stall cycles, with it 0.75 × 20 = 15 cycles</text></g>

  <text x="40" y="630" class="legend">F: fetch · D: decode · E: execute · S: store the result</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="seq n1" data-focus="seq">
      <div class="step-kicker">Step 1 · how it was</div>
      <h4>Each instruction waits for the previous one to finish completely</h4>
      <p>This is how the 8086 worked in our model: four stages in a row, then the next instruction. Seven instructions of four stages make 28 cycles, and at any moment three quarters of the processor's units are idle.</p>
      <p>Here every stage is one cycle long for clarity. In reality the fetch was much more expensive.</p>
    </div>
    <div class="step-panel" data-on="seq pipe n2" data-focus="pipe">
      <div class="step-kicker">Step 2 · how it is now</div>
      <h4>Stages are shifted by one cycle instead of four</h4>
      <p>As soon as the first instruction has left the fetch stage, the fetch unit is free and takes the second one. After four cycles the pipeline is full: four instructions live in it at once, at different stages.</p>
      <p>An individual instruction has not become faster, it is the <em>stream</em> of instructions that moves faster.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain n3" data-focus="gain">
      <div class="step-kicker">Step 3 · the gain</div>
      <h4>28 cycles against 10</h4>
      <p>Sequential execution needs <code>N × S</code> cycles, a pipeline needs <code>S + (N − 1)</code>. For seven instructions this is 28 against 10, a speedup of 2.8 times; for a long program the gain approaches the number of stages.</p>
      <p>That is why pipelines were made longer: the Pentium 4 had more than twenty stages.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain stall n4" data-focus="stall">
      <div class="step-kicker">Step 4 · what breaks</div>
      <h4>A branch breaks the pipeline</h4>
      <p>Our fifth instruction is <code>jle L1</code>. To decide whether to jump, it needs the flags from <code>cmp ax, 20</code>, which has not yet reached the execute stage. The pipeline stalls.</p>
      <p>Besides, the processor does not know which instruction to fetch next: <code>mov ax, 100</code> or <code>add ax, 5</code>. Any guess may turn out wrong, and then everything that has already entered the pipeline has to be thrown away.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain pred n5" data-focus="pred">
      <div class="step-kicker">Step 5 · the solution</div>
      <h4>The branch predictor guesses and does not wait</h4>
      <p>Instead of stalling, the processor places a bet: it looks at the history of this branch and keeps filling the pipeline along the guessed path. If the guess is right, there was no stall at all. If it is wrong, the pipeline is flushed, and that costs a penalty of 15–20 cycles.</p>
      <p>On modern cores the prediction accuracy exceeds 95%, and on predictable loops it reaches 99%.</p>
    </div>
    <div class="step-panel" data-on="seq pipe gain pred math n6" data-focus="math">
      <div class="step-kicker">Step 6 · the arithmetic of the bet</div>
      <h4>Why the bet pays off even with mistakes</h4>
      <p>About 15% of the instructions in code are branches. Without a predictor each one waits about ten cycles: per 100 instructions this is <code>15 × 10 = 150</code> stall cycles.</p>
      <p>With a predictor at 95% accuracy, <code>15 × 0.05 = 0.75</code> instructions are mispredicted, with a penalty of 20 cycles each: <code>0.75 × 20 = 15</code> cycles. The stall time dropped tenfold, even though a mistake costs twice as much as waiting.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → arrow keys to navigate.</p>

### Caches: three levels between registers and memory

<p>
  Clock rates grew much faster than memory speed. To close this gap, designers added a hierarchy of caches: small fast buffers right on the chip that keep whatever the processor accessed recently. <code>L1</code> is split into a data cache and an instruction cache. This is the same idea of separation that in its pure form is called the Harvard architecture.
</p>

<table class="shape-table">
  <tr><th>Where the data is</th><th>Size</th><th>Access price</th><th>Times slower than a register</th></tr>
  <tr><td>registers</td><td>16 × 8 bytes</td><td>1 cycle</td><td>1</td></tr>
  <tr><td>L1 (data and instructions separately)</td><td>16–128 KB per core</td><td>1–3 cycles</td><td>up to 3</td></tr>
  <tr><td>L2</td><td>256 KB – 2 MB per core</td><td>5–15 cycles</td><td>up to 15</td></tr>
  <tr><td>L3 (shared by all cores)</td><td>2–64 MB</td><td>30–60 cycles</td><td>up to 60</td></tr>
  <tr><td>main memory</td><td>gigabytes</td><td>200–300 cycles</td><td>up to 300</td></tr>
  <tr><td>SSD NVMe</td><td>terabytes</td><td>about 10<sup>5</sup> cycles</td><td>up to 100 000</td></tr>
</table>

<p>
  Look at the last column. A cache miss that goes to main memory costs about as much as three hundred register accesses, that is, as three runs of our whole program. That is why modern code is often optimized not by the number of operations but by how the data is laid out in memory.
</p>

### More ALUs and vector units

<p>
  The 8086 had one arithmetic logic unit that could add, subtract, shift, and compare 16-bit numbers; multiplication was built from dozens of elementary steps, and there were no fractional numbers at all. Today a core has several ALUs working in parallel, separate multiply and divide units, a floating-point unit, and <strong>SIMD</strong> units: vector devices in which one instruction performs an operation on a whole set of numbers. For example, <code>vaddps</code> adds 16 pairs of 32-bit fractional numbers in one cycle, where an ordinary ALU would need sixteen instructions.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> wide buses, caches, the pipeline, prediction, and vector units all solve one problem: keep the execution units from sitting idle while they wait for bytes.
</div>

---

## Part 9. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>Register names are nested inside each other.</strong> <code>AL</code>, <code>AH</code>, <code>AX</code>, <code>EAX</code>, <code>RAX</code>: five names for nested pieces of one cell. x86 compatibility rests on this nesting doll.</li>

  <li><strong>Word size and the amount of memory are not the same thing.</strong> The first sets the width of the registers, the second depends on the number of address bus lines. For the 8086 these are 16 and 20.</li>

  <li><strong>A memory access follows a four-cycle protocol.</strong> The address on <code>A0…A15</code>, <code>RD = 0</code> and <code>WR = 1</code> on the control bus, <code>CE</code> and <code>OE</code> in response, the byte on <code>D0…D7</code>. On the control bus zero is active, not one.</li>

  <li><strong>Instruction = opcode + operands.</strong> The first byte sets the operation, the destination, and the length of the whole instruction. x86 instructions have variable length, so only the decoder knows the boundary between them.</li>

  <li><strong>Little-endian.</strong> <code>0A 00</code> in memory means the number <code>000Ah</code> = 10, not <code>0A00h</code>.</li>

  <li><strong>The IP register sets the order of execution.</strong> After executing an instruction, the processor adds its length to <code>IP</code>; a conditional jump simply writes a different number there, and the bytes of the skipped branch stay unread.</li>

  <li><strong>The condition flips in assembly.</strong> <code>if (c &gt; 20)</code> turns into <code>jle</code>, because the jump skips over the body of the condition.</li>

  <li><strong>Instruction price = fetch + execution.</strong> Four cycles per byte plus the instruction's time from the table. In our program 68 cycles out of 105 went to the fetch.</li>

  <li><strong>A pipeline speeds up the stream, not an individual instruction.</strong> <code>N × S</code> cycles turn into <code>S + (N − 1)</code>, and branches eat up this gain, which is why the branch predictor is needed.</li>

  <li><strong>Modern architecture fights the wait for memory.</strong> Caches, wide buses, prefetching, and the pipeline give different answers to the same question: how to keep the processor busy while the bytes are on their way.</li>
</ol>

<p>
  If you remember one picture from this article, let it be the trace table from Part 6. Twenty bytes, seven rows, one counter <code>IP</code> that grows each time by the length of the executed instruction, and at the end <code>AX</code> holds twenty. Everything else, from the L3 cache to vector instructions, is built on top of these seven rows to make them run faster.
</p>

<p class="tiny">
  The numbers in the article were obtained as follows: the program from the section was assembled into x86-16 machine code by hand and checked with a script (jump offset, instruction lengths, byte-by-byte memory image), execution was simulated, and the flags were computed by the rules of 16-bit subtraction. The cycles are the sum of 4 cycles per fetched byte (the model of the original section) and the execution time from the 8086 tables: MOV r16,imm16: 4, ADD r/m16,r16: 3, CMP AX,imm16: 4, a conditional jump when taken: 16, HLT: 2. The model is simplified: the real 8086 partly overlapped fetch and execution through the prefetch queue, so 105 cycles here is an upper bound. The cache figures, the share of branches (15%), the prediction accuracy (more than 95%), and the misprediction penalty (15–20 cycles) are taken from the original Handbook section and are given as orders of magnitude, not as parameters of a specific processor model.
</p>
