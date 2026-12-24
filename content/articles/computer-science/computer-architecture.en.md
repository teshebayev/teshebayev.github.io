<p class="lead">
  Computer architecture answers one awkward fact: the processor is hundreds of thousands of times faster than everything else. Two memories instead of one, three groups of lines in the bus, caches inside the processor, a chipset next to it: everything in this article was invented to close that gap somehow.
</p>

<p>
  We will build a computer from scratch. We start with the processor and memory, add peripherals, and connect everything with a bus. Then we see where this design hits its ceiling and what it has turned into on a modern motherboard. At the end we walk the whole path of a signal twice: from a double-click on a game icon to the first frame on the monitor.
</p>

<p>
  You need no background, neither electronics nor programming. All the numbers in the article are typical of a desktop computer of the 2020s. They are here to give a sense of scale, not to be exact.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>What you need</span> <strong>Nothing but curiosity</strong>
    <p>It is enough to know that there is a processor and memory inside the case.</p>
  </div>
  <div class="contract-card">
    <span>Running example</span> <strong>One desktop computer</strong>
    <p>A 3.2 GHz CPU, DDR5-6400 in two channels, a 7 GB/s NVMe SSD, an 8 GB game. These numbers run through the whole article.</p>
  </div>
  <div class="contract-card">
    <span>What you get</span> <strong>You will be able to explain the diagram</strong>
    <p>Why RAM and ROM are separate, what the von Neumann bottleneck is, and why the graphics card is connected to the processor while the mouse is connected to the chipset.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Color key for the article">
  <span><i style="background:#3576C0"></i>data, memory, storage</span> <span><i style="background:#C29E08"></i>who does the work: processor, chipset</span> <span><i style="background:#73B222"></i>result, output to the outside</span> <span><i style="background:#C30B0A"></i>bottleneck, losses, waiting</span>
</div>


<div class="callout-blue">
  <strong>How to use the interactive scenes:</strong> press “Next” and look only at the bright part of the diagram. The diagram is not redrawn: a block that was on the left at step two is still there at step seven, and only the highlighting changes. The arrow keys work when the scene is in focus.
</div>

## Part 1. The central part: a processor and two memories

<p>
  <strong>Computer architecture</strong> describes what parts a computer is built from and how those parts agree with each other: who passes what to whom, and in what order. We will build this diagram ourselves, adding one block at a time and asking each time why it was needed.
</p>

<p>
  It all starts with two things: one that <em>computes</em> and one that <em>remembers</em>. The <strong>central processing unit</strong> (CPU) computes: it fetches the next instruction from memory, executes it, and controls all the other devices. <strong>Main memory</strong> (RAM) remembers: it holds both the program that is running now and the data the program works with. Together the processor and the internal memory form the <strong>central part</strong>, the block that controls the whole machine.
</p>

<p>
  RAM alone is not enough. RAM is <strong>volatile</strong>: it keeps data only while it has power. Turn the power off, and the information in it is gone. Picture the moment the computer is turned on: RAM is empty, the processor cannot read the disk (it does not yet know which disk is connected or how to talk to it), and there are no programs. There is nowhere to get the first instruction from.
</p>

<p>
  So a second memory is placed next to it, <strong>read-only memory</strong> (ROM). It is non-volatile, small (usually tens of megabytes), and written in advance: it holds the BIOS/UEFI firmware with the boot instructions and the basic system settings. This is where the processor starts its work.
</p>

<p>Let’s assemble the central part step by step.</p>

<div class="stage" id="stageCore" tabindex="0">
  <div class="stage-figure">
<svg id="cp" viewBox="0 0 960 480" role="img" aria-label="The central part of a computer: processor, main memory, read-only memory">
  <style>
    #cp { font-family: Helvetica, Arial, sans-serif; }
    #cp .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #cp .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #cp .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #cp .br  { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #cp .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 6; }
    #cp .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #cp .lbl { font-size: 16px; fill: #111111; }
    #cp .cap { font-size: 13px; fill: #5E5850; }
    #cp .capr { font-size: 13.5px; fill: #C30B0A; }
    #cp .capg { font-size: 13.5px; fill: #4d7a15; }
    #cp .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #cp .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="cp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="core">
    <rect x="60" y="95" width="520" height="305" rx="16" class="frame"/>
    <text x="62" y="82" class="cap">CENTRAL PART: works with nothing connected from outside yet</text>
  </g>

  <g data-key="cpu">
    <rect x="90" y="130" width="200" height="110" rx="10" class="by"/>
    <text x="190" y="172" class="big" text-anchor="middle">CPU</text>
    <text x="190" y="197" class="cap" text-anchor="middle">processor</text>
    <text x="190" y="219" class="cap" text-anchor="middle">executes instructions</text>
  </g>

  <g data-key="ram">
    <rect x="350" y="130" width="210" height="110" rx="10" class="bx"/>
    <text x="455" y="168" class="lbl" text-anchor="middle">RAM</text>
    <text x="455" y="192" class="cap" text-anchor="middle">program and data,</text>
    <text x="455" y="212" class="cap" text-anchor="middle">while there is power</text>
  </g>

  <g data-key="busram">
    <line x1="292" y1="185" x2="348" y2="185" class="edge" marker-start="url(#cp-arw)" marker-end="url(#cp-arw)"/>
    <text x="320" y="172" class="cap" text-anchor="middle">bus</text>
  </g>

  <g data-key="rom">
    <rect x="350" y="290" width="210" height="90" rx="10" class="bx"/>
    <text x="455" y="325" class="lbl" text-anchor="middle">ROM</text>
    <text x="455" y="350" class="cap" text-anchor="middle">BIOS/UEFI firmware,</text>
    <text x="455" y="370" class="cap" text-anchor="middle">written permanently</text>
  </g>

  <g data-key="busrom">
    <path d="M 190 240 L 190 335 L 348 335" class="edge" marker-end="url(#cp-arw)"/>
    <text x="200" y="325" class="cap">read at power-on</text>
  </g>

  <g data-key="vol" data-only="1">
    <rect x="630" y="130" width="300" height="110" rx="10" class="br"/>
    <text x="648" y="165" class="lbl">Power turned off</text>
    <text x="648" y="192" class="capr">RAM is empty</text>
    <text x="648" y="214" class="capr">everything unsaved is gone</text>
  </g>

  <g data-key="nonvol" data-only="1">
    <rect x="630" y="290" width="300" height="90" rx="10" class="bg"/>
    <text x="648" y="325" class="lbl">ROM always remembers</text>
    <text x="648" y="352" class="capg">so startup begins with it</text>
  </g>

  <g data-key="boot" data-only="1">
    <rect x="630" y="130" width="300" height="250" rx="10" class="bg"/>
    <text x="648" y="162" class="lbl">Cold start</text>
    <text x="648" y="196" class="cap">1 · power is on, RAM is empty</text>
    <text x="648" y="226" class="cap">2 · CPU reads from ROM</text>
    <text x="648" y="256" class="cap">3 · firmware checks hardware</text>
    <text x="648" y="286" class="cap">4 · loader copies the OS to RAM</text>
    <text x="648" y="316" class="cap">5 · from here all lives in RAM</text>
    <text x="648" y="352" class="capg">ROM is not needed until a reboot</text>
  </g>

  <text x="60" y="462" class="legend">yellow: the one doing the work · blue: memory and data · green: what survives power-off · red: loss</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="core" data-focus="core">
      <div class="step-kicker">Step 1 · what we are building</div>
      <h4>What is inside the dashed line is already a computer</h4>
      <p>We have not connected a monitor, a keyboard, or a disk yet. Still, this outline holds everything needed to run a program: something that executes it and its memory.</p>
      <p>Everything that appears later is there to give this block data from outside and to take the result from it.</p>
    </div>
    <div class="step-panel" data-on="core cpu" data-focus="cpu">
      <div class="step-kicker">Step 2 · the executor</div>
      <h4>The processor: fetch an instruction, execute it, repeat</h4>
      <p>The CPU runs the same loop over and over: take the next instruction from memory, decode it, execute it, take the next one. Our processor does this 3.2 billion times per second, so one clock cycle lasts 0.3125 nanoseconds.</p>
      <p>The processor also controls the other devices: it decides when to address each of them.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram" data-focus="ram">
      <div class="step-kicker">Step 3 · working memory</div>
      <h4>RAM: what the processor is working with right now</h4>
      <p>RAM is fast and volatile. It holds the running programs and their data: an open document, the state of a game world, the contents of browser tabs.</p>
      <p>A typical size today is 16–64 GB. Keeping the whole disk in it is unnecessary and impossible: RAM is hundreds of times smaller and costs tens of times more per gigabyte.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram busram" data-focus="busram">
      <div class="step-kicker">Step 4 · the link</div>
      <h4>The two exchange data constantly</h4>
      <p>The processor is connected directly to RAM and accesses it all the time: it reads instructions, reads data, and writes results. This is the busiest route in the computer, and in Part 3 we will take it apart down to individual lines.</p>
      <p>Instructions and data sit in <em>the same</em> memory and travel along the same path. In Part 4 this turns into the main limitation of the whole design.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram busram rom busrom vol nonvol" data-focus="rom vol nonvol">
      <div class="step-kicker">Step 5 · the second memory</div>
      <h4>ROM is needed for one moment: power-on</h4>
      <p>The main difference between the two memories is how long they keep data, not speed or size. RAM lives while there is power. ROM survives power-off.</p>
      <p>That is why one memory is not enough: at power-on RAM is empty, and if the first instruction were not in ROM, the processor would have nothing to execute.</p>
    </div>
    <div class="step-panel" data-on="core cpu ram busram rom busrom boot" data-focus="boot">
      <div class="step-kicker">Step 6 · the startup sequence</div>
      <h4>Five steps from the power button to the desktop</h4>
      <p>The processor starts at a fixed address in ROM. The firmware checks the hardware, finds the boot disk, and copies the beginning of the operating system into RAM. Then control passes to the OS, and ROM is not needed until the next reboot.</p>
      <p>The data here always moves <em>into</em> RAM. Everything the processor is going to execute gets there first.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the two memories of the central part have different duties. RAM serves the work, and ROM serves the startup, when RAM is still empty.
</div>

---

## Part 2. Peripherals: four doors to the outside

<p>
  The central part can run a program, but for now it is closed in on itself: it has nowhere to get a task from and no one to show the result to. Everything outside the central part that connects the computer to the outside world is called a <strong>peripheral device</strong>.
</p>

<p>
  It is convenient to sort these devices by the tasks they solve, not by their connectors. There are four tasks: get information, give information out, store it for a long time, and pass it to another machine.
</p>

<div class="stage" id="stagePeri" tabindex="0">
  <div class="stage-figure">
<svg id="pf" viewBox="0 0 960 540" role="img" aria-label="Peripheral devices around the central part: input, output, external storage, network">
  <style>
    #pf { font-family: Helvetica, Arial, sans-serif; }
    #pf .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #pf .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #pf .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #pf .bn  { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1.6; stroke-dasharray: 7 6; }
    #pf .lbl { font-size: 17px; fill: #111111; }
    #pf .cap { font-size: 13.5px; fill: #5E5850; }
    #pf .sum { font-size: 15px; fill: #111111; }
    #pf .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #pf .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="pf-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="center">
    <rect x="370" y="225" width="220" height="110" rx="12" class="bn"/>
    <text x="480" y="265" class="lbl" text-anchor="middle">Central part</text>
    <text x="480" y="292" class="cap" text-anchor="middle">CPU · RAM · ROM</text>
    <text x="480" y="314" class="cap" text-anchor="middle">computes and remembers</text>
  </g>

  <g data-key="in">
    <rect x="50" y="70" width="250" height="100" rx="10" class="bx"/>
    <text x="175" y="108" class="lbl" text-anchor="middle">Input devices</text>
    <text x="175" y="133" class="cap" text-anchor="middle">keyboard, mouse, microphone,</text>
    <text x="175" y="153" class="cap" text-anchor="middle">camera, scanner, sensors</text>
    <line x1="300" y1="140" x2="366" y2="232" class="edge" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="out">
    <rect x="660" y="70" width="250" height="100" rx="10" class="bg"/>
    <text x="785" y="108" class="lbl" text-anchor="middle">Output devices</text>
    <text x="785" y="133" class="cap" text-anchor="middle">monitor, speakers,</text>
    <text x="785" y="153" class="cap" text-anchor="middle">printer, projector</text>
    <line x1="594" y1="232" x2="658" y2="140" class="edge" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="disk">
    <rect x="50" y="390" width="250" height="100" rx="10" class="bx"/>
    <text x="175" y="428" class="lbl" text-anchor="middle">External storage</text>
    <text x="175" y="453" class="cap" text-anchor="middle">SSD, HDD, flash drive</text>
    <text x="175" y="473" class="cap" text-anchor="middle">from 512 GB to several TB</text>
    <line x1="300" y1="420" x2="366" y2="330" class="edge" marker-start="url(#pf-arw)" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="net">
    <rect x="660" y="390" width="250" height="100" rx="10" class="bx"/>
    <text x="785" y="428" class="lbl" text-anchor="middle">Network devices</text>
    <text x="785" y="453" class="cap" text-anchor="middle">Ethernet, Wi-Fi,</text>
    <text x="785" y="473" class="cap" text-anchor="middle">Bluetooth, modem</text>
    <line x1="594" y1="330" x2="658" y2="420" class="edge" marker-start="url(#pf-arw)" marker-end="url(#pf-arw)"/>
  </g>

  <g data-key="memcmp" data-only="1">
    <rect x="330" y="378" width="300" height="118" rx="10" class="by"/>
    <text x="348" y="406" class="cap">RAM: while powered, 16–64 GB</text>
    <text x="348" y="436" class="cap">ROM: permanent, but 16–128 MB</text>
    <text x="348" y="466" class="cap">Disk: permanent, hundreds of GB</text>
  </g>

  <g data-key="summary" data-only="1">
    <text x="480" y="204" class="sum" text-anchor="middle">input → processing → output, plus storage and network</text>
  </g>

  <text x="50" y="524" class="legend">blue: data and storage · green: what goes out to a person · dashed line: the central part we already built</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="center" data-focus="center">
      <div class="step-kicker">Step 1 · starting point</div>
      <h4>The central part has shrunk to a single rectangle</h4>
      <p>Everything we built in Part 1 now lives inside this frame: the processor, RAM, and ROM. We no longer look inside and turn to what is around it.</p>
      <p>On its own it is useless: there is nowhere to get a program from and no one to show the result to.</p>
    </div>
    <div class="step-panel" data-on="center in" data-focus="in">
      <div class="step-kicker">Step 2 · inward</div>
      <h4>Input: turning a person’s action into numbers</h4>
      <p>A keyboard, a mouse, a microphone, and a camera all do the same thing: they turn an event in the outside world into a digital signal the processor understands. A key press becomes a code, and sound becomes a sequence of numbers.</p>
      <p>The arrow goes one way: an input device only gives data.</p>
    </div>
    <div class="step-panel" data-on="center in out" data-focus="out">
      <div class="step-kicker">Step 3 · outward</div>
      <h4>Output: turning numbers back into something a person understands</h4>
      <p>A monitor, speakers, and a printer do the reverse conversion: they receive data and turn it into an image, sound, or text on paper.</p>
      <p>Input and output mirror each other, so the diagram places them symmetrically and draws them in different colors: blue for input, green for the result.</p>
    </div>
    <div class="step-panel" data-on="center in out disk memcmp" data-focus="disk memcmp">
      <div class="step-kicker">Step 4 · the third memory</div>
      <h4>External storage: a third kind of memory, again with its own role</h4>
      <p>The computer already had two memories. Now a third one appears, and it has its own reason to exist. External storage differs from RAM in that it survives power-off. It differs from ROM in size: hundreds and thousands of gigabytes against tens of megabytes, and you can write to it freely.</p>
      <p>The processor turns to ROM right after power-on, and to the disk later, once the operating system is running.</p>
    </div>
    <div class="step-panel" data-on="center in out disk net" data-focus="net">
      <div class="step-kicker">Step 5 · other machines</div>
      <h4>Network: the same input and output, but the other side is not a person</h4>
      <p>A network card, a Wi-Fi adapter, and a modem send data to other computers and receive the reply. This is two-way input and output with another machine of the same kind at the far end.</p>
      <p>In Part 8, the information about a cast spell goes out this way: other players will receive it.</p>
    </div>
    <div class="step-panel" data-on="center in out disk net summary" data-focus="summary">
      <div class="step-kicker">Step 6 · the whole picture</div>
      <h4>Four doors, each with its own task</h4>
      <p>Input brings the task, output returns the answer, external storage keeps what must survive power-off, and the network links to other machines. There is no fifth class of devices: any new piece of hardware falls into one of these categories, or into two at once.</p>
      <p>One last problem remains: so far all these blocks are drawn next to each other but not connected by anything.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> peripherals are divided by four tasks (input, output, store, transfer), not by connectors. So a printer and a monitor end up in one group, and an SSD and a flash drive in another, although their connectors differ.
</div>

---

## Part 3. The system bus: address, data, control

<p>
  The blocks are in place, but there is nothing between them. What is missing is a highway for exchanging data: the <strong>system bus</strong>. Modern computers follow the <strong>bus-and-module principle</strong>: each device is a separate module (a board or a chip) that plugs into a shared system of connections and uses it to talk to all the others. This is what makes the architecture open: you can replace the graphics card without touching anything else, because it speaks the common language of the bus.
</p>

<div class="callout-blue">
  <strong>Why “bus”, and what does a bus have to do with it:</strong> this shared line is called a <code>bus</code>. The term took hold in the 1960s, when engineers replaced individual point-to-point wiring between every pair of blocks with one shared highway: just as a bus carries many passengers along one route, one set of wires serves many devices. When technical literature was translated in the USSR, the word was not copied. Translators took the familiar engineering term “shina”, a common line that all the equipment is connected to. In Russian the same word also means a car tire, but tires have nothing to do with it.
</div>

<p>
  One line is not enough: for an exchange to happen, we have to say <em>where</em>, <em>what</em>, and <em>which operation</em> we are performing. So the bus is made of several parts and splits into three groups of lines: the <strong>address bus</strong>, the <strong>data bus</strong>, and the <strong>control bus</strong>. We will go through one memory access step by step and work out what it costs.
</p>

<div class="stage" id="stageBus" tabindex="0">
  <div class="stage-figure">
<svg id="bs" viewBox="0 0 960 520" role="img" aria-label="The system bus: address, data, and control lines between the processor and memory">
  <style>
    #bs { font-family: Helvetica, Arial, sans-serif; }
    #bs .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #bs .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #bs .bgr { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.4; }
    #bs .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #bs .lbl { font-size: 15px; fill: #111111; }
    #bs .cap { font-size: 13.5px; fill: #5E5850; }
    #bs .capr { font-size: 14px; fill: #C30B0A; }
    #bs .capg { font-size: 14px; fill: #4d7a15; }
    #bs .mini { font-size: 12px; fill: #4d7a15; }
    #bs .wire { stroke: #3576C0; stroke-width: 3; fill: none; }
    #bs .wirey { stroke: #C29E08; stroke-width: 3; fill: none; }
    #bs .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #bs .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bs-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="bs-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="bs-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="cpu">
    <rect x="40" y="120" width="170" height="170" rx="10" class="by"/>
    <text x="125" y="185" class="big" text-anchor="middle">CPU</text>
    <text x="125" y="212" class="cap" text-anchor="middle">one block needs</text>
    <text x="125" y="232" class="cap" text-anchor="middle">something from another</text>
  </g>

  <g data-key="mem">
    <rect x="750" y="120" width="170" height="170" rx="10" class="bx"/>
    <text x="835" y="185" class="big" text-anchor="middle">RAM</text>
    <text x="835" y="212" class="cap" text-anchor="middle">billions of cells,</text>
    <text x="835" y="232" class="cap" text-anchor="middle">each has its number</text>
  </g>

  <g data-key="addr">
    <line x1="215" y1="155" x2="745" y2="155" class="wire" marker-end="url(#bs-arb)"/>
    <text x="480" y="143" class="lbl" text-anchor="middle">address bus · cell number, only from the processor</text>
  </g>

  <g data-key="ctrl">
    <line x1="215" y1="255" x2="745" y2="255" class="wirey" marker-start="url(#bs-ary)" marker-end="url(#bs-ary)"/>
    <text x="480" y="243" class="lbl" text-anchor="middle">control bus · “read” or “write”, clock, acknowledge</text>
  </g>

  <g data-key="data">
    <line x1="215" y1="205" x2="745" y2="205" class="wire" marker-start="url(#bs-arb)" marker-end="url(#bs-arb)"/>
    <text x="480" y="193" class="lbl" text-anchor="middle">data bus · 64 lines, both directions</text>
  </g>

  <g data-key="mods">
    <line x1="325" y1="255" x2="325" y2="328" class="edge"/>
    <line x1="505" y1="255" x2="505" y2="328" class="edge"/>
    <line x1="685" y1="255" x2="685" y2="328" class="edge"/>
    <rect x="250" y="330" width="150" height="70" rx="9" class="bx"/>
    <text x="325" y="362" class="lbl" text-anchor="middle">graphics card</text>
    <text x="325" y="384" class="cap" text-anchor="middle">module</text>
    <rect x="430" y="330" width="150" height="70" rx="9" class="bx"/>
    <text x="505" y="362" class="lbl" text-anchor="middle">sound card</text>
    <text x="505" y="384" class="cap" text-anchor="middle">module</text>
    <rect x="610" y="330" width="150" height="70" rx="9" class="bx"/>
    <text x="685" y="362" class="lbl" text-anchor="middle">network card</text>
    <text x="685" y="384" class="cap" text-anchor="middle">module</text>
  </g>

  <g data-key="wait" data-only="1">
    <text x="40" y="440" class="capr">About 80 ns pass between “I need this cell” and “here is the data”: 256 cycles the processor just waits.</text>
  </g>

  <g data-key="burst" data-only="1">
    <rect x="250" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="310" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="370" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="430" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="490" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="550" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="610" y="214" width="50" height="18" rx="4" class="bgr"/>
    <rect x="670" y="214" width="50" height="18" rx="4" class="bgr"/>
    <text x="275" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="335" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="395" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="455" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="515" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="575" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="635" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="695" y="228" class="mini" text-anchor="middle">8 B</text>
    <text x="40" y="470" class="capg">The 64 bytes themselves leave in 1.25 ns: 8 transfers of 8 bytes. Waiting takes 98.5% of the whole access time.</text>
  </g>

  <text x="40" y="502" class="legend">blue: addresses and data · yellow: control signals · green: useful transfer · red: lost time</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="cpu mem" data-focus="cpu mem">
      <div class="step-kicker">Step 1 · the task</div>
      <h4>The processor needs a memory cell. How does it ask for one?</h4>
      <p>Memory has billions of cells, each with its own number (address). To get the contents of one of them, running a wire is not enough: you have to send the number, wait for the answer, and know that the answer has arrived.</p>
      <p>That gives the three groups of lines we will now add one by one.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr" data-focus="addr">
      <div class="step-kicker">Step 2 · where</div>
      <h4>The address bus: a cell number, and only one way</h4>
      <p>The processor uses it to send the address of the memory cell or device port it wants to work with. The direction is always the same, from the processor: memory itself never decides what to access.</p>
      <p>The width of the address bus sets how many cells can be numbered at all: 32 lines give 4 GB of addresses, and that is why 32-bit systems hit this ceiling.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl" data-focus="ctrl">
      <div class="step-kicker">Step 3 · what we do</div>
      <h4>The control bus: “read”, “write”, “ready”</h4>
      <p>The same address means different things depending on the operation. The control lines carry read and write signals, clock pulses, and acknowledgements: everything that lets devices understand which operation is in progress and when it is finished.</p>
      <p>Without this group of lines the address and the data would make no sense: it would be unclear who is talking and at what moment.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data" data-focus="data">
      <div class="step-kicker">Step 4 · what we carry</div>
      <h4>The data bus: the only two-way bus of the three</h4>
      <p>It carries the contents of the cells. On a read, data flows from memory to the processor; on a write, it flows back. Our computer has 64 of these lines, so one transfer moves 8 bytes.</p>
      <p>DDR5-6400 memory makes 6.4 billion transfers per second, and each transfer carries 8 bytes:</p>
      <div class="math-display" data-tex="8\ \text{B} \times 6.4\cdot 10^{9}\ \text{1/s} = 51.2\ \text{GB/s per channel}"></div>
      <p>In two channels that is 102.4 GB/s.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data mods" data-focus="mods">
      <div class="step-kicker">Step 5 · why a highway</div>
      <h4>Everything else connects to the same lines</h4>
      <p>A new device does not need new wires to every neighbor: it is enough to connect to the bus and follow its protocol. This is how the computer became modular: with a replaceable graphics card, an add-in network card, and expandable memory.</p>
      <p>The price is this: the lines are shared, and only one device can talk on them at any moment.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data mods wait" data-focus="wait">
      <div class="step-kicker">Step 6 · the cost of an access</div>
      <h4>The most expensive part of a memory access is waiting</h4>
      <p>Sending an address and waiting for the data takes about 80 nanoseconds. A person would never notice it, but for a processor with a 0.3125 ns cycle it is 256 cycles, enough to execute hundreds of instructions.</p>
      <p>This is physics, not a defect of a particular board: memory is large, and so far there is no faster way to find the right row in it.</p>
    </div>
    <div class="step-panel" data-on="cpu mem addr ctrl data mods burst" data-focus="burst">
      <div class="step-kicker">Step 7 · what the number tells us</div>
      <h4>If you have to wait anyway, carry a lot at once</h4>
      <p>Transferring 64 bytes takes 1.25 ns: eight transfers of 8 bytes in a row. Next to the 80 ns of waiting, that is 1.5% of the time: almost the whole access is waiting, not transfer.</p>
      <p>So memory never returns a single byte. It always returns a whole chunk of 64 bytes (a cache line). Since you have to wait in any case, taking one byte would be a waste.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a bus is three groups of lines plus an exchange protocol, and its main characteristic is latency, not width: the processor spends 98.5% of a memory access waiting.
</div>

---

## Part 4. Von Neumann: the stored program and its bottleneck

<p>
  The diagram we have just built is called the <strong>von Neumann architecture</strong> (also the Princeton architecture). It was formulated in the mid-1940s. Its main idea seems obvious today but was new at the time: the program is stored in the same memory as the data.
</p>

<p>
  Before that, a program was set up physically: with switches, plugs, and rewiring. The <strong>stored-program concept</strong> turned the program into numbers in memory, like everything else. The processor reads instructions one after another, decodes them, and executes them, working with data in the same memory. This made the computer universal: to make it do something else, you only have to put different numbers into memory.
</p>

<p>
  This solution has a price, and you can see it right on the diagram.
</p>

<div class="stage" id="stageVN" tabindex="0">
  <div class="stage-figure">
<svg id="vn" viewBox="0 0 960 560" role="img" aria-label="Von Neumann architecture: processor, single memory, shared bus, and the queue of accesses">
  <style>
    #vn { font-family: Helvetica, Arial, sans-serif; }
    #vn .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #vn .bxi { fill: #FFFFFF; stroke: #3576C0; stroke-width: 1.4; }
    #vn .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #vn .byi { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #vn .lbl { font-size: 16px; fill: #111111; }
    #vn .hdr { font-size: 15px; fill: #5E5850; }
    #vn .cap { font-size: 12.5px; fill: #5E5850; }
    #vn .cell { font-size: 15px; fill: #111111; }
    #vn .capr { font-size: 13px; fill: #C30B0A; }
    #vn .costr { font-size: 14px; fill: #C30B0A; }
    #vn .wire { stroke: #5E5850; stroke-width: 4; fill: none; }
    #vn .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #vn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="vn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="mem">
    <rect x="620" y="110" width="280" height="220" rx="12" class="bx"/>
    <text x="760" y="134" class="hdr" text-anchor="middle">one memory for everything</text>
    <rect x="645" y="145" width="230" height="70" rx="8" class="bxi"/>
    <text x="760" y="178" class="lbl" text-anchor="middle">program instructions</text>
    <text x="760" y="200" class="cap" text-anchor="middle">the processor fetches them in turn</text>
    <rect x="645" y="235" width="230" height="70" rx="8" class="bxi"/>
    <text x="760" y="268" class="lbl" text-anchor="middle">program data</text>
    <text x="760" y="290" class="cap" text-anchor="middle">the processor reads and writes it too</text>
  </g>

  <g data-key="cpu">
    <rect x="60" y="110" width="280" height="220" rx="12" class="by"/>
    <text x="200" y="134" class="hdr" text-anchor="middle">processor (CPU)</text>
    <rect x="85" y="145" width="110" height="60" rx="8" class="byi"/>
    <text x="140" y="172" class="lbl" text-anchor="middle">CU</text>
    <text x="140" y="192" class="cap" text-anchor="middle">control</text>
    <rect x="205" y="145" width="110" height="60" rx="8" class="byi"/>
    <text x="260" y="172" class="lbl" text-anchor="middle">ALU</text>
    <text x="260" y="192" class="cap" text-anchor="middle">arithmetic</text>
    <rect x="85" y="230" width="230" height="60" rx="8" class="byi"/>
    <text x="200" y="257" class="lbl" text-anchor="middle">registers</text>
    <text x="200" y="278" class="cap" text-anchor="middle">a few cells right inside the CPU</text>
  </g>

  <g data-key="bus">
    <line x1="344" y1="220" x2="616" y2="220" class="wire" marker-start="url(#vn-arw)" marker-end="url(#vn-arw)"/>
    <text x="480" y="205" class="lbl" text-anchor="middle">one bus</text>
    <text x="480" y="248" class="cap" text-anchor="middle">instructions and data both travel here</text>
  </g>

  <g data-key="cycle">
    <rect x="60" y="360" width="210" height="44" rx="22" class="byi"/>
    <text x="165" y="388" class="cell" text-anchor="middle">1 · fetch instruction</text>
    <line x1="272" y1="382" x2="286" y2="382" class="edge" marker-end="url(#vn-arw)"/>
    <rect x="290" y="360" width="180" height="44" rx="22" class="byi"/>
    <text x="380" y="388" class="cell" text-anchor="middle">2 · decode</text>
    <line x1="472" y1="382" x2="486" y2="382" class="edge" marker-end="url(#vn-arw)"/>
    <rect x="490" y="360" width="160" height="44" rx="22" class="byi"/>
    <text x="570" y="388" class="cell" text-anchor="middle">3 · execute</text>
    <line x1="652" y1="382" x2="666" y2="382" class="edge" marker-end="url(#vn-arw)"/>
    <rect x="670" y="360" width="230" height="44" rx="22" class="byi"/>
    <text x="785" y="388" class="cell" text-anchor="middle">4 · write the result</text>
  </g>

  <g data-key="conflict" data-only="1">
    <text x="480" y="277" class="capr" text-anchor="middle">only one thing crosses the bus per cycle</text>
  </g>

  <g data-key="tl">
    <text x="60" y="432" class="cap">the queue on one bus, cycle by cycle (I: instruction, D: data)</text>
    <rect x="60" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="95" y="466" class="cell" text-anchor="middle">I</text>
    <rect x="138" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="173" y="466" class="cell" text-anchor="middle">D</text>
    <rect x="216" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="251" y="466" class="cell" text-anchor="middle">I</text>
    <rect x="294" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="329" y="466" class="cell" text-anchor="middle">I</text>
    <rect x="372" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="407" y="466" class="cell" text-anchor="middle">D</text>
    <rect x="450" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="485" y="466" class="cell" text-anchor="middle">I</text>
    <rect x="528" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="563" y="466" class="cell" text-anchor="middle">D</text>
    <rect x="606" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="641" y="466" class="cell" text-anchor="middle">I</text>
    <rect x="684" y="440" width="70" height="40" rx="7" class="byi"/>
    <text x="719" y="466" class="cell" text-anchor="middle">I</text>
    <rect x="762" y="440" width="70" height="40" rx="7" class="bxi"/>
    <text x="797" y="466" class="cell" text-anchor="middle">D</text>
  </g>

  <g data-key="cost" data-only="1">
    <text x="60" y="512" class="costr">About every third instruction goes for data: 100 instructions make about 135 trips on one bus.</text>
  </g>

  <text x="60" y="542" class="legend">yellow: processor work and instruction fetch · blue: data · red: what makes us lose time</text>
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
      <div class="step-kicker">Step 1 · the main idea</div>
      <h4>Instructions and data are mixed together in one memory</h4>
      <p>Memory sees no difference between the number 42 and the instruction “add two registers”: both are stored as a set of bits in a cell. The difference appears when the processor reads those bits.</p>
      <p>This makes the machine universal: the same computer calculates salaries, plays “Dota”, and edits text. Only the contents of memory change.</p>
    </div>
    <div class="step-panel" data-on="mem cpu" data-focus="cpu">
      <div class="step-kicker">Step 2 · what is inside the processor</div>
      <h4>Three parts: control, arithmetic, and a few cells of its own</h4>
      <p>The control unit decides which instruction is next and which part gets a signal. The arithmetic logic unit computes. The registers are the processor’s own tiny memory: only a few dozen cells, but each is available in one clock cycle.</p>
      <p>Registers are one more kind of memory in the computer, the fourth. It is the fastest and the smallest.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle" data-focus="cycle">
      <div class="step-kicker">Step 3 · the working cycle</div>
      <h4>Fetch → decode → execute → write back</h4>
      <p>This cycle repeats billions of times per second and has not changed since the 1940s. The first step is always the same: go to memory for the next instruction, because that is where the program is.</p>
      <p>The trip to memory is <em>always</em> in the cycle, even if the instruction computes nothing.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus" data-focus="bus">
      <div class="step-kicker">Step 4 · one route</div>
      <h4>Both trips use the same bus</h4>
      <p>Both the instruction fetch and the data read are memory accesses. They share the same lines because instructions and data are in one memory.</p>
      <p>While there were few instructions, this bothered no one: in the 1940s the processor was slower than memory, not faster.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus conflict" data-focus="conflict">
      <div class="step-kicker">Step 5 · the conflict</div>
      <h4>You cannot take an instruction and data at the same time</h4>
      <p>There is one bus, and only one thing travels on it at any moment. If the processor is pulling data now, the fetch of the next instruction waits, and vice versa.</p>
      <p>This is the <strong>von Neumann bottleneck</strong>: the speed of the whole system is set by the bandwidth of the channel to memory, not by the speed of computation.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus tl" data-focus="tl">
      <div class="step-kicker">Step 6 · how it looks in time</div>
      <h4>The queue: I, D, I, I, D…</h4>
      <p>Each cell shows one use of the bus. Instructions come all the time, and data accesses squeeze in between them. The more heavily a program works with memory, the longer the queue.</p>
      <p>Meanwhile the processor computes nothing: it waits for its cell.</p>
    </div>
    <div class="step-panel" data-on="mem cpu cycle bus tl cost" data-focus="cost">
      <div class="step-kicker">Step 7 · the price in numbers</div>
      <h4>About a third of instructions access data, which adds a third more trips</h4>
      <p>If roughly every third instruction reads or writes data, then 100 instructions take about 135 uses of the bus instead of 100. A third more channel work appears only because the route is shared.</p>
      <p>From here on, architecture developed so as to remove these extra trips without giving up the convenience of the stored program.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-red">
  <strong>Where exactly it breaks:</strong> the von Neumann bottleneck exists because there is one bus, not because the bus is narrow. A wider bus carries more at a time but does not remove the queue: the instruction and the data still travel one after the other.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the stored program made the computer universal and at the same time created competition for the only channel to memory. The solutions in the next parts were invented because of this conflict.
</div>

---

## Part 5. Harvard and the hybrid architecture: caches inside

<p>
  An alternative appeared almost at the same time as the von Neumann architecture. In the <strong>Harvard architecture</strong>, instructions and data are stored separately: in different memory modules with separate buses. The principle was implemented in Howard Aiken’s Harvard Mark I in the late 1930s, hence the name.
</p>

<p>
  The gain is direct: in one clock cycle the processor can receive a new instruction and exchange data at the same time, so the queue from Part 4 does not exist. The loss is direct too: two memory subsystems, twice as many lines, more complex control. In the early years this was expensive, so general-purpose computers took the simpler von Neumann path. Pure Harvard stayed in niches: specialized controllers, signal processors, early microcontrollers.
</p>

<p>
  Later engineers combined the two designs by stacking them in layers. Every modern processor is built this way.
</p>

<div class="stage" id="stageHarv" tabindex="0">
  <div class="stage-figure">
<svg id="hv" viewBox="0 0 960 580" role="img" aria-label="Architectures compared: von Neumann, Harvard, and the hybrid with instruction and data caches">
  <style>
    #hv { font-family: Helvetica, Arial, sans-serif; }
    #hv .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #hv .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #hv .byi { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #hv .ttl { font-size: 16px; font-weight: 700; fill: #111111; }
    #hv .sub { font-size: 12.5px; fill: #5E5850; }
    #hv .big { font-size: 18px; font-weight: 700; fill: #111111; }
    #hv .lbl { font-size: 15px; fill: #111111; }
    #hv .cap { font-size: 12.5px; fill: #5E5850; }
    #hv .capr { font-size: 13px; fill: #C30B0A; }
    #hv .capg { font-size: 13.5px; fill: #4d7a15; }
    #hv .capb { font-size: 13px; fill: #2a5e9b; }
    #hv .wire { stroke: #5E5850; stroke-width: 3.5; fill: none; }
    #hv .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="hv-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="vnc">
    <text x="170" y="120" class="ttl" text-anchor="middle">von Neumann</text>
    <rect x="90" y="150" width="160" height="70" rx="9" class="by"/>
    <text x="170" y="192" class="big" text-anchor="middle">CPU</text>
    <line x1="170" y1="222" x2="170" y2="296" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <text x="182" y="265" class="cap">one bus</text>
    <rect x="90" y="300" width="160" height="90" rx="9" class="bx"/>
    <text x="170" y="334" class="lbl" text-anchor="middle">instructions</text>
    <text x="170" y="360" class="lbl" text-anchor="middle">+ data</text>
  </g>

  <g data-key="hrv">
    <text x="480" y="120" class="ttl" text-anchor="middle">Harvard</text>
    <rect x="400" y="150" width="160" height="70" rx="9" class="by"/>
    <text x="480" y="192" class="big" text-anchor="middle">CPU</text>
    <line x1="430" y1="222" x2="405" y2="296" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <line x1="530" y1="222" x2="555" y2="296" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <text x="480" y="268" class="cap" text-anchor="middle">two buses</text>
    <rect x="340" y="300" width="130" height="90" rx="9" class="bx"/>
    <text x="405" y="334" class="lbl" text-anchor="middle">instructions</text>
    <text x="405" y="360" class="cap" text-anchor="middle">own memory</text>
    <rect x="490" y="300" width="130" height="90" rx="9" class="bx"/>
    <text x="555" y="334" class="lbl" text-anchor="middle">data</text>
    <text x="555" y="360" class="cap" text-anchor="middle">own memory</text>
  </g>

  <g data-key="mix">
    <text x="800" y="105" class="ttl" text-anchor="middle">hybrid</text>
    <text x="800" y="126" class="sub" text-anchor="middle">modified Harvard</text>
    <rect x="700" y="150" width="200" height="120" rx="10" class="by"/>
    <text x="800" y="176" class="lbl" text-anchor="middle">CPU</text>
    <rect x="715" y="190" width="80" height="55" rx="7" class="byi"/>
    <text x="755" y="213" class="cap" text-anchor="middle">i-cache</text>
    <text x="755" y="233" class="cap" text-anchor="middle">instructions</text>
    <rect x="805" y="190" width="80" height="55" rx="7" class="byi"/>
    <text x="845" y="213" class="cap" text-anchor="middle">d-cache</text>
    <text x="845" y="233" class="cap" text-anchor="middle">data</text>
    <line x1="800" y1="272" x2="800" y2="336" class="wire" marker-start="url(#hv-arw)" marker-end="url(#hv-arw)"/>
    <text x="812" y="310" class="cap">one bus to the outside</text>
    <rect x="720" y="340" width="160" height="90" rx="9" class="bx"/>
    <text x="800" y="374" class="lbl" text-anchor="middle">one memory</text>
    <text x="800" y="400" class="cap" text-anchor="middle">instructions + data</text>
  </g>

  <g data-key="cost" data-only="1">
    <text x="340" y="462" class="capr">Two memories and twice as many lines: in the 1940s this was too expensive.</text>
  </g>

  <g data-key="where" data-only="1">
    <text x="340" y="486" class="capb">So pure Harvard moved to microcontrollers and signal processors.</text>
  </g>

  <g data-key="nums" data-only="1">
    <text x="560" y="512" class="capb">95% cache hits → 16.6 cycles per access on average</text>
    <text x="560" y="535" class="capb">99% hits → 6.52 cycles instead of 256 with no cache</text>
  </g>

  <g data-key="pview" data-only="1">
    <text x="40" y="512" class="capg">The programmer still sees one memory,</text>
    <text x="40" y="535" class="capg">the split is hidden inside the processor.</text>
  </g>

  <text x="40" y="562" class="legend">yellow: the processor and its fast memory · blue: main memory and buses · red: the price of the solution</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="vnc" data-focus="vnc">
      <div class="step-kicker">Step 1 · the starting point</div>
      <h4>On the left is what we have already built</h4>
      <p>One memory, one bus, a queue of instructions and data. A simple and cheap design that became the standard for the first generations of computers.</p>
      <p>Remember this picture: each of the next two diagrams differs from it in exactly one detail.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv" data-focus="hrv">
      <div class="step-kicker">Step 2 · separation</div>
      <h4>Harvard: two stores and two roads</h4>
      <p>Instructions are in one memory, data is in another, and each has its own channel. Now the next instruction is fetched and the data is read at the same time, and the queue from the previous scene disappears.</p>
      <p>But the program cannot simply be changed like data: it is in a different memory. This is both a protection and a limitation.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv cost" data-focus="cost">
      <div class="step-kicker">Step 3 · the price</div>
      <h4>Speed is bought by doubling the hardware</h4>
      <p>Two memory subsystems mean twice as many lines, separate controllers, and more complex control. At a time when every kilobyte of memory was expensive, this outweighed the gain.</p>
      <p>Engineers had to choose: a simple design that is slow, or a fast one that does not pay off.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv cost where" data-focus="where">
      <div class="step-kicker">Step 4 · where it stayed</div>
      <h4>Niches where the program does not change</h4>
      <p>In a washing machine’s microcontroller or in a signal processor, the program is written once and for all, while the data stream is dense. Separate memories fit there best, and the lost flexibility does not matter.</p>
      <p>A general-purpose computer, though, has to run any program the user has just downloaded.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv mix" data-focus="mix">
      <div class="step-kicker">Step 5 · the compromise</div>
      <h4>Von Neumann outside, Harvard inside</h4>
      <p>A modern processor keeps a <strong>cache</strong> inside: a small, very fast memory with copies of frequently used instructions and data. This cache is split: an i-cache for instructions and a d-cache for data, each with its own path inside the processor.</p>
      <p>Outside, there is still one memory: the programming model does not change, and the conflict between the two streams is resolved where it hurts most.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv mix nums" data-focus="nums">
      <div class="step-kicker">Step 6 · how much this gives</div>
      <h4>The cache pays off because what we need is almost always there</h4>
      <p>Accessing the first-level cache costs about 4 cycles, and a miss costs the full
      256. With a hit rate of <code>p</code>, the average access is computed like this:</p>
      <div class="math-display" data-tex="\bar{t} = p\cdot 4 + (1-p)\cdot 256"></div>
      <p>With <code>p = 0.95</code> we get 16.6 cycles, and with <code>p = 0.99</code> we get 6.52 cycles.</p>
      <p>Compare this with 256 cycles without a cache: the nearly fortyfold difference comes not from faster wires but from the fact that most accesses never reach the wires.</p>
    </div>
    <div class="step-panel" data-on="vnc hrv mix nums pview" data-focus="pview">
      <div class="step-kicker">Step 7 · what the programmer sees</div>
      <h4>None of this is visible from outside</h4>
      <p>For the program, memory is still one continuous space: code and data live in a shared address space. The caches, their split, and the loading of 64-byte lines are handled by the processor.</p>
      <p>Almost all modern CPUs (Intel, AMD, ARM) are built this way, and so are GPUs and digital signal processors.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-blue">
  <strong>Cache is not cash:</strong> the spelling <code>cache</code> comes from the French <em>cacher</em>, “to hide”. It is a store of recently used data hidden from the programmer, not money.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a modern processor combines both designs: von Neumann on the outside for convenience, Harvard on the inside for speed. The whole gain rests on a high cache hit rate.
</div>

---

## Part 6. The speed ladder: where the whole design comes from

<p>
  We have come across several numbers: 256 cycles to RAM, 4 cycles to the cache, 98.5% of the time spent waiting. Let’s put them in one row: it explains the rest of the computer’s design.
</p>

<p>
  Take our processor with a clock rate of 3.2 GHz. One cycle lasts 0.3125 nanoseconds. Now we simply convert the access time of each kind of memory into cycles: what a trip in each direction costs the processor.
</p>

<div class="stage" id="stageHier" tabindex="0">
  <div class="stage-figure">
<svg id="hr" viewBox="0 0 960 540" role="img" aria-label="A logarithmic scale of latencies: registers, caches, main memory, storage, network">
  <style>
    #hr { font-family: Helvetica, Arial, sans-serif; }
    #hr .b1 { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #hr .b2 { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #hr .b3 { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #hr .val { font-size: 12.5px; fill: #5E5850; }
    #hr .tick { font-size: 12.5px; fill: #111111; }
    #hr .nm  { font-size: 14px; fill: #111111; }
    #hr .hd  { font-size: 13px; fill: #5E5850; }
    #hr .hu  { font-size: 12.5px; fill: #2a5e9b; }
    #hr .cap { font-size: 13px; fill: #5E5850; }
    #hr .capg { font-size: 14px; fill: #4d7a15; }
    #hr .base { stroke: #5E5850; stroke-width: 1.4; }
    #hr .legend { font-size: 13px; fill: #5E5850; }
  </style>

  <text x="30" y="32" class="cap">how long the processor waits for an answer · bar height grows logarithmically</text>
  <line x1="20" y1="400" x2="940" y2="400" class="base"/>

  <g data-key="regs">
    <rect x="30" y="381" width="100" height="19" class="b1"/>
    <text x="80" y="355" class="val" text-anchor="middle">0.3 ns</text>
    <text x="80" y="372" class="tick" text-anchor="middle">1 cycle</text>
    <text x="80" y="422" class="nm" text-anchor="middle">registers</text>
  </g>

  <g data-key="caches">
    <rect x="145" y="358" width="100" height="42" class="b1"/>
    <text x="195" y="332" class="val" text-anchor="middle">1.25 ns</text>
    <text x="195" y="349" class="tick" text-anchor="middle">4 cycles</text>
    <text x="195" y="422" class="nm" text-anchor="middle">L1 cache</text>
    <rect x="260" y="338" width="100" height="62" class="b1"/>
    <text x="310" y="312" class="val" text-anchor="middle">4.4 ns</text>
    <text x="310" y="329" class="tick" text-anchor="middle">14 cycles</text>
    <text x="310" y="422" class="nm" text-anchor="middle">L2 cache</text>
    <rect x="375" y="320" width="100" height="80" class="b1"/>
    <text x="425" y="294" class="val" text-anchor="middle">12.5 ns</text>
    <text x="425" y="311" class="tick" text-anchor="middle">40 cycles</text>
    <text x="425" y="422" class="nm" text-anchor="middle">L3 cache</text>
  </g>

  <g data-key="ram">
    <rect x="490" y="290" width="100" height="110" class="b2"/>
    <text x="540" y="264" class="val" text-anchor="middle">80 ns</text>
    <text x="540" y="281" class="tick" text-anchor="middle">256 cycles</text>
    <text x="540" y="422" class="nm" text-anchor="middle">RAM</text>
  </g>

  <g data-key="disk">
    <rect x="605" y="172" width="100" height="228" class="b2"/>
    <text x="655" y="146" class="val" text-anchor="middle">0.1 ms</text>
    <text x="655" y="163" class="tick" text-anchor="middle">320K cycles</text>
    <text x="655" y="422" class="nm" text-anchor="middle">NVMe SSD</text>
    <rect x="720" y="100" width="100" height="300" class="b3"/>
    <text x="770" y="74" class="val" text-anchor="middle">8 ms</text>
    <text x="770" y="91" class="tick" text-anchor="middle">25.6M cycles</text>
    <text x="770" y="422" class="nm" text-anchor="middle">hard disk</text>
  </g>

  <g data-key="net">
    <rect x="835" y="78" width="100" height="322" class="b3"/>
    <text x="885" y="52" class="val" text-anchor="middle">30 ms</text>
    <text x="885" y="69" class="tick" text-anchor="middle">96M cycles</text>
    <text x="885" y="422" class="nm" text-anchor="middle">network ping</text>
  </g>

  <g data-key="human" data-only="1">
    <text x="30" y="448" class="hd">now imagine that one processor cycle lasts one second:</text>
    <text x="80" y="472" class="hu" text-anchor="middle">1 second</text>
    <text x="195" y="472" class="hu" text-anchor="middle">4 seconds</text>
    <text x="310" y="472" class="hu" text-anchor="middle">14 seconds</text>
    <text x="425" y="472" class="hu" text-anchor="middle">40 seconds</text>
    <text x="540" y="472" class="hu" text-anchor="middle">4 minutes</text>
    <text x="655" y="472" class="hu" text-anchor="middle">3.7 days</text>
    <text x="770" y="472" class="hu" text-anchor="middle">296 days</text>
    <text x="885" y="472" class="hu" text-anchor="middle">3 years</text>
  </g>

  <g data-key="rule" data-only="1">
    <text x="30" y="500" class="capg">The whole architecture of a computer helps it stay in the left half of this scale more often.</text>
  </g>

  <text x="30" y="526" class="legend">yellow: memory inside the processor · blue: memory outside · red: what is measured in milliseconds</text>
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
      <div class="step-kicker">Step 1 · the zero mark</div>
      <h4>Registers: the data is already there</h4>
      <p>A few dozen cells right inside the processor. Accessing them costs nothing: the value is available in the same cycle in which it is needed.</p>
      <p>This is our reference. For everything else on the scale we count how many times slower it is.</p>
    </div>
    <div class="step-panel" data-on="regs caches" data-focus="caches">
      <div class="step-kicker">Step 2 · three levels of cache</div>
      <h4>L1, L2, L3: small and fast, then larger and slower</h4>
      <p>Cache is built in levels because fast memory is expensive and has to be physically small, or the signal will not get across in time. L1, a few tens of kilobytes, answers in 4 cycles; L3, tens of megabytes, answers in 40.</p>
      <p>The scale is logarithmic, and the three cache levels look like neighbors on it. Compared with what comes next, they are neighbors.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram" data-focus="ram">
      <div class="step-kicker">Step 3 · leaving the processor</div>
      <h4>RAM: 256 cycles, and that is still fast</h4>
      <p>The very first step outside the processor costs 256 cycles of waiting. This number is the reason for the cache, for loading whole lines of 64 bytes, and for the processor’s habit of guessing what will be needed next.</p>
      <p>And RAM is considered fast.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk" data-focus="disk">
      <div class="step-kicker">Step 4 · storage</div>
      <h4>Disk: a different order of magnitude, not just “slower”</h4>
      <p>An NVMe SSD answers in about 0.1 milliseconds, which is 320 thousand cycles. A hard disk with a mechanical head answers in about 8 milliseconds, or 25.6 million cycles.</p>
      <p>The gap between RAM and an SSD is larger than the gap between the cache and RAM, so the operating system tries hard to keep what is needed in memory.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk net" data-focus="net">
      <div class="step-kicker">Step 5 · the far edge</div>
      <h4>Network: here the processor sends and forgets</h4>
      <p>A 30-millisecond ping equals 96 million cycles. Waiting for the answer and doing nothing is not an option here: almost two frames of a game could be drawn in that time.</p>
      <p>So network operations are always asynchronous: send the packet and go do something else.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk net human" data-focus="human">
      <div class="step-kicker">Step 6 · the scale in human terms</div>
      <h4>If a cycle lasted one second</h4>
      <p>Then a trip to the L1 cache would take 4 seconds, to RAM 4 minutes, to the SSD almost four days, to the hard disk 296 days, and to the network three years. All of this on the scale of a single processor operation.</p>
      <p>That is why engineers are ready to complicate the design for every access they can save.</p>
    </div>
    <div class="step-panel" data-on="regs caches ram disk net human rule" data-focus="rule">
      <div class="step-kicker">Step 7 · what this was for</div>
      <h4>This scale explains the computer’s design</h4>
      <p>Caches, separate channels to memory, a chipset for slow peripherals, a graphics card with its own memory: all these solutions appear where the next step of the scale becomes too expensive.</p>
      <p>Now let’s assemble a modern board with this scale in mind.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the speeds of a computer’s components differ by orders of magnitude, and the whole architecture is built to step one level down as rarely as possible.
</div>

---

## Part 7. The modern board: the processor took over the fast devices

<p>
  In a real computer, the highway that connects everything is the <strong>motherboard</strong>. The name is historical: in the 1980s daughterboards were plugged into it, and in general all devices connect to it. Each connector on the board is in effect a bus: a place where a module plugs in and starts talking to the others.
</p>

<div class="callout-blue">
  <strong>A bit of slang:</strong> the Russian term for “motherboard” is long, so people shortened it to “materinka” and “mat” (“mother”). Enthusiasts overclocked processors and memory beyond factory speeds, the boards sometimes did not survive it, and in conversation this came out as “my mother died”. Said in a smoking room, the phrase made a strong impression on the uninitiated.
</div>

<p>
  Over thirty years the logic of the connections has changed. All components used to hang on a shared bus, and two controller chips stood next to the processor: the <strong>northbridge</strong> (memory, graphics card, fast buses) and the <strong>southbridge</strong> (everything slow). Today there is no northbridge: its functions have moved inside the processor. The southbridge remained and is called the <strong>chipset</strong>.
</p>

<div class="stage" id="stageBoard" tabindex="0">
  <div class="stage-figure">
<svg id="mb" viewBox="0 0 960 600" role="img" aria-label="A modern board: the processor connects directly to memory, the graphics card, and storage; the chipset serves slow peripherals">
  <style>
    #mb { font-family: Helvetica, Arial, sans-serif; }
    #mb .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mb .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #mb .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 8 7; }
    #mb .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #mb .mid { font-size: 18px; font-weight: 700; fill: #111111; }
    #mb .lbl { font-size: 16px; fill: #111111; }
    #mb .cap { font-size: 13px; fill: #5E5850; }
    #mb .capb { font-size: 13px; fill: #2a5e9b; }
    #mb .capr { font-size: 13px; fill: #C30B0A; }
    #mb .fast { stroke: #3576C0; stroke-width: 4; fill: none; }
    #mb .slowl { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #mb .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mb-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="mb-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="board">
    <rect x="25" y="45" width="910" height="520" rx="16" class="frame"/>
    <text x="930" y="36" class="cap" text-anchor="end">motherboard: all the connectors on it are buses</text>
  </g>

  <g data-key="cpu">
    <rect x="380" y="180" width="200" height="120" rx="10" class="by"/>
    <text x="480" y="228" class="big" text-anchor="middle">CPU</text>
    <text x="480" y="254" class="cap" text-anchor="middle">memory controller inside,</text>
    <text x="480" y="276" class="cap" text-anchor="middle">PCIe lanes inside too</text>
  </g>

  <g data-key="ram">
    <rect x="60" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="175" y="222" class="lbl" text-anchor="middle">DDR5-6400 RAM</text>
    <text x="175" y="250" class="cap" text-anchor="middle">2 channels, 51.2 GB/s each</text>
    <text x="175" y="274" class="cap" text-anchor="middle">together 102.4 GB/s</text>
    <line x1="292" y1="215" x2="376" y2="215" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
    <line x1="292" y1="265" x2="376" y2="265" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
  </g>

  <g data-key="gpu">
    <rect x="670" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="785" y="222" class="lbl" text-anchor="middle">Graphics card (GPU)</text>
    <text x="785" y="250" class="cap" text-anchor="middle">PCIe ×16</text>
    <text x="785" y="274" class="cap" text-anchor="middle">with its own video memory</text>
    <line x1="584" y1="240" x2="666" y2="240" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
  </g>

  <g data-key="nvme">
    <rect x="380" y="60" width="200" height="80" rx="10" class="bx"/>
    <text x="480" y="98" class="lbl" text-anchor="middle">NVMe SSD</text>
    <text x="480" y="122" class="cap" text-anchor="middle">PCIe ×4 · about 7 GB/s</text>
    <line x1="480" y1="144" x2="480" y2="176" class="fast" marker-start="url(#mb-arb)" marker-end="url(#mb-arb)"/>
  </g>

  <g data-key="chip">
    <rect x="380" y="380" width="200" height="90" rx="10" class="by"/>
    <text x="480" y="418" class="mid" text-anchor="middle">Chipset</text>
    <text x="480" y="444" class="cap" text-anchor="middle">former southbridge</text>
    <line x1="480" y1="304" x2="480" y2="376" class="slowl" marker-start="url(#mb-arg)" marker-end="url(#mb-arg)"/>
    <text x="492" y="346" class="cap">one DMI bus</text>
  </g>

  <g data-key="slow">
    <line x1="470" y1="470" x2="160" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <line x1="476" y1="472" x2="380" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <line x1="486" y1="472" x2="595" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <line x1="492" y1="470" x2="810" y2="486" class="slowl" marker-end="url(#mb-arg)"/>
    <rect x="60" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="155" y="516" class="cap" text-anchor="middle">SATA · disks</text>
    <text x="155" y="537" class="cap" text-anchor="middle">0.55 GB/s</text>
    <rect x="280" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="375" y="516" class="cap" text-anchor="middle">USB · mouse, keyboard</text>
    <text x="375" y="537" class="cap" text-anchor="middle">polled 1000 times per second</text>
    <rect x="500" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="595" y="516" class="cap" text-anchor="middle">Sound</text>
    <text x="595" y="537" class="cap" text-anchor="middle">speakers, headphones</text>
    <rect x="720" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="815" y="516" class="cap" text-anchor="middle">Ethernet / Wi-Fi</text>
    <text x="815" y="537" class="cap" text-anchor="middle">ping about 30 ms</text>
  </g>

  <g data-key="bridges" data-only="1">
    <text x="60" y="360" class="capr">1990s: northbridge is a separate chip</text>
    <text x="60" y="386" class="capr">it ran memory and the graphics card</text>
    <text x="60" y="412" class="capr">today it is all inside the processor</text>
  </g>

  <g data-key="speeds" data-only="1">
    <text x="620" y="360" class="capb">fast: straight to the processor</text>
    <text x="620" y="386" class="capb">slow: through the chipset</text>
    <text x="620" y="412" class="capb">there is no single shared bus now</text>
  </g>

  <text x="30" y="586" class="legend">yellow: what controls · blue: memory and devices · thick blue line: fast bus · thin gray line: slow bus</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="board" data-focus="board">
      <div class="step-kicker">Step 1 · the base</div>
      <h4>The board is the diagram from Part 3 made real</h4>
      <p>The processor socket, the memory slots, the PCIe slot for the graphics card, the M.2 connector for storage, the row of USB ports: each of them is a bus with its own protocol.</p>
      <p>The set of components is the same one we have been building from the start. What changed is the logic of the connections, and that is what we will look at.</p>
    </div>
    <div class="step-panel" data-on="board cpu" data-focus="cpu">
      <div class="step-kicker">Step 2 · the center</div>
      <h4>Today the processor is also a communication hub</h4>
      <p>A modern CPU contains a memory controller and dozens of PCIe lanes. So the processor not only computes but also serves the connections of the fastest devices itself.</p>
      <p>This is what “the northbridge moved inside” means: the shorter the path to memory, the fewer of the waiting cycles from Part 6.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram" data-focus="ram">
      <div class="step-kicker">Step 3 · memory</div>
      <h4>Memory is connected directly, and by more than one channel</h4>
      <p>DDR5 modules sit on their own lines that go straight to the processor. Each channel gives 8 bytes × 6.4 billion transfers = 51.2 GB/s, and two channels give 102.4 GB/s.</p>
      <p>The latency hardly changes: channels add bandwidth, but the 256 cycles of waiting remain.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu" data-focus="gpu">
      <div class="step-kicker">Step 4 · graphics</div>
      <h4>The graphics card: a separate computer on a fast bus</h4>
      <p>A GPU has its own memory and thousands of simple compute units, and it is connected to the processor over PCIe ×16. The processor does not draw the frame itself: it prepares the commands and the scene data, and the graphics card builds the image.</p>
      <p>That is why graphics connects directly to the CPU: they exchange data every frame, up to hundreds of times per second.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme" data-focus="nvme">
      <div class="step-kicker">Step 5 · fast storage</div>
      <h4>An NVMe SSD is also connected directly to the processor</h4>
      <p>NVMe is a protocol for accessing an SSD over PCIe lanes instead of the old SATA. This explains the difference in numbers: about 7 GB/s against 0.55 GB/s.</p>
      <p>Once storage became fast, keeping it on the slow branch became wasteful, so it joined memory and the graphics card.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme chip slow" data-focus="chip slow">
      <div class="step-kicker">Step 6 · everything else</div>
      <h4>The chipset takes on the slow peripherals</h4>
      <p>Mouse, keyboard, sound, network, SATA disks, old expansion slots: all of this goes to the chipset, which passes ready-made events to the processor over one bus (Intel calls it DMI).</p>
      <p>There is no point in spending processor lanes on a device that is polled a thousand times per second when the processor itself makes 3.2 billion cycles in the same time.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme chip slow bridges" data-focus="bridges">
      <div class="step-kicker">Step 7 · how it used to be</div>
      <h4>Two bridges instead of one chipset</h4>
      <p>In the 1990s and 2000s two controllers stood next to the processor. The northbridge handled memory, the graphics card, and high-speed buses; the southbridge handled disks, USB, sound, and everything slow.</p>
      <p>The northbridge did not become unnecessary. It moved inside the processor, where the path is shorter and the latency is lower.</p>
    </div>
    <div class="step-panel" data-on="board cpu ram gpu nvme chip slow speeds" data-focus="speeds">
      <div class="step-kicker">Step 8 · how to read the diagram</div>
      <h4>Divided by speed, not by purpose</h4>
      <p>Everything fast (memory, graphics card, NVMe) is connected to the processor by dedicated buses. Everything slow is gathered behind the chipset. The single shared bus of the original diagram no longer exists: each thick blue line in the picture is a separate highway.</p>
      <p>The exact set of lanes depends on the processor: different product lines (Core, Ryzen, Xeon, EPYC) have different numbers of PCIe lanes and memory channels, and sometimes the graphics is built right into the CPU.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a modern board repeats the diagram from Part 3, rebuilt by one rule: the faster the device, the shorter its path to the processor, up to moving the controller onto the processor die.
</div>

---

## Part 8. Two scenarios: launching a game and pressing a button

<p>
  The diagram is complete, so let’s test it. Take an ordinary story: you double-clicked a game icon on the desktop. The map in the scene below is the same as in Part 7, and not a single block has moved. Only the arrows are new: they show the path the signal takes.
</p>

<div class="stage" id="stageGame" tabindex="0">
  <div class="stage-figure">
<svg id="gm" viewBox="0 0 960 600" role="img" aria-label="The signal path when a game starts: from a mouse click to the first frame on the monitor">
  <style>
    #gm { font-family: Helvetica, Arial, sans-serif; }
    #gm .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #gm .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #gm .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #gm .frame { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 8 7; }
    #gm .big { font-size: 21px; font-weight: 700; fill: #111111; }
    #gm .mid { font-size: 18px; font-weight: 700; fill: #111111; }
    #gm .lbl { font-size: 16px; fill: #111111; }
    #gm .cap { font-size: 13px; fill: #5E5850; }
    #gm .note { font-size: 13px; fill: #2a5e9b; }
    #gm .link { stroke: #C9C4B8; stroke-width: 2; fill: none; }
    #gm .flow { stroke: #3576C0; stroke-width: 5; fill: none; }
    #gm .bdg { fill: #C29E08; }
    #gm .bdgt { font-size: 15px; font-weight: 700; fill: #FFFFFF; }
    #gm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="gm-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
  </defs>

  <g data-key="base">
    <rect x="25" y="45" width="910" height="520" rx="16" class="frame"/>
    <text x="930" y="36" class="cap" text-anchor="end">the same board as in the previous scene</text>
    <rect x="380" y="180" width="200" height="120" rx="10" class="by"/>
    <text x="480" y="235" class="big" text-anchor="middle">CPU</text>
    <text x="480" y="262" class="cap" text-anchor="middle">runs the game code</text>
    <rect x="60" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="175" y="228" class="lbl" text-anchor="middle">DDR5 RAM</text>
    <text x="175" y="256" class="cap" text-anchor="middle">102.4 GB/s</text>
    <rect x="670" y="180" width="230" height="120" rx="10" class="bx"/>
    <text x="785" y="228" class="lbl" text-anchor="middle">Graphics card (GPU)</text>
    <text x="785" y="256" class="cap" text-anchor="middle">builds frames</text>
    <rect x="380" y="60" width="200" height="80" rx="10" class="bx"/>
    <text x="480" y="98" class="lbl" text-anchor="middle">NVMe SSD</text>
    <text x="480" y="122" class="cap" text-anchor="middle">game files, 8 GB</text>
    <rect x="670" y="60" width="230" height="80" rx="10" class="bg"/>
    <text x="785" y="98" class="lbl" text-anchor="middle">Monitor and speakers</text>
    <text x="785" y="122" class="cap" text-anchor="middle">first screen of the game</text>
    <rect x="380" y="380" width="200" height="90" rx="10" class="by"/>
    <text x="480" y="418" class="mid" text-anchor="middle">Chipset</text>
    <text x="480" y="444" class="cap" text-anchor="middle">DMI bus to the processor</text>
    <rect x="280" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="375" y="516" class="cap" text-anchor="middle">USB · mouse</text>
    <text x="375" y="537" class="cap" text-anchor="middle">double-click</text>
    <rect x="60" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="155" y="516" class="cap" text-anchor="middle">SATA · old disks</text>
    <text x="155" y="537" class="cap" text-anchor="middle">not involved</text>
    <rect x="500" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="595" y="516" class="cap" text-anchor="middle">Sound</text>
    <text x="595" y="537" class="cap" text-anchor="middle">startup jingle</text>
    <rect x="720" y="490" width="190" height="60" rx="9" class="bx"/>
    <text x="815" y="516" class="cap" text-anchor="middle">Ethernet / Wi-Fi</text>
    <text x="815" y="537" class="cap" text-anchor="middle">waits its turn</text>
    <line x1="292" y1="240" x2="376" y2="240" class="link"/>
    <line x1="584" y1="240" x2="666" y2="240" class="link"/>
    <line x1="480" y1="144" x2="480" y2="176" class="link"/>
    <line x1="785" y1="144" x2="785" y2="176" class="link"/>
    <line x1="480" y1="304" x2="480" y2="376" class="link"/>
    <line x1="470" y1="472" x2="380" y2="487" class="link"/>
    <line x1="490" y1="472" x2="595" y2="487" class="link"/>
    <line x1="466" y1="470" x2="160" y2="487" class="link"/>
    <line x1="494" y1="470" x2="810" y2="487" class="link"/>
  </g>

  <g data-key="s1" data-only="1">
    <line x1="380" y1="487" x2="466" y2="473" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="330" cy="470" r="15" class="bdg"/>
    <text x="330" y="476" class="bdgt" text-anchor="middle">1</text>
  </g>

  <g data-key="s2" data-only="1">
    <line x1="480" y1="376" x2="480" y2="306" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="430" cy="340" r="15" class="bdg"/>
    <text x="430" y="346" class="bdgt" text-anchor="middle">2</text>
  </g>

  <g data-key="s3" data-only="1">
    <line x1="468" y1="176" x2="468" y2="146" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="420" cy="160" r="15" class="bdg"/>
    <text x="420" y="166" class="bdgt" text-anchor="middle">3</text>
  </g>

  <g data-key="s4" data-only="1">
    <line x1="492" y1="146" x2="492" y2="176" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="540" cy="160" r="15" class="bdg"/>
    <text x="540" y="166" class="bdgt" text-anchor="middle">4</text>
  </g>

  <g data-key="s5" data-only="1">
    <line x1="376" y1="240" x2="296" y2="240" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="335" cy="320" r="15" class="bdg"/>
    <text x="335" y="326" class="bdgt" text-anchor="middle">5</text>
    <text x="250" y="352" class="note">code, textures in memory</text>
  </g>

  <g data-key="s6" data-only="1">
    <circle cx="560" cy="196" r="15" class="bdg"/>
    <text x="560" y="202" class="bdgt" text-anchor="middle">6</text>
    <text x="480" y="332" class="note" text-anchor="middle">the processor runs the game code</text>
  </g>

  <g data-key="s7" data-only="1">
    <line x1="584" y1="240" x2="664" y2="240" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="625" cy="205" r="15" class="bdg"/>
    <text x="625" y="211" class="bdgt" text-anchor="middle">7</text>
  </g>

  <g data-key="s8" data-only="1">
    <line x1="785" y1="176" x2="785" y2="146" class="flow" marker-end="url(#gm-arb)"/>
    <circle cx="735" cy="160" r="15" class="bdg"/>
    <text x="735" y="166" class="bdgt" text-anchor="middle">8</text>
  </g>

  <text x="30" y="586" class="legend">blue arrow: where data is going now · yellow circle: step number · gray line: not working now</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="base s1" data-focus="s1">
      <div class="step-kicker">Step 1 · input</div>
      <h4>The mouse registers two quick clicks</h4>
      <p>The input device detects that there were two clicks and that they came in quick succession, and passes the event to the USB controller, which is connected to the chipset. The mouse is polled about a thousand times per second: very rarely for a processor, too often for a person to notice.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2" data-focus="s2">
      <div class="step-kicker">Step 2 · the slow branch</div>
      <h4>The chipset forwards the event to the processor</h4>
      <p>The chipset receives the event from the input controller and sends it on over the DMI bus. Here you can see why it is needed: the processor does not poll the mouse itself but receives a ready-made event.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3" data-focus="s3">
      <div class="step-kicker">Step 3 · the decision</div>
      <h4>The processor understands that it has to launch the game</h4>
      <p>Together with the operating system and the drivers, the processor interprets the double-click on the icon as a launch command and forms a request to storage: read the executable file and the resources.</p>
      <p>The request itself takes a few cycles. Then the waiting begins.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4" data-focus="s4">
      <div class="step-kicker">Step 4 · reading from disk</div>
      <h4>The SSD delivers 8 gigabytes, and this is the longest part</h4>
      <p>At about 7 GB/s, reading 8 GB takes about 1.14 seconds. In the same time the processor could make 3.7 billion cycles, so it does not sit idle: the operating system switches it to other tasks.</p>
      <p>An old hard disk would take about 53 seconds to read the same 8 GB. That is where long loading screens came from.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5" data-focus="s5">
      <div class="step-kicker">Step 5 · moving into RAM</div>
      <h4>Code and resources settle in main memory</h4>
      <p>The data flows through the memory controller inside the processor straight into RAM. From then on the game lives there: 256 cycles to memory is expensive, but 1250 times cheaper than going to the SSD every time.</p>
      <p>That is why the amount of RAM matters so much for games: if the game does not fit, data has to be loaded from storage while you play.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5 s6" data-focus="s6">
      <div class="step-kicker">Step 6 · execution</div>
      <h4>The usual cycle from Part 4 begins</h4>
      <p>The processor executes the game code step by step: it handles input, computes physics and logic, and prepares commands for the graphics card. It takes instructions and data from that same single memory, and each cache miss costs it hundreds of cycles.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5 s6 s7" data-focus="s7">
      <div class="step-kicker">Step 7 · rendering</div>
      <h4>The graphics card builds the scene and assembles the frame</h4>
      <p>The GPU receives commands from the processor, builds the three-dimensional scene, and forms the image. A 1920×1080 frame has about 2.07 million pixels, and at 60 frames per second each frame gets 16.7 ms, which is 53 million processor cycles.</p>
      <p>The work is divided like this: the CPU decides what happens in the world, and the GPU decides how it looks.</p>
    </div>
    <div class="step-panel" data-on="base s1 s2 s3 s4 s5 s6 s7 s8" data-focus="s8">
      <div class="step-kicker">Step 8 · output</div>
      <h4>The first screen of the game and the startup sound</h4>
      <p>The finished frame goes to the video output and the monitor shows it, while the audio path plays the jingle through the chipset. The circle from Part 2 is closed: input, processing, storage, output.</p>
      <p>The whole journey took about a second, and almost all of that second went into reading from storage.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### The second scenario: you pressed a button in a game that is already running

<p>
  The game is running and you cast a spell. The route is similar, but the load falls on other parts of the diagram: storage is almost not needed, but the network appears, because other players have to be told what happened.
</p>

<table class="shape-table">
  <tr><th>Step</th><th>Launching the game</th><th>Pressing a button in the game</th></tr>
  <tr><td>1</td><td>the mouse registers a double-click</td><td>the keyboard or mouse registers a press</td></tr>
  <tr><td>2</td><td>the chipset passes the event to the CPU</td><td>the same, over the same DMI bus</td></tr>
  <tr><td>3</td><td>the CPU decides to launch the game and turns to the SSD</td><td>the CPU matches the press with the game context and computes damage and effects</td></tr>
  <tr><td>4</td><td>the SSD delivers 8 GB of files</td><td>storage is not needed: everything is already in RAM</td></tr>
  <tr><td>5</td><td>the data settles in RAM</td><td>the CPU updates the state of the world in RAM: health, effects, positions</td></tr>
  <tr><td>6</td><td>the CPU starts executing the game code</td><td>the CPU builds a network packet and hands it to the network controller</td></tr>
  <tr><td>7</td><td>the GPU builds the first frame</td><td>the GPU draws the spell animation and effects</td></tr>
  <tr><td>8</td><td>the monitor and speakers present the intro</td><td>the monitor shows a flash, the sound system plays the effect</td></tr>
</table>

<p>
  The logic is the same: data enters the system through input devices or from storage, the processor handles it, memory keeps the intermediate results, buses connect the modules, and the result goes out. The only difference is which part of the diagram carries more load: at launch it is storage, in the game it is memory, the graphics card, and the network.
</p>

<div class="callout-yellow">
  <strong>A practical detail:</strong> a packet flies to the other players and comes back in 30 ms, which is 96 million processor cycles. So the game never waits for the network before showing you the next frame: it draws a predicted result, and the reply corrects the picture if needed when it arrives.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the scenarios differ in which step of the speed ladder comes into play. That step determines what you will feel: a long load, stuttering, or lag.
</div>

---

## Part 9. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>Architecture describes rules of interaction, not a list of parts.</strong> The same set of components can be connected in different ways, and that is how machines will differ.</li>

  <li><strong>The central part consists of the processor and internal memory.</strong> RAM serves the work and lives while there is power; ROM serves power-on, when RAM is still empty.</li>

  <li><strong>Peripherals are divided by task, not by connector:</strong> input, output, external storage, network. Any device falls into one of these four groups.</li>

  <li><strong>The bus consists of three groups of lines.</strong> Address (where, one-way), data (what, two-way), control (which operation and when). The bus-and-module principle grew out of this.</li>

  <li><strong>Von Neumann: instructions and data in one memory.</strong> This made the computer universal and at the same time created a bottleneck: a single channel that instruction fetches and data accesses compete for.</li>

  <li><strong>Harvard separates memory and buses, and the hybrid architecture hides this inside.</strong> From the outside the processor is von Neumann; inside it has a separate i-cache and d-cache. The programming model does not change.</li>

  <li><strong>The main numbers show waiting.</strong> Register 1 cycle, L1 cache 4, RAM 256, SSD 320 thousand, hard disk 25.6 million, network 96 million.</li>

  <li><strong>A modern board is divided by speed.</strong> Memory, the graphics card, and NVMe are connected to the processor by separate buses; everything slow is gathered behind the chipset; the northbridge moved inside the CPU, and the southbridge became the chipset.</li>

  <li><strong>Any scenario can be read off the diagram.</strong> Input → chipset → CPU → memory or storage → GPU → output. The only thing that changes is which link turns out to be the slowest this time.</li>
</ol>

<p>
  Remember the speed ladder. The processor works in nanoseconds, while storage and the network answer in microseconds and milliseconds. Two memories instead of one, caches on the die, separate channels to DDR, a chipset for the mouse and keyboard, a graphics card with its own memory: all of this is the same answer to the same gap, given at different levels of the system. When you see the diagram of an unfamiliar computer (a server, a smartphone, a microcontroller), look for the same answer on it: what is fast here, what is slow, and what separates them.
</p>

<p class="tiny">
  The numbers in the article are typical of a desktop computer of the early 2020s: a 3.2 GHz processor (0.3125 ns cycle), DDR5-6400 memory in two channels (8 bytes × 6.4 billion transfers = 51.2 GB/s per channel), an NVMe SSD at about 7 GB/s, a SATA SSD at 0.55 GB/s, a hard disk at 0.15 GB/s, latencies of 4 / 14 / 40 cycles for the L1–L3 caches, 80 ns for RAM, 0.1 ms for NVMe, 8 ms for an HDD, and 30 ms for a network ping. The conversion to cycles, the shares of waiting time, the average access time at different cache hit rates, and the time to load 8 GB were computed by a script and rounded to three significant digits. The exact values depend on the model of the processor, memory, and storage, so treat them as orders of magnitude, not as the specifications of your machine.
</p>
