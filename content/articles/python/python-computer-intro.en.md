

<p class="lead">
  A computer is simpler than it looks. It is a few parts connected by wires, plus one processor that endlessly repeats the same thing: it takes the next instruction, executes it, and moves on to the one after.
</p>

<p>
  This is the introduction to a series about Python. Before learning how lists, loops, and functions work, it helps to know where all of it ends up: in hardware that knows nothing about Python or lists. You need no background: we start from the very beginning and use plain words throughout.
</p>

<p>
  Each topic here is covered briefly, to give you the overall picture. If you want to go deeper, each one has its own detailed article, linked right in the text.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>Input</span> <strong>Nothing required</strong>
    <p>It is enough to be able to turn on a computer and start a program.</p>
  </div>
  <div class="contract-card">
    <span>Running example</span> <strong>A three-line program</strong>
    <p>We add 2 and 5, multiply by 10, and show the result.</p>
  </div>
  <div class="contract-card">
    <span>Output</span> <strong>Explain it in your own words</strong>
    <p>What happened between launching the file and seeing a number on the screen.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Color key for this article">
  <span><i style="background:#3576C0"></i>memory and data</span> <span><i style="background:#C29E08"></i>the processor and its work</span> <span><i style="background:#73B222"></i>the result and the outside world</span> <span><i style="background:#C30B0A"></i>waiting and losses</span>
</div>

<div class="callout-blue">
  <strong>How to use the interactive scenes:</strong> press “Next” and look only at the bright part of the diagram. The picture itself is not redrawn, only the highlighted spot changes. The arrow keys work too if you click the diagram.
</div>

<h2 id="part-1">Part 1. What parts a computer is made of</h2>

<p>
  There are not many different things inside the case. There is the <strong>processor</strong>: the only part that can compute. There is <strong>main memory</strong>, or RAM: it is fast, but it loses everything when the power goes off. There is the <strong>disk</strong>, a hard drive or a solid-state drive: it is slower, but it remembers without electricity. And there are <strong>input/output devices</strong>: the keyboard, mouse, screen, speakers, and network card.
</p>

<p>
  All of this is connected by the <strong>bus</strong>, a shared set of wires over which the parts pass addresses and data to each other. That is why a computer can be assembled from different parts: as long as they can talk over the bus, they do not care who is on the other end.
</p>

<div class="stage" id="stageParts" tabindex="0">
  <div class="stage-figure">
<svg id="cm" viewBox="0 0 960 520" role="img" aria-label="Parts of a computer: processor, main memory, disk, input and output devices, connected by a shared bus">
  <style>
    #cm { font-family: Helvetica, Arial, sans-serif; }
    #cm .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #cm .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #cm .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #cm .bus { fill: #ECE9E0; stroke: #5E5850; stroke-width: 1.5; }
    #cm .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #cm .sub { font-size: 14px; fill: #111111; }
    #cm .cap { font-size: 13px; fill: #5E5850; }
    #cm .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #cm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="cpu">
    <rect x="380" y="110" width="200" height="110" rx="10" class="by"/>
    <text x="480" y="148" class="lbl" text-anchor="middle">Processor</text>
    <text x="480" y="174" class="sub" text-anchor="middle">CPU</text>
    <text x="480" y="200" class="cap" text-anchor="middle">the only one that computes</text>
  </g>
  <g data-key="ram">
    <rect x="90" y="110" width="200" height="110" rx="10" class="bx"/>
    <text x="190" y="148" class="lbl" text-anchor="middle">Main</text>
    <text x="190" y="172" class="lbl" text-anchor="middle">memory</text>
    <text x="190" y="200" class="cap" text-anchor="middle">remembers while powered</text>
  </g>
  <g data-key="disk">
    <rect x="670" y="110" width="200" height="110" rx="10" class="bx"/>
    <text x="770" y="148" class="lbl" text-anchor="middle">Disk</text>
    <text x="770" y="174" class="sub" text-anchor="middle">HDD or SSD</text>
    <text x="770" y="200" class="cap" text-anchor="middle">always remembers</text>
  </g>
  <g data-key="bus">
    <line x1="190" y1="220" x2="190" y2="258" class="edge"/>
    <line x1="480" y1="220" x2="480" y2="258" class="edge"/>
    <line x1="770" y1="220" x2="770" y2="258" class="edge"/>
    <rect x="90" y="258" width="780" height="18" rx="6" class="bus"/>
    <line x1="250" y1="276" x2="250" y2="320" class="edge"/>
    <line x1="710" y1="276" x2="710" y2="320" class="edge"/>
    <text x="480" y="302" class="cap" text-anchor="middle">bus: shared wires for everyone</text>
  </g>
  <g data-key="io">
    <rect x="140" y="320" width="220" height="96" rx="10" class="bg"/>
    <text x="250" y="356" class="lbl" text-anchor="middle">Input</text>
    <text x="250" y="384" class="cap" text-anchor="middle">keyboard, mouse, microphone</text>
    <rect x="600" y="320" width="220" height="96" rx="10" class="bg"/>
    <text x="710" y="356" class="lbl" text-anchor="middle">Output</text>
    <text x="710" y="384" class="cap" text-anchor="middle">screen, sound, printer</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="90" y="456" class="cap">data keeps moving in a circle: from disk to memory, from memory to the processor, from the processor to the screen</text>
  </g>
  <text x="90" y="496" class="legend">blue: memory and data · yellow: processor · green: link to the outside world</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cpu" data-focus="cpu">
      <div class="step-kicker">Step 1 · the one in charge</div>
      <h4>The processor is the only part that does anything</h4>
      <p>
        It can add, compare, and move numbers from place to place. Everything that happens in a computer happens because the processor executed another instruction. It cannot store much data, and for that it needs memory.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram" data-focus="ram">
      <div class="step-kicker">Step 2 · the desk</div>
      <h4>Main memory holds what is being worked on right now</h4>
      <p>
        It is fast and large: gigabytes. But when the power goes off, it empties completely. It is like a desk: handy while you are sitting at it.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk" data-focus="disk">
      <div class="step-kicker">Step 3 · the warehouse</div>
      <h4>The disk remembers even when switched off</h4>
      <p>
        Files, programs, photos, the operating system itself: all of it is on the disk. It is noticeably slower than main memory, but it loses nothing. If main memory is like a desk, the disk is like a warehouse.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk io" data-focus="io">
      <div class="step-kicker">Step 4 · doors to the outside</div>
      <h4>The computer talks to the world through input/output devices</h4>
      <p>
        What you pressed and said comes in on one side. What you see and hear goes out on the other. For the processor both are just numbers that arrive and leave.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk io bus" data-focus="bus">
      <div class="step-kicker">Step 5 · wires</div>
      <h4>The bus ties everything together</h4>
      <p>
        Some wires carry the number of the cell you need, others carry the data itself, and a third group carries short signals such as “read” or “ready”. Every part can talk over the bus, so parts can be replaced one at a time.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram disk io bus sum" data-focus="sum">
      <div class="step-kicker">Step 6 · the whole picture</div>
      <h4>Data moves in a circle</h4>
      <p>
        The program is on the disk. To execute it, the computer copies it into main memory. From there the processor takes instructions and data, computes, and sends the result to the screen. The rest of the article goes through this circle in more detail.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a computer has one computing unit, two kinds of memory with different properties, and devices for contact with the outside world, all connected by shared wires. Each part, and why it is built the way it is, is covered in detail in <a href="article.html?slug=computer-architecture">“What parts a computer is made of”</a>.
</div>

<hr>

<h2 id="part-2">Part 2. Why there are several kinds of memory, not one</h2>

<p>
  It would make sense to have one memory: fast, huge, and never losing data. No such memory exists. The faster the memory, the more it costs and the less of it fits near the processor. So memory is built in <strong>steps</strong>: a little very fast memory right by the core and a lot of slow memory further away.
</p>

<p>
  The top step is the <strong>registers</strong>, right inside the processor. There are a few dozen of them, each holds one number, and the processor can work with them instantly. Below them is the <strong>cache</strong>: a small memory, also inside the processor, that holds copies of the pieces of main memory in use right now. Below that is main memory, and at the very bottom is the disk.
</p>

<div class="stage" id="stageSpeed" tabindex="0">
  <div class="stage-figure">
<svg id="sp" viewBox="0 0 960 540" role="img" aria-label="Four steps of memory: registers, cache, main memory, and disk, with speed and size compared">
  <style>
    #sp { font-family: Helvetica, Arial, sans-serif; }
    #sp .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #sp .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #sp .bn { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.4; }
    #sp .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #sp .sub { font-size: 13px; fill: #5E5850; }
    #sp .right { font-size: 14px; fill: #111111; }
    #sp .cap { font-size: 13px; fill: #5E5850; }
    #sp .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="regs">
    <rect x="60" y="84" width="430" height="64" rx="9" class="by"/>
    <text x="76" y="112" class="lbl">Registers</text>
    <text x="76" y="134" class="sub">inside the processor, a few dozen numbers</text>
    <text x="530" y="124" class="right">instantly</text>
  </g>
  <g data-key="cache">
    <rect x="60" y="164" width="430" height="64" rx="9" class="by"/>
    <text x="76" y="192" class="lbl">Cache</text>
    <text x="76" y="214" class="sub">a copy of what is in use right now</text>
    <text x="530" y="204" class="right">very fast</text>
  </g>
  <g data-key="ram">
    <rect x="60" y="244" width="430" height="64" rx="9" class="bx"/>
    <text x="76" y="272" class="lbl">Main memory</text>
    <text x="76" y="294" class="sub">gigabytes; wiped when the power goes off</text>
    <text x="530" y="284" class="right">hundreds of times slower than registers</text>
  </g>
  <g data-key="disk">
    <rect x="60" y="324" width="430" height="64" rx="9" class="bx"/>
    <text x="76" y="352" class="lbl">Disk</text>
    <text x="76" y="374" class="sub">terabytes; remembers without power</text>
    <text x="530" y="364" class="right">thousands of times slower still</text>
  </g>
  <g data-key="analogy" data-only="1">
    <rect x="60" y="410" width="840" height="60" rx="9" class="bn"/>
    <text x="76" y="436" class="cap">if one processor step took one second, then an answer from main memory</text>
    <text x="76" y="458" class="cap">would take a few minutes, and data from the disk from a day to several months</text>
  </g>
  <g data-key="moral" data-only="1">
    <text x="60" y="500" class="cap">so a program is first copied whole from disk to memory, and what is needed often is kept in the cache</text>
  </g>
  <text x="60" y="530" class="legend">yellow: memory inside the processor · blue: memory outside it</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="regs" data-focus="regs">
      <div class="step-kicker">Step 1 · the top step</div>
      <h4>Registers: the numbers the processor computes with</h4>
      <p>
        The processor can add only numbers that are in registers. There are few of them by design: the closer memory is to the computing unit, the less of it fits there.
      </p>
    </div>
    <div class="step-panel" data-on="regs ram" data-focus="ram">
      <div class="step-kicker">Step 2 · the desk</div>
      <h4>Main memory is large but far away</h4>
      <p>
        The whole program and all its data fit here. But it is outside the processor, and every access to it means a trip over the bus and a wait for the answer.
      </p>
    </div>
    <div class="step-panel" data-on="regs ram disk" data-focus="disk">
      <div class="step-kicker">Step 3 · the warehouse</div>
      <h4>The disk is huge but very slow</h4>
      <p>
        But only the disk survives a shutdown. Everything you want to keep ends up on the disk sooner or later, and everything you are working with right now is in main memory.
      </p>
    </div>
    <div class="step-panel" data-on="regs cache ram disk" data-focus="cache">
      <div class="step-kicker">Step 4 · a trick in the middle</div>
      <h4>The cache hides the gap between fast and slow</h4>
      <p>
        When the processor asks memory for one number, it gets a whole chunk of neighboring data, and that chunk stays in the cache. Programs usually work with data that sits close together, so the next few accesses are almost free.
      </p>
    </div>
    <div class="step-panel" data-on="regs cache ram disk analogy" data-focus="analogy">
      <div class="step-kicker">Step 5 · scale</div>
      <h4>The gap between the steps is huge</h4>
      <p>
        Let’s stretch time: say one processor step lasts a second. Then an answer from main memory arrives in a few minutes, and from the disk in a day or in months. This is a rough analogy for orders of magnitude, but it shows that most of the time the processor is waiting, not computing.
      </p>
    </div>
    <div class="step-panel" data-on="regs cache ram disk analogy moral" data-focus="moral">
      <div class="step-kicker">Step 6 · what follows from this</div>
      <h4>The whole design exists to wait less</h4>
      <p>
        The program is copied from disk to memory in advance. The pieces of memory that are needed are pulled into the cache. The numbers being computed with are kept in registers. Every step is there so that the processor stands idle less often.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> no memory is both fast and large, so memory is built as a ladder: from tiny and instant to huge and slow. Almost everything that seems complicated in computers was invented to get around this ladder.
</div>

<hr>
<h2 id="part-3">Part 3. How the processor talks to main memory</h2>

<p>
  Main memory is a very long row of numbered cells. The number of a cell is called its <strong>address</strong>. Memory decides nothing by itself: it can only give back what is stored at the address you name, or write there what it was given.
</p>

<p>
  The processor always starts the conversation, and it runs over three groups of wires. On one group the processor names the address. On another the data itself travels. The third carries short signals: “reading”, “writing”, “ready”. A pair of wires is enough for a signal: it can hold four combinations.
</p>

<div class="stage" id="stageBus" tabindex="0">
  <div class="stage-figure">
<svg id="bs" viewBox="0 0 960 526" role="img" aria-label="The processor talking to main memory: address, data, and control wires and four control signals">
  <style>
    #bs { font-family: Helvetica, Arial, sans-serif; }
    #bs .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #bs .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #bs .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #bs .cap { font-size: 13px; fill: #5E5850; }
    #bs .sig { font-size: 14px; fill: #111111; }
    #bs .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #bs .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bs-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="cpu">
    <rect x="60" y="110" width="220" height="150" rx="10" class="by"/>
    <text x="170" y="154" class="lbl" text-anchor="middle">Processor</text>
    <text x="170" y="184" class="cap" text-anchor="middle">wants to get a number</text>
    <text x="170" y="208" class="cap" text-anchor="middle">from memory</text>
  </g>
  <g data-key="ram">
    <rect x="680" y="110" width="220" height="150" rx="10" class="bx"/>
    <text x="790" y="148" class="lbl" text-anchor="middle">Main</text>
    <text x="790" y="172" class="lbl" text-anchor="middle">memory</text>
    <text x="790" y="202" class="cap" text-anchor="middle">billions of cells,</text>
    <text x="790" y="226" class="cap" text-anchor="middle">each with its own number</text>
  </g>
  <g data-key="addr">
    <line x1="285" y1="150" x2="675" y2="150" class="edge" marker-end="url(#bs-arw)"/>
    <text x="480" y="140" class="cap" text-anchor="middle">address: number of the cell needed</text>
  </g>
  <g data-key="ctrl">
    <line x1="285" y1="250" x2="675" y2="250" class="edge" marker-end="url(#bs-arw)"/>
    <text x="480" y="240" class="cap" text-anchor="middle">control: what exactly to do</text>
  </g>
  <g data-key="data">
    <line x1="675" y1="200" x2="285" y2="200" class="edge" marker-end="url(#bs-arw)"/>
    <text x="480" y="190" class="cap" text-anchor="middle">data: what is stored in the cell</text>
  </g>
  <g data-key="signals">
    <text x="60" y="320" class="sig">00: do nothing</text>
    <text x="60" y="348" class="sig">01: read a byte from memory</text>
    <text x="60" y="376" class="sig">10: write a byte to memory</text>
    <text x="60" y="404" class="sig">11: ready, the data can be taken</text>
  </g>
  <g data-key="wait" data-only="1">
    <text x="60" y="440" class="cap">while memory looks for the cell, the processor just waits, and that is what it does most often</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="60" y="470" class="cap">one such conversation lasts hundreds of processor steps, so a cache is kept next to the core</text>
  </g>
  <text x="60" y="506" class="legend">yellow: processor · blue: memory · arrows: bus wires</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cpu ram" data-focus="cpu">
      <div class="step-kicker">Step 1 · two sides of the conversation</div>
      <h4>The processor asks, memory answers</h4>
      <p>
        The processor always takes the initiative. Memory only carries out requests: it starts nothing by itself and does not know what kind of number it stores. To memory these are just numbered bytes.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr" data-focus="addr">
      <div class="step-kicker">Step 2 · address</div>
      <h4>First the processor names the cell number</h4>
      <p>
        It puts the address on the wires. This is like giving the number of a locker at a train station. There is no such thing as “give me the variable x”: there are only numbers.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals" data-focus="signals">
      <div class="step-kicker">Step 3 · command</div>
      <h4>Then it says what to do with that cell</h4>
      <p>
        The combination <code>01</code>, “read”, appears on the control wires. If it were <code>10</code>, memory would write down what is on the data wires. There are four such combinations in all, and memory has no other commands.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals wait" data-focus="wait">
      <div class="step-kicker">Step 4 · pause</div>
      <h4>Memory searches, the processor waits</h4>
      <p>
        Finding the right cell takes time. For us it is a fraction of a microsecond, but in that time the processor could have executed hundreds of instructions. It spends most of its time waiting like this.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals wait data" data-focus="data">
      <div class="step-kicker">Step 5 · answer</div>
      <h4>The number travels back over the data wires</h4>
      <p>
        Memory puts the contents of the cell on the wires and raises the signal <code>11</code>, “ready”. The processor takes the number into a register, and now it can do something with it.
      </p>
    </div>
    <div class="step-panel" data-on="cpu ram addr ctrl signals wait data sum" data-focus="sum">
      <div class="step-kicker">Step 6 · conclusion</div>
      <h4>Every access to memory is expensive</h4>
      <p>
        So memory hands out data in chunks, not one byte at a time: the number you need arrives together with its neighbors. These chunks settle in the cache. One trip pays off over the next several accesses.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> memory has no variable names and no types, only cell numbers and bytes. The whole exchange comes down to three things: name the address, say “read” or “write”, and wait for the answer.
</div>

<hr>

<h2 id="part-4">Part 4. What is inside the processor</h2>

<p>
  From the outside a processor looks like a small flat chip. Inside it has four things, and they are enough to explain all of its work.
</p>

<p>
  <strong>Registers</strong>: a few dozen cells for the numbers being computed with right now. One of them is special: it holds the address of the next instruction and is called the <strong>program counter</strong>. The <strong>ALU</strong>, the arithmetic logic unit, is a built-in calculator: it adds, subtracts, and compares. The <strong>control unit</strong> decodes the next instruction and tells the others what to do. And the <strong>cache</strong> is that same fast copy of pieces of main memory.
</p>

<div class="stage" id="stageInside" tabindex="0">
  <div class="stage-figure">
<svg id="in" viewBox="0 0 960 484" role="img" aria-label="The inside of a processor: registers, ALU, control unit, and cache">
  <style>
    #in { font-family: Helvetica, Arial, sans-serif; }
    #in .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #in .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #in .bn { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.4; }
    #in .frame { fill: none; stroke: #5E5850; stroke-width: 1.5; stroke-dasharray: 8 5; }
    #in .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #in .cap { font-size: 13px; fill: #5E5850; }
    #in .mono { font-size: 14px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; }
    #in .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="regs">
    <rect x="60" y="70" width="840" height="330" rx="12" class="frame"/>
    <text x="66" y="58" class="lbl">Processor</text>
    <rect x="90" y="110" width="280" height="180" rx="9" class="bx"/>
    <text x="230" y="142" class="lbl" text-anchor="middle">Registers</text>
    <rect x="110" y="158" width="240" height="34" rx="5" class="bn"/>
    <text x="122" y="181" class="mono">AX = 7</text>
    <rect x="110" y="202" width="240" height="34" rx="5" class="bn"/>
    <text x="122" y="225" class="mono">BX = 5</text>
    <rect x="110" y="246" width="240" height="34" rx="5" class="bn"/>
    <text x="122" y="269" class="mono">IP = instr. address</text>
  </g>
  <g data-key="alu">
    <rect x="410" y="110" width="220" height="120" rx="9" class="by"/>
    <text x="520" y="150" class="lbl" text-anchor="middle">ALU</text>
    <text x="520" y="180" class="cap" text-anchor="middle">adds, subtracts,</text>
    <text x="520" y="202" class="cap" text-anchor="middle">multiplies, compares</text>
  </g>
  <g data-key="ctl">
    <rect x="410" y="250" width="220" height="110" rx="9" class="by"/>
    <text x="520" y="288" class="lbl" text-anchor="middle">Control</text>
    <text x="520" y="316" class="cap" text-anchor="middle">decodes instructions</text>
    <text x="520" y="338" class="cap" text-anchor="middle">and gives orders</text>
  </g>
  <g data-key="cache">
    <rect x="670" y="110" width="200" height="250" rx="9" class="bx"/>
    <text x="770" y="150" class="lbl" text-anchor="middle">Cache</text>
    <text x="770" y="180" class="cap" text-anchor="middle">copies of pieces</text>
    <text x="770" y="202" class="cap" text-anchor="middle">of main memory</text>
    <text x="770" y="240" class="cap" text-anchor="middle">to make fewer</text>
    <text x="770" y="262" class="cap" text-anchor="middle">trips outside</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="60" y="432" class="cap">registers are like a desk, the ALU like a calculator, control like a conductor, the cache like papers kept at hand</text>
  </g>
  <text x="60" y="464" class="legend">yellow: what computes and gives orders · blue: what stores numbers</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="regs" data-focus="regs">
      <div class="step-kicker">Step 1 · where the numbers are</div>
      <h4>The processor computes only with numbers in registers</h4>
      <p>
        It can add two numbers only if both are in registers. The other parts are there to bring them in and then put them away. The <code>IP</code> register holds the address of the instruction to execute next.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu" data-focus="alu">
      <div class="step-kicker">Step 2 · who computes</div>
      <h4>ALU: the calculator inside the processor</h4>
      <p>
        It is given two numbers from registers and told what to do with them. It puts the result back into a register. Addition takes it almost no time, division takes noticeably longer.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu ctl" data-focus="ctl">
      <div class="step-kicker">Step 3 · who gives orders</div>
      <h4>The control unit decodes instructions</h4>
      <p>
        An instruction arrives from memory as a few bytes. The control unit works out what they mean: which operation it is, where to take the numbers, where to put the result. Then it switches on the parts of the processor that are needed.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu ctl cache" data-focus="cache">
      <div class="step-kicker">Step 4 · who cuts the waiting</div>
      <h4>The cache keeps the most needed things at hand</h4>
      <p>
        If the piece of memory you need is already in the cache, there is no need to go outside. Programs usually keep using the same data, so there are far more hits than misses.
      </p>
    </div>
    <div class="step-panel" data-on="regs alu ctl cache sum" data-focus="sum">
      <div class="step-kicker">Step 5 · four roles</div>
      <h4>You do not need to know anything more</h4>
      <p>
        All of the processor’s work is moving numbers between registers, memory, and the ALU as the control unit directs. In the next part we will see how this adds up to executing a program.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> there are only four roles inside the processor: where the numbers are, who adds them, who gives orders, and who cuts the waiting. Registers, the bus, and machine instructions are covered in detail in <a href="article.html?slug=cpu-what-processor-does">“What a processor does”</a>.
</div>

<hr>
<h2 id="part-5">Part 5. How the processor executes a program</h2>

<p>
  Let’s take a small program with three actions: add 2 and 5, multiply the result by 10, show it on the screen. In memory it is stored as three instructions, each with its own address, let’s say <code>0xF2</code>, <code>0xF3</code>, and <code>0xF4</code>.
</p>

<p>
  The processor does not execute the program all at once. It takes one instruction at a time and spends the same cycle of four steps on each. <strong>Fetch</strong>: get the instruction from memory at the address in the counter. <strong>Decode</strong>: work out what it means. <strong>Execute</strong>: do it. <strong>Write back</strong>: store the result and move the counter to the next instruction. Then it all starts again.
</p>

<div class="stage" id="stageExec" tabindex="0">
  <div class="stage-figure">
<svg id="ex" viewBox="0 0 960 612" role="img" aria-label="Executing a program of three instructions: registers, the program in memory, and the four steps of the cycle: fetch, decode, execute, write back">
  <style>
    #ex { font-family: Helvetica, Arial, sans-serif; }
    #ex .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #ex .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #ex .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #ex .bn { fill: #FFFFFF; stroke: #C9C4B8; stroke-width: 1.4; }
    #ex .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #ex .st { font-size: 16px; fill: #111111; font-weight: 700; }
    #ex .cap { font-size: 13px; fill: #5E5850; }
    #ex .mono { font-size: 14px; fill: #111111; font-family: "DejaVu Sans Mono", Menlo, Consolas, monospace; white-space: pre; }
    #ex .res { font-size: 14px; fill: #111111; }
    #ex .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <g data-key="regs">
    <rect x="60" y="110" width="260" height="150" rx="9" class="bx"/>
    <text x="190" y="142" class="lbl" text-anchor="middle">Registers</text>
    <rect x="80" y="162" width="220" height="38" rx="5" class="bn"/>
    <text x="92" y="187" class="mono">AX = 0</text>
    <rect x="80" y="210" width="220" height="38" rx="5" class="bn"/>
    <text x="92" y="235" class="mono">IP = 0xF2</text>
  </g>
  <g data-key="prog">
    <rect x="560" y="110" width="340" height="170" rx="9" class="bx"/>
    <text x="730" y="142" class="lbl" text-anchor="middle">Program in memory</text>
    <text x="578" y="182" class="mono">0xF2  AX = 2 + 5</text>
    <text x="578" y="214" class="mono">0xF3  AX = AX * 10</text>
    <text x="578" y="246" class="mono">0xF4  show AX</text>
  </g>
  <g data-key="s1">
    <rect x="60" y="330" width="200" height="90" rx="9" class="by"/>
    <text x="160" y="364" class="st" text-anchor="middle">1. Fetch</text>
    <text x="160" y="388" class="cap" text-anchor="middle">take the instruction</text>
    <text x="160" y="408" class="cap" text-anchor="middle">at the address in IP</text>
  </g>
  <g data-key="s2">
    <rect x="280" y="330" width="200" height="90" rx="9" class="by"/>
    <text x="380" y="364" class="st" text-anchor="middle">2. Decode</text>
    <text x="380" y="388" class="cap" text-anchor="middle">work out what exactly</text>
    <text x="380" y="408" class="cap" text-anchor="middle">has to be done</text>
  </g>
  <g data-key="s3">
    <rect x="500" y="330" width="200" height="90" rx="9" class="by"/>
    <text x="600" y="364" class="st" text-anchor="middle">3. Execute</text>
    <text x="600" y="388" class="cap" text-anchor="middle">the ALU performs</text>
    <text x="600" y="408" class="cap" text-anchor="middle">the operation</text>
  </g>
  <g data-key="s4">
    <rect x="720" y="330" width="200" height="90" rx="9" class="bg"/>
    <text x="820" y="364" class="st" text-anchor="middle">4. Write back</text>
    <text x="820" y="388" class="cap" text-anchor="middle">result to a register,</text>
    <text x="820" y="408" class="cap" text-anchor="middle">IP moves on</text>
  </g>
  <g data-key="r1" data-only="1">
    <text x="60" y="470" class="res">after the first cycle: AX = 7, next instruction 0xF3</text>
  </g>
  <g data-key="r2" data-only="1">
    <text x="60" y="498" class="res">after the second cycle: AX = 70, next instruction 0xF4</text>
  </g>
  <g data-key="r3" data-only="1">
    <text x="60" y="526" class="res">the third cycle sends the number 70 to the screen</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="60" y="564" class="cap">the processor makes billions of these cycles per second, and any program is built from them</text>
  </g>
  <text x="60" y="596" class="legend">blue: memory and registers · yellow: the processor at work · green: finished result</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="regs prog" data-focus="prog">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>The program’s instructions sit in memory one after another</h4>
      <p>
        For the processor there is no such thing as a “file”: there are memory cells with instructions written in them, and there are the addresses of those cells. The <code>IP</code> register holds the address of the first one, <code>0xF2</code>.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1" data-focus="s1">
      <div class="step-kicker">Step 2 · fetch</div>
      <h4>The processor takes the instruction at the address in the counter</h4>
      <p>
        This is the same conversation as in Part 3: name the address <code>0xF2</code>, say “reading”, wait for the answer. The bytes of the instruction <code>AX = 2 + 5</code> come back.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2" data-focus="s2">
      <div class="step-kicker">Step 3 · decode</div>
      <h4>The control unit sees that this is an addition</h4>
      <p>
        The bytes of the instruction say: add two numbers and put the result in the register <code>AX</code>. The processor switches on the ALU and feeds it the values.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3" data-focus="s3">
      <div class="step-kicker">Step 4 · execute</div>
      <h4>The ALU adds 2 and 5</h4>
      <p>
        This is the fastest part of the cycle: addition takes the processor one step. Going to memory for the instruction took much longer than executing it.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1" data-focus="s4">
      <div class="step-kicker">Step 5 · write back</div>
      <h4>The result goes into a register, the counter moves on</h4>
      <p>
        <code>AX</code> now holds 7, and <code>IP</code> points to <code>0xF3</code>. Nobody specifically “moved to the next line”: the next instruction is at the next address.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1 r2" data-focus="r2">
      <div class="step-kicker">Step 6 · second cycle</div>
      <h4>The same four steps for multiplication</h4>
      <p>
        The processor takes an instruction again, now at the address <code>0xF3</code>, decodes it, hands it to the ALU, and writes the result. <code>AX</code> becomes 70.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1 r2 r3" data-focus="r3">
      <div class="step-kicker">Step 7 · third cycle</div>
      <h4>Showing something on the screen is an instruction too</h4>
      <p>
        For the processor, outputting a number is no different from addition: it passes the value to an output device over the same bus. The rest is up to the graphics card and the screen.
      </p>
    </div>
    <div class="step-panel" data-on="regs prog s1 s2 s3 s4 r1 r2 r3 sum" data-focus="sum">
      <div class="step-kicker">Step 8 · scale</div>
      <h4>The only difference is the number of cycles</h4>
      <p>
        Our program took three cycles. Opening a browser takes trillions of the same cycles. The processor does nothing else: it takes an instruction, executes it, and moves the counter, from the moment it is switched on until it is switched off.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-blue">
  <strong>Where the speed comes from.</strong> A modern processor does not wait for one cycle to finish before starting the next: while the first instruction is being executed, the second is already being decoded, and the third is being fetched from memory. This is called a pipeline, and it works like an assembly line in a factory. A processor also usually has several cores, and each runs its own cycles independently.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the processor endlessly repeats the same cycle of four steps. Any program, from a calculator to a video game, consists of a very large number of these cycles.
</div>

<hr>

<h2 id="part-6">Part 6. What happens when you start a program</h2>

<p>
  Let’s put the whole picture together. You double-clicked an icon or typed a command in the terminal. From there the <strong>operating system</strong> does everything: Windows, macOS, or Linux. It is the computer’s main program: it manages memory, the disk, and the processor, and it starts all other programs.
</p>

<div class="stage" id="stageRun" tabindex="0">
  <div class="stage-figure">
<svg id="rn" viewBox="0 0 960 444" role="img" aria-label="How a program starts: file on disk, operating system, program in memory, processor, and screen">
  <style>
    #rn { font-family: Helvetica, Arial, sans-serif; }
    #rn .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #rn .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #rn .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #rn .lbl { font-size: 16px; fill: #111111; font-weight: 700; }
    #rn .cap { font-size: 13px; fill: #5E5850; }
    #rn .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #rn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="rn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="f1">
    <rect x="20" y="120" width="160" height="90" rx="9" class="bx"/>
    <text x="100" y="158" class="lbl" text-anchor="middle">File</text>
    <text x="100" y="182" class="lbl" text-anchor="middle">on disk</text>
    <text x="100" y="244" class="cap" text-anchor="middle">just a set of bytes</text>
  </g>
  <g data-key="f2">
    <line x1="184" y1="165" x2="206" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="210" y="120" width="160" height="90" rx="9" class="by"/>
    <text x="290" y="158" class="lbl" text-anchor="middle">Operating</text>
    <text x="290" y="182" class="lbl" text-anchor="middle">system</text>
    <text x="290" y="244" class="cap" text-anchor="middle">finds, checks,</text>
    <text x="290" y="264" class="cap" text-anchor="middle">allocates memory</text>
  </g>
  <g data-key="f3">
    <line x1="374" y1="165" x2="396" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="400" y="120" width="160" height="90" rx="9" class="bx"/>
    <text x="480" y="158" class="lbl" text-anchor="middle">Program</text>
    <text x="480" y="182" class="lbl" text-anchor="middle">in memory</text>
    <text x="480" y="244" class="cap" text-anchor="middle">instructions and data</text>
    <text x="480" y="264" class="cap" text-anchor="middle">ready to run</text>
  </g>
  <g data-key="f4">
    <line x1="564" y1="165" x2="586" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="590" y="120" width="160" height="90" rx="9" class="by"/>
    <text x="670" y="170" class="lbl" text-anchor="middle">Processor</text>
    <text x="670" y="244" class="cap" text-anchor="middle">executes instructions</text>
    <text x="670" y="264" class="cap" text-anchor="middle">one after another</text>
  </g>
  <g data-key="f5">
    <line x1="754" y1="165" x2="776" y2="165" class="edge" marker-end="url(#rn-arw)"/>
    <rect x="780" y="120" width="160" height="90" rx="9" class="bg"/>
    <text x="860" y="170" class="lbl" text-anchor="middle">Screen</text>
    <text x="860" y="244" class="cap" text-anchor="middle">you see the result</text>
  </g>
  <g data-key="explain" data-only="1">
    <text x="20" y="316" class="cap">a program does not run directly from disk: first it is copied whole into main memory</text>
  </g>
  <g data-key="watch" data-only="1">
    <text x="20" y="346" class="cap">while it runs, the operating system shares the processor among all running programs</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="20" y="376" class="cap">so the operating system always takes part in starting a program, not only your code</text>
  </g>
  <text x="20" y="418" class="legend">blue: data · yellow: who does the work · green: what is visible from outside</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="f1" data-focus="f1">
      <div class="step-kicker">Step 1 · before the launch</div>
      <h4>There is just a file on the disk</h4>
      <p>
        Until you start it, it is a set of bytes among millions of other files. Nothing happens, and nothing can happen: a disk cannot compute.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2" data-focus="f2">
      <div class="step-kicker">Step 2 · the system gets to work</div>
      <h4>The operating system prepares the launch</h4>
      <p>
        It finds the file, checks that it is allowed to run, gives the new program a piece of main memory, and loads everything the program will need.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain" data-focus="f3">
      <div class="step-kicker">Step 3 · the move</div>
      <h4>The program is copied from disk to memory</h4>
      <p>
        Only now is there something to execute: the instructions are in main memory at specific addresses. A running program with everything that belongs to it is called a <strong>process</strong>.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain f4" data-focus="f4">
      <div class="step-kicker">Step 4 · work</div>
      <h4>The processor starts running its cycles</h4>
      <p>
        The system tells the processor the address of the first instruction, and from there it goes as in Part 5: fetch, decode, execute, write back. Millions of times per second.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain f4 f5" data-focus="f5">
      <div class="step-kicker">Step 5 · result</div>
      <h4>The number reaches the screen</h4>
      <p>
        To show something, a program does not draw pixels itself. It asks the operating system to do it, and the system turns to the graphics card. Every file save and every network request takes the same route.
      </p>
    </div>
    <div class="step-panel" data-on="f1 f2 f3 explain f4 f5 watch sum" data-focus="sum">
      <div class="step-kicker">Step 6 · who is in charge here</div>
      <h4>Your program is not alone</h4>
      <p>
        Dozens of processes are running at the same time, but the processor has only a few cores. The system switches between them quickly: each gets a tiny slice of time, then the turn passes to the next. That is why everything seems to run at once.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> at launch a program is copied from disk to memory, and from then on the operating system watches over it all the time. What exactly it does is covered in detail in <a href="article.html?slug=operating-system">“Why we need an operating system”</a>.
</div>

<hr>

<h2 id="part-7">Part 7. Where Python fits in</h2>

<p>
  The processor understands only machine instructions, short byte-level orders such as “add these two registers”. Your Python file consists of text, and a processor cannot execute text. So something has to stand between them.
</p>

<p>
  That something is called the <strong>Python interpreter</strong>, a program named <code>python</code>. When you type <code>python program.py</code>, it is the interpreter that starts, not your program; the interpreter receives your file as data, reads it, and does what is written there. Nothing we have covered so far changes: the interpreter runs as an ordinary process, it sits in main memory, and the processor runs its instructions in the same cycles.
</p>

<div class="stage" id="stagePython" tabindex="0">
  <div class="stage-figure">
<svg id="py" viewBox="0 0 960 556" role="img" aria-label="Layers: the Python file, the interpreter, machine instructions, and the processor">
  <style>
    #py { font-family: Helvetica, Arial, sans-serif; }
    #py .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.7; }
    #py .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #py .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #py .lbl { font-size: 18px; fill: #111111; font-weight: 700; }
    #py .cap { font-size: 13px; fill: #5E5850; }
    #py .edge { stroke: #5E5850; stroke-width: 2; fill: none; }
    #py .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="py-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>
  <g data-key="f">
    <rect x="200" y="80" width="560" height="70" rx="9" class="bx"/>
    <text x="480" y="112" class="lbl" text-anchor="middle">Your file program.py</text>
    <text x="480" y="136" class="cap" text-anchor="middle">the text you wrote</text>
  </g>
  <g data-key="pyi">
    <line x1="480" y1="152" x2="480" y2="176" class="edge" marker-end="url(#py-arw)"/>
    <rect x="200" y="180" width="560" height="70" rx="9" class="by"/>
    <text x="480" y="212" class="lbl" text-anchor="middle">Python interpreter</text>
    <text x="480" y="236" class="cap" text-anchor="middle">an ordinary program: reads your file and does what is written in it</text>
  </g>
  <g data-key="mc">
    <line x1="480" y1="252" x2="480" y2="276" class="edge" marker-end="url(#py-arw)"/>
    <rect x="200" y="280" width="560" height="70" rx="9" class="by"/>
    <text x="480" y="312" class="lbl" text-anchor="middle">Machine instructions</text>
    <text x="480" y="336" class="cap" text-anchor="middle">the only thing the processor understands</text>
  </g>
  <g data-key="cpu">
    <line x1="480" y1="352" x2="480" y2="376" class="edge" marker-end="url(#py-arw)"/>
    <rect x="200" y="380" width="560" height="70" rx="9" class="bg"/>
    <text x="480" y="412" class="lbl" text-anchor="middle">Processor</text>
    <text x="480" y="436" class="cap" text-anchor="middle">executes them cycle after cycle</text>
  </g>
  <g data-key="note" data-only="1">
    <text x="40" y="482" class="cap">one more program stands between your line and the processor, so Python is convenient but not fast</text>
  </g>
  <g data-key="sum" data-only="1">
    <text x="40" y="510" class="cap">later in the series we will look at what exactly the interpreter does with your code</text>
  </g>
  <text x="40" y="542" class="legend">blue: what you wrote · yellow: programs in between · green: hardware</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="f" data-focus="f">
      <div class="step-kicker">Step 1 · your code</div>
      <h4>A Python file contains just text</h4>
      <p>
        You can open it in a text editor and read it. To the computer it is letters, spaces, and line breaks stored as bytes. The file does nothing by itself.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi" data-focus="pyi">
      <div class="step-kicker">Step 2 · the translator</div>
      <h4>The interpreter reads your file and executes it</h4>
      <p>
        It parses the text, understands that <code>print</code> means output and <code>+</code> means addition, and performs the actions one after another. To the operating system it is a perfectly ordinary process, just like a browser.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc" data-focus="mc">
      <div class="step-kicker">Step 3 · down to the hardware</div>
      <h4>The interpreter itself consists of machine instructions</h4>
      <p>
        It was once written in C and translated into machine code in advance, so it can work with the processor directly. The processor still does not see your code: it sees only the interpreter’s instructions.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc cpu" data-focus="cpu">
      <div class="step-kicker">Step 4 · the familiar cycle</div>
      <h4>From here it is the same as in Part 5</h4>
      <p>
        Fetch, decode, execute, write back. The processor knows nothing about Python or your variables, it simply executes what it was given.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc cpu note" data-focus="note">
      <div class="step-kicker">Step 5 · cost and benefit</div>
      <h4>You pay for convenience with an extra layer</h4>
      <p>
        One line of yours turns into dozens of interpreter actions and hundreds of machine instructions. That is why Python is slower than C. In return, you can write in ten minutes what would otherwise take a day.
      </p>
    </div>
    <div class="step-panel" data-on="f pyi mc cpu note sum" data-focus="sum">
      <div class="step-kicker">Step 6 · what comes next</div>
      <h4>Now we can turn to the language itself</h4>
      <p>
        Next in the series are variables, lists, loops, and functions. When something in them seems unclear, remember this ladder: at the bottom there are still registers, memory, and the four steps of one cycle.
      </p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the Python interpreter reads your file and does what is written in it. Where compilers and interpreters came from in the first place is told in <a href="article.html?slug=programming-languages">“How programming languages appeared”</a>.
</div>

<hr>

<h2 id="part-8">Part 8. What to remember</h2>

<ol class="end-list">
  <li><strong>A computer consists of several parts on shared wires.</strong> The processor computes, main memory holds what is current, the disk holds what is permanent, and input/output devices connect it to the world.</li>
  <li><strong>There are several kinds of memory because there is no ideal one.</strong> Registers, cache, main memory, disk: from tiny and instant to huge and slow.</li>
  <li><strong>Main memory consists of numbered cells.</strong> The processor names an address, says “read” or “write”, and waits for the answer. At this level there are no variable names anymore.</li>
  <li><strong>There are four roles inside the processor.</strong> Registers hold numbers, the ALU computes, the control unit decodes instructions, and the cache cuts the waiting.</li>
  <li><strong>A program is executed in a cycle of four steps.</strong> Fetch, decode, execute, write back, and the program counter moves to the next instruction.</li>
  <li><strong>The operating system starts programs.</strong> It copies the file from disk to memory, allocates resources, and then shares the processor among all processes.</li>
  <li><strong>Python runs as one more program on top of all this.</strong> To it, your file is just data. That is why the language is convenient but slower than C.</li>
  <li><strong>The processor mostly waits rather than computes.</strong> Addition is the cheapest thing it does; getting to the data is expensive.</li>
</ol>

<p>
  If you remember one picture from this article, make it the cycle: take an instruction, decode it, execute it, move the counter. The other parts are there to feed this cycle with data faster. Now, when you write a loop or create a list in Python, you will have a rough idea of what happens underneath, and that is enough to move on.
</p>

<p class="tiny">
  This is an introductory article: the addresses <code>0xF2</code>, <code>0xF3</code>, <code>0xF4</code> and the register contents in the example are made up for illustration. The speed comparisons (“minutes”, “months”) are a rough analogy for orders of magnitude: the numbers differ noticeably from machine to machine. Exact measurements and detailed explanations are in the articles linked in the text.
</p>
