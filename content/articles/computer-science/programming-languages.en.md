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
  Behind every programming language there is a working translator program, written in a language one floor below. The history of languages shows how translation was gradually moved from people to machines, while memory still holds nothing but bits.
</p>

<p>
  In the <a href="article.html?slug=operating-system">previous article</a> we took the operating system apart and found that it is itself a program. So someone wrote it in some language. And the language it was written in was also written by someone. This article is about what lies at the base of this pyramid and what had to be paid for each next floor.
</p>

<p>
  We go from the bottom up and solve the same problem on every floor: compute five factorial. First by hand in bytes, then in mnemonics, then with one line of a loop. All the bytes in the article are real: they were produced by an assembler and a compiler on an x86-64 machine, and all measurements were made there too.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>What you need</span> <strong>The processor executes numbers</strong>
    <p>It is enough to remember that a program lies in memory next to its data, and the processor takes instructions from there one after another.</p>
  </div>
  <div class="contract-card">
    <span>Running example</span> <strong>5! = 120 on seven floors</strong>
    <p>One problem: from 21 bytes of machine code to five lines of Python, with a measurement of how many times more expensive that is.</p>
  </div>
  <div class="contract-card">
    <span>What you get</span> <strong>How an assembler differs from a compiler</strong>
    <p>You will be able to explain why an interpreter is tens of times slower rather than thousands, and what “a language is written in a language” means.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Color key of the article">
  <span><i style="background:#3576C0"></i>data, bytes, source text</span> <span><i style="background:#C29E08"></i>translation and what we are looking at now</span> <span><i style="background:#73B222"></i>result</span> <span><i style="background:#C30B0A"></i>problem and price</span>
</div>


<div class="callout-blue">
  <strong>How to use the interactives:</strong> press “Next” and look only at the bright part, not at the whole diagram at once. The objects stay in place, so from step to step the meaning changes, not the map in front of you. The arrow keys work when the scene has focus.
</div>

## Part 1. Floor zero: a program of 21 bytes

<p>
  The processor cannot read. It can take a number from memory, recognize an instruction in it, and execute it. <strong>Machine code</strong> is a sequence of such numbers: no text, no names, only bytes, each of which means something to this particular processor model.
</p>

<p>
  Here is our whole problem. The program puts one into one register and one into another, multiplies the first by the second, increases the counter, compares it with five, and jumps back if it has not got there yet. Twenty-one bytes.
</p>

<div class="term">
  <div class="term-title">We assemble it and look at what ended up in memory</div>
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
  The left column shows addresses, the middle one those very bytes, and the right one their decoding, which <code>objdump</code> added for a human. Only the middle column exists in memory. Let's go through it piece by piece.
</p>

<div class="stage" id="stageMc" tabindex="0">
  <div class="stage-figure">
<svg id="mc" viewBox="0 0 960 574" role="img" aria-label="A table of the seven machine instructions of the factorial, with individual bytes split into fields">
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

  <text x="52" y="36" class="hd">ADDR</text>
  <text x="115" y="36" class="hd">BYTES IN MEMORY</text>
  <text x="325" y="36" class="hd">MNEMONIC</text>
  <text x="525" y="36" class="hd">WHAT IT MEANS</text>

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
    <text x="525" y="74"  class="cap">result f = 1</text>
    <text x="525" y="118" class="cap">counter i = 1</text>
    <text x="525" y="162" class="cap">f = f × i</text>
    <text x="525" y="206" class="cap">i = i + 1</text>
    <text x="525" y="250" class="cap">have we reached five</text>
    <text x="525" y="294" class="cap">if not, back to multiplying</text>
    <text x="525" y="338" class="cap">return control; the answer is in eax</text>
  </g>

  <g data-key="hA" data-only="1"><rect x="38" y="46" width="884" height="88" rx="8" class="sel"/></g>
  <g data-key="hB" data-only="1"><rect x="38" y="134" width="884" height="44" rx="8" class="sel"/></g>
  <g data-key="hC" data-only="1"><rect x="38" y="178" width="884" height="88" rx="8" class="sel"/></g>
  <g data-key="hD" data-only="1"><rect x="38" y="266" width="884" height="44" rx="8" class="sel"/></g>

  <text x="40" y="382" class="hd">TAKING THE INSTRUCTION APART</text>

  <g data-key="dA" data-only="1">
    <rect x="60" y="394" width="88" height="46" rx="7" class="boxy"/>
    <text x="104" y="424" class="mono" text-anchor="middle">b8</text>
    <rect x="158" y="394" width="382" height="46" rx="7" class="box"/>
    <text x="349" y="424" class="mono" text-anchor="middle">01 00 00 00</text>
    <text x="104" y="462" class="cap" text-anchor="middle">opcode</text>
    <text x="349" y="462" class="cap" text-anchor="middle">four-byte number</text>
    <text x="60" y="492" class="cap">b8 means “put the next number into register eax”. The number itself is stored</text>
    <text x="60" y="512" class="cap">low byte first: 01 00 00 00 reads as one, not as 16 777 216.</text>
  </g>

  <g data-key="dA2" data-only="1">
    <rect x="60" y="394" width="88" height="46" rx="7" class="boxy"/>
    <text x="104" y="424" class="mono" text-anchor="middle">b9</text>
    <rect x="158" y="394" width="382" height="46" rx="7" class="box"/>
    <text x="349" y="424" class="mono" text-anchor="middle">01 00 00 00</text>
    <text x="104" y="462" class="cap" text-anchor="middle">opcode</text>
    <text x="349" y="462" class="cap" text-anchor="middle">the same number</text>
    <text x="60" y="492" class="cap">The second row differs from the first by exactly one bit in the opcode: b8 for eax,</text>
    <text x="60" y="512" class="cap">b9 for ecx. The register number is built into the instruction code, with no field of its own.</text>
  </g>

  <g data-key="dB" data-only="1">
    <rect x="60" y="394" width="130" height="46" rx="7" class="boxy"/>
    <text x="125" y="424" class="mono" text-anchor="middle">0f af</text>
    <rect x="200" y="394" width="88" height="46" rx="7" class="box"/>
    <text x="244" y="424" class="mono" text-anchor="middle">c1</text>
    <text x="125" y="462" class="cap" text-anchor="middle">“multiply”</text>
    <text x="244" y="462" class="cap" text-anchor="middle">who with whom</text>
    <rect x="330" y="394" width="34" height="34" rx="4" class="bit"/><text x="347" y="417" class="mono" text-anchor="middle">1</text>
    <rect x="366" y="394" width="34" height="34" rx="4" class="bit"/><text x="383" y="417" class="mono" text-anchor="middle">1</text>
    <rect x="406" y="394" width="34" height="34" rx="4" class="bit"/><text x="423" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="442" y="394" width="34" height="34" rx="4" class="bit"/><text x="459" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="478" y="394" width="34" height="34" rx="4" class="bit"/><text x="495" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="518" y="394" width="34" height="34" rx="4" class="bit"/><text x="535" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="554" y="394" width="34" height="34" rx="4" class="bit"/><text x="571" y="417" class="mono" text-anchor="middle">0</text>
    <rect x="590" y="394" width="34" height="34" rx="4" class="bit"/><text x="607" y="417" class="mono" text-anchor="middle">1</text>
    <text x="365" y="446" class="cap" text-anchor="middle">mod</text>
    <text x="459" y="446" class="cap" text-anchor="middle">to</text>
    <text x="571" y="446" class="cap" text-anchor="middle">from</text>
    <text x="330" y="478" class="cap">11: both operands are in registers, not in memory;</text>
    <text x="330" y="498" class="cap">000 is eax, 001 is ecx. The single byte c1 answers the question</text>
    <text x="330" y="518" class="cap">of which registers exactly to multiply.</text>
    <text x="60" y="498" class="cap">The opcode here</text>
    <text x="60" y="518" class="cap">is two bytes long.</text>
  </g>

  <g data-key="dC" data-only="1">
    <rect x="60" y="394" width="130" height="46" rx="7" class="boxy"/>
    <text x="125" y="424" class="mono" text-anchor="middle">ff c1</text>
    <rect x="210" y="394" width="180" height="46" rx="7" class="boxy"/>
    <text x="300" y="424" class="mono" text-anchor="middle">83 f9 05</text>
    <text x="125" y="462" class="cap" text-anchor="middle">add one to ecx</text>
    <text x="300" y="462" class="cap" text-anchor="middle">compare ecx with the number 5</text>
    <text x="60" y="494" class="cap">Both instructions are short because the processor has separate compact forms for them:</text>
    <text x="60" y="514" class="cap">adding one costs two bytes, and the five in the comparison fits into one byte instead of four.</text>
  </g>

  <g data-key="dD" data-only="1">
    <rect x="60" y="394" width="88" height="46" rx="7" class="boxy"/>
    <text x="104" y="424" class="mono" text-anchor="middle">7e</text>
    <rect x="158" y="394" width="88" height="46" rx="7" class="box"/>
    <text x="202" y="424" class="mono" text-anchor="middle">f6</text>
    <text x="104" y="462" class="cap" text-anchor="middle">“jump if ≤”</text>
    <text x="202" y="462" class="cap" text-anchor="middle">how far</text>
    <foreignObject x="300" y="392" width="600" height="50">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="\text{0x14} + (-10) = \text{0x0a}"></div>
    </foreignObject>
    <text x="300" y="470" class="cap">f6 is −10 in two's complement.</text>
    <text x="60" y="500" class="cap">The jump address is not in the instruction: it stores an offset from the next instruction.</text>
    <text x="60" y="520" class="cap">The next one starts at 0x14; we step ten bytes back and land exactly on imul.</text>
  </g>

  <g data-key="sum" data-only="1">
    <rect x="60" y="394" width="840" height="58" rx="9" class="boxg"/>
    <text x="480" y="429" class="lbl" text-anchor="middle">21 bytes in memory · 23 instructions executed · 120 is left in eax</text>
    <text x="60" y="486" class="cap">Not a single name, not a single letter. The processor sees only these twenty-one bytes;</text>
    <text x="60" y="506" class="cap">the disassembler added the mnemonics and comments so that a human could read them.</text>
  </g>

  <text x="40" y="562" class="legend">blue: data and numbers · yellow: operation code and the place we look at · green: result</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="tbl" data-focus="tbl">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>The whole program is a column of bytes</h4>
      <p>Addresses are on the left, contents on the right. The processor starts at address 00, takes the first byte, and learns from it how many more bytes belong to the same instruction. Instructions have different lengths: from one byte to five.</p>
      <div class="sf">
        <div><span>what happens</span><p>The program lies in memory like ordinary data: this is how the von Neumann architecture works.</p></div>
        <div class="sf-num"><span>numbers</span><p>7 instructions, 21 bytes, addresses from 0x00 to 0x14.</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hA dA" data-focus="dA">
      <div class="step-kicker">Step 2 · the first instruction</div>
      <h4>An opcode plus a number</h4>
      <p>The first byte, b8, is the operation code: “put the next number into eax”. The other four bytes hold the number itself, written backward. The processor does not need to know that we called this variable “f”: it has no name, it has a register.</p>
      <div class="sf">
        <div><span>formula of this step</span><p><code>b8</code> + four bytes of the number = 5 bytes of the instruction</p></div>
        <div class="sf-num"><span>with numbers</span><p><code>01 00 00 00</code> → 1 (low byte first)</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hA dA2" data-focus="dA2">
      <div class="step-kicker">Step 3 · the second instruction</div>
      <h4>The register number is hidden inside the opcode</h4>
      <p>The second row differs from the first by a single byte: b8 versus b9. The processor designers set aside a whole range of codes for such instructions, where the register number is added to a base value. This is what ties assembly language to a specific machine: another processor has a different range.</p>
      <div class="sf">
        <div><span>formula of this step</span><p>opcode = base <code>b8</code> + register number</p></div>
        <div class="sf-num"><span>with numbers</span><p><code>b8</code> → eax (number 0), <code>b9</code> → ecx (number 1)</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hB dB" data-focus="dB">
      <div class="step-kicker">Step 4 · multiplication</div>
      <h4>One byte decides what to multiply by what</h4>
      <p>The multiplication instruction takes three bytes: two for the opcode and one to describe the operands. This third byte is divided into three fields, and they tell the processor to multiply the contents of eax and ecx and leave the result in eax.</p>
      <div class="sf">
        <div><span>formula of this step</span><p><code>c1</code> = 11 · 000 · 001 (mode, to, from)</p></div>
        <div class="sf-num"><span>with numbers</span><p>eax = eax × ecx, both operands in registers</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hC dC" data-focus="dC">
      <div class="step-kicker">Step 5 · counter and comparison</div>
      <h4>Frequent operations are made short</h4>
      <p>Increasing the counter by one costs two bytes. Comparing it with five costs three, because a small constant fits into one byte. The shorter the code, the more program fits into expensive memory, and in the fifties memory was very expensive.</p>
      <div class="sf">
        <div><span>what happens</span><p>i = i + 1, then i is compared with the loop limit</p></div>
        <div class="sf-num"><span>with numbers</span><p><code>ff c1</code> 2 bytes, <code>83 f9 05</code> 3 bytes</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl hD dD" data-focus="dD">
      <div class="step-kicker">Step 6 · the loop</div>
      <h4>The jump is stored as a distance, not an address</h4>
      <p>Byte 7e means “jump if the previous comparison gave less than or equal”. The second byte, f6, equals −10: that is how far to step back from the start of the next instruction. This is why the program can be loaded into memory at any address: the distances inside it do not change.</p>
      <div class="sf">
        <div><span>formula of this step</span><div class="math-display" data-tex="\begin{aligned}&\text{jump address} =\\ &\text{next instruction address} + \text{offset}\end{aligned}"></div></div>
        <div class="sf-num"><span>with numbers</span><div class="math-display" data-tex="\text{0x14} + (-10) = \text{0x0a}"></div></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl mn" data-focus="mn">
      <div class="step-kicker">Step 7 · translation for a human</div>
      <h4>The same bytes, but in words</h4>
      <p>The mnemonic column already shows assembly language: each row of bytes matches exactly one line of text. The text adds nothing new and hides nothing, it is simply readable. For now this is a one-way translation made by a disassembler.</p>
      <div class="sf">
        <div><span>what happens</span><p>one processor instruction ↔ one line of mnemonics, nothing left over</p></div>
        <div class="sf-num"><span>numbers</span><p>7 lines of text against 21 bytes of code</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="tbl mn cm sum" data-focus="sum">
      <div class="step-kicker">Step 8 · the result</div>
      <h4>Twenty-one bytes and not a single name</h4>
      <p>The loop runs five times, the processor executes 23 instructions in total, and 120 is left in eax. The program works, but you can write it in this form only with an opcode table at hand, and you can change it only by recalculating all the offsets.</p>
      <div class="sf">
        <div><span>what happens</span><p>five multiplications: 1 → 1 → 2 → 6 → 24 → 120</p></div>
        <div class="sf-num"><span>numbers</span><p>21 bytes of code · 23 instructions executed · answer 120</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<p>
  Let's see what happens inside the loop. The multiplication and the counter increase come before the comparison, so the last pass happens at <code>i = 5</code>, and the exit happens when the counter is already six.
</p>

<table class="shape-table">
  <tr><th>Pass</th><th>eax before</th><th>ecx</th><th>after imul</th><th>after inc</th><th>ecx ≤ 5?</th></tr>
  <tr><td>1</td><td>1</td><td>1</td><td>1</td><td>2</td><td>yes, back</td></tr>
  <tr><td>2</td><td>1</td><td>2</td><td>2</td><td>3</td><td>yes, back</td></tr>
  <tr><td>3</td><td>2</td><td>3</td><td>6</td><td>4</td><td>yes, back</td></tr>
  <tr><td>4</td><td>6</td><td>4</td><td>24</td><td>5</td><td>yes, back</td></tr>
  <tr><td>5</td><td>24</td><td>5</td><td>120</td><td>6</td><td>no, exit</td></tr>
</table>

<p>
  Before assemblers appeared, a column of bytes like this was entered by hand: with toggle switches on a panel, plugs, punched cards, or punched tape. An error in one bit looked no different from a correct bit: the program simply did something else. The Yandex handbook that this article follows compares this work with that of a watchmaker: a hand that slips costs just as much.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> memory has no names, no lines, and no labels. It holds only numbers that have a length and a meaning. All the languages below give a way not to write these numbers by hand, but the numbers themselves stay.
</div>

---

## Part 2. Mnemonics and the first translator program

<p>
  All languages began with this idea: write letters instead of numbers, and let the machine itself turn the letters back into numbers. <strong>Assembly language</strong> consists of short mnemonics and symbolic names, each of which matches a specific machine instruction. It is the same machine code, written so that it can be read.
</p>

<p>
  Kathleen and Andrew Booth were among the first. In 1947, during a trip to the Institute for Advanced Study in Princeton, they wrote two reports about their machine, the ARC, and in the second one, <em>Coding for A.R.C.</em>, Kathleen Booth described a shortened symbolic notation. It looked like this:
</p>

<pre><code>A 44   # add the number in memory cell 44</code></pre>

<p>
  This notation was an agreement between people. The program was written in symbols on paper and then translated into machine code by hand. What the Booths came up with was the <em>idea</em>: a program does not have to be written in numbers.
</p>

<p>
  Turning the idea into a tool was separate work. It was done in Cambridge by Maurice Wilkes, David Wheeler, and Stanley Gill on the EDSAC machine. Wheeler wrote the <strong>initial orders</strong>, a program that itself read symbolic notation from tape and turned it into machine words. From that moment the translating was done by a program, not a person.
</p>

<div class="callout-blue">
  <strong>Why these are two different inventions:</strong> notation answers the question “how to write it down”, and an assembler answers “who will translate it”. The first without the second saves the programmer's attention but not their time. The second without the first is not possible at all.
</div>

<p>
  Our problem is the best way to see what exactly an assembler program does. In the source text the name <code>loop_body</code> stands in place of address 0x0a, and it can be turned into a number only when we know where this line will end up in memory. Let's go through the two passes step by step.
</p>

<div class="stage" id="stageAs" tabindex="0">
  <div class="stage-figure">
<svg id="as" viewBox="0 0 960 566" role="img" aria-label="How an assembler works: source text, symbol table, and bytes in memory">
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
    <text x="40" y="60" class="hd">WHAT THE HUMAN WROTE</text>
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
    <text x="380" y="150" class="hd">SYMBOL TABLE</text>
    <rect x="380" y="162" width="220" height="96" rx="10" class="boxy"/>
    <text x="396" y="188" class="cap">name</text>
    <text x="512" y="188" class="cap">address</text>
    <text x="396" y="224" class="mono">loop_body</text>
    <rect x="505" y="204" width="80" height="28" rx="6" class="cell"/>
    <line x1="336" y1="212" x2="374" y2="212" class="edge" marker-end="url(#as-arw)"/>
  </g>
  <g data-key="symq" data-only="1"><text x="545" y="224" class="mono" text-anchor="middle">?</text></g>
  <g data-key="symval" data-only="1"><text x="545" y="224" class="mono" text-anchor="middle">0x0a</text></g>

  <g data-key="bytes">
    <text x="650" y="60" class="hd">WHAT THE ASSEMBLER PUT IN</text>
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
    <text x="40" y="468" class="cap">label address minus next instruction address gives the offset</text>
  </g>

  <g data-key="same" data-only="1">
    <rect x="40" y="486" width="880" height="42" rx="9" class="boxg"/>
    <text x="480" y="513" class="lbl" text-anchor="middle">the output is the same 21 bytes we took apart in part 1</text>
  </g>

  <g data-key="ins" data-only="1">
    <rect x="620" y="384" width="300" height="84" rx="10" class="boxr"/>
    <text x="634" y="410" class="capr">three instructions added at the start:</text>
    <text x="634" y="430" class="capr">the label moved from 0x0a to 0x0d,</text>
    <text x="634" y="450" class="capr">but the offset stayed the same: f6</text>
  </g>

  <g data-key="dep" data-only="1">
    <rect x="620" y="384" width="300" height="84" rx="10" class="boxr"/>
    <text x="634" y="410" class="capr">the same program for ARM:</text>
    <text x="634" y="432" class="mono">mov w0, #1</text>
    <text x="634" y="454" class="mono">mul w0, w0, w1</text>
  </g>

  <text x="40" y="552" class="legend">blue: machine code · yellow: the translator's work · green: result · red: the price of the solution</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="src" data-focus="src">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>A text with a name instead of an address</h4>
      <p>Eight lines. Seven of them will become instructions, and one, <code>loop_body:</code>, will not turn into anything: it is a label, a note in the margin. It says “remember that this place is called so”.</p>
      <div class="sf">
        <div><span>what happens</span><p>a human writes mnemonics and names, not opcodes and addresses</p></div>
        <div class="sf-num"><span>numbers</span><p>8 lines of text, of which 7 instructions and 1 label</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symq" data-focus="addrs">
      <div class="step-kicker">Step 2 · the first pass</div>
      <h4>Counting lengths and assigning addresses</h4>
      <p>The assembler goes through the text from top to bottom and keeps an address counter. It does not produce bytes yet, but it already knows the length of each instruction: <code>mov</code> with a four-byte constant takes five, <code>imul</code> three, <code>ret</code> one. The counter grows by the length of each instruction it meets.</p>
      <div class="sf">
        <div><span>formula of this step</span><p>address of the next instruction = address of the current one + its length</p></div>
        <div class="sf-num"><span>with numbers</span><p>0 + 5 = 5, 5 + 5 = 0x0a, 0x0a + 3 = 0x0d, then 0x0f, 0x12, 0x14</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval" data-focus="sym">
      <div class="step-kicker">Step 3 · the symbol table</div>
      <h4>The label gets a number</h4>
      <p>When it reaches the line with the label, the assembler writes a pair into a separate table: the name and the current value of the counter. Before that, this was the job of a person with a pencil, who kept track of names and addresses in their head or in the margins.</p>
      <div class="sf">
        <div><span>what happens</span><p>the name <code>loop_body</code> is tied to the value of the address counter</p></div>
        <div class="sf-num"><span>with numbers</span><p>loop_body → 0x0a</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes" data-focus="bytes">
      <div class="step-kicker">Step 4 · the second pass</div>
      <h4>Mnemonics turn into opcodes</h4>
      <p>Now the assembler goes through the text a second time and picks the right instruction form for each line: which opcode, how many bytes the constant takes, which numbers the registers have. Lines without instructions, such as a label, are simply skipped.</p>
      <div class="sf">
        <div><span>what happens</span><p>one line of text → one set of bytes, exactly as in part 1</p></div>
        <div class="sf-num"><span>numbers</span><p>7 instructions turn into 21 bytes</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc" data-focus="jmpcalc">
      <div class="step-kicker">Step 5 · a reference back</div>
      <h4>Why two passes were needed</h4>
      <p>The line <code>jle loop_body</code> refers to a name, but the bytes must contain a distance. The assembler takes the address from the symbol table, subtracts the address where the current instruction ends, and gets −10, that is, byte f6. A forward reference, to a label not met yet, cannot be computed in one pass at all, which is why there are two.</p>
      <div class="sf">
        <div><span>formula of this step</span><div class="math-display" data-tex="\begin{aligned}&\text{offset} =\\ &\text{label address} - \text{next instruction address}\end{aligned}"></div></div>
        <div class="sf-num"><span>with numbers</span><div class="math-display" data-tex="\text{0x0a} - \text{0x14} = -10 = \text{f6}"></div></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc same" data-focus="same">
      <div class="step-kicker">Step 6 · checking</div>
      <h4>Nothing new appeared in memory</h4>
      <p>The bytes on the right match, byte for byte, the ones we took apart in the first part. The assembler added neither abstraction nor overhead: it did exactly the work that otherwise would have to be done by hand. An assembler always translates one to one.</p>
      <div class="sf">
        <div><span>what happens</span><p>the translator program replaced a person with an opcode table</p></div>
        <div class="sf-num"><span>numbers</span><p>21 bytes go into the processor, the same number as before</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc ins" data-focus="ins">
      <div class="step-kicker">Step 7 · what this gave us</div>
      <h4>Edits no longer need recalculating</h4>
      <p>Let's insert three one-byte instructions at the start. The label moves from 0x0a to 0x0d, and so do all the addresses after it, but the human does not touch a single digit: the assembler recalculates the symbol table itself. The offset in the jump does not even change, because the distance inside the loop stayed the same.</p>
      <div class="sf">
        <div><span>what happens</span><p>addresses became relative to the text instead of being baked into the code</p></div>
        <div class="sf-num"><span>with numbers</span><p>label 0x0a → 0x0d, offset f6 → f6</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src addrs sym symval bytes jmpcalc dep" data-focus="dep">
      <div class="step-kicker">Step 8 · what this did not give us</div>
      <h4>Mnemonics are tied to one processor</h4>
      <p>Assembly language can express exactly as much as the machine below it. Registers have different names, the instruction set is different, there may be no division at all, and the text has to be rewritten completely. A program for x86 will not run on ARM, and vice versa: one-to-one translation works only with one specific opcode table.</p>
      <div class="sf">
        <div><span>what happens</span><p>no portability: the language describes specific hardware</p></div>
        <div class="sf-num"><span>numbers</span><p>the same problem = a different text for each architecture</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<p>
  The insertion from step seven can be checked: let's add three empty instructions and see what the disassembler says.
</p>

<div class="term">
  <div class="term-title">Three extra bytes at the start, and all addresses are different</div>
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
  The label moved to 0x0d, the addresses of all instructions after it shifted, but the offset in the jump is still f6, because the distance from the end of the jump to the start of the loop did not change. We did not touch a single digit by hand.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> an assembler translates one to one and keeps track of addresses. It simplifies nothing in the machine itself, but it frees people from counting bytes, the task where they make the most mistakes.
</div>

---

## Part 3. EDSAC: the machine that loads itself

<p>
  If an assembler is also a program, it has to be loaded into memory somehow. And loading is also a program. Someone has to put the first program into the machine from outside, and here is how this was solved on EDSAC in 1949.
</p>

<p>
  EDSAC, an electronic machine at the University of Cambridge, was started on 6 May 1949: about 3000 vacuum tubes, memory on mercury delay lines, input from five-track paper tape, output to a teleprinter. It had no non-volatile memory of its own: after power-off nothing was left in the cells.
</p>

<div class="stage" id="stageEd" tabindex="0">
  <div class="stage-figure">
<svg id="ed" viewBox="0 0 960 540" role="img" aria-label="How EDSAC is loaded: uniselectors, a memory of 512 words, and punched tape">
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
    <text x="40" y="98" class="hd">UNISELECTORS · 31 ORDERS</text>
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
    <text x="140" y="326" class="cap" text-anchor="middle">wires instead of bits</text>
  </g>

  <g data-key="load">
    <line x1="248" y1="200" x2="360" y2="200" class="edge" marker-end="url(#ed-arw)"/>
    <text x="304" y="190" class="cap" text-anchor="middle">the “start” button</text>
  </g>

  <g data-key="mem">
    <text x="372" y="70" class="hd">EDSAC MEMORY · 512 WORDS OF 17 BITS</text>
    <rect x="372" y="82" width="200" height="268" rx="10" class="panel"/>
    <text x="472" y="366" class="cap" text-anchor="middle">mercury delay lines</text>
  </g>

  <g data-key="zoneA">
    <rect x="384" y="96" width="176" height="62" rx="8" class="boxy"/>
    <text x="472" y="122" class="lbl" text-anchor="middle">cells 0–30</text>
    <text x="472" y="144" class="cap" text-anchor="middle">initial orders</text>
  </g>

  <g data-key="zoneB">
    <rect x="384" y="172" width="176" height="164" rx="8" class="box"/>
    <text x="472" y="200" class="lbl" text-anchor="middle">cells 31 and up</text>
    <text x="472" y="222" class="cap" text-anchor="middle">program from tape</text>
    <text x="472" y="258" class="mono" text-anchor="middle">A 44</text>
    <text x="472" y="282" class="mono" text-anchor="middle">↓</text>
    <text x="472" y="306" class="mono" text-anchor="middle">11100 0000101100 0</text>
  </g>

  <g data-key="tape">
    <text x="640" y="98" class="hd">PAPER TAPE · 5 TRACKS</text>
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
    <text x="640" y="186" class="cap">not bits on tape but mnemonics</text>
    <text x="640" y="204" class="cap">and decimal addresses</text>
    <line x1="636" y1="240" x2="580" y2="240" class="edge" marker-end="url(#ed-arw)"/>
  </g>

  <g data-key="asm">
    <rect x="640" y="216" width="290" height="52" rx="9" class="boxy"/>
    <text x="785" y="248" class="lbl" text-anchor="middle">initial orders turn a symbol into a word</text>
  </g>

  <g data-key="run">
    <rect x="640" y="286" width="290" height="60" rx="9" class="boxg"/>
    <text x="785" y="312" class="lbl" text-anchor="middle">control goes to cell 31</text>
    <text x="785" y="334" class="cap" text-anchor="middle">the program computes</text>
  </g>

  <g data-key="prob" data-only="1">
    <rect x="40" y="392" width="880" height="76" rx="10" class="boxr"/>
    <text x="60" y="420" class="capr">Chicken and egg: to read the tape, you need a program that reads tape.</text>
    <text x="60" y="446" class="capr">And you can put it into memory only... by reading the tape.</text>
  </g>

  <g data-key="num" data-only="1">
    <rect x="40" y="392" width="280" height="76" rx="10" class="boxg"/>
    <text x="180" y="422" class="lbl" text-anchor="middle">1088 bytes</text>
    <text x="180" y="448" class="cap" text-anchor="middle">whole memory: 512 × 17 bits</text>
    <rect x="340" y="392" width="280" height="76" rx="10" class="boxg"/>
    <text x="480" y="422" class="lbl" text-anchor="middle">6⅔ characters per second</text>
    <text x="480" y="448" class="cap" text-anchor="middle">≈75 s per program of 100 orders</text>
    <rect x="640" y="392" width="280" height="76" rx="10" class="boxg"/>
    <text x="780" y="422" class="lbl" text-anchor="middle">≈650 orders per second</text>
    <text x="780" y="448" class="cap" text-anchor="middle">our factorial: about 35 ms</text>
  </g>

  <text x="40" y="516" class="legend">blue: data and memory · yellow: translation · green: result · red: dead end</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="mem" data-focus="mem">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>Empty memory and a tape next to it</h4>
      <p>512 cells of 17 bits, and there is nothing in them. The program is on paper tape, but the tape is just holes in paper: it will not get into memory by itself.</p>
      <div class="sf">
        <div><span>what happens</span><p>after power-on the machine has not a single instruction</p></div>
        <div class="sf-num"><span>numbers</span><p>512 words × 17 bits = 8704 bits = 1088 bytes for the whole machine</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem tape prob" data-focus="prob">
      <div class="step-kicker">Step 2 · dead end</div>
      <h4>Reading the tape is also a program</h4>
      <p>The tape drive is controlled by instructions: to take a character from the tape, you have to execute a read order. So before the first read there must already be some orders in memory. And there is nowhere to get them except from the tape.</p>
      <div class="sf">
        <div><span>what happens</span><p>a closed circle: the program is needed before it can be loaded</p></div>
        <div class="sf-num"><span>numbers</span><p>0 instructions in memory at the start</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem tape uni" data-focus="uni">
      <div class="step-kicker">Step 3 · breaking the circle</div>
      <h4>Thirty-one orders wired into the hardware</h4>
      <p>Wheeler wrote a minimal loader, the <strong>initial orders</strong>, and they were wired into uniselectors, stepping switches from telephone equipment. This is mechanical read-only memory: the instructions in it are set not by bits in cells but by how the wires are laid.</p>
      <div class="sf">
        <div><span>what happens</span><p>the first program is not loaded, it exists physically</p></div>
        <div class="sf-num"><span>numbers</span><p>31 orders in the May 1949 version; in September it was replaced with a version of 41 orders</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA" data-focus="zoneA">
      <div class="step-kicker">Step 4 · start</div>
      <h4>The “start” button copies them into memory</h4>
      <p>When the button is pressed, the contents of the uniselectors are copied into cells zero through thirty, and the machine starts executing the first of them. In a modern computer the same role is played by BIOS or UEFI firmware: it lives outside main memory and loads the rest.</p>
      <div class="sf">
        <div><span>what happens</span><p>the contents of the mechanical ROM move into main memory</p></div>
        <div class="sf-num"><span>numbers</span><p>cells 0–30 are taken, 481 words are free</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape" data-focus="tape">
      <div class="step-kicker">Step 5 · the tape</div>
      <h4>The tape is written in words</h4>
      <p>The program is not punched on the tape in machine code: it has an order letter and a decimal address, such as <code>A 44</code>, which means “add the contents of cell 44”. This is the kind of notation the Booths came up with, only now it is not a human who reads it.</p>
      <div class="sf">
        <div><span>what happens</span><p>the symbolic notation is stored on the tape as is</p></div>
        <div class="sf-num"><span>numbers</span><p>5-track tape, read at 6⅔ characters per second</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape asm zoneB" data-focus="asm">
      <div class="step-kicker">Step 6 · translating on the fly</div>
      <h4>The initial orders work as an assembler</h4>
      <p>The initial orders turn what they read into 17-bit words: the letter into an operation code, the digits into a binary address. The finished word is put into the next cell, starting from the thirty-first. This was the world's first assembler, and it fit into thirty-one instructions.</p>
      <div class="sf">
        <div><span>formula of this step</span><p>word = letter code · 2¹² + address · 2 + length bit</p></div>
        <div class="sf-num"><span>with numbers</span><p>“A 44” → one 17-bit word in cell 31</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape asm zoneB run" data-focus="run">
      <div class="step-kicker">Step 7 · launch</div>
      <h4>The loader gives way to the program</h4>
      <p>When the tape ends, the last order passes control to cell 31, where the program that was just assembled begins. The initial orders have done their job and are no longer needed, though they stay in memory.</p>
      <div class="sf">
        <div><span>what happens</span><p>the loader and assembler in one hands over control</p></div>
        <div class="sf-num"><span>numbers</span><p>the program starts at cell 31, with 481 words available</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="mem uni load zoneA tape asm zoneB run num" data-focus="num">
      <div class="step-kicker">Step 8 · scale</div>
      <h4>EDSAC's memory size and speed</h4>
      <p>The whole memory of EDSAC is 1088 bytes. A program of a hundred orders took about seventy-five seconds to load from tape. The machine executed around 650 orders per second, so our factorial of 23 instructions would take about 35 milliseconds.</p>
      <div class="sf">
        <div><span>what happens</span><p>every instruction was expensive, hence the savings on everything</p></div>
        <div class="sf-num"><span>numbers</span><p>1088 bytes of memory · 6⅔ characters/s input · ≈650 orders/s</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout-red">
  <strong>A correction to the source:</strong> the handbook says that the operator entered the initial orders with switches on the panel, one bit at a time. In fact they were not entered again each time: the 31 orders were hardwired on uniselectors and copied into memory at the press of a button. The panel switches on EDSAC were used to set individual values, not to load all the initial code.
</div>

<p>
  Together with Wilkes and Wheeler, Gill wrote the book <em>The Preparation of Programs for an Electronic Digital Computer</em> (1951), the first detailed guide to what an assembler gives a programmer and how subroutine libraries work. Many people used it to move from machine code to symbolic languages.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> the first program of any machine cannot be loaded in the usual way: it is put in from outside, by hand or with wires. It then loads all the other software. Today it is called firmware.
</div>

---

## Part 4. The first three high-level languages

<p>
  The assembler took over counting bytes but left everything else. The programmer still thought in registers, not formulas, and moving to another machine meant rewriting. In the forties and fifties there were three attempts to go one floor up. One did not live to see an implementation, the second turned out too expensive, and the third still works today.
</p>

### Plankalkül: a language ahead of its machines

<p>
  Konrad Zuse devised <strong>Plankalkül</strong> between 1942 and 1945; it is the first high-level language in history. It already had arrays, compound types, subroutines, conditions, and assignment with an arrow. Circumstances got in the way: Zuse worked in isolation, first in Nazi Germany and then in the ruins after the war, his own Z3 machine could not run such programs, and there was no academic community around that would have been interested.
</p>

<p>
  Zuse published an article about the language in 1948, but it got no response. The full manuscript was printed only in 1972, the first compiler appeared in Joachim Hohmann's dissertation in 1975, and working implementations appeared in 1998 and 2000 at the Free University of Berlin. Fifty years passed between the idea and the launch.
</p>

<div class="callout-blue">
  <strong>A language and a tool are different things.</strong> Plankalkül was the first language but not the first programming tool: without a translator, a program stays a notation on paper. That is why translators, not syntaxes, take the main place in the history of languages.
</div>

### Short Code: translation moved inside the machine

<p>
  <strong>Short Code</strong> was proposed by John Mauchly in 1949 and implemented by William Schmitt: first for BINAC, where the version was never debugged, and then for UNIVAC I, where the language started working in 1950. The idea was new: the programmer writes a mathematical expression, and during execution a special program reads it and calls the right subroutines. This is the first <strong>interpreter</strong>.
</p>

<p>
  The formula had to be written in two-character codes, and the programmer had to pack them into the machine's twelve-byte words. Let's look at a real example from the documentation of the time.
</p>

<div class="stage" id="stageSc" tabindex="0">
  <div class="stage-figure">
<svg id="sc" viewBox="0 0 960 540" role="img" aria-label="Turning a formula into Short Code codes and packing them into twelve-byte words">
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
    <text x="40" y="76" class="hd">WHAT THE ENGINEER WANTED TO COMPUTE</text>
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
    <text x="40" y="146" class="hd">REPLACING VARIABLES</text>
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
    <text x="40" y="216" class="hd">REPLACING OPERATORS AND PARENTHESES</text>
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
    <text x="40" y="288" class="cap">03: equals sign · 09: opening parenthesis · 02: closing · 07: plus · 04: division</text>
  </g>

  <g data-key="mult" data-only="1">
    <rect x="742" y="226" width="68" height="40" rx="6" class="dash"/>
    <text x="776" y="253" class="mono" text-anchor="middle" fill="#C30B0A">—</text>
    <text x="776" y="310" class="capr" text-anchor="middle">multiplication has no code:</text>
    <text x="776" y="330" class="capr" text-anchor="middle">it is written by adjacency</text>
  </g>

  <g data-key="words">
    <text x="40" y="366" class="hd">PACKING INTO WORDS OF 12 BYTES</text>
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
    <text x="271" y="438" class="cap" text-anchor="middle">one machine word</text>
    <text x="691" y="438" class="cap" text-anchor="middle">second word, padded with zeros</text>
  </g>

  <g data-key="count" data-only="1">
    <rect x="40" y="300" width="660" height="46" rx="9" class="boxy"/>
    <text x="60" y="330" class="lbl">10 codes × 2 bytes = 20 bytes, words are 12 → two words and 4 bytes of padding</text>
  </g>

  <g data-key="interp" data-only="1">
    <rect x="40" y="452" width="420" height="52" rx="9" class="boxb"/>
    <text x="250" y="484" class="lbl" text-anchor="middle">the interpreter takes code 07 and jumps to the subroutine</text>
    <line x1="466" y1="478" x2="516" y2="478" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="522" y="452" width="398" height="52" rx="9" class="boxy"/>
    <text x="721" y="484" class="lbl" text-anchor="middle">“add two numbers”: for every code, every time</text>
  </g>

  <g data-key="cost" data-only="1">
    <rect x="40" y="452" width="880" height="52" rx="9" class="boxr"/>
    <text x="480" y="484" class="lbl" text-anchor="middle">parsing at run time cost roughly a 50-fold slowdown compared with machine code</text>
  </g>

  <text x="40" y="528" class="legend">blue: data · yellow: service codes and translation · green: packed result · red: price</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="expr" data-focus="expr">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>An ordinary formula</h4>
      <p>An engineer needs to compute an expression: divide the sum of b and c by b and multiply by c. In assembly language this is about ten instructions with registers assigned by hand. Short Code promised to let them write it almost as in a notebook.</p>
      <div class="sf">
        <div><span>what happens</span><p>the original form of the problem, readable by a human</p></div>
        <div class="sf-num"><span>numbers</span><p>11 elements: three variables, five operators, two parentheses</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars" data-focus="vars">
      <div class="step-kicker">Step 2 · variables</div>
      <h4>Names turn into cells</h4>
      <p>Variables get two-character codes: a becomes X3, b becomes X1, c becomes Y1. There is no table of names here, as there is in an assembler: the programmer keeps the mapping in their head.</p>
      <div class="sf">
        <div><span>what happens</span><p>each name is replaced with a two-character code</p></div>
        <div class="sf-num"><span>with numbers</span><p>a → X3, b → X1, c → Y1</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes" data-focus="codes">
      <div class="step-kicker">Step 3 · operators</div>
      <h4>Signs become numbers too</h4>
      <p>Each operator has its own two-digit code: 03 for assignment, 09 and 02 for parentheses, 07 for addition, 04 for division. The list of codes was part of the language, and you had to remember it or keep it nearby on a card.</p>
      <div class="sf">
        <div><span>what happens</span><p>operators are replaced with numeric codes from the language table</p></div>
        <div class="sf-num"><span>with numbers</span><p>= → 03, ( → 09, ) → 02, + → 07, / → 04</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes mult" data-focus="mult">
      <div class="step-kicker">Step 4 · saving space</div>
      <h4>Multiplication takes no space</h4>
      <p>There was no code for multiplication at all: two codes standing side by side already mean a product. In a language where every character costs memory this is a sensible saving, but it is also the first sign that the notation was made for the machine, not for a person.</p>
      <div class="sf">
        <div><span>what happens</span><p>the asterisk disappears, adjacent codes remain</p></div>
        <div class="sf-num"><span>numbers</span><p>there were 11 elements, 10 codes are left</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes count" data-focus="count">
      <div class="step-kicker">Step 5 · packing arithmetic</div>
      <h4>The line has to fit into machine words</h4>
      <p>BINAC and UNIVAC worked with twelve-byte words. Ten codes of two characters take twenty bytes: they do not fit into one word, and they fit into two with four bytes to spare. These four bytes have to be filled with zeros, and the programmer did this by hand.</p>
      <div class="sf">
        <div><span>formula of this step</span><div class="math-display" data-tex="\lceil 10 \cdot 2 / 12 \rceil = 2 \text{ words}"></div></div>
        <div class="sf-num"><span>with numbers</span><p>20 bytes of codes + 4 bytes of zeros = 24 bytes = 2 words</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes words" data-focus="words">
      <div class="step-kicker">Step 6 · the result</div>
      <h4>What is put into memory</h4>
      <p>The words are filled from the end of the expression, so the padding zeros end up at the beginning of the second word. These twenty-four bytes are the “Short Code program”: they have not been turned into machine code and never will be.</p>
      <div class="sf">
        <div><span>what happens</span><p>the formula became two words of codes, not processor instructions</p></div>
        <div class="sf-num"><span>numbers</span><p>2 words × 12 bytes; 4 bytes out of 24 are empty padding</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes words interp" data-focus="interp">
      <div class="step-kicker">Step 7 · at run time</div>
      <h4>Translation happens anew every time</h4>
      <p>When the program runs, an interpreter sits in memory: it takes the next code, works out which operation it is, and calls a subroutine. Parsing happens not once before launch but at every operation it meets, no matter how many times that operation repeats.</p>
      <div class="sf">
        <div><span>what happens</span><p>the translator works during execution, not before it</p></div>
        <div class="sf-num"><span>numbers</span><p>1 code = 1 parsing + 1 subroutine call, on every pass of the loop</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="expr vars codes words cost" data-focus="cost">
      <div class="step-kicker">Step 8 · the price</div>
      <h4>Convenience cost a factor of fifty</h4>
      <p>Estimates of the time give about a fifty-fold slowdown compared with machine code. On a machine that was already slow this was too expensive, and Short Code remained an interesting experiment. The idea of a translator that lives inside the machine survived.</p>
      <div class="sf">
        <div><span>what happens</span><p>a clearer language, a slower program: this trade-off is still debated</p></div>
        <div class="sf-num"><span>numbers</span><p>≈50× slower than machine code</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

### Fortran: translation before launch

<p>
  The third attempt was made by IBM under John Backus. In 1957 the <strong>Fortran</strong> compiler came out, and it did exactly what Short Code did not: it translated the program into machine code <em>before</em> launch, as a whole. No parsing was left for run time: the processor executed ordinary instructions.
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
  The main argument was speed: the code produced by the compiler was close in efficiency to hand-written assembly, and the small loss was paid back by weeks of work saved. By the early 1960s there were more than forty Fortran compilers for different computers, and one and the same program became portable. Today it is used to compute linear algebra, model physical processes, and design things in aerospace and energy.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> the language that won was the one where translation happened once and in advance. The moment of translation, before launch or at run time, turned out to matter more than differences in syntax. The next part explains why.
</div>

---

## Part 5. Compiler versus interpreter

<p>
  The handbook explains the difference with two schoolboys, Vasya and Petya: Vasya prepared for ten minutes and recited a poem with feeling, while Petya was pushed onto the stage with a sheet of paper. Vasya plays the compiler, Petya the interpreter. But this analogy does not answer the question “how many times faster”. Let's measure it.
</p>

<p>
  Take the same loop: ten million times, multiply the accumulated value by the counter and take the remainder. We write it in C and in Python, build the first with a compiler, run the second with an interpreter, and compare.
</p>

<div class="term">
  <div class="term-title">One loop, two ways to run it</div>
<pre><span class="cm"># C, compiled with gcc -O2</span>
<span class="cmd">./benchc</span>
C  best=0.0404 s   f=682498929   ns/iter=4.042

<span class="cm"># Python 3.12, the same loop inside a function</span>
<span class="cmd">python3 bench2.py</span>
PY best=0.5254 s  f=<span class="ok">682498929</span>  ns/iter=52.5  ns/bytecode=5.84</pre>
</div>

<p>
  The answer matches to the last digit, the time does not. Let's see where the difference goes.
</p>

<div class="stage" id="stageCi" tabindex="0">
  <div class="stage-figure">
<svg id="ci" viewBox="0 0 960 600" role="img" aria-label="Two tracks for running one loop: compilation before launch and interpretation at run time">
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
    <text x="115" y="238" class="lbb" text-anchor="middle">one loop</text>
    <text x="115" y="262" class="cap" text-anchor="middle">f = f · i mod m</text>
    <text x="115" y="286" class="cap" text-anchor="middle">10 000 000 times</text>
  </g>

  <g data-key="comp">
    <path d="M 196 235 C 226 235, 226 145, 246 142" class="edge" marker-end="url(#ci-arw)"/>
    <text x="250" y="86" class="hd">COMPILER TRACK</text>
    <rect x="250" y="104" width="170" height="72" rx="10" class="boxy"/>
    <text x="335" y="136" class="lbl" text-anchor="middle">compiler</text>
    <text x="335" y="158" class="cap" text-anchor="middle">once, before launch</text>
  </g>

  <g data-key="mcode">
    <line x1="424" y1="140" x2="446" y2="140" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="450" y="104" width="210" height="72" rx="10" class="box"/>
    <text x="555" y="136" class="lbl" text-anchor="middle">11 machine instructions</text>
    <text x="555" y="158" class="cap" text-anchor="middle">loop body: 43 bytes</text>
  </g>

  <g data-key="cpu1">
    <line x1="664" y1="140" x2="686" y2="140" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="690" y="104" width="230" height="72" rx="10" class="boxg"/>
    <text x="805" y="136" class="lbl" text-anchor="middle">the processor runs them</text>
    <text x="805" y="158" class="cap" text-anchor="middle">and nothing else</text>
  </g>

  <g data-key="trick" data-only="1">
    <rect x="450" y="190" width="470" height="52" rx="9" class="boxy"/>
    <text x="464" y="212" class="cap">no division in the machine code: the compiler replaced the remainder</text>
    <text x="464" y="232" class="mono">umul 0x89705f3112a28fe5 → shr → imul → sub</text>
  </g>

  <g data-key="bcode">
    <path d="M 196 275 C 226 275, 226 375, 246 378" class="edge" marker-end="url(#ci-arw)"/>
    <text x="250" y="326" class="hd">INTERPRETER TRACK</text>
    <rect x="250" y="344" width="170" height="72" rx="10" class="boxy"/>
    <text x="335" y="376" class="lbl" text-anchor="middle">parse to bytecode</text>
    <text x="335" y="398" class="cap" text-anchor="middle">once, at import</text>
  </g>

  <g data-key="bc">
    <line x1="424" y1="380" x2="446" y2="380" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="450" y="344" width="210" height="72" rx="10" class="box"/>
    <text x="555" y="376" class="lbl" text-anchor="middle">9 bytecode operations</text>
    <text x="555" y="398" class="cap" text-anchor="middle">on every iteration</text>
  </g>

  <g data-key="eval">
    <line x1="664" y1="380" x2="686" y2="380" class="edge" marker-end="url(#ci-arw)"/>
    <rect x="690" y="344" width="230" height="72" rx="10" class="boxy"/>
    <text x="805" y="372" class="lbl" text-anchor="middle">interpreter loop</text>
    <text x="805" y="394" class="cap" text-anchor="middle">56 311 bytes of machine code</text>
  </g>

  <g data-key="evloop" data-only="1">
    <path d="M 800 420 C 800 450, 560 450, 558 422" class="edge" marker-end="url(#ci-arw)"/>
    <text x="679" y="456" class="cap" text-anchor="middle">and so on ten million times in a row</text>
  </g>

  <g data-key="bars">
    <text x="40" y="486" class="hd">TIME OF ONE ITERATION</text>
    <text x="140" y="512" class="lbl" text-anchor="end">C</text>
    <rect x="150" y="496" width="57" height="22" rx="4" class="barc"/>
    <text x="216" y="513" class="lbl">4.04 ns</text>
    <text x="140" y="546" class="lbl" text-anchor="end">Python</text>
    <rect x="150" y="530" width="735" height="22" rx="4" class="barp"/>
    <text x="875" y="547" class="lbl" text-anchor="end">52.5 ns</text>
  </g>

  <g data-key="same" data-only="1">
    <rect x="450" y="190" width="470" height="52" rx="9" class="boxg"/>
    <text x="685" y="222" class="lbl" text-anchor="middle">both versions gave 682 498 929</text>
  </g>

  <text x="40" y="586" class="legend">blue: data and code · yellow: the translator's work · green: result</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="src" data-focus="src">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>One problem, two paths</h4>
      <p>The loop is simple: multiply, take the remainder, repeat. The body runs ten million times, and the repetitions reveal the difference between translating in advance and translating on the go.</p>
      <div class="sf">
        <div><span>formula of this step</span><div class="math-display" data-tex="f_{k+1} = f_k \cdot k \bmod 1000000007"></div></div>
        <div class="sf-num"><span>with numbers</span><p>10 000 000 iterations, answer 682 498 929</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp" data-focus="comp">
      <div class="step-kicker">Step 2 · the upper track</div>
      <h4>The compiler finishes before launch</h4>
      <p>It reads the whole text, parses it, checks the types, chooses instructions, and writes the result to a file. The program computes nothing at this point. But later, on every launch, this work is not repeated.</p>
      <div class="sf">
        <div><span>what happens</span><p>translation is separated from execution in time</p></div>
        <div class="sf-num"><span>numbers</span><p>1 translation for any number of launches</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode trick" data-focus="trick">
      <div class="step-kicker">Step 3 · what came out</div>
      <h4>The compiler does not translate line by line</h4>
      <p>The loop body has eleven machine instructions in forty-three bytes, and none of them is a division. The compiler knew that the modulus is constant and replaced the remainder with multiplication by a specially chosen constant plus a shift, because that is faster. An assembler cannot do this: it translates one to one.</p>
      <div class="sf">
        <div><span>what happens</span><p>the translator got the right to rewrite the program as long as the answer matches</p></div>
        <div class="sf-num"><span>numbers</span><p>11 instructions, 43 bytes, zero divisions</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode cpu1" data-focus="cpu1">
      <div class="step-kicker">Step 4 · execution</div>
      <h4>The processor has nothing else to do</h4>
      <p>At run time there is no translator in memory: the processor cycles through eleven instructions and updates two registers. Hence 4.04 nanoseconds per iteration, about nine clock cycles on our machine.</p>
      <div class="sf">
        <div><span>formula of this step</span><p>time = number of iterations × time of one iteration</p></div>
        <div class="sf-num"><span>with numbers</span><p>10⁷ × 4.04 ns = 0.0404 s</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src bcode bc" data-focus="bc">
      <div class="step-kicker">Step 5 · the lower track</div>
      <h4>Python compiles too, but not to machine code</h4>
      <p>On the first run the file is parsed and turned into bytecode, compact instructions of an imaginary machine: take a variable, multiply, take the remainder, put it back, jump back. One iteration of ours needs nine of them. The processor does not understand them.</p>
      <div class="sf">
        <div><span>what happens</span><p>there is a translation, but it stops halfway</p></div>
        <div class="sf-num"><span>numbers</span><p>9 bytecode operations per iteration</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src bcode bc eval evloop" data-focus="eval">
      <div class="step-kicker">Step 6 · who executes the bytecode</div>
      <h4>A huge loop that decodes one instruction at a time</h4>
      <p>Bytecode is executed by a function inside the interpreter: 56 311 bytes of machine code, with a separate piece for every bytecode operation. Each of the nine operations takes a check, a jump, and work with objects. And so on ten million times.</p>
      <div class="sf">
        <div><span>what happens</span><p>decoding happens not once but on every iteration</p></div>
        <div class="sf-num"><span>numbers</span><p>9 × 10⁷ = 90 000 000 decodings in one run</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode cpu1 bcode bc eval bars" data-focus="bars">
      <div class="step-kicker">Step 7 · the measurement</div>
      <h4>A thirteen-fold difference</h4>
      <p>52.5 nanoseconds against 4.04, a thirteen-fold difference. One bytecode operation takes about 5.8 nanoseconds, and the interpreter is written to make this path as short as possible. The fifty-fold estimate for Short Code is of the same order; in seventy-five years the gap has narrowed, if anything.</p>
      <div class="sf">
        <div><span>formula of this step</span><div class="math-display" data-tex="52.5 / 4.04 = 13.0"></div></div>
        <div class="sf-num"><span>with numbers</span><p>0.525 s against 0.0404 s for 10⁷ iterations</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="src comp mcode cpu1 bcode bc eval bars same" data-focus="same">
      <div class="step-kicker">Step 8 · what we bought</div>
      <h4>The answer is the same, only the price differs</h4>
      <p>Both paths gave 682 498 929. The compiled version is faster, but it has to be rebuilt for each architecture. The interpreted one works anywhere there is an interpreter and runs right after an edit. Vasya wins if the poem has to be read ten million times; Petya wins if it is once and right now.</p>
      <div class="sf">
        <div><span>what happens</span><p>the choice is where to pay: in development time or in run time</p></div>
        <div class="sf-num"><span>numbers</span><p>×13 in time, zero in correctness</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<p>
  You can see the bytecode yourself: Python has the <code>dis</code> module for this. Here is the body of the loop: nine operations between the label and the jump back.
</p>

<div class="term">
  <div class="term-title">What actually runs in a Python loop</div>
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
  <strong>The border has blurred.</strong> Java is compiled to bytecode, and then a virtual machine compiles the hot spots to machine code on the go. JavaScript in the browser does the same. So “compiled” and “interpreted” describe not a language but a particular implementation: one and the same language can be either.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a compiler and an interpreter solve the same problem, translating what a human wrote into processor instructions, and differ in the moment when they do it. The difference in speed follows from this too.
</div>

---

## Part 6. The pyramid: languages are written in languages

<p>
  Back to the question of what a language is written in. When people say “Python is an interpreted language”, there is a specific program behind it, sitting in a file on the disk. You can look at it.
</p>

<div class="term">
  <div class="term-title">What “the Python language” is made of on this machine</div>
<pre><span class="cmd">python3 -c "import sys; print(sys.version)"</span>
3.12.3 (main, Mar  3 2026, 12:15:18) [<span class="hi">GCC 13.3.0</span>]

<span class="cmd">ls -l /usr/bin/python3.12 /usr/lib/x86_64-linux-gnu/libpython3.12.so.1.0</span>
-rwxr-xr-x 1 root root <span class="hi">8020928</span> /usr/bin/python3.12
-rw-r--r-- 1 root root <span class="hi">9056904</span> /usr/lib/x86_64-linux-gnu/libpython3.12.so.1.0

<span class="cm"># the main loop of the interpreter, ordinary machine code</span>
<span class="cmd">objdump -d libpython3.12.so.1.0</span>
0000000000119500 &lt;_PyEval_EvalFrameDefault&gt;:
  119500:	f3 0f 1e fa          	endbr64
  119504:	55                   	push   %rbp
  119505:	48 89 e5             	mov    %rsp,%rbp
  119508:	41 57                	push   %r15
     ...                          <span class="cm">(56 311 bytes in total)</span></pre>
</div>

<p>
  The line <code>[GCC 13.3.0]</code> says that the Python interpreter is written in C and built with the GCC compiler. And GCC itself is also a program, and it was also built by something. Let's go through this ladder from top to bottom.
</p>

<div class="stage" id="stagePy" tabindex="0">
  <div class="stage-figure">
<svg id="py" viewBox="0 0 960 586" role="img" aria-label="A pyramid of levels: from machine code through the assembler and C to a Python script">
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

  <text x="250" y="62" class="hd">WHAT YOU RUN</text>
  <text x="726" y="62" class="hd">HOW MUCH IT WEIGHS</text>

  <g data-key="l5">
    <rect x="250" y="72" width="450" height="60" rx="10" class="boxg"/>
    <text x="475" y="98" class="lbl" text-anchor="middle">fact.py, your script</text>
    <text x="475" y="120" class="cap" text-anchor="middle">five lines of text</text>
    <text x="726" y="108" class="cap">81 bytes</text>
  </g>

  <g data-key="l4">
    <line x1="475" y1="136" x2="475" y2="160" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="164" width="450" height="60" rx="10" class="boxy"/>
    <text x="475" y="190" class="lbl" text-anchor="middle">the CPython interpreter</text>
    <text x="475" y="212" class="cap" text-anchor="middle">parses into bytecode and runs it</text>
    <text x="726" y="192" class="cap">8 020 928 bytes python3</text>
    <text x="726" y="212" class="cap">9 056 904 bytes libpython</text>
  </g>

  <g data-key="l3">
    <line x1="475" y1="228" x2="475" y2="252" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="256" width="450" height="60" rx="10" class="boxy"/>
    <text x="475" y="282" class="lbl" text-anchor="middle">C source code and the GCC compiler</text>
    <text x="475" y="304" class="cap" text-anchor="middle">turns C into processor instructions</text>
    <text x="726" y="284" class="cap">cc1: 30 487 984 bytes,</text>
    <text x="726" y="304" class="cap">the compiler itself</text>
  </g>

  <g data-key="l2">
    <line x1="475" y1="320" x2="475" y2="344" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="348" width="450" height="60" rx="10" class="boxy"/>
    <text x="475" y="374" class="lbl" text-anchor="middle">assembler</text>
    <text x="475" y="396" class="cap" text-anchor="middle">mnemonics to opcodes, one to one</text>
    <text x="726" y="386" class="cap">in 1949 it fit into 31 orders</text>
  </g>

  <g data-key="l1">
    <line x1="475" y1="412" x2="475" y2="436" class="edge" marker-end="url(#py-arw)"/>
    <rect x="250" y="440" width="450" height="60" rx="10" class="box"/>
    <text x="475" y="466" class="lbl" text-anchor="middle">x86-64 machine code</text>
    <text x="475" y="488" class="mono" text-anchor="middle">0f af c1</text>
    <text x="726" y="478" class="cap">21 bytes for our factorial</text>
  </g>

  <g data-key="boot" data-only="1">
    <rect x="40" y="164" width="190" height="244" rx="10" class="boxr"/>
    <text x="135" y="196" class="lbl" text-anchor="middle">bootstrapping</text>
    <text x="54" y="228" class="cap">GCC is written in C and</text>
    <text x="54" y="248" class="cap">compiled by the previous</text>
    <text x="54" y="268" class="cap">version of itself.</text>
    <text x="54" y="300" class="cap">The first Fortran compiler</text>
    <text x="54" y="320" class="cap">was written in assembly.</text>
    <text x="54" y="352" class="cap">The first assembler was</text>
    <text x="54" y="372" class="cap">written in machine code.</text>
  </g>

  <g data-key="sum2" data-only="1">
    <rect x="40" y="516" width="880" height="46" rx="9" class="boxg"/>
    <text x="480" y="545" class="lbl" text-anchor="middle">“what is the language written in” always means “who translates and when”</text>
  </g>

  <text x="40" y="578" class="legend">blue: machine code · yellow: translators · green: what a human writes · red: how it began</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="l5" data-focus="l5">
      <div class="step-kicker">Step 1 · the top of the pyramid</div>
      <h4>Five lines that execute nothing</h4>
      <p>The file <code>fact.py</code> holds ordinary text. By itself it is not a program in the sense in which the twenty-one bytes from the first part were: the processor cannot take a single instruction from it.</p>
      <div class="sf">
        <div><span>what happens</span><p>source text describes the problem, it does not contain instructions</p></div>
        <div class="sf-num"><span>numbers</span><p>5 lines, 81 bytes of text</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4" data-focus="l4">
      <div class="step-kicker">Step 2 · who reads it</div>
      <h4>Behind the language is a program on disk</h4>
      <p>The text is read by <code>python3</code>, an executable file of eight megabytes plus a library of nine more. Inside it is that same function of 56 311 bytes of machine code that runs the bytecode. This is what “the Python language” is in the practical sense.</p>
      <div class="sf">
        <div><span>what happens</span><p>a language exists as a specific set of files, not as an idea</p></div>
        <div class="sf-num"><span>numbers</span><p>8 020 928 + 9 056 904 bytes against 81 bytes of script</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3" data-focus="l3">
      <div class="step-kicker">Step 3 · one floor down</div>
      <h4>The interpreter is written in C</h4>
      <p>The line <code>[GCC 13.3.0]</code>, printed by Python itself, says which compiler built it. So somewhere there is C source code, and somewhere there is a program that translated this C into machine code: cc1, thirty megabytes of processor instructions.</p>
      <div class="sf">
        <div><span>what happens</span><p>the translator of one language is written in another language</p></div>
        <div class="sf-num"><span>numbers</span><p>cc1: 30 487 984 bytes of machine code</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2" data-focus="l2">
      <div class="step-kicker">Step 4 · further down</div>
      <h4>The compiler relies on the assembler</h4>
      <p>GCC does not produce bytes directly: it generates assembly text, and the assembler turns mnemonics into opcodes exactly as we saw in the second part. That is why the command <code>gcc -c fact.s</code> at the very beginning of the article worked: the assembler comes with the compiler.</p>
      <div class="sf">
        <div><span>what happens</span><p>the floors do not replace each other, they call each other in turn</p></div>
        <div class="sf-num"><span>numbers</span><p>one-to-one translation: 7 lines → 21 bytes</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1" data-focus="l1">
      <div class="step-kicker">Step 5 · the base</div>
      <h4>The same bytes at the bottom</h4>
      <p>Whatever is written at the top, the same thing reaches the processor: a sequence of numbers. The bytes <code>0f af c1</code> are the same both for a program built from C and for the insides of the interpreter that runs our script.</p>
      <div class="sf">
        <div><span>what happens</span><p>no floor canceled the one below, they all come down to machine code</p></div>
        <div class="sf-num"><span>numbers</span><p>21 bytes for the factorial, no matter which floor we came from</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1 boot" data-focus="boot">
      <div class="step-kicker">Step 6 · chicken and egg, the second time</div>
      <h4>The compiler compiles itself</h4>
      <p>GCC is written in C. To build a new GCC you need a working GCC, and the new version is built with the previous one. This is called <strong>bootstrapping</strong>. The chain goes down to the first Fortran compiler, which was written in assembly language, and to the first assembler, which was written directly in machine code.</p>
      <div class="sf">
        <div><span>what happens</span><p>every tool was made with the previous tool</p></div>
        <div class="sf-num"><span>numbers</span><p>at the base are Wheeler's 31 orders, entered by hand</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1 boot sum2" data-focus="sum2">
      <div class="step-kicker">Step 7 · how to read this</div>
      <h4>“What is the language written in” has an answer</h4>
      <p>There is an agreement about notation, and there is a program that turns this notation into something. Asking “what is Python written in” is the same as asking who translates and when: CPython is written in C, PyPy in Python, and the Go compiler in Go.</p>
      <div class="sf">
        <div><span>what happens</span><p>a language and its implementation are different things, and there can be several implementations</p></div>
        <div class="sf-num"><span>numbers</span><p>one language can have any number of translators</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="l5 l4 l3 l2 l1 sum2" data-focus="sum2">
      <div class="step-kicker">Step 8 · why we need this picture</div>
      <h4>Every floor costs something and gives something</h4>
      <p>Going up a floor, you pay with run time and give up control over details. You get development speed, portability, and fewer chances to make a mistake. Different languages choose different points on this trade-off.</p>
      <div class="sf">
        <div><span>what happens</span><p>a floor is chosen for the engineering task, not by fashion</p></div>
        <div class="sf-num"><span>numbers</span><p>×13 run time for 5 lines instead of 7 lines of mnemonics</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> every translator is written in a language that could already be translated, and the lowest step was once made by a human by hand, a single time.
</div>

---

## Part 7. Branching: why there are many languages

<p>
  After Fortran it was clear that the approach works, and languages began to appear one after another. Each had its own reason: some specific work forced people to write too much.
</p>

<div class="stage" id="stageTl" tabindex="0">
  <div class="stage-figure">
<svg id="tl" viewBox="0 0 960 604" role="img" aria-label="A timeline of programming languages by field of use">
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
    <text x="44" y="74"  class="lname">SCIENCE AND ENGINEERING</text>
    <line x1="44" y1="110" x2="920" y2="110" class="lane"/>
    <text x="44" y="139" class="lname">BUSINESS, ACCOUNTING</text>
    <line x1="44" y1="175" x2="920" y2="175" class="lane"/>
    <text x="44" y="224" class="lname">TEACHING</text>
    <line x1="44" y1="240" x2="920" y2="240" class="lane"/>
    <text x="44" y="289" class="lname">OBJECTS</text>
    <line x1="44" y1="305" x2="920" y2="305" class="lane"/>
    <text x="44" y="354" class="lname">SYSTEMS</text>
    <line x1="44" y1="370" x2="920" y2="370" class="lane"/>
    <text x="44" y="419" class="lname">SCRIPTS AND WEB</text>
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
    <text x="482" y="569" class="lbl" text-anchor="middle">a new language appears where the old one makes you write too much</text>
  </g>

  <text x="44" y="600" class="legend">years go horizontally, the task a language was made for goes vertically</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="axis lanes" data-focus="lanes">
      <div class="step-kicker">Step 1 · how to read the map</div>
      <h4>The vertical axis shows the task</h4>
      <p>The tracks in the diagram are fields where people felt cramped. Languages appeared not because the previous ones were outdated but because the previous ones needed too much manual work for a new task.</p>
      <div class="sf">
        <div><span>what happens</span><p>six fields, each with its own reason for a new language</p></div>
        <div class="sf-num"><span>numbers</span><p>1957–1995: almost the whole modern palette formed in 38 years</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA" data-focus="pA">
      <div class="step-kicker">Step 2 · formulas</div>
      <h4>Fortran and Algol: computing and describing algorithms</h4>
      <p>Fortran gave loops, arrays, subroutines, and fast machine code. Algol, created by an international group led by Peter Naur, Friedrich Bauer, and John Backus, added the block structure <code>begin…end</code>, and people began to write down algorithms in it, in papers and textbooks.</p>
      <div class="sf">
        <div><span>what happens</span><p>the notion of program structure appears, not just a sequence of instructions</p></div>
        <div class="sf-num"><span>numbers</span><p>by the early 1960s more than 40 Fortran compilers</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB" data-focus="pB">
      <div class="step-kicker">Step 3 · money</div>
      <h4>COBOL: so that an accountant can read the program</h4>
      <p>Big business and the US Department of Defense were tired of paying for programmers who knew a dozen different languages. The industry committee CODASYL, whose work was coordinated by Grace Hopper, released a language with a syntax close to English. It is still alive in banking and government systems.</p>
      <div class="sf">
        <div><span>what happens</span><p>the language is designed for readability and maintenance, not for speed</p></div>
        <div class="sf-num"><span>numbers</span><p>1959, a requirement to supply the language with all business machines</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC" data-focus="pC">
      <div class="step-kicker">Step 4 · the entry barrier</div>
      <h4>BASIC and Pascal: to teach, not to struggle</h4>
      <p>BASIC was invented by John Kemeny and Thomas Kurtz at Dartmouth College so that humanities students could program: simple syntax and immediate launch. Niklaus Wirth made Pascal with strict typing so that errors would be found at compile time, not while debugging.</p>
      <div class="sf">
        <div><span>what happens</span><p>the language becomes a teaching tool and gets onto home computers</p></div>
        <div class="sf-num"><span>numbers</span><p>1964 and 1970</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD" data-focus="pD">
      <div class="step-kicker">Step 5 · objects</div>
      <h4>Simula, C++, Java: modeling the world in pieces</h4>
      <p>Ole-Johan Dahl and Kristen Nygaard wrote simulation programs and introduced classes, objects, inheritance, and virtual methods in Simula 67. Bjarne Stroustrup brought these ideas to C while keeping its speed. James Gosling added a virtual machine to them so that one build would work everywhere.</p>
      <div class="sf">
        <div><span>what happens</span><p>a way appears to assemble a program from independent parts with their own state</p></div>
        <div class="sf-num"><span>numbers</span><p>1967 → 1983 → 1995: sixteen years from the idea to a mass platform</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD pE" data-focus="pE">
      <div class="step-kicker">Step 6 · systems</div>
      <h4>C: writing an operating system without assembly</h4>
      <p>Dennis Ritchie created C at Bell Labs for Unix. The language gave direct access to memory and addresses, for which people used to go down to assembly, but kept loops, functions, and portability. That is why kernels, drivers, compilers, and, as we have seen, interpreters of other languages are written in C.</p>
      <div class="sf">
        <div><span>what happens</span><p>the lower floor finally gets a language for writing portable code</p></div>
        <div class="sf-num"><span>numbers</span><p>1972; both CPython and GCC itself are written in C</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD pE pF" data-focus="pF">
      <div class="step-kicker">Step 7 · the network</div>
      <h4>Python, Lua, PHP, JavaScript: gluing and bringing to life</h4>
      <p>Client-server architecture spreads from the mid-1980s, the internet from the early 1990s. Languages appear where development speed matters more than computing speed: Python as a universal glue, Lua for embedding in games, PHP for pages on the server, JavaScript for pages in the browser.</p>
      <div class="sf">
        <div><span>what happens</span><p>the price of machine time falls, the price of human time grows</p></div>
        <div class="sf-num"><span>numbers</span><p>1991, 1993, 1995, 1995: four languages in five years</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="axis lanes pA pB pC pD pE pF rule" data-focus="rule">
      <div class="step-kicker">Step 8 · the pattern</div>
      <h4>Every language removes some unneeded work</h4>
      <p>Fortran removed assigning registers by hand, COBOL removed text that a non-specialist could not read, Simula removed linking data and procedures by hand, C removed the choice between portability and control, and JavaScript removed reloading the page for every action.</p>
      <div class="sf">
        <div><span>what happens</span><p>a language can be better only for a certain task</p></div>
        <div class="sf-num"><span>numbers</span><p>6 fields, 12 languages in the diagram</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<p>
  The same languages as a table, so that you have somewhere to come back to.
</p>

<table class="shape-table">
  <tr><th>Language</th><th>Year</th><th>Who</th><th>What it brought</th><th>Where it lives today</th></tr>
  <tr><td>Fortran</td><td>1957</td><td>John Backus, IBM</td><td>compilation to fast code, loops and arrays</td><td>numerical modeling, aerospace, energy</td></tr>
  <tr><td>COBOL</td><td>1959</td><td>the CODASYL committee</td><td>syntax close to English</td><td>banking and government systems</td></tr>
  <tr><td>Algol</td><td>1960</td><td>Naur, Bauer, Backus</td><td>block structure and structured programming</td><td>descendants: almost all modern languages</td></tr>
  <tr><td>BASIC</td><td>1964</td><td>Kemeny and Kurtz</td><td>low entry barrier, interactive launch</td><td>Visual Basic, macros in office suites</td></tr>
  <tr><td>Simula 67</td><td>1967</td><td>Dahl and Nygaard</td><td>classes, objects, inheritance</td><td>the idea of OOP in all languages</td></tr>
  <tr><td>Pascal</td><td>1970</td><td>Niklaus Wirth</td><td>strict typing, modularity</td><td>teaching, Delphi</td></tr>
  <tr><td>C</td><td>1972</td><td>Dennis Ritchie</td><td>control over memory with portability</td><td>kernels, drivers, embedded systems</td></tr>
  <tr><td>C++</td><td>1983</td><td>Bjarne Stroustrup</td><td>objects and templates without losing speed</td><td>game engines, browsers, heavy applications</td></tr>
  <tr><td>Python</td><td>1991</td><td>Guido van Rossum</td><td>brevity and a huge library</td><td>data analysis, machine learning, automation</td></tr>
  <tr><td>Lua</td><td>1993</td><td>Ierusalimschy and colleagues</td><td>a light embeddable scripting language</td><td>games and application extensions</td></tr>
  <tr><td>Java</td><td>1995</td><td>James Gosling</td><td>a virtual machine: “write once, run anywhere”</td><td>corporate systems, Android</td></tr>
  <tr><td>PHP</td><td>1995</td><td>Rasmus Lerdorf</td><td>generating web pages on the server</td><td>WordPress, Wikipedia</td></tr>
  <tr><td>JavaScript</td><td>1995</td><td>Brendan Eich</td><td>interactivity right in the browser</td><td>practically the whole web, plus servers on Node.js</td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> a new language does not cancel the previous ones. Languages spread out over different fields, and a language lives as long as the task it was made for remains.
</div>

---

## Part 8. One factorial on seven floors

<p>
  Let's put the whole path into one picture. The problem is still the same, computing 5!, but it is written in five different ways, and only one thing differs each time: who translates this text into processor instructions, and when.
</p>

<div class="stage" id="stageSt" tabindex="0">
  <div class="stage-figure">
<svg id="st" viewBox="0 0 960 566" role="img" aria-label="Summary table: the same problem at different levels of abstraction, with the translator and the price">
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
    <text x="52"  y="73" class="hd">FLOOR</text>
    <text x="202" y="73" class="hd">WHAT THE PROBLEM LOOKS LIKE</text>
    <text x="482" y="73" class="hd">WHO TRANSLATES</text>
    <text x="662" y="73" class="hd">WHEN</text>
    <text x="802" y="73" class="hd">PRICE</text>
  </g>

  <g data-key="r1">
    <rect x="40" y="92" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="126" class="lbl">machine code</text>
    <text x="202" y="120" class="mono">b8 01 00 00 00 …</text>
    <text x="202" y="142" class="cap">21 bytes, 7 instructions, not one name</text>
    <text x="482" y="126" class="lbl">nobody</text>
    <text x="482" y="146" class="cap">already instructions</text>
    <text x="662" y="126" class="lbl">—</text>
  </g>

  <g data-key="r2">
    <rect x="40" y="166" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="200" class="lbl">assembler</text>
    <text x="202" y="194" class="mono">imul %ecx, %eax</text>
    <text x="202" y="216" class="cap">7 lines of mnemonics and one label</text>
    <rect x="474" y="182" width="150" height="26" rx="13" class="chip"/>
    <text x="549" y="200" class="num" text-anchor="middle">assembler</text>
    <text x="482" y="224" class="cap">one to one</text>
    <text x="662" y="200" class="lbl">before launch</text>
  </g>

  <g data-key="r3">
    <rect x="40" y="240" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="274" class="lbl">C and Fortran</text>
    <text x="202" y="268" class="mono">for (i = 1; i &lt;= n; i++)</text>
    <text x="202" y="290" class="cap">one line of a loop</text>
    <rect x="474" y="256" width="150" height="26" rx="13" class="chip"/>
    <text x="549" y="274" class="num" text-anchor="middle">compiler</text>
    <text x="482" y="298" class="cap">may rewrite the code</text>
    <text x="662" y="274" class="lbl">before launch</text>
  </g>

  <g data-key="r4">
    <rect x="40" y="314" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="348" class="lbl">Python</text>
    <text x="202" y="342" class="mono">for i in range(1, n + 1):</text>
    <text x="202" y="364" class="cap">five lines</text>
    <rect x="474" y="330" width="150" height="26" rx="13" class="chip"/>
    <text x="549" y="348" class="num" text-anchor="middle">bytecode, then</text>
    <text x="482" y="372" class="cap">interpreter loop</text>
    <text x="662" y="342" class="lbl">at import</text>
    <text x="662" y="364" class="cap">and on each iteration</text>
  </g>

  <g data-key="r5">
    <rect x="40" y="388" width="880" height="68" rx="7" class="row"/>
    <text x="52"  y="422" class="lbl">under all of them</text>
    <text x="202" y="416" class="mono">0f af c1</text>
    <text x="202" y="438" class="cap">the same register multiplication</text>
    <rect x="474" y="404" width="150" height="26" rx="13" class="chipg"/>
    <text x="549" y="422" class="num" text-anchor="middle">processor</text>
    <text x="662" y="422" class="lbl">always</text>
  </g>

  <g data-key="cost" data-only="1">
    <rect x="788" y="90" width="134" height="368" rx="8" class="colsel"/>
    <text x="802" y="132" class="num">full control</text>
    <text x="802" y="206" class="num">x86-64 only</text>
    <text x="802" y="280" class="num">4.04 ns</text>
    <text x="802" y="354" class="num">52.5 ns</text>
    <text x="802" y="428" class="num">answer 120</text>
  </g>

  <g data-key="port" data-only="1">
    <rect x="40" y="474" width="880" height="60" rx="9" class="boxb"/>
    <text x="480" y="500" class="lbl" text-anchor="middle">every floor is paid for with run time, and what it buys is portability</text>
    <text x="480" y="522" class="cap" text-anchor="middle">five lines of Python run on ARM and on RISC-V too; 21 bytes run nowhere except x86-64</text>
  </g>

  <g data-key="sum" data-only="1">
    <rect x="40" y="474" width="880" height="60" rx="9" class="boxg"/>
    <text x="480" y="500" class="lbl" text-anchor="middle">all five rows give 120</text>
    <text x="480" y="522" class="cap" text-anchor="middle">the difference is how much work the human does and how much the machine does</text>
  </g>

  <text x="40" y="556" class="legend">yellow: translators · green: what does not change on any floor</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="hdr r1" data-focus="r1">
      <div class="step-kicker">Step 1 · the ground floor</div>
      <h4>Twenty-one bytes</h4>
      <p>This is where we started. The program has to be written with an opcode table, any insertion breaks all the offsets, and it works only on processors of one family. But there is nothing at all between what you wrote and what is executed.</p>
      <div class="sf">
        <div><span>what happens</span><p>the human does all the translator's work</p></div>
        <div class="sf-num"><span>numbers</span><p>21 bytes, 23 instructions executed</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2" data-focus="r2">
      <div class="step-kicker">Step 2 · the first translator</div>
      <h4>Assembler: the same instructions, but readable</h4>
      <p>Mnemonics and labels, one-to-one translation, all the address bookkeeping done by the machine. Nothing new appears in the machine code, and the result is predictable down to the byte.</p>
      <div class="sf">
        <div><span>what happens</span><p>translation is handed to a program but stays literal</p></div>
        <div class="sf-num"><span>numbers</span><p>7 lines → the same 21 bytes</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3" data-focus="r3">
      <div class="step-kicker">Step 3 · the compiler</div>
      <h4>One line instead of seven</h4>
      <p>In C the loop is written in one line, and the translator gets the right not to follow it literally: it chooses instructions, assigns registers, unrolls the loop, replaces division with multiplication. You can still check its work with a disassembler.</p>
      <div class="sf">
        <div><span>what happens</span><p>translation stopped being literal</p></div>
        <div class="sf-num"><span>numbers</span><p>11 instructions in the loop body, 4.04 ns per iteration</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4" data-focus="r4">
      <div class="step-kicker">Step 4 · the interpreter</div>
      <h4>A translation that never ends</h4>
      <p>Python takes the text only as far as bytecode and does the last step at run time, again on every iteration. In return nothing has to be rebuilt: edit the file, run it, see the result.</p>
      <div class="sf">
        <div><span>what happens</span><p>part of the translation is moved to run time</p></div>
        <div class="sf-num"><span>numbers</span><p>9 bytecode operations, 52.5 ns per iteration</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5" data-focus="r5">
      <div class="step-kicker">Step 5 · the base</div>
      <h4>Everyone has the same thing at the bottom</h4>
      <p>The bytes <code>0f af c1</code> are executed in all four cases: in one a human wrote them, in another the assembler, in the third the compiler, and in the fourth they are inside the interpreter. Floors are added on top, the machine code at the bottom stays.</p>
      <div class="sf">
        <div><span>what happens</span><p>abstraction hides machine code but does not replace it</p></div>
        <div class="sf-num"><span>numbers</span><p>one and the same multiplication instruction on every floor</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5 cost" data-focus="cost">
      <div class="step-kicker">Step 6 · the bill</div>
      <h4>The price column</h4>
      <p>The higher the floor, the more expensive the iteration: from full control at the bottom to a thirteen-fold slowdown at the top. But the scale here is tens of percent and several times, not thousands of times. That is why going up paid off.</p>
      <div class="sf">
        <div><span>formula of this step</span><div class="math-display" data-tex="52.5\ \text{ns} \;/\; 4.04\ \text{ns} = 13"></div></div>
        <div class="sf-num"><span>with numbers</span><p>0.525 s against 0.0404 s for 10 000 000 iterations</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5 cost port" data-focus="port">
      <div class="step-kicker">Step 7 · what was bought</div>
      <h4>The program is no longer tied to the machine</h4>
      <p>The twenty-one bytes from the first part work only on one family of processors. Five lines of Python will run anywhere there is an interpreter. In 1957 Fortran was sold with exactly this argument, and it proved stronger than the argument about speed.</p>
      <div class="sf">
        <div><span>what happens</span><p>the main thing high-level languages gave: portability</p></div>
        <div class="sf-num"><span>numbers</span><p>by the early 1960s 40+ Fortran compilers for different computers</p></div>
      </div>
    </div>
    <div class="step-panel" data-on="hdr r1 r2 r3 r4 r5 cost sum" data-focus="sum">
      <div class="step-kicker">Step 8 · the result</div>
      <h4>The answer is the same everywhere</h4>
      <p>No floor made the computation more precise or more correct: 120 is still
      120. Only the division of work between human and machine changed.</p>
      <div class="sf">
        <div><span>what happens</span><p>abstraction redistributes labor, the math stays the same</p></div>
        <div class="sf-num"><span>numbers</span><p>5! = 120 in all five rows of the table</p></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> going up a floor changes how much the human thinks and how much the machine works. When you choose a language, you choose a point on this trade-off.
</div>

---

## Part 9. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>Memory holds only numbers.</strong> An instruction has a length and an operation code, and a jump has an offset, not an address. Names, lines, and labels do not exist at this level in any language.</li>

  <li><strong>Assembly language is translated one to one.</strong> One mnemonic matches one machine instruction, so the assembler optimizes nothing and hides nothing; it keeps the symbol table and computes offsets.</li>

  <li><strong>The notation and the tool were invented by different people.</strong> In 1947 Kathleen and Andrew Booth proposed a symbolic notation that was translated by hand; Wheeler, Wilkes, and Gill made a program for EDSAC that translated it by itself.</li>

  <li><strong>The first program cannot be loaded in the usual way.</strong> On EDSAC the 31 initial orders were wired into uniselectors and copied into memory with a button. Today firmware plays the same role.</li>

  <li><strong>The moment of translation matters more than syntax.</strong> A compiler translates before launch and produces machine code; an interpreter decodes the program at run time. This explains the whole difference in speed and convenience.</li>

  <li><strong>The gap is a factor of several, not orders of magnitude.</strong> In 1950 Short Code was estimated to be 50 times slower; modern CPython on the measured loop is 13 times behind GCC code. The answer matches to the last digit.</li>

  <li><strong>The compiler has the right to rewrite.</strong> In our loop, division by a constant became a multiplication and a shift, and the factorial, when optimized, was unrolled to two multiplications per pass. You can check this with a disassembler.</li>

  <li><strong>Languages are written in languages.</strong> CPython is written in C, C is translated by GCC, GCC is built with its own previous version, and at the base of the chain someone once entered bytes by hand. The question “what is the language written in” means “who translates”.</li>

  <li><strong>A new language removes unneeded work.</strong> Fortran removed manual work with registers, COBOL removed text a non-specialist could not read, C removed the choice between control and portability, JavaScript removed page reloads. There are many languages because there are many ways to write too much.</li>
</ol>

<p>
  The easiest thing to remember is the pyramid from the sixth part. Twenty-one bytes at the bottom, five lines at the top, and between them translators, each of which was once someone's program. When you write <code>f *= i</code>, somewhere below it <code>0f af c1</code> is still executed, and languages differ in who wrote these three bytes for you and at what moment.
</p>

<p class="tiny">
  Where the numbers come from. All bytes and disassembled listings were obtained on an x86-64 machine (Ubuntu 24.04, GCC 13.3.0, CPython 3.12.3): built with <code>gcc -c</code>, disassembled with <code>objdump -d</code>, bytecode from the <code>dis</code> module. The timings are the best of several runs on one Intel Xeon core at 2.1 GHz: a loop of 10 000 000 iterations, both versions give 682 498 929; times are rounded to three significant digits. File sizes come from <code>ls -l</code> on the same system, the size of the interpreter function from the libpython symbol table. The historical figures are taken from descriptions of the machines: EDSAC had 512 words of 17 bits, about 3000 tubes, 31 initial orders in the May 1949 version (41 in September), a tape reader at 6⅔ characters per second, and around 650 orders per second; the estimate that Short Code was “about 50 times slower than machine code” comes from literature on the history of the language. The Short Code encoding example is taken from the documentation of the time; the example of x86 assembly instructions is taken from the section of the Yandex handbook that this article follows.
</p>
