


<p class="lead">
  The line <code>total += x</code> is not what runs. What runs is a stream of machine instructions that the Python compiler, the interpreter loop, and the processor itself turn it into. On each floor it gets more expensive or cheaper by a factor you can measure.
</p>

<p>
  This is the base article for the whole Python branch. Later we will talk about lists, dictionaries, functions, and modules as things in their own right, although each of them ends up as memory accesses and processor clock cycles. Here we walk the whole path from top to bottom once, so that we do not have to come back to it.
</p>

<p>
  Separate floors of this path have already been covered in detail: the hardware in <a href="article.html?slug=computer-architecture">“What parts a computer is made of”</a>, the operating system in <a href="article.html?slug=operating-system">“Why we need an operating system”</a>, and where compilers and interpreters came from in <a href="article.html?slug=programming-languages">“How programming languages appeared”</a>. Here we stitch them into one picture and put in measured numbers wherever we can.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>What you need</span> <strong>To be able to read a Python loop</strong>
    <p>It is enough to understand <code>for</code>, assignment, and what a function is.</p>
  </div>
  <div class="contract-card">
    <span>Running example</span> <strong>Adding ten million numbers</strong>
    <p>The same loop is run on four floors, from Python to vector instructions.</p>
  </div>
  <div class="contract-card">
    <span>What you get</span> <strong>You can explain a 69-fold difference</strong>
    <p>Why one iteration costs 23.34 ns in Python and 0.337 ns in C, and where the difference goes.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Color key for the article">
  <span><i style="background:#3576C0"></i>data and structure</span> <span><i style="background:#C29E08"></i>operation, cycle, work of the processor</span> <span><i style="background:#73B222"></i>result and gain</span> <span><i style="background:#C30B0A"></i>loss, idle time, error</span>
</div>


<div class="callout-blue">
  <strong>How to use the interactive scenes:</strong> press “Next” and look only at the bright part, not at the whole diagram at once. The blocks stay in place from step to step, only the place to look at changes. The arrow keys work when the scene has focus.
</div>

<div class="callout-yellow">
  <strong>Where the numbers come from:</strong> everything called a measurement below was measured on one machine: a virtual machine with one Intel Xeon core at 2.1 GHz, Linux 6.18, CPython 3.12.3, gcc 13.3.0, NumPy 2.4.4. Cache: L1d 48 KiB, L2 2 MiB, 64-byte lines. One clock cycle on this machine is 0.476 ns. On your machine the absolute numbers will differ, the ratios will be about the same.
</div>

## Part 1. What actually runs

<p>
  Take the simplest program: add ten million numbers.
</p>

<pre><code>def total_of(data):
    total = 0
    for x in data:
        total += x
    return total</code></pre>

<p>
  The processor cannot read this text. It can read bytes and work out from them what to do: add two registers, put a number in memory, jump to an address. So something has to stand between the text and the processor. In Python there are <em>two</em> such intermediaries.
</p>

<p>
  The first intermediary is the <strong>Python compiler</strong>. It does not run once for the whole program at launch. It runs before each file is executed, and it translates the text not into machine instructions but into <strong>bytecode</strong>: a set of 140 instructions invented by the authors of Python. The second intermediary is the <strong>interpreter</strong>, also called the evaluation loop. It is an ordinary program, written in C and compiled to machine code in advance, that reads the bytecode one instruction at a time and does what it says. The difference between these two roles is covered in detail in <a href="article.html?slug=programming-languages">“How programming languages appeared”</a>; here only one consequence matters: every line of yours is paid for twice.
</p>

<p>
  You can see the bytecode with your own eyes. The <code>dis</code> module prints what the function has turned into:
</p>

<pre><code>&gt;&gt;&gt; import dis; dis.dis(total_of)
  2           0 RESUME                   0
  3           2 LOAD_CONST               1 (0)
              4 STORE_FAST               1 (total)
  4           6 LOAD_FAST                0 (data)
              8 GET_ITER
        &gt;&gt;   10 FOR_ITER                 7 (to 28)
             14 STORE_FAST               2 (x)
  5          16 LOAD_FAST                1 (total)
             18 LOAD_FAST                2 (x)
             20 BINARY_OP               13 (+=)
             24 STORE_FAST               1 (total)
             26 JUMP_BACKWARD            9 (to 10)
  4     &gt;&gt;   28 END_FOR
  6          30 LOAD_FAST                1 (total)
             32 RETURN_VALUE</code></pre>

<p>
  The body of the loop is lines 10 to 26: seven opcodes that are executed on every iteration. <code>FOR_ITER</code> takes the next element, <code>STORE_FAST</code> puts it in <code>x</code>, two <code>LOAD_FAST</code> fetch <code>total</code> and <code>x</code>, <code>BINARY_OP</code> adds, <code>STORE_FAST</code> writes the result back, and <code>JUMP_BACKWARD</code> returns us to the start. Ten million elements take seventy million opcodes.
</p>

<p>
  Now let us measure the same loop on different floors. Below is the time per iteration (per element), the best of five runs over ten million elements:
</p>

<table class="shape-table">
  <tr><th>How the loop is written</th><th>ns per element</th><th>cycles</th><th>times slower than the best</th></tr>
  <tr><td>Python, loop inside a function</td><td>23.34</td><td>49.0</td><td>×69</td></tr>
  <tr><td>Python, the same loop at module top level</td><td>60.98</td><td>128.1</td><td>×181</td></tr>
  <tr><td>Python, built-in <code>sum(data)</code></td><td>6.01</td><td>12.6</td><td>×18</td></tr>
  <tr><td>C, <code>gcc -O0</code></td><td>2.576</td><td>5.4</td><td>×7.6</td></tr>
  <tr><td>C, <code>gcc -O2</code>, no vectorization</td><td>1.131</td><td>2.4</td><td>×3.4</td></tr>
  <tr><td>NumPy, <code>a.sum()</code></td><td>0.42</td><td>0.9</td><td>×1.2</td></tr>
  <tr><td>C, <code>gcc -O3 -march=native</code> (vector instructions)</td><td>0.337</td><td>0.71</td><td>×1</td></tr>
</table>

<p>
  The gap between the first and the last row is 69 times, and the words “Python is slow” do not explain it. It breaks down into several specific causes, each of them easy to understand on its own, and the rest of the article goes through them one by one. Look at the second row too: the same loop, moved from a function to the top level of a module, becomes 2.6 times slower, because the names <code>total</code> and <code>x</code> are looked up in the module dictionary instead of being taken from the numbered slots of the function.
</p>

<p>Let us look at all the floors at once.</p>

<div class="stage" id="stageLevels" tabindex="0">
  <div class="stage-figure">
<svg id="lv" viewBox="0 0 960 650" role="img" aria-label="Five levels of executing the line total += x: source text, bytecode, interpreter loop, machine instructions, processor clock cycles">
  <style>
    #lv { font-family: Helvetica, Arial, sans-serif; }
    #lv .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #lv .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #lv .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #lv .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #lv .lbl { font-size: 17px; fill: #111111; }
    #lv .mono{ font-size: 13px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .mono17 { font-size: 17px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .op  { font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .arg { font-size: 12px; fill: #5E5850; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #lv .cap { font-size: 13px; fill: #5E5850; }
    #lv .step{ font-size: 13px; fill: #244F81; font-weight: 700; }
    #lv .white { font-size: 12px; fill: #FFFFFF; font-weight: 700; }
    #lv .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <g data-key="src">
    <text x="20" y="56" class="step">1 · source</text>
    <text x="20" y="74" class="step">text</text>
    <rect x="190" y="36" width="300" height="48" rx="8" class="bx"/>
    <text x="206" y="67" class="mono17">total += x</text>
    <text x="510" y="66" class="cap">one line of your .py file</text>
  </g>

  <g data-key="bc">
    <text x="20" y="140" class="step">2 · bytecode</text>
    <text x="20" y="158" class="step">Python</text>
    <rect x="190" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="240" y="140" class="op" text-anchor="middle">FOR_ITER</text>
    <text x="240" y="158" class="arg" text-anchor="middle">next()</text>
    <rect x="298" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="348" y="140" class="op" text-anchor="middle">STORE_FAST</text>
    <text x="348" y="158" class="arg" text-anchor="middle">x</text>
    <rect x="406" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="456" y="140" class="op" text-anchor="middle">LOAD_FAST</text>
    <text x="456" y="158" class="arg" text-anchor="middle">total</text>
    <rect x="514" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="564" y="140" class="op" text-anchor="middle">LOAD_FAST</text>
    <text x="564" y="158" class="arg" text-anchor="middle">x</text>
    <rect x="622" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="672" y="140" class="op" text-anchor="middle">BINARY_OP</text>
    <text x="672" y="158" class="arg" text-anchor="middle">+</text>
    <rect x="730" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="780" y="140" class="op" text-anchor="middle">STORE_FAST</text>
    <text x="780" y="158" class="arg" text-anchor="middle">total</text>
    <rect x="838" y="118" width="100" height="54" rx="6" class="by"/>
    <text x="888" y="140" class="op" text-anchor="middle">JUMP_BACK</text>
    <text x="888" y="158" class="arg" text-anchor="middle">−12</text>
    <text x="190" y="192" class="cap">seven opcodes per iteration · 18 bytes of bytecode including inline caches</text>
  </g>

  <g data-key="ev">
    <text x="20" y="234" class="step">3 · loop of the</text>
    <text x="20" y="252" class="step">interpreter</text>
    <rect x="190" y="204" width="748" height="76" rx="8" class="bx"/>
    <text x="206" y="232" class="lbl">_PyEval_EvalFrameDefault: one switch over 140 opcodes</text>
    <text x="206" y="260" class="cap">56 311 bytes of machine code: a program that reads opcodes and does what they say</text>
  </g>

  <g data-key="mc">
    <text x="20" y="352" class="step">4 · machine</text>
    <text x="20" y="370" class="step">instructions</text>
    <rect x="190" y="300" width="748" height="124" rx="8" class="by"/>
    <text x="206" y="326" class="mono">movzbl (%r10),%eax</text>
    <text x="470" y="326" class="cap">take the opcode byte</text>
    <text x="206" y="348" class="mono">movzbl 0x1(%r10),%r15d</text>
    <text x="470" y="348" class="cap">take the argument byte</text>
    <text x="206" y="370" class="mono">mov    %rax,%r13</text>
    <text x="470" y="370" class="cap">remember the opcode number</text>
    <text x="206" y="392" class="mono">mov    (%rdi,%rax,8),%rax</text>
    <text x="470" y="392" class="cap">find the handler address in the table</text>
    <text x="206" y="414" class="mono">jmp    *%rax</text>
    <text x="470" y="414" class="cap">jump to the handler</text>
    <text x="190" y="444" class="cap">this is only dispatch: five instructions to find out which opcode to execute</text>
  </g>

  <g data-key="barp">
    <text x="20" y="480" class="step">5 · processor</text>
    <text x="20" y="498" class="step">cycles</text>
    <rect x="190" y="462" width="735" height="24" rx="4" fill="#3576C0"/>
    <text x="200" y="479" class="white">49 cycles: one iteration of the Python loop</text>
  </g>

  <g data-key="barc">
    <rect x="190" y="498" width="36" height="24" rx="4" fill="#73B222"/>
    <text x="236" y="515" class="cap">2.4 cycles: the same iteration built by a C compiler</text>
  </g>

  <g data-key="split">
    <rect x="190" y="546" width="12" height="12" fill="#3576C0"/>
    <text x="212" y="557" class="cap">13.3 cycles: loop mechanics (take an opcode, jump to its handler, return)</text>
    <rect x="190" y="568" width="12" height="12" fill="#C29E08"/>
    <text x="212" y="579" class="cap">35.7 cycles: four opcodes of addition (type check, addition, new object, reference counts)</text>
    <rect x="190" y="590" width="12" height="12" fill="#73B222"/>
    <text x="212" y="601" class="cap">2.4 cycles: the cost of this whole iteration when a C compiler builds it</text>
  </g>

  <text x="20" y="636" class="legend">blue: data and structure · yellow: work of the processor · green: gain</text>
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
      <h4>A line of text is not a program yet</h4>
      <p>
        <code>total += x</code> exists only in the file. No transistor knows what “plus equals” means: the file holds nothing but UTF-8 bytes.
      </p>
    </div>
    <div class="step-panel" data-on="src bc" data-focus="bc">
      <div class="step-kicker">Step 2 · compilation</div>
      <h4>The Python compiler turns the line into seven opcodes</h4>
      <p>
        This happens once, before the function runs. Opcodes are different from machine instructions: the authors of Python invented them, they have their own numbers, and no processor understands them. The loop body takes 18 bytes of bytecode.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev" data-focus="ev">
      <div class="step-kicker">Step 3 · who executes the opcodes</div>
      <h4>An ordinary C program reads them</h4>
      <p>
        The function <code>_PyEval_EvalFrameDefault</code> is a loop: take the next opcode, find its handler, run it, move on to the next one. In the <code>libpython3.12.so</code> library it takes 56 311 bytes of machine code. When people say “Python is running my program”, they mean this function.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc" data-focus="mc">
      <div class="step-kicker">Step 4 · what the processor sees</div>
      <h4>Below the bytecode, real machine code begins</h4>
      <p>
        This is a real fragment of the disassembled <code>libpython3.12.so</code>: five instructions that only find out which opcode to execute now and jump to the right piece of code. The useful work, the addition, starts after <code>jmp</code>.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc barp" data-focus="barp">
      <div class="step-kicker">Step 5 · the measured price</div>
      <h4>49 cycles per iteration</h4>
      <p>
        23.34 nanoseconds per element at 2.1 GHz make 49 processor cycles. They cover seven opcodes, so that is 7 cycles per opcode. In 49 cycles the processor could have done about fifty additions.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc barp barc" data-focus="barc">
      <div class="step-kicker">Step 6 · the same work without intermediaries</div>
      <h4>2.4 cycles if you remove both floors</h4>
      <p>
        The same loop in C, built with <code>gcc -O2</code>, takes 1.131 ns per element. The compiler turned the loop body into four machine instructions, and there is no bytecode between the program and the processor.
      </p>
    </div>
    <div class="step-panel" data-on="src bc ev mc barp barc split" data-focus="split">
      <div class="step-kicker">Step 7 · where the cycles went</div>
      <h4>The difference can be measured part by part</h4>
      <p>
        The empty loop <code>for x in data: pass</code> (three opcodes out of seven) costs 6.32 ns, or 13.3 cycles. Adding the four opcodes of addition adds 17.02 ns, or 35.7 cycles. That is where type checks, creating a new integer, and handling reference counts happen, and the C version has none of these.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> Python is slower than C because two translators stand between your line and the processor. The rest of the article is about what happens below the second of them, and that is the same for Python, C, and any other language.
</div>

---

## Part 2. The processor loop: fetch, decode, execute, write back

<p>
  Let us go down to the floor where Python has already ended. We take the same loop written in C and look at what the compiler turned it into. There are no intermediaries here: what <code>objdump</code> printed is exactly what the processor executes, byte for byte.
</p>

<pre><code>1300:  48 03 07        add    (%rdi),%rax    ; total += *p
1303:  48 83 c7 08     add    $0x8,%rdi      ; p++
1307:  48 39 d7        cmp    %rdx,%rdi      ; reached the end?
130a:  75 f4           jne    1300           ; if not, back 12 bytes</code></pre>

<p>
  Four instructions, twelve bytes. On the left is the address in memory, then the bytes themselves, then their human-readable form. The whole loop body fits in one <strong>cache line</strong>, the 64-byte chunk in which memory hands out data (more on it in Part 5).
</p>

<p>
  To execute any of these instructions, the processor needs three things. <strong>Registers</strong>: a few dozen named cells right inside the core, the fastest memory in the machine. Here <code>RAX</code> holds the accumulator <code>total</code>, <code>RDI</code> holds the address of the current element, and <code>RDX</code> the address of the end of the array. A separate register <code>RIP</code>, the <strong>program counter</strong>, holds the address of the instruction to execute next. The <strong>ALU</strong>, the arithmetic logic unit, can add, compare, and shift. And the <strong>decoder</strong> works out from the bytes of an instruction what exactly to do.
</p>

<div class="callout-blue">
  <strong>Why <code>75 f4</code> means “back 12 bytes”:</strong> the byte <code>f4</code> is read as a signed number, that is, −12. The jump is counted from the end of the instruction, not from its start: <code>0x130c − 12 = 0x1300</code>. <code>JUMP_BACKWARD −12</code> in Python bytecode does exactly the same, only there the “bytes” are opcodes, and the address is kept in a field of the frame, not in <code>RIP</code>.
</div>

<p>
  Then begins the loop that the processor runs from power-on to power-off: take the instruction at the address in <code>RIP</code>, decode it, execute it, write the result, move <code>RIP</code>. Let us go through one round with the instruction <code>add (%rdi),%rax</code>.
</p>

<div class="stage" id="stageDatapath" tabindex="0">
  <div class="stage-figure">
<svg id="dp" viewBox="0 0 960 580" role="img" aria-label="The processor datapath: registers, decoder, ALU, cache, bus, and main memory with code and data">
  <style>
    #dp { font-family: Helvetica, Arial, sans-serif; }
    #dp .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #dp .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #dp .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #dp .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #dp .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #dp .lbl { font-size: 17px; fill: #111111; }
    #dp .mono{ font-size: 13px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #dp .mono12 { font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #dp .cap { font-size: 13px; fill: #5E5850; }
    #dp .cap12 { font-size: 12px; fill: #5E5850; }
    #dp .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #dp .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="dp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="regs">
    <rect x="20" y="58" width="560" height="440" rx="10" class="frame"/>
    <text x="26" y="48" class="lbl">Processor</text>
    <rect x="38" y="88" width="240" height="270" rx="8" class="bx"/>
    <text x="158" y="114" class="lbl" text-anchor="middle">Registers</text>
    <rect x="50" y="126" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="147" class="mono">RIP = 0x1300</text>
    <rect x="50" y="166" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="187" class="mono">RAX = 0        total</text>
    <rect x="50" y="206" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="227" class="mono">RDI = 0x…40    &amp;d[i]</text>
    <rect x="50" y="246" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="267" class="mono">RDX = 0x…      end</text>
    <rect x="50" y="286" width="216" height="32" rx="5" class="bn"/>
    <text x="60" y="307" class="mono">FLAGS</text>
    <text x="38" y="342" class="cap12">the fastest memory: under one cycle</text>
  </g>

  <g data-key="dec">
    <rect x="308" y="88" width="252" height="100" rx="8" class="by"/>
    <text x="434" y="126" class="lbl" text-anchor="middle">Decoder</text>
    <text x="434" y="152" class="cap" text-anchor="middle">which instruction, on what</text>
  </g>

  <g data-key="alu">
    <rect x="308" y="218" width="252" height="100" rx="8" class="by"/>
    <text x="434" y="256" class="lbl" text-anchor="middle">ALU</text>
    <text x="434" y="282" class="cap" text-anchor="middle">add, compare, shift</text>
  </g>

  <g data-key="cache">
    <rect x="38" y="390" width="522" height="70" rx="8" class="bx"/>
    <text x="299" y="418" class="lbl" text-anchor="middle">L1 cache and bus interface</text>
    <text x="299" y="442" class="cap" text-anchor="middle">the copy of memory chunks nearest the core</text>
  </g>

  <g data-key="busA">
    <line x1="582" y1="150" x2="636" y2="150" class="edge" marker-end="url(#dp-arw)"/>
    <text x="609" y="140" class="cap12" text-anchor="middle">address</text>
  </g>

  <g data-key="busD">
    <line x1="636" y1="300" x2="582" y2="300" class="edge" marker-end="url(#dp-arw)"/>
    <text x="609" y="290" class="cap12" text-anchor="middle">data</text>
  </g>

  <g data-key="memcode">
    <rect x="640" y="58" width="300" height="440" rx="10" class="bx"/>
    <text x="790" y="48" class="lbl" text-anchor="middle">Main memory</text>
    <rect x="652" y="88" width="276" height="148" rx="6" class="bn"/>
    <text x="658" y="110" class="cap12">code: loop body, 12 bytes</text>
    <text x="658" y="134" class="mono12">0x1300  48 03 07     add (%rdi),%rax</text>
    <text x="658" y="162" class="mono12">0x1303  48 83 c7 08  add $0x8,%rdi</text>
    <text x="658" y="190" class="mono12">0x1307  48 39 d7     cmp %rdx,%rdi</text>
    <text x="658" y="218" class="mono12">0x130a  75 f4        jne 0x1300</text>
  </g>

  <g data-key="memdata">
    <rect x="652" y="266" width="276" height="140" rx="6" class="bn"/>
    <text x="658" y="288" class="cap12">data: array of 10 000 000 numbers</text>
    <rect x="664" y="302" width="80" height="40" rx="5" class="bg"/>
    <text x="704" y="328" class="mono" text-anchor="middle">7</text>
    <rect x="752" y="302" width="80" height="40" rx="5" class="bn"/>
    <text x="792" y="328" class="mono" text-anchor="middle">9</text>
    <rect x="840" y="302" width="80" height="40" rx="5" class="bn"/>
    <text x="880" y="328" class="mono" text-anchor="middle">11</text>
    <text x="704" y="360" class="cap12" text-anchor="middle">0x…40</text>
    <text x="792" y="360" class="cap12" text-anchor="middle">0x…48</text>
    <text x="880" y="360" class="cap12" text-anchor="middle">0x…50</text>
    <text x="658" y="388" class="cap12">each number takes 8 bytes, all in a row</text>
  </g>

  <g data-key="note" data-only="1">
    <text x="20" y="530" class="cap">one round of the loop: four instructions, twelve bytes of code, 2.4 cycles per element</text>
  </g>

  <text x="20" y="562" class="legend">blue: memory and data · yellow: work of the processor · green: what is being read now</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="regs memcode memdata" data-focus="regs">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>Three registers and two pieces of memory</h4>
      <p>
        <code>RAX</code> accumulates the sum, <code>RDI</code> holds the address of the current element, and <code>RDX</code> the address to stop at. Two regions of memory matter to us: twelve bytes of code and eighty megabytes of data. Code and data sit in the same memory, and this design is called the von Neumann architecture.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA" data-focus="memcode">
      <div class="step-kicker">Step 2 · fetch</div>
      <h4>The processor takes the instruction at the address in RIP</h4>
      <p>
        <code>RIP</code> equals <code>0x1300</code>. This address goes out on the bus, and the bytes <code>48 03 07</code> come back. In practice they are almost always already in the instruction cache: the loop body takes twelve bytes, they are pulled in once and then stay inside the core for a million iterations.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec" data-focus="dec">
      <div class="step-kicker">Step 3 · decode</div>
      <h4>Bytes turn into an action</h4>
      <p>
        The decoder splits <code>48 03 07</code> into parts: the prefix <code>48</code> says we work with 64-bit numbers, <code>03</code> means addition with the result written to a register, and <code>07</code> says that the first operand is <code>RAX</code> and the second is <em>in memory</em> at the address in <code>RDI</code>.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD" data-focus="memdata">
      <div class="step-kicker">Step 4 · operand</div>
      <h4>The second term has to come from memory</h4>
      <p>
        One instruction already needs two memory accesses: for the instruction itself and for the data. The number at address <code>0x…40</code> travels over the bus to the core. This is the most expensive part of the step, and the cache exists for exactly this: if the neighboring numbers have already been pulled in, an access costs a few cycles instead of a few hundred.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD alu" data-focus="alu">
      <div class="step-kicker">Step 5 · execute</div>
      <h4>The ALU adds</h4>
      <p>
        The arithmetic turns out to be the cheapest part of the whole round. Adding two 64-bit numbers takes the ALU one cycle, and when things line up well the processor manages several such additions in one cycle (Part 4 is about this).
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD alu" data-focus="regs">
      <div class="step-kicker">Step 6 · write back</div>
      <h4>The result returns to the register, RIP moves</h4>
      <p>
        <code>RAX</code> is now 7. <code>RIP</code> grows by the length of the instruction, three bytes, and becomes <code>0x1303</code>. Nobody deliberately “moved on to the next line”: the next instruction is written in the next bytes.
      </p>
    </div>
    <div class="step-panel" data-on="regs memcode memdata cache busA dec busD alu note" data-focus="memcode">
      <div class="step-kicker">Step 7 · the circle closes</div>
      <h4>Three more instructions, and it starts over</h4>
      <p>
        <code>add $0x8,%rdi</code> moves the pointer to the next number, <code>cmp</code> compares it with the end of the array and sets the flags, and <code>jne</code> looks at the flags and returns <code>RIP</code> to <code>0x1300</code>. The whole loop is these four instructions repeated ten million times.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the processor endlessly repeats the same round: take the instruction at the address in the counter, decode it, execute it, move the counter. Everything else, Python included, is built on top of this round.
</div>

---

## Part 3. The pipeline and the price of a wrong guess

<p>
  In Part 2 we went through one full round: fetch, decode, execute, write back. If instructions ran strictly one after another, one instruction would take four cycles, and a processor at 2.1 GHz would execute 525 million instructions per second. In reality it executes several times more, because the four stages work at the same time on different instructions.
</p>

<p>
  This is a <strong>pipeline</strong>, and it works like an assembly line in a factory. While the first instruction is being executed in the ALU, the second is already being decoded, and the third is being fetched from memory. No single instruction became faster, but <em>results</em> start to come out every cycle instead of every fourth one.
</p>

<div class="callout-blue">
  <strong>Why there are many stages.</strong> A clock cycle cannot be shorter than the longest stage. If you cut the work into fifteen short stages instead of four long ones, you can raise the frequency. This is how processors reached gigahertz speeds. The last steps of the scene show what this costs.
</div>

<div class="stage" id="stagePipe" tabindex="0">
  <div class="stage-figure">
<svg id="pl" viewBox="0 0 960 620" role="img" aria-label="A four-stage pipeline: the four instructions of the loop pass through fetch, decode, execute, and write back, each shifted by one cycle">
  <style>
    #pl { font-family: Helvetica, Arial, sans-serif; }
    #pl .cb  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.4; }
    #pl .cy  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.4; }
    #pl .cg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.4; }
    #pl .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #pl .cell{ font-size: 13px; fill: #111111; }
    #pl .hdr { font-size: 12px; fill: #5E5850; }
    #pl .cap { font-size: 13px; fill: #5E5850; }
    #pl .white { font-size: 12px; fill: #FFFFFF; font-weight: 700; }
    #pl .rdash { fill: none; stroke: #C30B0A; stroke-width: 1.6; stroke-dasharray: 6 4; }
    #pl .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <g data-key="p1">
    <text x="20" y="100" class="hdr">cycles →</text>
    <text x="234" y="100" class="hdr" text-anchor="middle">1</text>
    <text x="326" y="100" class="hdr" text-anchor="middle">2</text>
    <text x="418" y="100" class="hdr" text-anchor="middle">3</text>
    <text x="510" y="100" class="hdr" text-anchor="middle">4</text>
    <text x="602" y="100" class="hdr" text-anchor="middle">5</text>
    <text x="694" y="100" class="hdr" text-anchor="middle">6</text>
    <text x="786" y="100" class="hdr" text-anchor="middle">7</text>
    <text x="878" y="100" class="hdr" text-anchor="middle">8</text>
    <text x="20" y="143" class="mono">add (%rdi),%rax</text>
    <rect x="190" y="116" width="88" height="44" rx="5" class="cb"/>
    <text x="234" y="143" class="cell" text-anchor="middle">Fetch</text>
    <rect x="282" y="116" width="88" height="44" rx="5" class="cy"/>
    <text x="326" y="143" class="cell" text-anchor="middle">Decode</text>
    <rect x="374" y="116" width="88" height="44" rx="5" class="cy"/>
    <text x="418" y="143" class="cell" text-anchor="middle">Execute</text>
    <rect x="466" y="116" width="88" height="44" rx="5" class="cg"/>
    <text x="510" y="143" class="cell" text-anchor="middle">Write</text>
  </g>

  <g data-key="p2">
    <text x="20" y="203" class="mono">add $0x8,%rdi</text>
    <rect x="282" y="176" width="88" height="44" rx="5" class="cb"/>
    <text x="326" y="203" class="cell" text-anchor="middle">Fetch</text>
    <rect x="374" y="176" width="88" height="44" rx="5" class="cy"/>
    <text x="418" y="203" class="cell" text-anchor="middle">Decode</text>
    <rect x="466" y="176" width="88" height="44" rx="5" class="cy"/>
    <text x="510" y="203" class="cell" text-anchor="middle">Execute</text>
    <rect x="558" y="176" width="88" height="44" rx="5" class="cg"/>
    <text x="602" y="203" class="cell" text-anchor="middle">Write</text>
  </g>

  <g data-key="p3">
    <text x="20" y="263" class="mono">cmp %rdx,%rdi</text>
    <rect x="374" y="236" width="88" height="44" rx="5" class="cb"/>
    <text x="418" y="263" class="cell" text-anchor="middle">Fetch</text>
    <rect x="466" y="236" width="88" height="44" rx="5" class="cy"/>
    <text x="510" y="263" class="cell" text-anchor="middle">Decode</text>
    <rect x="558" y="236" width="88" height="44" rx="5" class="cy"/>
    <text x="602" y="263" class="cell" text-anchor="middle">Execute</text>
    <rect x="650" y="236" width="88" height="44" rx="5" class="cg"/>
    <text x="694" y="263" class="cell" text-anchor="middle">Write</text>
  </g>

  <g data-key="p4">
    <text x="20" y="323" class="mono">jne 0x1300</text>
    <rect x="466" y="296" width="88" height="44" rx="5" class="cb"/>
    <text x="510" y="323" class="cell" text-anchor="middle">Fetch</text>
    <rect x="558" y="296" width="88" height="44" rx="5" class="cy"/>
    <text x="602" y="323" class="cell" text-anchor="middle">Decode</text>
    <rect x="650" y="296" width="88" height="44" rx="5" class="cy"/>
    <text x="694" y="323" class="cell" text-anchor="middle">Execute</text>
    <rect x="742" y="296" width="88" height="44" rx="5" class="cg"/>
    <text x="786" y="323" class="cell" text-anchor="middle">Write</text>
  </g>

  <g data-key="thr">
    <text x="20" y="372" class="cap">the first result is ready in cycle 4, after that one result every cycle</text>
    <text x="20" y="394" class="cap">without a pipeline these four instructions would take 16 cycles, with it 7</text>
  </g>

  <g data-key="deep">
    <text x="20" y="422" class="cap">a real x86 has not four stages but 15–20: short stages allow a higher frequency</text>
  </g>

  <g data-key="br" data-only="1">
    <rect x="460" y="290" width="376" height="56" rx="7" class="rdash"/>
    <text x="20" y="450" class="cap">the last instruction is a jump: until it is executed, the next address is unknown</text>
  </g>

  <g data-key="flush" data-only="1">
    <rect x="20" y="468" width="360" height="26" rx="4" fill="#C30B0A"/>
    <text x="30" y="486" class="white">≈17 cycles thrown away on a wrong prediction</text>
  </g>

  <g data-key="nums">
    <text x="20" y="524" class="cap">sorted data: 1.20 cycles per element, the predictor is almost never wrong</text>
    <text x="20" y="546" class="cap">random data: 9.84 cycles per element, about half of the jumps are guessed wrong</text>
    <text x="20" y="568" class="cap">hence the penalty per miss: (9.84 − 1.20) ÷ 0.5 ≈ 17 cycles</text>
  </g>

  <text x="20" y="600" class="legend">blue: fetch · yellow: decode and execute · green: write result · red: losses</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="p1" data-focus="p1">
      <div class="step-kicker">Step 1 · one instruction</div>
      <h4>Four stages, four cycles</h4>
      <p>
        This is how <code>add (%rdi),%rax</code> runs without overlap: four cycles from the moment the instruction is taken from memory to the moment the result lands in the register. Each stage stands idle three quarters of the time.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2" data-focus="p2">
      <div class="step-kicker">Step 2 · overlap</div>
      <h4>The second instruction enters one cycle later</h4>
      <p>
        As soon as the first instruction has left the fetch stage, the stage is free and can take the next one. Nobody waits for the first instruction to reach the end.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4" data-focus="p3 p4">
      <div class="step-kicker">Step 3 · the pipeline is full</div>
      <h4>In the fourth cycle all stages work at once</h4>
      <p>
        The fourth cycle: the first instruction writes its result, the second is being executed, the third decoded, the fourth fetched. The processor has four instructions in progress at the same time.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr" data-focus="thr">
      <div class="step-kicker">Step 4 · what this gave us</div>
      <h4>Seven cycles instead of sixteen</h4>
      <p>
        The latency of one instruction stayed the same: four cycles. What changed is the <em>throughput</em>: once the pipeline is full, the processor finishes one instruction every cycle. Our C loop runs at 2.4 cycles per four instructions, which is more than one instruction per cycle, but that is for the next part.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr deep" data-focus="deep">
      <div class="step-kicker">Step 5 · depth</div>
      <h4>There are really 15–20 stages</h4>
      <p>
        Four stages are a teaching diagram. A real x86 has fifteen to twenty of them, and hundreds of instructions are in progress at once. The deeper the pipeline, the higher the frequency can be, and the more a mistake costs.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr deep br" data-focus="br">
      <div class="step-kicker">Step 6 · where it breaks</div>
      <h4>A jump does not know where to go</h4>
      <p>
        To fetch an instruction, you need its address. But the address after <code>jne</code> depends on the result of the comparison, which will be ready only at the execute stage. Waiting is not an option: the pipeline would run empty. So the processor <strong>guesses</strong>: it remembers how this jump ended before and pulls in instructions from the guessed address ahead of time.
      </p>
    </div>
    <div class="step-panel" data-on="p1 p2 p3 p4 thr deep br flush nums" data-focus="nums">
      <div class="step-kicker">Step 7 · the price of a mistake</div>
      <h4>A miss costs about 17 cycles</h4>
      <p>
        If the guess was wrong, everything that has entered the pipeline is thrown away. A measurement: a loop with the condition <code>if a[i] &gt;= 128</code> over the same array takes 1.20 cycles per element if the array is sorted and 9.84 cycles if it is shuffled. The data, the work, and the cache are the same. The only difference is how predictable the jump is.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<p>
  These two numbers also give the price of one miss. In the sorted array the jump is guessed right almost every time, in the shuffled one it is wrong on about half of the elements, and all the extra time goes to these misses:
</p>

<div class="math-display" data-tex="\text{penalty} \approx \frac{9.84 - 1.20}{0.5} \approx 17\ \text{cycles}"></div>

<p>
  Seventeen cycles is about the depth of the pipeline: that is how many instructions manage to enter it before it turns out they entered for nothing.
</p>

<p>
  An eightfold difference because of a single <code>if</code> happens in ordinary programs. It also shows one of the reasons why the interpreter is expensive. Recall the five instructions from Part 1: the interpreter loop ends with the instruction <code>jmp *%rax</code>, a jump to an address computed in a register. Where it lands depends on which opcode comes next, and the opcodes in your program come in arbitrary order. Such a jump is hard to predict by design, and this happens seventy million times during our loop.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> the processor is fast because it keeps dozens of instructions in progress at once. For the same reason, unpredictable jumps cost it so much.
</div>

---

## Part 4. More than one instruction per cycle

<p>
  In Part 3 we worked out that a pipeline gives one instruction per cycle. Our C loop runs faster: four instructions in 2.4 cycles, that is, 1.7 instructions per cycle. So there is more than one execute stage.
</p>

<p>
  A modern core is <strong>superscalar</strong>: it has several execution units, and each does its own kind of work. Two or three adders, a separate multiplier, a separate divider, several ports for reading and writing memory. If the queue holds instructions in a row that need different units and do not depend on each other’s data, they go to execution at the same time.
</p>

<p>
  Let us test the “do not depend” condition with a direct measurement. The same array of a million numbers, the same number of additions, and the only difference is how many accumulators we add into:
</p>

<pre><code>// one chain: each addition waits for the previous one
for (i = 0; i &lt; n; i++) s += a[i];                → 1.41 cycles per element

// four independent chains
for (i = 0; i &lt; n; i += 4) {
    s0 += a[i];   s1 += a[i+1];
    s2 += a[i+2]; s3 += a[i+3];
}                                                  → 0.67 cycles per element</code></pre>

<p>
  The same amount of work in half the time. In the first case the processor physically cannot start the next addition until the previous one is ready: they share an accumulator. In the second case there are four independent chains, and the adders work in parallel.
</p>

<p>
  The second consequence of being superscalar is called <strong>out-of-order execution</strong>. Instructions have different costs: on this machine integer addition takes 1.48 cycles, multiplication 1.50, and integer division 7.46. If the processor kept to the order, division would hold everything up. Instead, it picks from the window of waiting instructions those whose operands are ready and starts them while the division is being computed. The order of the <em>results</em> is preserved, so the program does not notice the swap.
</p>

<div class="stage" id="stageOoO" tabindex="0">
  <div class="stage-figure">
<svg id="oo" viewBox="0 0 960 616" role="img" aria-label="The instruction window, several execution ports, independent chains of additions, and a vector instruction that adds four pairs of numbers">
  <style>
    #oo { font-family: Helvetica, Arial, sans-serif; }
    #oo .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #oo .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #oo .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #oo .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #oo .lbl { font-size: 17px; fill: #111111; }
    #oo .cell{ font-size: 14px; fill: #111111; }
    #oo .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #oo .cap { font-size: 13px; fill: #5E5850; }
    #oo .cap12 { font-size: 12px; fill: #5E5850; }
    #oo .big { font-size: 20px; fill: #111111; }
    #oo .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #oo .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="oo-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="queue">
    <rect x="20" y="90" width="230" height="280" rx="8" class="bx"/>
    <text x="135" y="118" class="lbl" text-anchor="middle">Instruction window</text>
    <text x="32" y="148" class="mono">load  a[i]   → r1</text>
    <text x="32" y="174" class="mono">add   r1     → s0</text>
    <text x="32" y="200" class="mono">load  a[i+1] → r2</text>
    <text x="32" y="226" class="mono">add   r2     → s1</text>
    <text x="32" y="252" class="mono">div   r3, r4</text>
    <text x="32" y="278" class="mono">load  a[i+2] → r5</text>
    <text x="32" y="304" class="mono">add   r5     → s2</text>
    <text x="20" y="392" class="cap12">the core looks hundreds of instructions ahead</text>
  </g>

  <g data-key="ports">
    <rect x="300" y="100" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="132" class="cell" text-anchor="middle">Adder 1</text>
    <rect x="300" y="168" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="200" class="cell" text-anchor="middle">Adder 2</text>
    <rect x="300" y="236" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="268" class="cell" text-anchor="middle">Memory read</text>
    <rect x="300" y="304" width="230" height="54" rx="6" class="by"/>
    <text x="415" y="336" class="cell" text-anchor="middle">Divider</text>
    <line x1="252" y1="230" x2="296" y2="230" class="edge" marker-end="url(#oo-arw)"/>
  </g>

  <g data-key="ilp">
    <text x="570" y="120" class="cap">one dependent chain: 1.41 cycles per element</text>
    <rect x="570" y="128" width="254" height="22" rx="4" fill="#C30B0A"/>
    <text x="570" y="180" class="cap">four independent chains: 0.67 cycles</text>
    <rect x="570" y="188" width="121" height="22" rx="4" fill="#73B222"/>
  </g>

  <g data-key="slow">
    <text x="570" y="252" class="cap">integer addition: 1.48 cycles</text>
    <text x="570" y="274" class="cap">integer multiplication: 1.50 cycles</text>
    <text x="570" y="296" class="cap">integer division: 7.46 cycles</text>
    <text x="570" y="318" class="cap">square root: 5.99 cycles</text>
    <text x="570" y="346" class="cap12">a slow instruction does not hold up the rest</text>
  </g>

  <g data-key="simd">
    <rect x="20" y="420" width="920" height="112" rx="8" class="by"/>
    <text x="30" y="458" class="big">A</text>
    <rect x="60" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="105" y="456" class="mono" text-anchor="middle">2</text>
    <rect x="158" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="203" y="456" class="mono" text-anchor="middle">4</text>
    <rect x="256" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="301" y="456" class="mono" text-anchor="middle">6</text>
    <rect x="354" y="436" width="90" height="28" rx="4" class="bn"/>
    <text x="399" y="456" class="mono" text-anchor="middle">8</text>
    <text x="30" y="494" class="big">B</text>
    <rect x="60" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="105" y="492" class="mono" text-anchor="middle">1</text>
    <rect x="158" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="203" y="492" class="mono" text-anchor="middle">3</text>
    <rect x="256" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="301" y="492" class="mono" text-anchor="middle">5</text>
    <rect x="354" y="472" width="90" height="28" rx="4" class="bn"/>
    <text x="399" y="492" class="mono" text-anchor="middle">7</text>
    <text x="466" y="478" class="big" text-anchor="middle">=</text>
    <rect x="500" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="550" y="474" class="mono" text-anchor="middle">3</text>
    <rect x="608" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="658" y="474" class="mono" text-anchor="middle">7</text>
    <rect x="716" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="766" y="474" class="mono" text-anchor="middle">11</text>
    <rect x="824" y="454" width="100" height="28" rx="4" class="bg"/>
    <text x="874" y="474" class="mono" text-anchor="middle">15</text>
    <text x="60" y="520" class="cap12">vpaddq (%rax),%ymm0,%ymm0: one instruction adds four pairs of 64-bit numbers</text>
  </g>

  <g data-key="simdnum">
    <text x="20" y="556" class="cap">C loop with vector instructions: 0.337 ns per element, or 0.71 cycles, under one cycle per number</text>
  </g>

  <g data-key="pynote" data-only="1">
    <text x="20" y="578" class="cap">a Python loop has no such option: each opcode depends on the result of the previous one</text>
  </g>

  <text x="20" y="604" class="legend">yellow: work of the processor · green: gain · red: time lost waiting</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="queue" data-focus="queue">
      <div class="step-kicker">Step 1 · a stock of work</div>
      <h4>The processor looks far ahead</h4>
      <p>
        Instructions are not executed one by one as they arrive. They go into a window (a buffer for hundreds of instructions), where the core sees them all at once and can choose which one to start next.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports" data-focus="ports">
      <div class="step-kicker">Step 2 · several units</div>
      <h4>There are several execution units inside a core</h4>
      <p>
        Two adders, a separate unit for reading memory, a separate divider. Several instructions can be handed out to them from the window in one cycle, if these instructions do not depend on each other.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp" data-focus="ilp">
      <div class="step-kicker">Step 3 · dependence decides</div>
      <h4>Independent chains run twice as fast</h4>
      <p>
        One chain of additions into a shared accumulator takes 1.41 cycles per element: each addition waits for the previous one. Four independent accumulators give 0.67 cycles. That is more than one addition per cycle, even though there is more code, not less.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow" data-focus="slow">
      <div class="step-kicker">Step 4 · different prices</div>
      <h4>Division costs five times as much as addition</h4>
      <p>
        The measured throughput on this machine: integer addition and multiplication about one and a half cycles, integer division 7.46, square root 5.99. Out-of-order execution is there precisely so that one slow instruction does not stop the pipeline: the others overtake it.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow simd" data-focus="simd">
      <div class="step-kicker">Step 5 · one more way</div>
      <h4>One instruction does four additions</h4>
      <p>
        The <code>ymm</code> registers are 256 bits wide and hold four 64-bit numbers. The instruction <code>vpaddq</code> adds them pairwise in one go. This is <strong>SIMD</strong>: single instruction, multiple data. The compiler puts in such instructions by itself when it sees a simple loop over an array.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow simd simdnum" data-focus="simdnum">
      <div class="step-kicker">Step 6 · measurement</div>
      <h4>0.71 cycles per number</h4>
      <p>
        The same summing loop built with <code>-O3 -march=native</code>: 0.337 ns per element against 1.131 ns without vectorization. One number takes less than one cycle.
      </p>
    </div>
    <div class="step-panel" data-on="queue ports ilp slow simd simdnum pynote" data-focus="pynote">
      <div class="step-kicker">Step 7 · what Python misses out on</div>
      <h4>The interpreter leaves no room to speed up</h4>
      <p>
        To overtake a slow instruction or add four numbers at once, you need to know in advance what comes next. In the interpreter loop each opcode decides where to jump only after the previous one has been executed, so there is nothing to fill the instruction window with.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout-blue">
  <strong>What does a “64-bit processor” have to do with this?</strong> A 64-bit processor is called that because its ordinary registers and addresses are 64 bits wide: it moves eight bytes in one go and can address a very large memory. Vector registers have nothing to do with this number, they are wider: 128, 256, or 512 bits. So “64-bit” describes the basic word width, not the limit on how much data one instruction can touch.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a processor’s performance depends on how much independent work it manages to find at the same time. Code in which every step waits for the previous one runs slowly on any hardware.
</div>

---

## Part 5. Memory: why the processor mostly waits

<p>
  We have seen how the processor executes instructions, and all along we silently assumed that the data is at hand. Usually it is not.
</p>

<p>
  A core has a few dozen registers, and they hold a few hundred bytes. Everything else is in main memory, and getting there is expensive. Let us measure it: a program walks through an array in a random permutation, so the next address cannot be predicted, and every access has to be waited for in full.
</p>

<table class="shape-table">
  <tr><th>Working set size</th><th>One access, ns</th><th>Cycles</th><th>Where the data is</th></tr>
  <tr><td>8–48 KiB</td><td>1.76–1.78</td><td>3.7</td><td>level 1 cache</td></tr>
  <tr><td>64 KiB</td><td>2.91</td><td>6.1</td><td>outside L1</td></tr>
  <tr><td>1 MiB</td><td>7.04</td><td>14.8</td><td>level 2 cache</td></tr>
  <tr><td>2 MiB</td><td>12.52</td><td>26.3</td><td>edge of L2</td></tr>
  <tr><td>16 MiB</td><td>42.97</td><td>90.2</td><td>further down the hierarchy</td></tr>
  <tr><td>256 MiB</td><td>151.47</td><td>318.1</td><td>in effect, main memory</td></tr>
</table>

<p>
  Three hundred and eighteen cycles. In that time the processor could have done five hundred additions. Hence the main rule of performance: <strong>most of the time the processor is waiting for data, not computing</strong>. Everything described below was invented to fight this waiting.
</p>

<p>
  The first remedy is the <strong>cache</strong>: a small fast memory right inside the core that keeps recently used pieces of main memory. The second remedy: the cache works not with single bytes but with <strong>lines</strong> of 64 bytes. You ask for one number and the whole line arrives, together with its seven neighbors. If your next operation touches a neighboring number, you do not pay again.
</p>

<p>
  How much this helps takes one line to compute. If the share of cache hits is <span class="math-inline" data-tex="p"></span>, the average access costs
</p>

<div class="math-display" data-tex="T = p \cdot T_{L1} + (1-p) \cdot T_{\text{RAM}}"></div>

<p>
  With <span class="math-inline" data-tex="T_{L1} = 3.7"></span> and <span class="math-inline" data-tex="T_{\text{RAM}} = 318"></span> cycles, a hit rate of 95 % gives 19.4 cycles per access, and 99 % gives 6.8. Even at 99 % hits, almost half of the average time comes from the single percent that missed.
</p>

<p>
  A measurement shows that the line really has this size. The same pass over 64 megabytes, only the stride changes:
</p>

<table class="shape-table">
  <tr><th>Stride</th><th>Bytes read</th><th>Time per pass</th></tr>
  <tr><td>16 bytes</td><td>4 194 304</td><td>8.72 ms</td></tr>
  <tr><td>32 bytes</td><td>2 097 152</td><td>5.99 ms</td></tr>
  <tr><td>64 bytes</td><td>1 048 576</td><td>2.39 ms</td></tr>
  <tr><td>128 bytes</td><td>524 288</td><td>2.31 ms</td></tr>
  <tr><td>256 bytes</td><td>262 144</td><td>1.58 ms</td></tr>
</table>

<p>
  Look at the change from 64 to 128: we touch half as many bytes, but the time stays the same. Then, from 256 bytes on, the time starts to fall again. So up to that point we were paying not for the bytes we read but for the lines that were delivered, and the only way to pay less was to start skipping whole lines.
</p>

<div class="callout-blue">
  <strong>Why the plateau reaches 128 and not 64.</strong> A line here is exactly 64 bytes, as <code>/sys/devices/system/cpu/cpu0/cache</code> also says. But on sequential reads Intel processors pull in lines in pairs, “just in case”. So the actual portion you pay for when walking through an array is 128 bytes.
</div>

<p>
  Now let us connect this to Python. The list <code>[2, 4, 6, 8, 10]</code> does not store the numbers themselves. It is an array of <em>pointers</em> to number objects, each of which sits separately on the heap and takes 28 bytes. Ten million numbers in a list take 76.3 MiB of pointers plus 267 MiB of objects; a process with one such list takes 392 MiB, against the 80 MB the same array would take in C. How the list itself is built was covered in <a href="article.html?slug=lists">“Introduction to lists”</a>; here it only matters that reaching a number costs two memory accesses instead of one.
</p>

<div class="stage" id="stageMem" tabindex="0">
  <div class="stage-figure">
<svg id="mm" viewBox="0 0 960 680" role="img" aria-label="The ladder of memory latencies, a 64-byte cache line, and a Python list as an array of pointers to scattered objects">
  <style>
    #mm { font-family: Helvetica, Arial, sans-serif; }
    #mm .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #mm .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #mm .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #mm .lbl { font-size: 17px; fill: #111111; }
    #mm .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #mm .cap { font-size: 13px; fill: #5E5850; }
    #mm .cap12 { font-size: 12px; fill: #5E5850; }
    #mm .row { font-size: 13px; fill: #111111; }
    #mm .white { font-size: 12px; fill: #FFFFFF; font-weight: 700; }
    #mm .edge{ stroke: #3576C0; stroke-width: 1.4; fill: none; }
    #mm .redge{ stroke: #C30B0A; stroke-width: 1.4; fill: none; }
    #mm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="mm-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <g data-key="ladder">
    <text x="20" y="52" class="lbl">How many cycles one access costs</text>
    <text x="20" y="95" class="row">registers</text>
    <rect x="280" y="76" width="8" height="28" rx="3" fill="#73B222"/>
    <text x="298" y="95" class="cap">under one cycle: they are inside the core</text>
    <text x="20" y="135" class="row">L1 · 48 KiB</text>
    <rect x="280" y="116" width="166" height="28" rx="3" fill="#3576C0"/>
    <text x="290" y="135" class="white">3.7 cycles</text>
    <text x="20" y="175" class="row">L2 · 2 MiB</text>
    <rect x="280" y="156" width="355" height="28" rx="3" fill="#3576C0"/>
    <text x="290" y="175" class="white">26.3 cycles</text>
    <text x="20" y="215" class="row">16 MiB</text>
    <rect x="280" y="196" width="485" height="28" rx="3" fill="#C29E08"/>
    <text x="290" y="215" class="white">90.2 cycles</text>
    <text x="20" y="255" class="row">256 MiB</text>
    <rect x="280" y="236" width="620" height="28" rx="3" fill="#C30B0A"/>
    <text x="290" y="255" class="white">318.1 cycles: this is already main memory</text>
    <text x="280" y="284" class="cap12">bar lengths use a logarithmic scale</text>
  </g>

  <g data-key="line">
    <text x="20" y="330" class="lbl">Memory hands out a 64-byte line, not a byte</text>
    <text x="20" y="374" class="row">line</text>
    <rect x="280" y="350" width="76" height="36" rx="4" class="bg"/>
    <text x="318" y="374" class="mono" text-anchor="middle">d[0]</text>
    <rect x="360" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="398" y="374" class="mono" text-anchor="middle">d[1]</text>
    <rect x="440" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="478" y="374" class="mono" text-anchor="middle">d[2]</text>
    <rect x="520" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="558" y="374" class="mono" text-anchor="middle">d[3]</text>
    <rect x="600" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="638" y="374" class="mono" text-anchor="middle">d[4]</text>
    <rect x="680" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="718" y="374" class="mono" text-anchor="middle">d[5]</text>
    <rect x="760" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="798" y="374" class="mono" text-anchor="middle">d[6]</text>
    <rect x="840" y="350" width="76" height="36" rx="4" class="bn"/>
    <text x="878" y="374" class="mono" text-anchor="middle">d[7]</text>
    <text x="280" y="406" class="cap12">you asked for one number, all eight arrived</text>
  </g>

  <g data-key="linenum" data-only="1">
    <text x="20" y="434" class="cap">stride 64 bytes: 2.39 ms per pass; stride 128 bytes: 2.31 ms, though we read half as much</text>
  </g>

  <g data-key="pylist">
    <text x="20" y="478" class="lbl">What a Python list gets out of this</text>
    <text x="20" y="520" class="row">list</text>
    <rect x="280" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="318" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="360" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="398" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="440" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="478" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="520" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="558" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="600" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="638" y="520" class="mono" text-anchor="middle">→</text>
    <rect x="680" y="498" width="76" height="32" rx="4" class="bx"/>
    <text x="718" y="520" class="mono" text-anchor="middle">→</text>
    <text x="20" y="598" class="row">objects</text>
    <rect x="280" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="318" y="598" class="mono" text-anchor="middle">2</text>
    <rect x="360" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="398" y="598" class="mono" text-anchor="middle">4</text>
    <rect x="440" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="478" y="598" class="mono" text-anchor="middle">6</text>
    <rect x="520" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="558" y="598" class="mono" text-anchor="middle">8</text>
    <rect x="600" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="638" y="598" class="mono" text-anchor="middle">10</text>
    <rect x="680" y="576" width="76" height="32" rx="4" class="bn"/>
    <text x="718" y="598" class="mono" text-anchor="middle">12</text>
    <text x="780" y="520" class="cap12">76.3 MiB of pointers</text>
    <text x="780" y="598" class="cap12">267 MiB of objects</text>
  </g>

  <g data-key="seq" data-only="1">
    <line x1="318" y1="532" x2="318" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="398" y1="532" x2="398" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="478" y1="532" x2="478" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="558" y1="532" x2="558" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="638" y1="532" x2="638" y2="572" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="718" y1="532" x2="718" y2="572" class="edge" marker-end="url(#mm-arw)"/>
  </g>

  <g data-key="shuf" data-only="1">
    <line x1="318" y1="532" x2="558" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="398" y1="532" x2="318" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="478" y1="532" x2="718" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="558" y1="532" x2="398" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="638" y1="532" x2="638" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
    <line x1="718" y1="532" x2="478" y2="572" class="redge" marker-end="url(#mm-arwr)"/>
  </g>

  <g data-key="pynum" data-only="1">
    <text x="20" y="632" class="cap">summing an ordered list takes 6.03 ns per element, a shuffled one 32.62 ns: same objects, same answer</text>
  </g>

  <text x="20" y="664" class="legend">blue: data and structure · green: what was requested · yellow and red: the growing price of waiting</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="ladder" data-focus="ladder">
      <div class="step-kicker">Step 1 · the ladder</div>
      <h4>From four cycles to three hundred</h4>
      <p>
        While the working set fits in 48 KiB, an access costs 3.7 cycles. At two megabytes it is already 26. At 256 megabytes it is 318. The program walks through the same array all the time, only its size changes.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line" data-focus="line">
      <div class="step-kicker">Step 2 · the line</div>
      <h4>The unit of exchange: 64 bytes</h4>
      <p>
        A request for one number pulls in the whole line: eight 64-bit numbers. That is why walking through an array in order is almost free: you pay the full price for the first number and nothing for the next seven.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum" data-focus="linenum">
      <div class="step-kicker">Step 3 · a check</div>
      <h4>We pay for lines, not for bytes</h4>
      <p>
        When we raised the stride from 64 to 128 bytes, we read half as much data, but the time per pass stayed the same, 2.3 ms. So we are not paying for the bytes we read.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist" data-focus="pylist">
      <div class="step-kicker">Step 4 · a Python list</div>
      <h4>An array of pointers, not an array of numbers</h4>
      <p>
        The list itself holds only addresses. The numbers are kept on the heap as separate objects of 28 bytes. To add two numbers, you first have to read the pointer and then read the object it points to: two accesses instead of one.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist seq" data-focus="seq">
      <div class="step-kicker">Step 5 · when you are lucky</div>
      <h4>Objects created in a row also sit in a row</h4>
      <p>
        <code>list(range(10_000_000))</code> creates the numbers one after another, and the allocator places them exactly 32 bytes apart. Walking through the list in order turns out to be walking through memory in order, and the lines work for you.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist shuf" data-focus="shuf">
      <div class="step-kicker">Step 6 · when you are not</div>
      <h4>Shuffle the list: the objects stay where they are</h4>
      <p>
        <code>random.shuffle</code> rearranges the pointers, not the objects. The list is the same, the objects are the same, the sum is the same. Only the order in which we jump around memory has changed.
      </p>
    </div>
    <div class="step-panel" data-on="ladder line linenum pylist shuf pynum" data-focus="pynum">
      <div class="step-kicker">Step 7 · the measured difference</div>
      <h4>The same data is 5.4 times slower</h4>
      <p>
        6.03 ns per element for the ordered list against 32.62 ns for the shuffled one. Not a single line of Python changed, only the locality did. This is the cheapest way to convince yourself that the cache exists.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the speed of a program is almost always set not by how many operations it does but by the order in which it touches memory. A data structure that puts related things next to each other beats one that scatters them over the heap, even with the same number of operations.
</div>

---

## Part 6. Several cores and one memory

<p>
  While there was one core, the cache simply sped things up: it is a copy of a piece of memory that nobody else knows about. As soon as there are two cores, there are two copies as well, and a question appears that did not exist before: what to do if one core has changed its value and the other does not know about it.
</p>

<p>
  It would seem that the more processors, the higher the performance. In practice the gain from parallelism is easily eaten up by the cost of communication between cores. In the past all processors hung on one shared bus and took turns seizing it: one speaks, the others wait. Today a network inside the chip connects them, but the rule is the same: <strong>any shared mutable data creates traffic</strong>, and the more often the data is touched, the more traffic there is.
</p>

<p>
  The rule by which caches agree is called <strong>coherence</strong>. Every line in every cache has a tag that says how its state relates to the state of the same line in the neighbors. The classic set of tags is called <strong>MESI</strong>, after the first letters of the four states.
</p>

<div class="stage" id="stageCores" tabindex="0">
  <div class="stage-figure">
<svg id="mc" viewBox="0 0 960 610" role="img" aria-label="Two cores with their own caches, a shared bus, and main memory; the states of a cache line in the MESI protocol">
  <style>
    #mc { font-family: Helvetica, Arial, sans-serif; }
    #mc .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mc .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #mc .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #mc .br  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #mc .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #mc .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #mc .lbl { font-size: 17px; fill: #111111; }
    #mc .mono{ font-size: 13px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #mc .cap { font-size: 13px; fill: #5E5850; }
    #mc .st  { font-size: 14px; fill: #111111; font-weight: 700; }
    #mc .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #mc .redge{ stroke: #C30B0A; stroke-width: 2; fill: none; }
    #mc .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <g data-key="cores">
    <rect x="40" y="58" width="380" height="222" rx="10" class="frame"/>
    <text x="230" y="86" class="lbl" text-anchor="middle">Core 1</text>
    <rect x="60" y="102" width="340" height="158" rx="8" class="bx"/>
    <text x="230" y="128" class="cap" text-anchor="middle">L1 cache · one 64-byte line</text>
    <rect x="80" y="144" width="300" height="44" rx="5" class="bn"/>
    <text x="230" y="172" class="mono" text-anchor="middle">counter</text>
    <rect x="540" y="58" width="380" height="222" rx="10" class="frame"/>
    <text x="730" y="86" class="lbl" text-anchor="middle">Core 2</text>
    <rect x="560" y="102" width="340" height="158" rx="8" class="bx"/>
    <text x="730" y="128" class="cap" text-anchor="middle">L1 cache · the same line</text>
    <rect x="580" y="144" width="300" height="44" rx="5" class="bn"/>
    <text x="730" y="172" class="mono" text-anchor="middle">counter</text>
  </g>

  <g data-key="bus">
    <line x1="230" y1="280" x2="230" y2="322" class="edge"/>
    <line x1="730" y1="280" x2="730" y2="322" class="edge"/>
    <line x1="120" y1="322" x2="840" y2="322" class="edge"/>
    <text x="480" y="312" class="cap" text-anchor="middle">shared bus between cores and memory</text>
  </g>

  <g data-key="ram">
    <line x1="480" y1="322" x2="480" y2="358" class="edge"/>
    <rect x="340" y="358" width="280" height="80" rx="8" class="bx"/>
    <text x="480" y="388" class="lbl" text-anchor="middle">Main memory</text>
    <text x="480" y="414" class="mono" text-anchor="middle">counter = 0</text>
  </g>

  <g data-key="c1E" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="bg"/>
    <text x="230" y="227" class="st" text-anchor="middle">Exclusive · counter = 0</text>
  </g>
  <g data-key="c1S" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="230" y="227" class="st" text-anchor="middle">Shared · counter = 0</text>
  </g>
  <g data-key="c1M" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="bg"/>
    <text x="230" y="227" class="st" text-anchor="middle">Modified · counter = 1</text>
  </g>
  <g data-key="c1S2" data-only="1">
    <rect x="80" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="230" y="227" class="st" text-anchor="middle">Shared · counter = 1</text>
  </g>
  <g data-key="c2S" data-only="1">
    <rect x="580" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="730" y="227" class="st" text-anchor="middle">Shared · counter = 0</text>
  </g>
  <g data-key="c2I" data-only="1">
    <rect x="580" y="204" width="300" height="34" rx="5" class="br"/>
    <text x="730" y="227" class="st" text-anchor="middle">Invalid: stale copy</text>
  </g>
  <g data-key="c2S2" data-only="1">
    <rect x="580" y="204" width="300" height="34" rx="5" class="by"/>
    <text x="730" y="227" class="st" text-anchor="middle">Shared · counter = 1</text>
  </g>

  <g data-key="traffic" data-only="1">
    <path d="M 250 296 C 400 262, 560 262, 710 296" class="redge" marker-end="url(#mc-arw)"/>
    <text x="480" y="348" class="cap" text-anchor="middle">the fresh value comes from the other cache, not memory</text>
  </g>

  <g data-key="mesi">
    <text x="40" y="480" class="cap">Modified: the line was changed, memory does not have the change yet</text>
    <text x="40" y="502" class="cap">Exclusive: matches memory, and nobody else has it</text>
    <text x="40" y="524" class="cap">Shared: matches memory, the neighbors have copies</text>
    <text x="40" y="546" class="cap">Invalid: the copy is not valid, a read will miss</text>
  </g>

  <g data-key="note" data-only="1">
    <text x="40" y="576" class="cap">every write to a shared variable kills the neighbors’ copies: the price of shared mutable state</text>
  </g>

  <text x="40" y="602" class="legend">blue: structure · yellow: shared state · green: the line is ours · red: invalid</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="cores bus ram" data-focus="cores">
      <div class="step-kicker">Step 1 · the setup</div>
      <h4>Two cores, two caches, one memory</h4>
      <p>
        Memory holds the variable <code>counter</code>. Each core has its own cache: physically it is a separate memory inside the core itself, and the second core does not look into it.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1E" data-focus="c1E">
      <div class="step-kicker">Step 2 · the first read</div>
      <h4>Exclusive: only I have a copy</h4>
      <p>
        Core 1 has read <code>counter</code>: the line arrived in its cache and is tagged <em>Exclusive</em>. The value matches memory, and no neighbor has a copy. This is the most convenient state: you can write to such a line without asking anyone.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1S c2S" data-focus="c2S">
      <div class="step-kicker">Step 3 · the second read</div>
      <h4>Shared: now there are two copies</h4>
      <p>
        Now core 2 reads the same variable. Both lines become <em>Shared</em>: the values match each other and memory. As long as everyone only reads, it is all free: any number of cores can read shared data at the same time.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1M c2I" data-focus="c1M">
      <div class="step-kicker">Step 4 · a write</div>
      <h4>Modified for one, Invalid for all the others</h4>
      <p>
        Core 1 does <code>counter += 1</code>. Before changing the line it must announce this on the bus, and the copy in core 2 is tagged <em>Invalid</em>. Memory still holds zero: the new value lives only in the cache of the first core.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram c1S2 c2S2 traffic" data-focus="traffic">
      <div class="step-kicker">Step 5 · the price of a write</div>
      <h4>The neighbor has to ask</h4>
      <p>
        Core 2 reads <code>counter</code> again and gets a miss, although the line is physically in its cache. The fresh value has to be pulled from the other cache. Both lines go back to <em>Shared</em> until the next write.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram mesi" data-focus="mesi">
      <div class="step-kicker">Step 6 · four tags</div>
      <h4>The whole protocol rests on four line states</h4>
      <p>
        A core looks at the tag of its line and decides whether it can read without asking, write without asking, or has to announce its intention. The rest depends on the particular implementation.
      </p>
    </div>
    <div class="step-panel" data-on="cores bus ram mesi note" data-focus="note">
      <div class="step-kicker">Step 7 · what follows from this</div>
      <h4>A shared variable costs more than it seems</h4>
      <p>
        If two threads take turns writing to one counter, the line travels back and forth between the caches on every operation. And it is not the variable that is kept consistent but the whole line: two independent variables that happen to land in the same 64 bytes will get in each other’s way just like one shared variable.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout-red">
  <strong>A caveat:</strong> all the other numbers in the article are measured, and this part is the only one without measurements of its own. The machine used for the article has one core, and a line bouncing between caches cannot be shown on one core. The diagram here describes the protocol, not the result of an experiment.
</div>

<div class="callout-blue">
  <strong>Where “int is atomic” comes from.</strong> People often say that on x86 a write of an <code>int</code> is atomic, and anything larger is not. The point is that the processor transfers a limited number of bytes in one exchange, and if a value fits entirely in one exchange and does not cross a line boundary, the neighbors will see it either old or new, but never half-updated. This is a property of a single write to memory, and it says nothing about <code>counter += 1</code>, where there are two writes with a read in between.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> each core has its own cache, and the cores keep these copies consistent with each other. Shared data can be read as much as you like for free; every write to shared data turns into a message to everyone else.
</div>

---

## Part 7. Who hands out the processor: processes, threads, virtual memory

<p>
  So far we have talked as if your program were alone on the machine. In fact there are hundreds of them. Someone has to hand out cores to them, make sure they do not get into each other’s memory, and keep one program from bringing down the whole system. This is the job of the operating system, covered in detail in <a href="article.html?slug=operating-system">“Why we need an operating system”</a>; here we need three of its concepts.
</p>

<p>
  A <strong>process</strong> is a running program with everything it has been given: its own address space, open files, permissions. A <strong>thread</strong> is a separate line of execution inside a process: it has its own registers and its own stack, while the heap, the code, and the files are shared with the other threads of the same process. That is why threads are cheaper than processes: creating and finishing a thread on this machine costs 35.5 µs, and starting a new Python interpreter costs 11.3 ms, three hundred times more.
</p>

<p>
  <strong>Virtual memory</strong> works like a promise that the operating system makes to every process: “here are addresses from zero up to a huge number, use them as you like”. The addresses are not real. Every access to an address is translated into a real, physical address by a block inside the processor called the <strong>MMU</strong>. It uses a table that the system has set up for this process. Translation works in chunks of 4096 bytes, called pages.
</p>

<div class="callout-blue">
  <strong>Three things this gives us.</strong> First, a program can be given more addresses than there is physical memory: <code>mmap</code> of a gigabyte takes 6.2 microseconds and does not spend a single byte until you write there. Second, processes are isolated: the same address in two processes leads to different physical pages, so there is simply no way to reach into someone else’s memory. Third, different regions can have different permissions: code can be executed but not changed, and all processes see the same single copy of <code>libc</code>.
</div>

<div class="stage" id="stageOS" tabindex="0">
  <div class="stage-figure">
<svg id="os" viewBox="0 0 960 686" role="img" aria-label="The address space of a process, threads, the MMU, pages of physical memory, and the scheduler">
  <style>
    #os { font-family: Helvetica, Arial, sans-serif; }
    #os .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #os .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #os .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #os .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #os .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #os .lbl { font-size: 17px; fill: #111111; }
    #os .seg { font-size: 13px; fill: #111111; }
    #os .cap { font-size: 13px; fill: #5E5850; }
    #os .cap12 { font-size: 12px; fill: #5E5850; }
    #os .in12 { font-size: 12px; fill: #111111; }
    #os .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #os .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="os-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="space">
    <text x="150" y="84" class="lbl" text-anchor="middle">Address space</text>
    <rect x="40" y="96" width="220" height="460" rx="10" class="frame"/>
    <rect x="54" y="112" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="142" class="seg" text-anchor="middle">stack of thread 1</text>
    <rect x="54" y="168" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="198" class="seg" text-anchor="middle">stack of thread 2</text>
    <rect x="54" y="224" width="192" height="34" rx="5" class="bn"/>
    <text x="150" y="246" class="seg" text-anchor="middle">free</text>
    <rect x="54" y="264" width="192" height="46" rx="5" class="bx"/>
    <text x="150" y="292" class="seg" text-anchor="middle">files and libraries</text>
    <rect x="54" y="316" width="192" height="34" rx="5" class="bn"/>
    <text x="150" y="338" class="seg" text-anchor="middle">free</text>
    <rect x="54" y="356" width="192" height="60" rx="5" class="bx"/>
    <text x="150" y="391" class="seg" text-anchor="middle">heap: Python objects</text>
    <rect x="54" y="422" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="452" class="seg" text-anchor="middle">global data</text>
    <rect x="54" y="478" width="192" height="50" rx="5" class="bx"/>
    <text x="150" y="508" class="seg" text-anchor="middle">program code</text>
    <text x="40" y="576" class="cap">the addresses here are virtual: from zero up to huge numbers, whatever the size of RAM</text>
  </g>

  <g data-key="threads">
    <rect x="290" y="112" width="250" height="106" rx="8" class="by"/>
    <text x="415" y="138" class="lbl" text-anchor="middle">Thread</text>
    <text x="302" y="164" class="in12">own registers: RIP, RSP, RAX…</text>
    <text x="302" y="186" class="in12">own stack: its own 8 MB</text>
    <text x="302" y="208" class="in12">the rest is shared in the process</text>
  </g>

  <g data-key="mmu">
    <line x1="262" y1="300" x2="286" y2="300" class="edge" marker-end="url(#os-arw)"/>
    <rect x="290" y="250" width="250" height="100" rx="8" class="by"/>
    <text x="415" y="282" class="lbl" text-anchor="middle">MMU</text>
    <text x="415" y="308" class="in12" text-anchor="middle">translates a virtual address</text>
    <text x="415" y="328" class="in12" text-anchor="middle">to a physical one, by 4 KiB pages</text>
  </g>

  <g data-key="phys">
    <line x1="544" y1="300" x2="612" y2="300" class="edge" marker-end="url(#os-arw)"/>
    <text x="768" y="84" class="lbl" text-anchor="middle">Physical memory</text>
    <rect x="616" y="96" width="304" height="460" rx="10" class="bx"/>
    <rect x="634" y="116" width="132" height="44" rx="5" class="bx"/>
    <text x="700" y="143" class="in12" text-anchor="middle">our process</text>
    <rect x="778" y="116" width="132" height="44" rx="5" class="bn"/>
    <text x="844" y="143" class="in12" text-anchor="middle">free</text>
    <rect x="634" y="172" width="132" height="44" rx="5" class="bg"/>
    <text x="700" y="199" class="in12" text-anchor="middle">other process</text>
    <rect x="778" y="172" width="132" height="44" rx="5" class="bx"/>
    <text x="844" y="199" class="in12" text-anchor="middle">our process</text>
    <rect x="634" y="228" width="132" height="44" rx="5" class="bn"/>
    <text x="700" y="255" class="in12" text-anchor="middle">free</text>
    <rect x="778" y="228" width="132" height="44" rx="5" class="bg"/>
    <text x="844" y="255" class="in12" text-anchor="middle">other process</text>
    <rect x="634" y="284" width="132" height="44" rx="5" class="bx"/>
    <text x="700" y="311" class="in12" text-anchor="middle">our process</text>
    <rect x="778" y="284" width="132" height="44" rx="5" class="bn"/>
    <text x="844" y="311" class="in12" text-anchor="middle">free</text>
    <rect x="634" y="340" width="132" height="44" rx="5" class="bg"/>
    <text x="700" y="367" class="in12" text-anchor="middle">other process</text>
    <rect x="778" y="340" width="132" height="44" rx="5" class="bx"/>
    <text x="844" y="367" class="in12" text-anchor="middle">our process</text>
    <text x="634" y="412" class="cap12">4 KiB pages, placed anywhere</text>
    <rect x="634" y="430" width="276" height="50" rx="6" class="bn"/>
    <text x="772" y="460" class="seg" text-anchor="middle">swap file on disk</text>
  </g>

  <g data-key="iso" data-only="1">
    <text x="40" y="600" class="cap">the same address in another process leads to a different physical page: this is isolation</text>
  </g>

  <g data-key="sched">
    <rect x="290" y="390" width="250" height="110" rx="8" class="bx"/>
    <text x="415" y="422" class="lbl" text-anchor="middle">Scheduler</text>
    <text x="415" y="448" class="in12" text-anchor="middle">hands out the core in time slices</text>
    <text x="415" y="470" class="in12" text-anchor="middle">a thread waiting for input</text>
    <text x="415" y="490" class="in12" text-anchor="middle">gives way at once</text>
  </g>

  <g data-key="nums" data-only="1">
    <text x="40" y="626" class="cap">allocating 1 GiB costs 6.2 µs and uses no memory: a page appears on first touch</text>
    <text x="40" y="648" class="cap">first touch of a page 18.6 µs, repeated write 0.25 µs; round trip between processes 3.48 µs</text>
  </g>

  <text x="40" y="674" class="legend">blue: our process and its structure · yellow: kernel mechanisms · green: another process</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="space" data-focus="space">
      <div class="step-kicker">Step 1 · what the program sees</div>
      <h4>Its own address space, sorted into shelves</h4>
      <p>
        At the bottom is the program code, which does not change. Above it are the global data and the heap: all Python objects live there. Higher still are the mapped files and libraries. At the top are the stacks. There is a lot of empty space between them, but empty addresses cost nothing.
      </p>
    </div>
    <div class="step-panel" data-on="space threads" data-focus="threads">
      <div class="step-kicker">Step 2 · threads</div>
      <h4>A thread has its own registers and stack, the rest is shared</h4>
      <p>
        A second thread adds one rectangle to the picture (its own stack) and a set of register values. The heap is shared, so threads see the same objects; this is also where all data races come from.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu" data-focus="mmu">
      <div class="step-kicker">Step 3 · address translation</div>
      <h4>A translator stands between the program and memory</h4>
      <p>
        Any address you meet in a machine instruction is virtual. The MMU translates it into a physical one using the page table. This operation is so frequent that it has its own small cache right inside the core.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys" data-focus="phys">
      <div class="step-kicker">Step 4 · how it is really laid out</div>
      <h4>Contiguous in the program, scattered in the hardware</h4>
      <p>
        The heap looks like one solid piece in the address space, but physically it is assembled from 4 KiB pages that lie anywhere, mixed with pages of other processes. Some of the pages may not be in memory at all: they have gone to the swap file.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys iso" data-focus="iso">
      <div class="step-kicker">Step 5 · isolation</div>
      <h4>You cannot reach another process’s memory, however hard you try</h4>
      <p>
        Each process has its own page table. The same virtual address in two processes points to two different places in physical memory. That is why a bug in your program brings down your program and not the whole machine.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys sched" data-focus="sched">
      <div class="step-kicker">Step 6 · who computes when</div>
      <h4>The scheduler hands out the core in time slices</h4>
      <p>
        There are more threads and processes than cores, so each gets the core for a short stretch of time and then gives way. A thread that is waiting for the disk or the network gives up the core at once: it can wait without occupying the processor.
      </p>
    </div>
    <div class="step-panel" data-on="space threads mmu phys sched nums" data-focus="nums">
      <div class="step-kicker">Step 7 · what it costs</div>
      <h4>Cheap to order, expensive to touch</h4>
      <p>
        Asking the system for a gigabyte of addresses costs 6.2 µs, and no physical memory is used at all. But the first access to each new page costs 18.6 µs against 0.25 µs for a repeated write: at that moment the system picks a real page and updates the table. Passing a message between two processes takes 3.48 µs per round trip.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

<div class="callout-yellow">
  <strong>Be careful with the absolute numbers:</strong> the article was prepared on a virtual machine, and page faults under virtualization are noticeably more expensive than on bare hardware. The ratio “first touch versus repeated” will be just as striking everywhere, but the 18.6 µs itself will be several times smaller on an ordinary laptop.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a process is a program together with the set of resources it has been given, first of all its own map of addresses. The memory a program sees is handed out by the system as you use it.
</div>

---

## Part 8. Where Python is in all this

<p>
  Let us put everything together and walk the path from the command <code>python main.py</code> to processor cycles, now that we know what happens on each floor.
</p>

<p>
  First the operating system starts a process: a new address space, loading the interpreter and its libraries. On this machine an empty run of <code>python3 -c pass</code> costs 11.3 ms against 0.8 ms for running <code>/bin/true</code>, and by the time your first line is reached, 70 modules are already loaded. How the interpreter itself is installed and where <code>PATH</code> comes from is covered in <a href="article.html?slug=ustanovka-python">“Installing the interpreter”</a>, and virtual environments are covered in <a href="article.html?slug=cmd-line-venv">the article on the command line</a>.
</p>

<p>
  Then your file is compiled to bytecode, and the <code>_PyEval_EvalFrameDefault</code> loop goes through the opcodes. Each opcode unfolds into dozens of machine instructions, which the processor executes by the rules of Parts 2–5.
</p>

### Why an opcode costs seven cycles

<p>
  Take <code>BINARY_OP</code> on the line <code>total += x</code>. Even when both terms are ordinary integers, the interpreter has to: check that they really are integers and not something with its own <code>__add__</code>; add them; <strong>create a new object</strong> for the result, because numbers in Python are immutable; decrease the reference count of the old value of <code>total</code> and free the object if the count has reached zero; increase the counts of the operands. This is where the measured 17.02 ns for the four opcodes of addition come from, against 6.32 ns for the three opcodes of the empty loop.
</p>

<p>
  Since version 3.11 the interpreter tries to fight this: it looks at which types actually occur and <strong>rewrites its own bytecode</strong> for them. To see it, just disassemble the function after a few calls:
</p>

<pre><code>&gt;&gt;&gt; dis.dis(total_of, adaptive=True)
        &gt;&gt;   10 FOR_ITER_LIST            7 (to 28)
             14 STORE_FAST__LOAD_FAST     2 (x)
             16 LOAD_FAST__LOAD_FAST      1 (total)
             18 LOAD_FAST                 2 (x)
             20 BINARY_OP_ADD_INT        13 (+=)</code></pre>

<p>
  <code>FOR_ITER</code> has become <code>FOR_ITER_LIST</code>, a version that knows it is iterating over a list. <code>BINARY_OP</code> has become <code>BINARY_OP_ADD_INT</code>, an addition that no longer checks types in the general way. Two pairs of neighboring opcodes have merged into superinstructions to save on dispatch. This is the same trick as branch prediction from Part 3, only one floor higher: a guess that things will go on as before.
</p>

<div class="stage" id="stagePy" tabindex="0">
  <div class="stage-figure">
<svg id="py" viewBox="0 0 960 654" role="img" aria-label="The path from the main.py file to machine instructions, the object heap, bytecode specialization, and the work of the global interpreter lock">
  <style>
    #py { font-family: Helvetica, Arial, sans-serif; }
    #py .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #py .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #py .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #py .bn  { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.3; }
    #py .lbl { font-size: 16px; fill: #111111; }
    #py .mono{ font-size: 12px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #py .cap { font-size: 13px; fill: #5E5850; }
    #py .cap12 { font-size: 12px; fill: #5E5850; }
    #py .in12 { font-size: 12px; fill: #111111; }
    #py .edge{ stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #py .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="py-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="f12">
    <rect x="20" y="90" width="160" height="70" rx="8" class="bx"/>
    <text x="100" y="130" class="lbl" text-anchor="middle">main.py</text>
    <text x="100" y="180" class="cap12" text-anchor="middle">text on disk</text>
    <line x1="182" y1="125" x2="206" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="210" y="90" width="160" height="70" rx="8" class="bx"/>
    <text x="290" y="122" class="lbl" text-anchor="middle">process:</text>
    <text x="290" y="144" class="in12" text-anchor="middle">interpreter</text>
    <text x="290" y="180" class="cap12" text-anchor="middle">start: 11.3 ms</text>
    <text x="290" y="198" class="cap12" text-anchor="middle">70 modules before line one</text>
  </g>

  <g data-key="fbc">
    <line x1="372" y1="125" x2="396" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="400" y="90" width="160" height="70" rx="8" class="by"/>
    <text x="480" y="130" class="lbl" text-anchor="middle">bytecode</text>
    <text x="480" y="180" class="cap12" text-anchor="middle">7 opcodes per iteration</text>
  </g>

  <g data-key="fev">
    <line x1="562" y1="125" x2="586" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="590" y="90" width="160" height="70" rx="8" class="by"/>
    <text x="670" y="122" class="lbl" text-anchor="middle">eval loop</text>
    <text x="670" y="144" class="in12" text-anchor="middle">switch, 140 opcodes</text>
    <text x="670" y="180" class="cap12" text-anchor="middle">56 311 bytes of code</text>
  </g>

  <g data-key="fmc">
    <line x1="752" y1="125" x2="776" y2="125" class="edge" marker-end="url(#py-arw)"/>
    <rect x="780" y="90" width="160" height="70" rx="8" class="bg"/>
    <text x="860" y="122" class="lbl" text-anchor="middle">machine</text>
    <text x="860" y="144" class="lbl" text-anchor="middle">instructions</text>
    <text x="860" y="180" class="cap12" text-anchor="middle">49 cycles per iteration</text>
  </g>

  <g data-key="heap">
    <rect x="20" y="232" width="430" height="140" rx="8" class="bx"/>
    <text x="235" y="260" class="lbl" text-anchor="middle">Heap: objects</text>
    <rect x="40" y="276" width="120" height="44" rx="5" class="bn"/>
    <text x="100" y="303" class="mono" text-anchor="middle">int · 28 B</text>
    <rect x="175" y="276" width="120" height="44" rx="5" class="bn"/>
    <text x="235" y="303" class="mono" text-anchor="middle">int · 28 B</text>
    <rect x="310" y="276" width="120" height="44" rx="5" class="bn"/>
    <text x="370" y="303" class="mono" text-anchor="middle">int · 28 B</text>
    <text x="40" y="348" class="cap12">every += creates a new object and updates reference counts</text>
  </g>

  <g data-key="spec">
    <rect x="490" y="232" width="450" height="140" rx="8" class="by"/>
    <text x="715" y="260" class="lbl" text-anchor="middle">Bytecode specialization</text>
    <text x="502" y="288" class="mono">BINARY_OP     → BINARY_OP_ADD_INT</text>
    <text x="502" y="312" class="mono">FOR_ITER      → FOR_ITER_LIST</text>
    <text x="502" y="336" class="mono">LOAD_FAST ×2  → LOAD_FAST__LOAD_FAST</text>
    <text x="502" y="360" class="cap12">the interpreter rewrites itself for your types</text>
  </g>

  <g data-key="gil">
    <rect x="20" y="402" width="920" height="150" rx="8" class="bx"/>
    <text x="480" y="430" class="lbl" text-anchor="middle">Global interpreter lock</text>
    <text x="30" y="472" class="cap">thread A</text>
    <rect x="180" y="452" width="120" height="26" rx="4" fill="#C29E08"/>
    <rect x="420" y="452" width="120" height="26" rx="4" fill="#C29E08"/>
    <rect x="660" y="452" width="120" height="26" rx="4" fill="#C29E08"/>
    <text x="30" y="512" class="cap">thread B</text>
    <rect x="300" y="492" width="120" height="26" rx="4" fill="#3576C0"/>
    <rect x="540" y="492" width="120" height="26" rx="4" fill="#3576C0"/>
    <rect x="780" y="492" width="120" height="26" rx="4" fill="#3576C0"/>
    <text x="180" y="540" class="cap12">exactly one thread runs bytecode at a time; the owner changes at most once every 5 ms</text>
  </g>

  <g data-key="gilnum" data-only="1">
    <text x="20" y="582" class="cap">a thread wakes up in 0.105 ms with no load and in 5.148 ms next to a busy Python thread</text>
    <text x="20" y="604" class="cap">the same load inside NumPy: 0.085 ms, the library releases the lock while computing</text>
  </g>

  <text x="20" y="634" class="legend">blue: data and structure · yellow: the interpreter at work · green: what the processor really runs</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="f12" data-focus="f12">
      <div class="step-kicker">Step 1 · launch</div>
      <h4>First the system starts the interpreter, not your program</h4>
      <p>
        <code>python main.py</code> asks the operating system to create a process with the program <code>python</code>. To the system your file is just an argument. It takes 11.3 ms for this process to appear and load its 70 modules, and only then is your first line read.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc" data-focus="fbc">
      <div class="step-kicker">Step 2 · compilation</div>
      <h4>Text turns into bytecode</h4>
      <p>
        Compilation is fast and happens once: for imported modules the result is also cached in <code>__pycache__</code>. Bytecode is a convenient way to write down your program, but the processor does not understand it.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev" data-focus="fev">
      <div class="step-kicker">Step 3 · executing the bytecode</div>
      <h4>From here on one big C loop does everything</h4>
      <p>
        Take an opcode, jump to the handler, run it, return. Seventy million rounds for our loop. And each round ends with the unpredictable jump <code>jmp *%rax</code>, the one that forces the pipeline to be emptied.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc" data-focus="fmc">
      <div class="step-kicker">Step 4 · the bottom of the ladder</div>
      <h4>The processor knows nothing about Python or opcodes</h4>
      <p>
        It sees only the machine instructions of the interpreter and handles them exactly as described in Parts 2–4: pipeline, prediction, cache. The 49 cycles per iteration go to the work it was given.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap" data-focus="heap">
      <div class="step-kicker">Step 5 · where the memory accesses come from</div>
      <h4>Every addition creates a new object</h4>
      <p>
        Numbers in Python are immutable, so <code>total += x</code> does not change the number in place but creates a new one of 28 bytes and updates the reference counts of the old one. The allocator, the counts, and following pointers make up those 35.7 cycles from Part 1.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap spec" data-focus="spec">
      <div class="step-kicker">Step 6 · how the interpreter fights back</div>
      <h4>It rewrites its bytecode for your types</h4>
      <p>
        When it sees that <code>BINARY_OP</code> keeps receiving integers, CPython replaces the opcode with a specialized one and glues neighboring opcodes into superinstructions. If the types suddenly change, the specialization is rolled back.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap spec gil" data-focus="gil">
      <div class="step-kicker">Step 7 · why threads do not add up</div>
      <h4>One thread executes bytecode at a time</h4>
      <p>
        The reference counts of objects are shared by the whole process, and protecting each one separately is too expensive. So CPython has one big lock for the whole interpreter: only one thread can own it, and it gives it up no more often than once every 5 milliseconds.
      </p>
    </div>
    <div class="step-panel" data-on="f12 fbc fev fmc heap spec gil gilnum" data-focus="gilnum">
      <div class="step-kicker">Step 8 · it can be measured</div>
      <h4>5 milliseconds of waiting instead of 0.1</h4>
      <p>
        A thread that simply wakes up every millisecond takes 0.105 ms to wake up when there is no load. If you run an ordinary number-crunching Python loop next to it, the median becomes 5.148 ms: it waits for its neighbor to give up the lock. If the same work is given to NumPy, the delay drops to 0.085 ms, because the library releases the lock while it computes.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use ← → to navigate.</p>

### What the lock does not promise

<p>
  From “one thread executes bytecode at a time” people often conclude that operations on shared data in Python are safe. They are not, and this is easy to check. Two versions of the same increment of a shared counter, four threads of 200 000 iterations each, the expected result is 800 000:
</p>

<pre><code>counter += 1                 → 800000, 800000, 800000
counter = counter + one()    → 379396, 587232, 467268</code></pre>

<p>
  The second version loses from a quarter to a half of the increments. The difference between the lines is where the interpreter allows itself to pass the lock to another thread: it checks this on the backward jump of a loop and on entering a function. In the first line there was no such point between reading <code>counter</code> and writing the result. In the second, the call <code>one()</code> creates one, and another thread has time to read the same old value.
</p>

<div class="callout-red">
  <strong>Do not rely on the first line.</strong> The language does not guarantee that <code>counter += 1</code> will not lose increments: it did not lose any here only because of how this particular version of CPython works inside. For shared data use a <code>Lock</code> or a queue; it is also the only option that will survive a change of interpreter version.
</div>

### What to do about it in practice

<p>
  The whole article comes down to one small table. To speed up a Python program, reduce the number of rounds of the interpreter loop rather than “optimize the algorithm inside the loop”:
</p>

<table class="shape-table">
  <tr><th>Technique</th><th>What changes below</th><th>Measured effect</th></tr>
  <tr><td>Move the loop from the module into a function</td><td>names are taken from slots, not from a dictionary</td><td>60.98 → 23.34 ns</td></tr>
  <tr><td>Replace the loop with <code>sum()</code></td><td>the loop moves inside C code</td><td>23.34 → 6.01 ns</td></tr>
  <tr><td>Use NumPy</td><td>the numbers sit in a row, vector instructions work</td><td>23.34 → 0.42 ns</td></tr>
  <tr><td>Do not break the traversal order</td><td>cache lines are no longer delivered for nothing</td><td>32.62 → 6.03 ns</td></tr>
  <tr><td>Threads for number crunching</td><td>nothing: there is one lock per process</td><td>no gain</td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> the Python interpreter is a C program that walks through your bytecode. To make a Python program faster, get as much work as possible done in one round of this loop, or move the work out of the loop altogether.
</div>

---

## Part 9. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>Two translators stand between the line and the processor.</strong> The Python compiler turns text into bytecode, and the interpreter, an ordinary C program, executes the bytecode. The processor knows about neither of them.</li>
  <li><strong>The processor repeats the same round.</strong> Take the instruction at the address in the counter, decode it, execute it, write the result, move the counter. Everything else is built on top of this round.</li>
  <li><strong>A pipeline raises throughput, not the speed of a single instruction.</strong> One instruction still takes several cycles, but dozens of them are in progress at once. That is why an unpredictable jump costs about 17 cycles: the pipeline has to be emptied.</li>
  <li><strong>Parallelism inside one core is found automatically.</strong> Several execution units, out-of-order execution, vector instructions. But it can be found only where instructions do not depend on each other.</li>
  <li><strong>The processor mostly waits for memory.</strong> 3.7 cycles to L1 and 318 cycles to main memory. Data is exchanged in lines of 64 bytes, so the order in which you walk through data affects the time more than the number of operations.</li>
  <li><strong>Shared mutable data is expensive.</strong> All cores can read the same thing at once for free; every write is announced to the neighbors and kills their copies.</li>
  <li><strong>The memory a program sees is virtual.</strong> The MMU translates addresses in pages of 4 KiB. This is where process isolation comes from, and it is also why ordering a gigabyte is cheap and touching it is expensive.</li>
  <li><strong>In Python the bookkeeping is expensive, not the arithmetic.</strong> Type checks, a new object for every result, reference counts, following pointers. Hence 49 cycles per iteration instead of 2.4.</li>
  <li><strong>To speed up a program, reduce the number of rounds of the interpreter loop.</strong> A function instead of a module, a built-in operation instead of a loop, an array instead of a list of objects. Threads do not help with number crunching: one thread executes bytecode at a time.</li>
</ol>

<p>
  If you remember one picture from this article, let it be the ladder. At the top is the line you wrote. Below it is the bytecode, below that the C loop, below that machine instructions, below them clock cycles and memory accesses. Each floor knows nothing about the one above it. When a program is “slow for some reason”, the answer is almost always on a different floor from the one where you wrote it, and now you know which one to go down to.
</p>

<p class="tiny">
  All the numbers in the article were measured on one machine: a virtual server with one Intel Xeon core at 2.1 GHz, Linux 6.18, CPython 3.12.3, gcc 13.3.0, NumPy 2.4.4; L1d 48 KiB, L2 2 MiB, cache line 64 bytes, page 4096 bytes. Times are the best of three to seven runs, and cycles are converted from nanoseconds at 2.1 GHz. The machine code fragments were obtained with <code>objdump</code> from binaries built here and from <code>libpython3.12.so</code>. Part 6 is the only one without measurements of its own: a cache line bouncing between cores cannot be shown on a single-core machine. On other hardware the absolute values will differ, the ratios will be close.
</p>
