<style>

  .term { background: #1B1D26; border: 1px solid #2C2F3C; border-radius: 12px; margin: 22px 0 6px; overflow: hidden; }
  .term-head { background: #252834; color: #C9CEDB; font-size: 12px; letter-spacing: .07em; text-transform: uppercase; padding: 8px 14px; border-bottom: 1px solid #2C2F3C; }
  .term-screen { font-family: "Courier New", Courier, monospace; font-size: 13.5px; line-height: 1.5; color: #DDE3EE; padding: 14px 16px; max-height: 360px; overflow: auto; white-space: pre; }
  .term-screen div { min-height: 1px; }
  .term-screen .cmd { color: #8FD14F; }
  .term-screen .bad { color: #F08B8A; }
  .term-screen .note { color: #9AA3B5; }
  .term-line { display: flex; align-items: center; gap: 8px; padding: 8px 16px; border-top: 1px solid #2C2F3C; background: #20232E; }
  .term-ps { color: #8FD14F; font-family: "Courier New", Courier, monospace; font-size: 14px; }
  .term-in { flex: 1; background: transparent; border: 0; outline: none; color: #FFE9A8; font-family: "Courier New", Courier, monospace; font-size: 14px; caret-color: #FFE9A8; }
  .term-cmds { display: flex; flex-wrap: wrap; gap: 6px; padding: 10px 14px 12px; background: #20232E; border-top: 1px solid #2C2F3C; }
  .term-cmds button { font-family: "Courier New", Courier, monospace; font-size: 12.5px; color: #DDE3EE; background: #2C3040; border: 1px solid #3A3F52; border-radius: 7px; padding: 5px 10px; cursor: pointer; }
  .term-cmds button:hover { background: #3A4056; }
  .term-hint { font-size: 13px; color: #5E5850; margin: 6px 0 26px; }
</style>



<p class="lead">
  An operating system is often called “the program that runs programs”, but something else matters more: it is the only code in the machine that the processor allows to touch the hardware. Everything else can only ask, and every request goes through the same gate.
</p>

<p>
  The <a href="article.html?slug=computer-architecture">article on how a computer is built</a> covered the hardware level: processor, memory, storage, bus. Here we go one floor up and look at who manages all that hardware. We follow one user action from a key press to bytes written on the disk, and stop at every kernel subsystem along the way.
</p>

<p>
  All the numbers in this article were measured on a real machine: Linux 6.18, x86-64, one 2.1 GHz core, 3.9 GiB of memory. The measuring code is simple, and each time the text says what exactly was measured.
</p>

<div class="reading-contract">
  <div class="contract-card">
    <span>What you need</span> <strong>What a computer is made of</strong>
    <p>It is enough to remember that there is a processor, main memory, storage, and a bus between them.</p>
  </div>
  <div class="contract-card">
    <span>Running example</span> <strong>The notes editor saves a file</strong>
    <p>You press W, you press “Save”, 4200 bytes go to the disk, and all of it happens on one core shared with two other processes.</p>
  </div>
  <div class="contract-card">
    <span>What you get</span> <strong>Who is responsible for each step</strong>
    <p>You will be able to name the kernel subsystem that serves any action of a program, and explain why the program cannot do without it.</p>
  </div>
</div>

<div class="semantic-key" aria-label="Color key of the article">
  <span><i style="background:#3576C0"></i>user space, data</span> <span><i style="background:#C29E08"></i>kernel work, an operation</span> <span><i style="background:#73B222"></i>a result returned to the application</span> <span><i style="background:#C30B0A"></i>a ban, a refusal, a failure</span> <span><i style="background:#5E5850"></i>hardware and context</span>
</div>


<div class="callout-blue">
  <strong>How to use this article:</strong> it has two kinds of interactives. Scenes are paged with the “Next” button: look only at the bright part, not at the whole diagram at once; the blocks stay in place, only the meaning of the step changes. The arrow keys work when a scene has focus. Besides the scenes there are black consoles: click a command or type it yourself and you see real output, recorded on the same machine where the measurements were made.
</div>

---

## Part 1. A layer between you and the hardware

<p>
  Imagine there is no operating system. You want to open a text file. That means you have to find where its bytes are on the disk, ask the storage controller to read the right sectors, pick a free piece of main memory to put them in, and lay out the pixels of the letters in video memory, all by yourself. And nothing else may run alongside, because there is no one to share the machine with and nothing to share it through.
</p>

<p>
  That is why the layer appeared.
</p>

<div class="callout-blue">
  An <strong>operating system</strong> (OS) is a set of programs that manages the computer's hardware and applications and distributes access to resources: memory, processor time, input/output devices, and file storage.
</div>

<p>
  The key word here is <strong>distributes</strong>. There is one resource and many who want it: a browser, an editor, an antivirus, dozens of service processes. The OS stands between them and the hardware and decides who gets how much and when. A program does not take memory, it asks the OS for it. A program does not read the disk, it asks for a file to be read.
</p>

<p>
  This gives a hierarchy: one system can have several users (that is why you pick yourself before entering the desktop), programs run on behalf of a user, programs turn to the OS, and the OS turns to the hardware. Multi-user work is still needed: in the 1960s one computer served dozens of terminals, and today remote sessions, application servers, and cloud services do the same thing.
</p>

<p>Let's look at the whole route at once: the rest of the article walks over this map.</p>

<div class="stage" id="stageOv" tabindex="0">
  <div class="stage-figure">
<svg id="ov" viewBox="0 0 960 580" role="img" aria-label="Overall map: user, applications, kernel boundary, kernel subsystems, drivers, and hardware">
  <style>
    #ov { font-family: Helvetica, Arial, sans-serif; }
    #ov .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ov .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ov .bh { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #ov .lbl { font-size: 16px; fill: #111111; }
    #ov .sm { font-size: 13px; fill: #5E5850; }
    #ov .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #ov .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #ov .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #ov .redge { stroke: #C30B0A; stroke-width: 2.2; fill: none; stroke-dasharray: 7 5; }
    #ov .rx { stroke: #C30B0A; stroke-width: 3; }
    #ov .rtx { font-size: 14px; fill: #C30B0A; }
    #ov .gedge { stroke: #73B222; stroke-width: 2.2; fill: none; }
    #ov .gtx { font-size: 13px; fill: #5A8C1C; }
    #ov .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ov-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="ov-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
    <marker id="ov-garw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <g data-key="usr">
    <rect x="40" y="40" width="880" height="54" rx="9" class="bx"/>
    <text x="60" y="73" class="lbl">User</text>
    <text x="215" y="73" class="sm">pressed the W key, then pressed “Save”</text>
    <line x1="175" y1="94" x2="175" y2="130" class="edge" marker-end="url(#ov-arw)"/>
  </g>

  <text x="40" y="126" class="band">USER SPACE</text>

  <g data-key="sh">
    <rect x="40" y="136" width="270" height="64" rx="9" class="bx"/>
    <text x="175" y="162" class="lbl" text-anchor="middle">Shell</text>
    <text x="175" y="184" class="sm" text-anchor="middle">bash, explorer.exe</text>
  </g>

  <g data-key="app">
    <line x1="310" y1="168" x2="341" y2="168" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="345" y="136" width="270" height="64" rx="9" class="bx"/>
    <text x="480" y="162" class="lbl" text-anchor="middle">The notes app</text>
    <text x="480" y="184" class="sm" text-anchor="middle">an ordinary text editor</text>
  </g>

  <g data-key="lib">
    <line x1="615" y1="168" x2="646" y2="168" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="650" y="136" width="270" height="64" rx="9" class="bx"/>
    <text x="785" y="162" class="lbl" text-anchor="middle">The libc library</text>
    <text x="785" y="184" class="sm" text-anchor="middle">.so on Linux, .dll on Windows</text>
  </g>

  <g data-key="bound">
    <line x1="40" y1="250" x2="920" y2="250" class="dash"/>
    <text x="40" y="242" class="band">PRIVILEGE BOUNDARY · EVERYTHING BELOW RUNS IN KERNEL MODE</text>
  </g>

  <g data-key="gate">
    <line x1="785" y1="200" x2="785" y2="218" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="650" y="222" width="270" height="56" rx="9" class="by"/>
    <text x="785" y="245" class="lbl" text-anchor="middle">System call</text>
    <text x="785" y="266" class="sm" text-anchor="middle">write(fd, buf, 4200)</text>
  </g>

  <text x="40" y="306" class="band">KERNEL SPACE</text>

  <g data-key="subs">
    <line x1="785" y1="278" x2="785" y2="300" class="edge"/>
    <line x1="122" y1="300" x2="838" y2="300" class="edge"/>
    <rect x="40" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="122" y="348" class="lbl" text-anchor="middle">Process</text>
    <text x="122" y="370" class="lbl" text-anchor="middle">scheduler</text>
    <line x1="122" y1="300" x2="122" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="219" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="301" y="348" class="lbl" text-anchor="middle">Interprocess</text>
    <text x="301" y="370" class="lbl" text-anchor="middle">communication</text>
    <line x1="301" y1="300" x2="301" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="398" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="480" y="348" class="lbl" text-anchor="middle">File</text>
    <text x="480" y="370" class="lbl" text-anchor="middle">system</text>
    <line x1="480" y1="300" x2="480" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="577" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="659" y="348" class="lbl" text-anchor="middle">Memory</text>
    <text x="659" y="370" class="lbl" text-anchor="middle">manager</text>
    <line x1="659" y1="300" x2="659" y2="312" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="756" y="316" width="164" height="76" rx="9" class="by"/>
    <text x="838" y="348" class="lbl" text-anchor="middle">Device</text>
    <text x="838" y="370" class="lbl" text-anchor="middle">subsystem</text>
    <line x1="838" y1="300" x2="838" y2="312" class="edge" marker-end="url(#ov-arw)"/>
  </g>

  <g data-key="drv">
    <line x1="122" y1="392" x2="122" y2="408" class="edge"/>
    <line x1="301" y1="392" x2="301" y2="408" class="edge"/>
    <line x1="480" y1="392" x2="480" y2="408" class="edge"/>
    <line x1="659" y1="392" x2="659" y2="408" class="edge"/>
    <line x1="838" y1="392" x2="838" y2="408" class="edge"/>
    <line x1="122" y1="408" x2="838" y2="408" class="edge"/>
    <line x1="480" y1="408" x2="480" y2="420" class="edge" marker-end="url(#ov-arw)"/>
    <rect x="340" y="424" width="280" height="50" rx="9" class="by"/>
    <text x="480" y="455" class="lbl" text-anchor="middle">Device drivers</text>
    <line x1="480" y1="474" x2="480" y2="492" class="edge" marker-end="url(#ov-arw)"/>
  </g>

  <text x="40" y="488" class="band">HARDWARE</text>

  <g data-key="hw">
    <rect x="40" y="496" width="880" height="54" rx="9" class="bh"/>
    <line x1="211" y1="496" x2="211" y2="550" class="edge"/>
    <line x1="390" y1="496" x2="390" y2="550" class="edge"/>
    <line x1="569" y1="496" x2="569" y2="550" class="edge"/>
    <line x1="748" y1="496" x2="748" y2="550" class="edge"/>
    <text x="125" y="529" class="lbl" text-anchor="middle">Processor</text>
    <text x="300" y="529" class="lbl" text-anchor="middle">Main memory</text>
    <text x="480" y="529" class="lbl" text-anchor="middle">SSD</text>
    <text x="658" y="529" class="lbl" text-anchor="middle">Keyboard</text>
    <text x="834" y="529" class="lbl" text-anchor="middle">Network card</text>
  </g>

  <g data-key="noway" data-only="1">
    <path d="M 480 200 L 480 490" class="redge" marker-end="url(#ov-rarw)"/>
    <line x1="466" y1="236" x2="494" y2="264" class="rx"/>
    <line x1="494" y1="236" x2="466" y2="264" class="rx"/>
    <text x="506" y="245" class="rtx">no direct hardware access</text>
  </g>

  <g data-key="back" data-only="1">
    <path d="M 926 520 L 946 520 L 946 120 L 928 120" class="gedge" marker-end="url(#ov-garw)"/>
    <text x="940" y="110" class="gtx" text-anchor="end">the answer returns the same way</text>
  </g>

  <text x="40" y="570" class="legend">blue: user space · yellow: kernel work · green: answer · red: ban · gray: hardware</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="usr sh app hw" data-focus="usr">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>A person, a program, and hardware</h4>
      <p>You press a key and press “Save”. There are several layers between your finger and the SSD chip, and you can see almost none of them.</p>
      <p>The shell and the application are drawn on the same level. The shell is an ordinary program too; its job just happens to be launching others.</p>
    </div>
    <div class="step-panel" data-on="usr sh app hw noway" data-focus="noway">
      <div class="step-kicker">Step 2 · the main ban</div>
      <h4>The application cannot reach the hardware</h4>
      <p>The red arrow is crossed out because this is a physical limit: while running ordinary program code, the processor refuses to execute instructions that access devices and does not allow reading someone else's memory.</p>
      <p>So application code has no way to “get around” the operating system.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib hw" data-focus="lib">
      <div class="step-kicker">Step 3 · convenience, not power</div>
      <h4>The library is not the kernel yet</h4>
      <p>An application almost never talks to the kernel directly. It calls a ready-made library function: <code>read()</code>, <code>fopen()</code>, <code>malloc()</code>.</p>
      <p>But the library lives in the same user space and has the same rights. It gives no new abilities, it only takes the routine work away.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate hw" data-focus="gate">
      <div class="step-kicker">Step 4 · the only door</div>
      <h4>System call</h4>
      <p>The only legal way across the boundary is called a system call. The program puts the operation number and the arguments into registers and executes a special instruction, after which the processor switches to kernel mode.</p>
      <p>Everything a program wants from outside its own memory, it gets only this way.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate subs hw" data-focus="subs">
      <div class="step-kicker">Step 5 · sorting the request</div>
      <h4>Five subsystems behind the gate</h4>
      <p>The kernel looks at the call number and hands the request to the right service: “open a file” goes to the file system, “give me memory” goes to the memory manager, “sleep for a second” goes to the scheduler.</p>
      <p>Parts 5 through 9 cover these five rectangles, one part for each.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate subs drv hw" data-focus="drv">
      <div class="step-kicker">Step 6 · talking to the device</div>
      <h4>The driver knows the language of the hardware</h4>
      <p>A kernel subsystem works with general notions: “file”, “block”, “packet”. Turning them into specific commands for a specific chip is the job of a driver, a program written for a particular device.</p>
    </div>
    <div class="step-panel" data-on="usr sh app lib bound gate subs drv hw back" data-focus="back">
      <div class="step-kicker">Step 7 · the way back</div>
      <h4>The answer takes the same route</h4>
      <p>The device answers, the kernel puts the result where the program expects it and returns the processor to unprivileged mode, and the application continues from the place where it stopped.</p>
      <p>The rest of the article moves over this map, from top to bottom and back.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the operating system is needed for more than convenience: an application program is physically not allowed to access the hardware and can only ask the kernel to do it.
</div>

---

## Part 2. Two processor modes and two spaces

<p>
  The ban from the first part has to be enforced by something. We cannot simply agree that programs behave well: any program consists of the same instructions as the kernel, and the same processor executes them. So the processor itself has to tell the kernel from everyone else.
</p>

<p>
  And it does. The x86-64 architecture has four <strong>privilege levels</strong>, traditionally called rings. Level 0 is <strong>kernel mode</strong>: everything is available, including instructions that work with devices and any memory. Level 3 is <strong>user mode</strong>: browsers, games, and office suites run here. Levels 1 and 2 were meant for system services, but neither Windows nor Linux uses them: the designers chose to keep things simple.
</p>

<div class="callout-red">
  <strong>The price of an error in ring 0:</strong> a failure in an ordinary program kills one program. A failure in code running in ring 0 has no one to catch it, and you get the “blue screen of death” on Windows or a kernel panic on Linux. That is why code is let into the kernel very reluctantly, and drivers remain the most common cause of such crashes.
</div>

<p>
  Two access levels call for two territories. The address space is divided into <strong>user space</strong>, where applications live, and <strong>kernel space</strong>, which can be entered only in ring 0. One and the same processor plays both roles in turn: a second ago it was running your editor, now it is running kernel code, and in a microsecond it will be back in the editor.
</p>

<div class="stage" id="stageRg" tabindex="0">
  <div class="stage-figure">
<svg id="rg" viewBox="0 0 960 560" role="img" aria-label="The four privilege rings of the processor and the split of the address space into kernel space and user space">
  <style>
    #rg { font-family: Helvetica, Arial, sans-serif; }
    #rg .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #rg .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #rg .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #rg .bn { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #rg .lbl { font-size: 15px; fill: #111111; }
    #rg .big { font-size: 16px; fill: #111111; }
    #rg .sm { font-size: 13px; fill: #5E5850; }
    #rg .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #rg .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #rg .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #rg .redge { stroke: #C30B0A; stroke-width: 2.4; fill: none; stroke-dasharray: 7 5; }
    #rg .rx { stroke: #C30B0A; stroke-width: 3; }
    #rg .rtx { font-size: 14px; fill: #C30B0A; }
    #rg .yedge { stroke: #C29E08; stroke-width: 2.6; fill: none; }
    #rg .ytx { font-size: 14px; fill: #8C7106; }
    #rg .gtx { font-size: 13px; fill: #5A8C1C; }
    #rg .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #rg .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #rg .stripval { font-size: 14px; fill: #111111; }
    #rg .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="rg-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
    <marker id="rg-yarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text x="240" y="44" class="sm" text-anchor="middle">Privilege levels of an x86-64 processor</text>

  <g data-key="r3">
    <circle cx="240" cy="250" r="190" class="bx"/>
    <text x="240" y="88" class="lbl" text-anchor="middle">Ring 3 · applications</text>
  </g>
  <g data-key="r2">
    <circle cx="240" cy="250" r="150" class="bn"/>
    <text x="240" y="128" class="lbl" text-anchor="middle">Ring 2</text>
  </g>
  <g data-key="r1">
    <circle cx="240" cy="250" r="110" class="bn"/>
    <text x="240" y="168" class="lbl" text-anchor="middle">Ring 1</text>
  </g>
  <g data-key="r0">
    <circle cx="240" cy="250" r="70" class="by"/>
    <text x="240" y="243" class="lbl" text-anchor="middle">Ring 0</text>
    <text x="240" y="265" class="sm" text-anchor="middle">kernel and drivers</text>
  </g>

  <g data-key="mid" data-only="1">
    <text x="240" y="450" class="sm" text-anchor="middle">rings 1 and 2 remain in the architecture,</text>
    <text x="240" y="470" class="sm" text-anchor="middle">but operating systems do not use them</text>
  </g>

  <g data-key="space">
    <rect x="580" y="70" width="300" height="100" rx="9" class="by"/>
    <text x="730" y="102" class="big" text-anchor="middle">Kernel space</text>
    <text x="730" y="124" class="sm" text-anchor="middle">kernel code, drivers, device buffers</text>
    <text x="730" y="148" class="sm" text-anchor="middle">can be entered only in ring 0</text>
    <rect x="580" y="170" width="300" height="260" rx="9" class="bx"/>
    <text x="730" y="206" class="big" text-anchor="middle">User space</text>
    <text x="730" y="228" class="sm" text-anchor="middle">application code, stack, heap, libraries</text>
    <text x="730" y="252" class="sm" text-anchor="middle">ring 3 works here</text>
    <text x="572" y="78" class="sm" text-anchor="end">high addresses</text>
    <text x="572" y="424" class="sm" text-anchor="end">low addresses</text>
    <text x="730" y="452" class="band" text-anchor="middle">ONE ADDRESS SPACE, TWO ZONES</text>
  </g>

  <g data-key="deny" data-only="1">
    <path d="M 640 260 L 640 132" class="redge" marker-end="url(#rg-rarw)"/>
    <line x1="626" y1="176" x2="654" y2="204" class="rx"/>
    <line x1="654" y1="176" x2="626" y2="204" class="rx"/>
    <text x="670" y="196" class="rtx">SIGSEGV</text>
  </g>

  <g data-key="door" data-only="1">
    <path d="M 830 260 L 830 132" class="yedge" marker-end="url(#rg-yarw)"/>
    <rect x="784" y="158" width="92" height="26" rx="6" class="by"/>
    <text x="830" y="176" class="ytx" text-anchor="middle">syscall</text>
  </g>

  <g data-key="vdso" data-only="1">
    <rect x="600" y="330" width="260" height="72" rx="8" class="bg"/>
    <text x="730" y="356" class="lbl" text-anchor="middle">vDSO</text>
    <text x="730" y="378" class="gtx" text-anchor="middle">a page with kernel code, mapped</text>
    <text x="730" y="394" class="gtx" text-anchor="middle">directly into user space</text>
  </g>

  <rect x="40" y="482" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="509" class="striplab">DATA</text>

  <g data-key="n1" data-only="1"><text x="106" y="509" class="stripval">the four rings are built into the processor, not into the operating system</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="509" class="stripval">ring 0 runs the Linux kernel, the Windows kernel, and all device drivers</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="509" class="stripval">Windows and Linux use exactly two levels out of four: 0 and 3</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="509" class="stripval">the border goes by address: the upper half of the space belongs to the kernel</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="509" class="stripval">reading memory that is not yours ends the process with SIGSEGV (Segmentation fault)</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="509" class="stripval">function call 2.8 ns · getpid() system call 116 ns · a 41-fold difference</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="509" class="stripval">clock_gettime() through the vDSO takes 29 ns: no need to enter ring 0</text></g>

  <text x="40" y="548" class="legend">blue: user space · yellow: kernel · green: the boundary that did not have to be crossed · red: refusal</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r3 r2 r1 r0 n1" data-focus="r3">
      <div class="step-kicker">Step 1 · on the outside</div>
      <h4>Ordinary programs run in ring 3</h4>
      <p>Everything you normally launch runs in the outermost ring. Instructions that access input/output ports simply do not work here: the processor raises an exception instead of executing them.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 n2" data-focus="r0">
      <div class="step-kicker">Step 2 · in the center</div>
      <h4>Everything is allowed in ring 0</h4>
      <p>The kernel and the drivers work here. There are no restrictions: any memory, any instruction, any device. The downside: there is no one to catch an error.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 mid n3" data-focus="mid">
      <div class="step-kicker">Step 3 · the unused middle</div>
      <h4>Rings 1 and 2 stayed empty</h4>
      <p>They were meant for system services that need slightly more rights than an application. In practice it turned out simpler to keep two states instead of four, and both mainstream OS families did exactly that.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space n4" data-focus="space">
      <div class="step-kicker">Step 4 · two territories</div>
      <h4>The ring decides where you may look</h4>
      <p>There is one address space, but it is divided. The upper half of the addresses is marked as belonging to the kernel, and the flag “ring 0 only” is stored right in the page tables, which the processor itself checks.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space deny n5" data-focus="deny">
      <div class="step-kicker">Step 5 · an attempt to get around</div>
      <h4>What happens if you just read kernel memory</h4>
      <p>The processor catches the access using the page table, the kernel receives an exception and sends the process the SIGSEGV signal. The program ends with the message “Segmentation fault”.</p>
      <p>The same mechanism protects processes from each other: another process's memory is just as unavailable to you as kernel memory.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space door n6" data-focus="door">
      <div class="step-kicker">Step 6 · the legal crossing</div>
      <h4>One instruction and a ring change</h4>
      <p>The <code>syscall</code> instruction is the only entrance. The processor switches to ring 0, but not to any place the program wants: the entry address is set in advance and stored in a register that cannot be changed from ring 3.</p>
      <p>The cost of the crossing can be measured. An ordinary function call on this machine takes 2.8 ns, about six clock cycles. The simplest system call, <code>getpid()</code>, takes 116 ns, roughly 244 cycles.</p>
    </div>
    <div class="step-panel" data-on="r3 r2 r1 r0 space vdso n7" data-focus="vdso">
      <div class="step-kicker">Step 7 · a speedup</div>
      <h4>vDSO: a call that does not enter the kernel</h4>
      <p>Some questions are asked so often that paying 116 ns for them is a waste. “What time is it” is one example. The kernel maps a small page with its own code and the current time directly into the space of every process.</p>
      <p><code>clock_gettime()</code> from that page costs 29 ns: the ring does not change and the kernel is not entered. This is longer than an ordinary function call but several times faster than 116 ns.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> kernel isolation rests on two processor states and on marks in the page tables. A program cannot get around the ban: the hardware checks it on every memory access.
</div>

---

## Part 3. User space: shell, application, libraries

<p>
  Three kinds of code live in user space, and it helps to tell them apart.
</p>

<p>
  An <strong>application</strong> solves a task for the user or the system: a browser, an editor, a media player, a server process. A <strong>shell</strong> is a special kind of application whose job is to accept your commands and launch other programs. Windows has two: the graphical <code>explorer.exe</code> (desktop, taskbar, file explorer) and the command-line one, <code>cmd.exe</code> or PowerShell. <strong>Libraries</strong> are sets of ready-made functions in separate files (<code>.so</code> on Linux, <code>.dll</code> on Windows) that everyone shares, so that each program author does not have to write their own file reading.
</p>

<div class="callout-blue">
  <strong>The shell has no special rights.</strong> Since it launches other programs, it may seem to have some kind of power. It does not: it is an ordinary process in ring 3 that knows how to use two system calls, “make a copy of me” and “replace your code with another file”. Any program can launch programs.
</div>

<p>
  Let's trace how a line typed in the shell becomes a running process, and where the library appears in this chain.
</p>

<div class="stage" id="stageEx" tabindex="0">
  <div class="stage-figure">
<svg id="ex" viewBox="0 0 960 560" role="img" aria-label="How the shell launches an application through fork and exec, and how the application calls a library function">
  <style>
    #ex { font-family: Helvetica, Arial, sans-serif; }
    #ex .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ex .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ex .lbl { font-size: 16px; fill: #111111; }
    #ex .sm { font-size: 13px; fill: #5E5850; }
    #ex .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #ex .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #ex .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #ex .ytx { font-size: 13.5px; fill: #8C7106; }
    #ex .yline { stroke: #C29E08; stroke-width: 1.6; fill: none; stroke-dasharray: 5 4; }
    #ex .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #ex .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #ex .stripval { font-size: 14px; fill: #111111; }
    #ex .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ex-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">LAUNCHING A PROGRAM</text>

  <g data-key="shellb">
    <rect x="40" y="80" width="200" height="64" rx="9" class="bx"/>
    <text x="140" y="108" class="lbl" text-anchor="middle">The bash shell</text>
    <text x="140" y="130" class="sm" text-anchor="middle">PID 3100, ring 3</text>
  </g>

  <g data-key="forkb">
    <line x1="240" y1="112" x2="294" y2="112" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="300" y="80" width="220" height="64" rx="9" class="bx"/>
    <text x="410" y="108" class="lbl" text-anchor="middle">fork()</text>
    <text x="410" y="130" class="sm" text-anchor="middle">process copy, PID 4210</text>
  </g>

  <g data-key="execb">
    <line x1="520" y1="112" x2="574" y2="112" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="580" y="80" width="180" height="64" rx="9" class="by"/>
    <text x="670" y="108" class="lbl" text-anchor="middle">exec("notes")</text>
    <text x="670" y="130" class="sm" text-anchor="middle">code replaced</text>
  </g>

  <g data-key="procb">
    <line x1="760" y1="112" x2="774" y2="112" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="780" y="80" width="140" height="64" rx="9" class="bx"/>
    <text x="850" y="108" class="lbl" text-anchor="middle">notes</text>
    <text x="850" y="130" class="sm" text-anchor="middle">PID 4210</text>
  </g>

  <g data-key="cow" data-only="1">
    <line x1="410" y1="144" x2="410" y2="176" class="yline"/>
    <text x="300" y="196" class="ytx">pages are still shared: a copy is made only on the first write</text>
  </g>

  <text x="40" y="234" class="band">CALLING A FUNCTION INSIDE A PROCESS</text>

  <g data-key="callb">
    <rect x="40" y="250" width="260" height="64" rx="9" class="bx"/>
    <text x="170" y="278" class="lbl" text-anchor="middle">notes calls read()</text>
    <text x="170" y="300" class="sm" text-anchor="middle">looks like a normal function</text>
  </g>

  <g data-key="libb">
    <line x1="300" y1="282" x2="334" y2="282" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="340" y="250" width="260" height="64" rx="9" class="bx"/>
    <text x="470" y="278" class="lbl" text-anchor="middle">libc.so.6</text>
    <text x="470" y="300" class="sm" text-anchor="middle">same memory, same rights</text>
  </g>

  <g data-key="insb">
    <line x1="600" y1="282" x2="654" y2="282" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="660" y="250" width="260" height="64" rx="9" class="by"/>
    <text x="790" y="278" class="lbl" text-anchor="middle">mov rax, 0 ; syscall</text>
    <text x="790" y="300" class="sm" text-anchor="middle">just two instructions</text>
  </g>

  <g data-key="bound">
    <line x1="40" y1="370" x2="920" y2="370" class="dash"/>
    <text x="40" y="362" class="band">USER SPACE BOUNDARY</text>
  </g>

  <g data-key="kern">
    <line x1="790" y1="314" x2="790" y2="386" class="edge" marker-end="url(#ex-arw)"/>
    <rect x="660" y="390" width="260" height="56" rx="9" class="by"/>
    <text x="790" y="424" class="lbl" text-anchor="middle">sys_read() in the kernel</text>
  </g>

  <rect x="40" y="470" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="497" class="striplab">FACT</text>

  <g data-key="n1" data-only="1"><text x="106" y="497" class="stripval">the shell is a process just like the editor: it has a PID and runs in ring 3</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="497" class="stripval">fork() copies the page table, not the memory: pages are marked “copy on write”</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="497" class="stripval">exec() keeps the process number but fully replaces the contents of its address space</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="497" class="stripval">in ps output the PPID column shows the parent, so you can see who launched whom</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="497" class="stripval">an ordinary function call on this machine takes 2.8 ns, about six cycles</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="497" class="stripval">ldd /bin/cat shows that even cat pulls in libc.so.6 and the vDSO</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="497" class="stripval">after the syscall instruction the same processor keeps working, now in ring 0</text></g>

  <text x="40" y="536" class="legend">blue: code in user space · yellow: entering the kernel and kernel work</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="shellb n1" data-focus="shellb">
      <div class="step-kicker">Step 1 · starting position</div>
      <h4>The shell waits for a command</h4>
      <p>You typed <code>./notes</code> and pressed Enter. The shell runs as an ordinary process with number 3100. It parsed the line and understood that it has to launch a file.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb cow n2" data-focus="forkb">
      <div class="step-kicker">Step 2 · splitting in two</div>
      <h4>fork(): the kernel makes a copy of the process</h4>
      <p>To launch another program, the shell first copies itself. A second process appears, with a new number and exactly the same memory.</p>
      <p>The copy is cheap. The memory is not physically duplicated: both copies look at the same pages, marked “read-only”. Real copying happens only if someone tries to write there.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb n3" data-focus="execb">
      <div class="step-kicker">Step 3 · replacing the contents</div>
      <h4>exec(): the code is replaced with another file</h4>
      <p>The copy of the shell immediately asks the kernel to throw away all its contents and load the executable file <code>notes</code> instead. The process number does not change.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb n4" data-focus="procb">
      <div class="step-kicker">Step 4 · the result</div>
      <h4>The notes process with PID 4210</h4>
      <p>The system now has a new running program, and its parent is recorded: 3100. That is why processes form a tree in the task manager and in the output of <code>ps</code>.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb callb n5" data-focus="callb">
      <div class="step-kicker">Step 5 · the program is running</div>
      <h4>notes calls read()</h4>
      <p>From the point of view of the code this is a completely ordinary line: call a function, get a result. Nothing in it hints that a change of privileges comes next.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb callb libb n6" data-focus="libb">
      <div class="step-kicker">Step 6 · what is inside the call</div>
      <h4>read() lives in the library</h4>
      <p>Control goes to <code>libc.so.6</code>, which is loaded into the same process. The library works with the same rights and in the same memory: it is just someone else's code next to yours.</p>
      <p>It is useful for another reason: it hides differences between kernel versions, checks the arguments, and turns error codes into the familiar <code>errno</code>.</p>
    </div>
    <div class="step-panel" data-on="shellb forkb execb procb callb libb insb bound kern n7" data-focus="insb kern">
      <div class="step-kicker">Step 7 · the boundary</div>
      <h4>Two instructions, and we are in the kernel</h4>
      <p>Inside the library wrapper everything ends with a pair of instructions: put the call number into a register and execute <code>syscall</code>. Below the dashed line there is no application code any more, the kernel works there.</p>
      <p>How exactly this crossing is built is the subject of the next part.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  You can see all of this for yourself. Below is a console with the recorded output of real commands: click a command or type it yourself.
</p>

<div class="term" id="tm1" data-first="ps -eo pid,ppid,stat,comm | head -8">
  <div class="term-head">Console 1 · who lives in user space</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Command input"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="ps -eo pid,ppid,stat,comm | head -8">ps</button>
    <button type="button" data-cmd="ldd /bin/cat">ldd /bin/cat</button>
    <button type="button" data-cmd="ls -l /bin/cat">ls -l /bin/cat</button>
    <button type="button" data-cmd="nproc">nproc</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">The output was recorded on the same machine where all the measurements of this article were made. The <code>help</code> command shows what is available, <code>clear</code> clears the screen.</p>

<p>
  The output of <code>ps</code> shows a tree: process 1 has no parent, and everything else grew out of it. And <code>ldd</code> shows that even a program as tiny as <code>cat</code> is not loaded alone: next to it in memory are <code>libc.so.6</code> and the <code>linux-vdso.so.1</code> page from the previous part.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> there is no hierarchy of rights in user space: the shell, the application, and the library have the same ones. They differ only in what job each of them does.
</div>

---

## Part 4. The system call: the gate to the kernel

<p>
  The application wants something it cannot reach on its own, so it files a request.
</p>

<div class="callout-blue">
  A <strong>system call</strong> is the mechanism a program uses to ask the operating system kernel to perform a certain operation: open a file, allocate memory, send a packet, create a process.
</div>

<p>
  A handy analogy is a public service center. You come to one window and describe what you need. The clerk looks at the category of your request and passes it to the right office: one handles real estate, another handles passports. You do not visit the offices yourself and do not even know where they are; you get the result at the same window.
</p>

<p>
  The kernel is built the same way. The category of a request is set by the call number, and this number leads the request to the right subsystem.
</p>

<table class="shape-table">
  <tr><th>What the program asks for</th><th>Examples of Linux calls</th><th>Where the request goes</th></tr>
  <tr><td>Open, read, or write a file</td><td><code>open</code>, <code>read</code>, <code>write</code>, <code>close</code></td><td>File system</td></tr>
  <tr><td>Get memory or give it back</td><td><code>mmap</code>, <code>munmap</code>, <code>brk</code></td><td>Memory manager</td></tr>
  <tr><td>Create a process, wait, sleep</td><td><code>fork</code>, <code>execve</code>, <code>wait4</code>, <code>nanosleep</code></td><td>Process scheduler</td></tr>
  <tr><td>Exchange data with another process</td><td><code>pipe</code>, <code>socket</code>, <code>shmget</code>, <code>send</code></td><td>Interprocess communication</td></tr>
  <tr><td>Control a device</td><td><code>ioctl</code>, reading and writing a device file</td><td>Device subsystem</td></tr>
</table>

<p>
  The five rows of this table match the next five parts of the article. But first let's look at the crossing itself: what physically happens between the last instruction of the application and the first instruction of the kernel.
</p>

<div class="stage" id="stageSc" tabindex="0">
  <div class="stage-figure">
<svg id="sc" viewBox="0 0 960 590" role="img" aria-label="Anatomy of a system call: registers, the syscall instruction, the kernel entry point, the table of call numbers, and the return of the result">
  <style>
    #sc { font-family: Helvetica, Arial, sans-serif; }
    #sc .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sc .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sc .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #sc .hl { fill: none; stroke: #C29E08; stroke-width: 2.4; }
    #sc .lbl { font-size: 16px; fill: #111111; }
    #sc .mono { font-size: 14px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #sc .big { font-size: 20px; fill: #111111; font-family: "Courier New", Courier, monospace; }
    #sc .sm { font-size: 13px; fill: #5E5850; }
    #sc .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #sc .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #sc .gedge { stroke: #73B222; stroke-width: 2.2; fill: none; }
    #sc .dash { stroke: #5E5850; stroke-width: 2; fill: none; stroke-dasharray: 8 6; }
    #sc .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #sc .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #sc .stripval { font-size: 14px; fill: #111111; }
    #sc .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="sc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="sc-garw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">RING 3 · THE NOTES APP</text>
  <text x="420" y="64" class="band">RING 0 · KERNEL</text>

  <g data-key="regs">
    <rect x="40" y="80" width="300" height="170" rx="9" class="bx"/>
    <text x="60" y="108" class="lbl">Processor registers</text>
  </g>

  <g data-key="rax">
    <text x="60" y="142" class="mono">rax = 1</text>
    <text x="152" y="142" class="sm">write call number</text>
  </g>

  <g data-key="args">
    <text x="60" y="172" class="mono">rdi = 3</text>
    <text x="152" y="172" class="sm">notes.txt descriptor</text>
    <text x="60" y="202" class="mono">rsi = address</text>
    <text x="182" y="202" class="sm">where the bytes are</text>
    <text x="60" y="232" class="mono">rdx = 4200</text>
    <text x="182" y="232" class="sm">how many to write</text>
  </g>

  <g data-key="ins">
    <rect x="40" y="280" width="300" height="56" rx="9" class="by"/>
    <text x="190" y="317" class="big" text-anchor="middle">syscall</text>
  </g>

  <g data-key="bound">
    <line x1="380" y1="76" x2="380" y2="470" class="dash"/>
  </g>

  <g data-key="entry">
    <line x1="340" y1="308" x2="414" y2="308" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="420" y="280" width="280" height="56" rx="9" class="by"/>
    <text x="560" y="313" class="lbl" text-anchor="middle">entry_SYSCALL_64</text>
  </g>

  <g data-key="table">
    <line x1="560" y1="280" x2="560" y2="256" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="420" y="100" width="280" height="150" rx="9" class="by"/>
    <text x="560" y="128" class="lbl" text-anchor="middle">The sys_call_table</text>
    <text x="446" y="158" class="mono">0  → sys_read</text>
    <text x="446" y="186" class="mono">1  → sys_write</text>
    <text x="446" y="214" class="mono">2  → sys_open</text>
    <text x="446" y="240" class="mono">57 → sys_fork</text>
  </g>

  <g data-key="pick" data-only="1">
    <rect x="434" y="168" width="252" height="26" rx="6" class="hl"/>
  </g>

  <g data-key="disp">
    <line x1="700" y1="181" x2="734" y2="181" class="edge" marker-end="url(#sc-arw)"/>
    <rect x="740" y="140" width="180" height="100" rx="9" class="by"/>
    <text x="830" y="176" class="lbl" text-anchor="middle">sys_write()</text>
    <text x="830" y="202" class="sm" text-anchor="middle">next: the file</text>
    <text x="830" y="222" class="sm" text-anchor="middle">system</text>
  </g>

  <g data-key="ret">
    <line x1="830" y1="240" x2="830" y2="384" class="gedge" marker-end="url(#sc-garw)"/>
    <rect x="420" y="390" width="500" height="56" rx="9" class="bg"/>
    <text x="670" y="424" class="lbl" text-anchor="middle">rax = 4200, that many bytes written</text>
    <path d="M 416 418 L 200 418 L 200 342" class="gedge" marker-end="url(#sc-garw)"/>
  </g>

  <rect x="40" y="500" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="527" class="striplab">DATA</text>

  <g data-key="n1" data-only="1"><text x="106" y="527" class="stripval">a system call follows a convention: where the operation number, arguments, and answer go</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="527" class="stripval">on Linux x86-64 the number goes into rax: 0 for read, 1 for write, 2 for open, 57 for fork</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="527" class="stripval">arguments go into rdi, rsi, rdx, r10, r8, r9: six at most, the rest is passed through memory</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="527" class="stripval">syscall changes the ring and switches to the kernel stack; the program cannot choose the entry address</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="527" class="stripval">there is one entry point for all calls: its address is stored in advance in the MSR_LSTAR register</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="527" class="stripval">the table in modern Linux has several hundred numbers, and freed ones are not reused</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="527" class="stripval">after dispatching, ordinary kernel code runs with full access to the hardware</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="527" class="stripval">the whole round trip: getpid() 116 ns, write() of one byte to /dev/null 129 ns</text></g>

  <text x="40" y="570" class="legend">blue: application data · yellow: crossing and kernel work · green: result returned to ring 3</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="regs n1" data-focus="regs">
      <div class="step-kicker">Step 1 · preparation</div>
      <h4>The request form is filled in registers</h4>
      <p>The program and the kernel agreed in advance that a request is passed through processor registers. This is the fastest way: the data is already inside the processor and nothing has to be copied.</p>
    </div>
    <div class="step-panel" data-on="regs rax n2" data-focus="rax">
      <div class="step-kicker">Step 2 · which operation</div>
      <h4>The call number goes into rax</h4>
      <p>One whole register is reserved for “what I am asking for”. One means “write”. The numbers are fixed forever: if they changed, old programs would stop working after a kernel update.</p>
    </div>
    <div class="step-panel" data-on="regs rax args n3" data-focus="args">
      <div class="step-kicker">Step 3 · details</div>
      <h4>Arguments go into the next registers</h4>
      <p>Where to write (descriptor 3 is our open <code>notes.txt</code>), where to take the data from, and how many bytes. What <code>rsi</code> holds is not the buffer itself but its address.</p>
      <p>The kernel sees all the memory of the process and can read the buffer itself. The program cannot read kernel memory.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound n4" data-focus="ins">
      <div class="step-kicker">Step 4 · the crossing</div>
      <h4>One instruction changes the ring</h4>
      <p><code>syscall</code> differs from a function call. The processor saves the return address, switches to ring 0, changes the stack to the kernel one, and jumps to the address that the kernel wrote into a special register at boot.</p>
      <p>The program does not choose where to jump. Otherwise it could enter the kernel bypassing the checks.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry n5" data-focus="entry">
      <div class="step-kicker">Step 5 · one door for everyone</div>
      <h4>The entry point</h4>
      <p>All system calls of all processes arrive at the same function. It saves the application's registers, checks that the call number is within the table, and only then looks at what is being asked.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry table pick n6" data-focus="table pick">
      <div class="step-kicker">Step 6 · sorting</div>
      <h4>The number becomes the address of a handler</h4>
      <p>The <code>sys_call_table</code> is an ordinary array of pointers to functions. The dispatcher takes the element whose number is in <code>rax</code> and calls it.</p>
      <p>The clerk at the service center does the same: looks at the category of the request and passes it to the right office.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry table disp n7" data-focus="disp">
      <div class="step-kicker">Step 7 · the right service</div>
      <h4>The subsystem works</h4>
      <p>From this moment ordinary kernel code runs: it checks the rights, finds the open file structure by descriptor 3, copies the bytes from the application's buffer, and passes them to the file system.</p>
    </div>
    <div class="step-panel" data-on="regs rax args ins bound entry table disp ret n8" data-focus="ret">
      <div class="step-kicker">Step 8 · return and price</div>
      <h4>The result goes into the same rax</h4>
      <p>The kernel restores the registers, returns the processor to ring 3, and passes control to the instruction after <code>syscall</code>. <code>rax</code> holds either the number of bytes written or a negative error code, which the library turns into <code>errno</code>.</p>
      <p>The trip costs about 116 ns, or 244 processor cycles. That is cheap for going to the disk and expensive if done for every byte, which is why all input/output libraries use buffering.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-yellow">
  <strong>A practical detail:</strong> because of the price of the crossing, <code>printf()</code> does not write to the screen right away. The library collects output in its own buffer and hands it to the kernel in one piece. A side effect: if a program crashes, the last lines of the log sometimes never appear. They stayed in the buffer, and the system call was never made.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> in a system call the processor changes its mode and enters the kernel at the only allowed address. The kernel gets only a number and up to six values from the application and checks everything itself.
</div>

---

## Part 5. The process scheduler

<p>
  The first subsystem behind the gate manages the scarcest resource, processor time. But first let's define the unit it works with.
</p>

<div class="callout-blue">
  A <strong>process</strong> is a program that is being executed. A file on the disk is not a process yet; a process appears when the code is loaded into memory, resources are allocated to it, and it gets its own number.
</div>

<p>
  One program can easily give several processes: you open Notepad and <code>notepad.exe</code> appears; you open a second file from it and, if the program is built that way, one more process appears with the same name and a different number.
</p>

<p>
  To manage a process, the kernel keeps a data structure about it, the <strong>process control block</strong> (PCB). It holds the state of the process, its identifier, the program counter (the address to continue from), register values, information about allocated memory, priority, and accounting data such as processor time used.
</p>

<p>
  There are dozens or hundreds of processes, but only one or a few cores. At any moment one core executes exactly one process. So something has to decide who goes next. This is the job of the <strong>process scheduler</strong>.
</p>

<div class="stage" id="stagePl" tabindex="0">
  <div class="stage-figure">
<svg id="pl" viewBox="0 0 960 590" role="img" aria-label="The process control block, the four process states, and a timeline of three processes taking turns on one core">
  <style>
    #pl { font-family: Helvetica, Arial, sans-serif; }
    #pl .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #pl .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #pl .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #pl .bn { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.2; }
    #pl .lbl { font-size: 15px; fill: #111111; }
    #pl .row { font-size: 13.5px; fill: #111111; }
    #pl .sm { font-size: 13px; fill: #5E5850; }
    #pl .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #pl .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #pl .rtick { fill: #C30B0A; }
    #pl .rtx { font-size: 13px; fill: #C30B0A; }
    #pl .ytx { font-size: 13px; fill: #8C7106; }
    #pl .yedge { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #pl .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #pl .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #pl .stripval { font-size: 14px; fill: #111111; }
    #pl .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="pl-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="pcb">
    <rect x="40" y="80" width="320" height="250" rx="9" class="bx"/>
    <text x="200" y="110" class="lbl" text-anchor="middle">Process control block</text>
    <text x="60" y="146" class="row">State: running</text>
    <text x="60" y="174" class="row">Identifier: PID 4210</text>
    <text x="60" y="202" class="row">Program counter: 0x401256</text>
    <text x="60" y="230" class="row">Registers: rax, rbx, rsp, …</text>
    <text x="60" y="258" class="row">Memory: code, stack, heap</text>
    <text x="60" y="286" class="row">Priority, time accounting</text>
    <text x="60" y="314" class="row">Open files and rights</text>
  </g>

  <g data-key="states">
    <text x="400" y="64" class="band">FOUR PROCESS STATES</text>
    <rect x="400" y="80" width="115" height="60" rx="9" class="bx"/>
    <text x="457" y="116" class="row" text-anchor="middle">ready</text>
    <rect x="535" y="80" width="115" height="60" rx="9" class="bg"/>
    <text x="592" y="116" class="row" text-anchor="middle">running</text>
    <rect x="670" y="80" width="115" height="60" rx="9" class="by"/>
    <text x="727" y="116" class="row" text-anchor="middle">waiting</text>
    <rect x="805" y="80" width="115" height="60" rx="9" class="bn"/>
    <text x="862" y="116" class="row" text-anchor="middle">finished</text>
    <line x1="515" y1="110" x2="531" y2="110" class="edge" marker-end="url(#pl-arw)"/>
    <line x1="650" y1="110" x2="666" y2="110" class="edge" marker-end="url(#pl-arw)"/>
    <line x1="785" y1="110" x2="801" y2="110" class="edge" marker-end="url(#pl-arw)"/>
    <path d="M 727 140 L 727 160 L 457 160 L 457 144" class="edge" marker-end="url(#pl-arw)"/>
    <text x="592" y="176" class="sm" text-anchor="middle">got its data: back in the queue</text>
  </g>

  <g data-key="exp">
    <rect x="400" y="200" width="520" height="130" rx="9" class="bg"/>
    <text x="420" y="228" class="lbl">Experiment: three counters, 3 seconds, one core</text>
    <text x="420" y="258" class="row">alone: 52 513 000 iterations</text>
    <text x="420" y="284" class="row">three together: 18.0 + 18.3 + 17.6 = 53.9 M iterations</text>
    <text x="420" y="310" class="row">each got 0.88 s of processor time and 227 preemptions</text>
  </g>

  <g data-key="lanes">
    <text x="40" y="362" class="band">ONE CORE · TIME →</text>
    <rect x="110" y="376" width="810" height="26" rx="5" class="bn"/>
    <rect x="110" y="410" width="810" height="26" rx="5" class="bn"/>
    <rect x="110" y="444" width="810" height="26" rx="5" class="bn"/>
    <text x="40" y="394" class="row">notes</text>
    <text x="40" y="428" class="row">browser</text>
    <text x="40" y="462" class="row">build</text>
    <text x="110" y="490" class="sm" text-anchor="middle">0</text>
    <text x="245" y="490" class="sm" text-anchor="middle">4</text>
    <text x="380" y="490" class="sm" text-anchor="middle">8</text>
    <text x="515" y="490" class="sm" text-anchor="middle">12</text>
    <text x="650" y="490" class="sm" text-anchor="middle">16</text>
    <text x="785" y="490" class="sm" text-anchor="middle">20</text>
    <text x="920" y="490" class="sm" text-anchor="end">24 ms</text>
  </g>

  <g data-key="slices">
    <rect x="110" y="376" width="135" height="26" rx="5" class="bx"/>
    <rect x="515" y="376" width="135" height="26" rx="5" class="bx"/>
    <rect x="245" y="410" width="135" height="26" rx="5" class="bx"/>
    <rect x="650" y="410" width="135" height="26" rx="5" class="bx"/>
    <rect x="380" y="444" width="135" height="26" rx="5" class="bx"/>
    <rect x="785" y="444" width="135" height="26" rx="5" class="bx"/>
  </g>

  <g data-key="quant" data-only="1">
    <line x1="110" y1="366" x2="245" y2="366" class="yedge"/>
    <line x1="110" y1="360" x2="110" y2="372" class="yedge"/>
    <line x1="245" y1="360" x2="245" y2="372" class="yedge"/>
    <text x="255" y="371" class="ytx">slice ≈ 3.87 ms</text>
  </g>

  <g data-key="sw">
    <rect x="244" y="376" width="3" height="94" class="rtick"/>
    <rect x="379" y="376" width="3" height="94" class="rtick"/>
    <rect x="514" y="376" width="3" height="94" class="rtick"/>
    <rect x="649" y="376" width="3" height="94" class="rtick"/>
    <rect x="784" y="376" width="3" height="94" class="rtick"/>
    <text x="620" y="352" class="rtx" text-anchor="middle">red line: a context switch, 1.22 µs</text>
  </g>

  <rect x="40" y="506" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="533" class="striplab">DATA</text>

  <g data-key="n1" data-only="1"><text x="106" y="533" class="stripval">in Linux the process control block is called task_struct and takes several kilobytes</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="533" class="stripval">a process becomes “waiting” when it asks for the disk, the network, or another process's data</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="533" class="stripval">this machine has one core: there is no real parallelism, only taking turns</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="533" class="stripval">Linux does not use a strict round robin, it tracks which process is owed the most time</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="533" class="stripval">0.88 s of processor time over 227 preemptions gives an average slice of 3.87 ms</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="533" class="stripval">one context switch takes 1.22 µs, about 2560 processor cycles</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="533" class="stripval">three together did 53.9 M iterations, one alone did 52.5 M: no time was added</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="533" class="stripval">overhead with a 3.87 ms slice is 0.03%; with a 10 µs slice it would be 10.9%</text></g>

  <text x="40" y="572" class="legend">blue: process on the processor · gray: process waiting its turn · red: the moment of switching</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="pcb n1" data-focus="pcb">
      <div class="step-kicker">Step 1 · what the kernel remembers</div>
      <h4>Process control block</h4>
      <p>Everything needed to pause a program and continue it later is in one structure. The key fields are the program counter and the registers. Without them the process could not continue from the place where it was interrupted.</p>
    </div>
    <div class="step-panel" data-on="pcb states n2" data-focus="states">
      <div class="step-kicker">Step 2 · life cycle</div>
      <h4>Ready, running, waiting, finished</h4>
      <p>“Ready” and “running” are different. There are always many ready processes, and exactly one per core is running. “Waiting” describes a process that asked for something slow: the disk, the network, user input.</p>
      <p>While it waits, it does not need the processor, and the scheduler gives the time to others.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes n3" data-focus="lanes">
      <div class="step-kicker">Step 3 · the setting</div>
      <h4>Three processes and one core</h4>
      <p>The editor, the browser, and a project build all want to compute at the same time. There is one core. The gray tracks show the time each process spends in the queue.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices n4" data-focus="slices">
      <div class="step-kicker">Step 4 · taking turns</div>
      <h4>A slice of time for everyone</h4>
      <p>The scheduler gives a process a time slice and, when it ends, takes the processor away by force, without asking. That is why programs seem to run at the same time: the switches happen faster than a person can notice.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices quant n5" data-focus="quant">
      <div class="step-kicker">Step 5 · slice length</div>
      <h4>The time slice can be measured</h4>
      <p>The kernel itself reports how many times a process was preempted: this is the <code>nonvoluntary_ctxt_switches</code> counter in <code>/proc</code>. In three seconds each of the three counters got 0.88 s of processor time and was preempted 227 times.</p>
      <p>0.88 s divided by 227 gives about 3.87 ms per slice. This value is not a constant: the Linux scheduler computes it from the number of ready processes and their priorities.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices sw n6" data-focus="sw">
      <div class="step-kicker">Step 6 · the moment of swapping</div>
      <h4>The context switch</h4>
      <p>Here is what happens at the red line: the registers and the program counter of the current process are saved into its PCB, the saved values of the next process are taken from its own PCB, the page table is switched, and the processor continues with a different program.</p>
      <p>You return to an unfinished letter after a phone call in the same way: finish the sentence, talk, come back to the same place.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices sw exp n7" data-focus="exp">
      <div class="step-kicker">Step 7 · checking with numbers</div>
      <h4>Processor time is divided</h4>
      <p>One process managed 52.5 million iterations in three seconds. Three processes in the same three seconds managed 18.0, 18.3, and 17.6 million, 53.9 million in total (the difference is within the spread between runs).</p>
      <p>Each got almost exactly a third. The scheduler does not speed up the counting, it shares the time equally.</p>
    </div>
    <div class="step-panel" data-on="pcb states lanes slices quant sw exp n8" data-focus="quant sw">
      <div class="step-kicker">Step 8 · why milliseconds</div>
      <h4>A trade-off between responsiveness and losses</h4>
      <p>The shorter the slice, the faster the system reacts to a key press. But every switch costs 1.22 µs, and this payment does no useful work.</p>
      <p>With a slice of 3.87 ms, switching takes 0.03% of the processor. With a slice of 10 µs it would take 10.9%: a tenth of the machine would be spent on moving registers around.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<table class="shape-table">
  <tr><th>Slice length</th><th>Share of time spent on switching</th><th>What it means in practice</th></tr>
  <tr><td>3.87 ms (measured)</td><td>0.03%</td><td>losses are unnoticeable, and so is the response delay</td></tr>
  <tr><td>1 ms</td><td>0.12%</td><td>still fine, real-time systems do this</td></tr>
  <tr><td>100 µs</td><td>1.2%</td><td>a percent of the machine is wasted</td></tr>
  <tr><td>10 µs</td><td>10.9%</td><td>one core in ten is busy only with itself</td></tr>
</table>

<p>
  The calculation takes one line: for every slice <span class="math-inline" data-tex="q"></span> the system pays for one switch <span class="math-inline" data-tex="t_{sw}"></span>, and this payment contains no useful work.
</p>

<div class="math-display" data-tex="\text{share of losses} \;=\; \frac{t_{sw}}{q + t_{sw}} \;=\; \frac{1.22}{3870 + 1.22} \;\approx\; 0.03\%"></div>

<p>
  Linux shows the preemption counters and the rest of the PCB contents right in the <code>/proc</code> file system. Here is a real snapshot of one of the three processes in the experiment, taken at second 2.6.
</p>

<div class="term" id="tm2" data-first="cat /proc/539/status">
  <div class="term-head">Console 2 · the scheduler from inside</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Command input"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="cat /proc/539/status">cat /proc/539/status</button>
    <button type="button" data-cmd="python3 sched_exp.py">python3 sched_exp.py</button>
    <button type="button" data-cmd="nproc">nproc</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">The <code>status</code> output is cut down to the fields discussed here; the other lines of the same structure are omitted.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the scheduler does not speed anything up. It divides the same processor time among those who want it so quickly that turn-taking looks like simultaneous work to us, and it charges about three hundredths of a percent for this.
</div>

---

## Part 6. Interprocess communication

<p>
  Isolating processes is useful, but complete isolation would make the system useless. The browser has downloaded a page and cannot pass it to the rendering process. Ten processes work with one database, and each loads its contents again. The editor cannot wait until the printer is free. So a permitted way to talk is needed.
</p>

<div class="callout-blue">
  <strong>Interprocess communication</strong> (IPC) is a set of mechanisms that processes use to exchange data and coordinate their actions.
</div>

<p>
  There are two ways, and they are very different. With <strong>message passing</strong>, data goes through the kernel: sockets, pipes, message queues. With <strong>shared memory</strong>, the kernel maps the same physical pages into both processes just once and then takes no part at all.
</p>

<div class="stage" id="stageIp" tabindex="0">
  <div class="stage-figure">
<svg id="ip" viewBox="0 0 960 580" role="img" aria-label="Two ways to exchange data between processes: through a kernel buffer with two copies and through a shared memory page without copies, plus a deadlock diagram">
  <style>
    #ip { font-family: Helvetica, Arial, sans-serif; }
    #ip .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ip .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ip .kb { fill: none; stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 7 5; }
    #ip .lbl { font-size: 16px; fill: #111111; }
    #ip .sm { font-size: 13px; fill: #5E5850; }
    #ip .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #ip .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #ip .gtx { font-size: 14px; fill: #5A8C1C; }
    #ip .ytx { font-size: 13.5px; fill: #8C7106; }
    #ip .yline { stroke: #C29E08; stroke-width: 1.6; fill: none; stroke-dasharray: 5 4; }
    #ip .redge { stroke: #C30B0A; stroke-width: 2.2; fill: none; stroke-dasharray: 7 5; }
    #ip .rtx { font-size: 14px; fill: #C30B0A; }
    #ip .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #ip .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #ip .stripval { font-size: 14px; fill: #111111; }
    #ip .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="ip-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="ip-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">THE FIRST WAY · MESSAGE PASSING</text>

  <g data-key="pa">
    <rect x="40" y="80" width="200" height="64" rx="9" class="bx"/>
    <text x="140" y="108" class="lbl" text-anchor="middle">Process A</text>
    <text x="140" y="130" class="sm" text-anchor="middle">browser downloaded a page</text>
  </g>

  <g data-key="pb">
    <rect x="720" y="80" width="200" height="64" rx="9" class="bx"/>
    <text x="820" y="108" class="lbl" text-anchor="middle">Process B</text>
    <text x="820" y="130" class="sm" text-anchor="middle">draws it on the screen</text>
  </g>

  <g data-key="buf">
    <rect x="360" y="62" width="240" height="100" rx="10" class="kb"/>
    <text x="480" y="56" class="band" text-anchor="middle">KERNEL</text>
    <rect x="380" y="80" width="200" height="64" rx="9" class="by"/>
    <text x="480" y="108" class="lbl" text-anchor="middle">Kernel buffer</text>
    <text x="480" y="130" class="sm" text-anchor="middle">pipe, socket, queue</text>
  </g>

  <g data-key="copies">
    <line x1="240" y1="112" x2="374" y2="112" class="edge" marker-end="url(#ip-arw)"/>
    <line x1="580" y1="112" x2="714" y2="112" class="edge" marker-end="url(#ip-arw)"/>
    <text x="307" y="100" class="sm" text-anchor="middle">copy 1</text>
    <text x="647" y="100" class="sm" text-anchor="middle">copy 2</text>
  </g>

  <g data-key="wait" data-only="1">
    <text x="40" y="192" class="gtx">while there is no data, process B goes into the “waiting” state and uses no processor time</text>
  </g>

  <text x="40" y="214" class="band">THE SECOND WAY · SHARED MEMORY</text>

  <g data-key="shm">
    <rect x="40" y="230" width="200" height="64" rx="9" class="bx"/>
    <text x="140" y="258" class="lbl" text-anchor="middle">Process A</text>
    <text x="140" y="280" class="sm" text-anchor="middle">writes right here</text>
    <rect x="380" y="230" width="200" height="64" rx="9" class="bx"/>
    <text x="480" y="258" class="lbl" text-anchor="middle">Shared page</text>
    <text x="480" y="280" class="sm" text-anchor="middle">the same bytes</text>
    <rect x="720" y="230" width="200" height="64" rx="9" class="bx"/>
    <text x="820" y="258" class="lbl" text-anchor="middle">Process B</text>
    <text x="820" y="280" class="sm" text-anchor="middle">reads in place</text>
    <line x1="240" y1="262" x2="374" y2="262" class="edge" marker-end="url(#ip-arw)"/>
    <line x1="714" y1="262" x2="586" y2="262" class="edge" marker-end="url(#ip-arw)"/>
    <text x="307" y="250" class="sm" text-anchor="middle">no copies</text>
    <text x="650" y="250" class="sm" text-anchor="middle">no copies</text>
  </g>

  <g data-key="sync" data-only="1">
    <path d="M 140 294 L 140 322 L 374 322" class="yline"/>
    <path d="M 820 294 L 820 322 L 586 322" class="yline"/>
    <rect x="380" y="306" width="200" height="32" rx="7" class="by"/>
    <text x="480" y="327" class="ytx" text-anchor="middle">semaphore or mutex</text>
  </g>

  <g data-key="dead" data-only="1">
    <text x="40" y="360" class="band">WHAT BREAKS</text>
    <rect x="110" y="370" width="170" height="54" rx="9" class="bx"/>
    <text x="195" y="403" class="lbl" text-anchor="middle">Process 1</text>
    <rect x="340" y="370" width="130" height="54" rx="9" class="by"/>
    <text x="405" y="403" class="lbl" text-anchor="middle">Resource A</text>
    <rect x="530" y="370" width="170" height="54" rx="9" class="bx"/>
    <text x="615" y="403" class="lbl" text-anchor="middle">Process 2</text>
    <rect x="760" y="370" width="130" height="54" rx="9" class="by"/>
    <text x="825" y="403" class="lbl" text-anchor="middle">Resource B</text>
    <line x1="280" y1="397" x2="334" y2="397" class="edge" marker-end="url(#ip-arw)"/>
    <line x1="700" y1="397" x2="754" y2="397" class="edge" marker-end="url(#ip-arw)"/>
    <text x="307" y="364" class="sm" text-anchor="middle">holds</text>
    <text x="727" y="364" class="sm" text-anchor="middle">holds</text>
    <path d="M 195 424 L 195 452 L 825 452 L 825 430" class="redge" marker-end="url(#ip-rarw)"/>
    <path d="M 615 370 L 615 344 L 405 344 L 405 364" class="redge" marker-end="url(#ip-rarw)"/>
    <text x="510" y="468" class="rtx" text-anchor="middle">waits</text>
    <text x="510" y="338" class="rtx" text-anchor="middle">waits</text>
    <text x="110" y="486" class="rtx">deadlock: both wait forever, and each one on its own behaves correctly</text>
  </g>

  <rect x="40" y="506" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="533" class="striplab">DATA</text>

  <g data-key="n1" data-only="1"><text x="106" y="533" class="stripval">without data exchange the browser could not pass the downloaded page to the rendering process</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="533" class="stripval">the buffer lives in the kernel: both processes see it only through system calls</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="533" class="stripval">256 MiB in chunks of 64 KiB: that is 8192 system calls and two copies of every byte</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="533" class="stripval">shared memory: set up once, then zero calls and zero copies</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="533" class="stripval">the “send and get a reply” round trip over two pipes took 2.45 µs: two context switches</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="533" class="stripval">a deadlock comes from the order of locking, not from an error in a single process</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="533" class="stripval">waiting for data puts a process into “waiting”, and the scheduler gives the core to another</text></g>

  <text x="40" y="570" class="legend">blue: process memory · yellow: what belongs to the kernel · red: deadlock</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="pa pb n1" data-focus="pa pb">
      <div class="step-kicker">Step 1 · why this is needed</div>
      <h4>Two processes that need something from each other</h4>
      <p>One has downloaded data, the other has to draw it. Their address spaces are isolated: the address 0x7fff… in one and in the other refers to different physical bytes. You cannot just pass a pointer.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf n2" data-focus="buf">
      <div class="step-kicker">Step 2 · the middleman</div>
      <h4>Data goes through the kernel</h4>
      <p>The sender makes a system call and gives the bytes to the kernel, and the kernel puts them into its buffer. The receiver makes its own system call and picks them up from there.</p>
      <p>A pipe (<code>pipe</code>), a socket, and a message queue all work this way and differ mostly in delivery rules.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies n3" data-focus="copies">
      <div class="step-kicker">Step 3 · what we pay for</div>
      <h4>Every byte is copied twice</h4>
      <p>From the sender's memory to the kernel buffer and from the buffer to the receiver's memory. Plus one system call per chunk on each side.</p>
      <p>In the measurement 256 MiB were sent in chunks of 64 KiB: that is 4096 <code>write</code> calls and 4096 <code>read</code> calls, 8192 crossings of the ring boundary in total.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm n4" data-focus="shm">
      <div class="step-kicker">Step 4 · the way without a middleman</div>
      <h4>The same physical pages</h4>
      <p>The kernel maps one region of physical memory into the address spaces of both processes. After that there are no copies: what the first one wrote, the second one sees in the same place, the kernel takes no part in the exchange, and no system calls happen.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm sync n5" data-focus="sync">
      <div class="step-kicker">Step 5 · what is missing now</div>
      <h4>Who will say that the data is ready</h4>
      <p>Messages have synchronization built in: if it has arrived, it is ready. Shared memory does not, so it has to be added separately: a semaphore, a mutex, a flag in the page itself.</p>
      <p>Synchronization is not cheap: the “send a signal and get a reply” round trip over two pipes took 2.45 µs, and almost all of it went into two context switches.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm sync dead n6" data-focus="dead">
      <div class="step-kicker">Step 6 · a new problem</div>
      <h4>Deadlock</h4>
      <p>You are walking down a narrow corridor and another person is coming toward you. Both of you stop and wait for the other to give way. It is the same with resources: the first took A and waits for B, the second took B and waits for A.</p>
      <p>Each process works correctly on its own. The error is in the order in which two different processes lock resources. That is why it is cured by agreeing on the locking order and by detection algorithms.</p>
    </div>
    <div class="step-panel" data-on="pa pb buf copies shm dead wait n7" data-focus="wait">
      <div class="step-kicker">Step 7 · the link to the scheduler</div>
      <h4>Waiting helps the scheduler</h4>
      <p>When a process asks for data that is not there yet, it does not spin in an empty loop. The kernel puts it into the “waiting” state, gives the processor to its neighbors, and wakes it up when the data appears.</p>
      <p>This is how two subsystems work together: IPC knows who is waiting for what, and the scheduler decides who gets the time.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-red">
  <strong>You cannot watch IPC at work live.</strong> Unlike processes, files, and memory, interprocess communication has no visible window: it is the internal mechanics of the kernel. You can see it only indirectly, by its consequences: a process stuck forever in the waiting state is most likely part of a deadlock.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> messages cost more, but they already include synchronization. Shared memory is free to transfer, but you have to build the access rules yourself, and this is where deadlocks appear.
</div>

---

## Part 7. The file system

<p>
  Our editor has reached the point of saving. The <code>write</code> system call has been made, and the request went to the subsystem that turns a human-friendly file name into specific bytes on a specific device.
</p>

<div class="callout-blue">
  The <strong>file system</strong> is the part of the kernel that organizes data storage in external memory: it defines the placement rules, is responsible for naming and permissions, and provides access to the contents.
</div>

<p>
  The set of operations on a file is so standard that it has its own name: <strong>CRUD</strong> (Create, Read, Update, Delete). The abbreviation is useful far beyond file systems: work with databases and web interfaces is described in exactly the same way.
</p>

<p>
  There are five levels between the name <code>notes.txt</code> and the SSD memory chip, and each has its own rather narrow task.
</p>

<div class="stage" id="stageFs" tabindex="0">
  <div class="stage-figure">
<svg id="fs" viewBox="0 0 960 600" role="img" aria-label="Five levels of the file system from the application to the block layer, and how a 4200-byte file takes two blocks of 4096 bytes">
  <style>
    #fs { font-family: Helvetica, Arial, sans-serif; }
    #fs .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #fs .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #fs .bn { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.3; }
    #fs .bh { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #fs .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #fs .lbl { font-size: 15px; fill: #111111; }
    #fs .sm { font-size: 13px; fill: #5E5850; }
    #fs .chip { font-size: 13px; fill: #111111; }
    #fs .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #fs .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #fs .rtx { font-size: 13px; fill: #C30B0A; }
    #fs .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #fs .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #fs .stripval { font-size: 14px; fill: #111111; }
    #fs .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fs-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <text x="40" y="64" class="band">THE REQUEST PATH FROM TOP TO BOTTOM</text>

  <g data-key="l1">
    <rect x="40" y="80" width="560" height="56" rx="9" class="bx"/>
    <text x="60" y="105" class="lbl">1 · User application</text>
    <text x="60" y="126" class="sm">sees a name and a path: /home/user/notes.txt</text>
  </g>

  <g data-key="l2">
    <line x1="320" y1="136" x2="320" y2="150" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="154" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="179" class="lbl">2 · Logical file system</text>
    <text x="60" y="200" class="sm">permissions, owner, directories, modification time: does the path exist</text>
  </g>

  <g data-key="l3">
    <line x1="320" y1="210" x2="320" y2="224" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="228" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="253" class="lbl">3 · Virtual file system (VFS)</text>
    <text x="60" y="274" class="sm">one interface over ext4, NTFS, FAT32, APFS</text>
  </g>

  <g data-key="l4">
    <line x1="320" y1="284" x2="320" y2="298" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="302" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="327" class="lbl">4 · Physical file system</text>
    <text x="60" y="348" class="sm">which disk blocks exactly hold this file</text>
  </g>

  <g data-key="l5">
    <line x1="320" y1="358" x2="320" y2="372" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="376" width="560" height="56" rx="9" class="by"/>
    <text x="60" y="401" class="lbl">5 · Block layer</text>
    <text x="60" y="422" class="sm">reads and writes in 4096-byte blocks, then the driver</text>
  </g>

  <g data-key="hw">
    <line x1="320" y1="432" x2="320" y2="446" class="edge" marker-end="url(#fs-arw)"/>
    <rect x="40" y="450" width="560" height="56" rx="9" class="bh"/>
    <text x="60" y="475" class="lbl">Storage</text>
    <text x="60" y="496" class="sm">SSD, hard disk, USB stick, memory card</text>
  </g>

  <g data-key="blocks">
    <text x="640" y="100" class="sm">File notes.txt, 4200 bytes</text>
    <rect x="640" y="112" width="280" height="44" rx="6" class="bx"/>
    <text x="652" y="140" class="chip">block 1 · 4096 B filled</text>
    <rect x="640" y="166" width="280" height="44" rx="6" class="bn"/>
    <rect x="640" y="166" width="7" height="44" class="bx"/>
    <text x="660" y="194" class="chip">block 2 · only 104 B of data</text>
    <text x="640" y="238" class="sm">on disk 8192 B instead of 4200:</text>
    <text x="640" y="258" class="sm">3992 B lost, that is 48.7%</text>
  </g>

  <g data-key="waste" data-only="1">
    <rect x="649" y="168" width="269" height="40" rx="5" class="br"/>
    <text x="783" y="193" class="rtx" text-anchor="middle">3992 B wasted</text>
  </g>

  <g data-key="types">
    <text x="640" y="296" class="band">TYPES OF FILE SYSTEMS</text>
    <rect x="640" y="308" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="326" class="chip">FAT · USB sticks, memory cards</text>
    <rect x="640" y="340" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="358" class="chip">NTFS · internal Windows disks</text>
    <rect x="640" y="372" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="390" class="chip">ext4 · Linux and Linux servers</text>
    <rect x="640" y="404" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="422" class="chip">HFS · old Macs</text>
    <rect x="640" y="436" width="280" height="26" rx="6" class="bn"/>
    <text x="652" y="454" class="chip">APFS · macOS and iOS 11 and later</text>
  </g>

  <rect x="40" y="520" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="547" class="striplab">DATA</text>

  <g data-key="n1" data-only="1"><text x="106" y="547" class="stripval">on Windows a path looks like C:\notes.txt, on Linux like /home/user/notes.txt</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="547" class="stripval">permissions and owner are not in the file but in its metadata: inode 622607, mode 0644</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="547" class="stripval">cat /proc/filesystems on this machine lists more than twenty types of file systems</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="547" class="stripval">this level knows how the storage device is laid out and maps a file to specific blocks</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="547" class="stripval">the block size on this disk is 4096 bytes; stat shows it in the IO Block field</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="547" class="stripval">stat notes.txt: Size 4200, Blocks 16. That is sixteen sectors of 512 B, or two blocks</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="547" class="stripval">the /etc directory: 302 files, 5 672 383 B of content, 6 541 312 B on disk, 13.3% wasted</text></g>

  <text x="40" y="586" class="legend">blue: what the application sees, and used data · yellow: kernel levels · gray: storage and empty space</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="l1 n1" data-focus="l1">
      <div class="step-kicker">Step 1 · the human level</div>
      <h4>A file has a name and a path</h4>
      <p>The application knows nothing about blocks. It works with a string and with the descriptor it got when opening the file, and the rest does not exist for it.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 n2" data-focus="l2">
      <div class="step-kicker">Step 2 · is it allowed at all</div>
      <h4>Logical file system: permissions and metadata</h4>
      <p>First it checks whether such a path exists and whether you may write there, and only then where the data is. Names, directories, owners, permissions, and creation and modification times live here.</p>
      <p>All of this is stored separately from the contents of the file. That is why renaming a huge file is instant: no data has to be moved.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 types n3" data-focus="l3">
      <div class="step-kicker">Step 3 · a layer of abstraction</div>
      <h4>VFS: the application does not care what is below</h4>
      <p>The virtual file system accepts the call, parses the path, and passes the operation to the driver of the file system where the file lives. Thanks to it the same <code>read()</code> works on ext4, on NTFS, and on a FAT32 USB stick.</p>
      <p>Things that are not files at all also work through VFS: <code>/proc</code> from the previous parts is a “file system” too, only the kernel makes up its contents on the fly.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 types n4" data-focus="l4">
      <div class="step-kicker">Step 4 · specifics</div>
      <h4>Physical file system</h4>
      <p>The layout of the storage device begins here: where the metadata is stored, how directories are built, which blocks this file occupies. The way data is laid out on the disk is what makes ext4 different from NTFS.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 l5 hw types n5" data-focus="l5 hw">
      <div class="step-kicker">Step 5 · the bottom of the stack</div>
      <h4>The block layer</h4>
      <p>Below this point there are no files, only numbered blocks of a fixed size, usually 512 bytes or 4 KiB. The block layer collects requests, reorders them if needed, and hands them to the device driver.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 l5 hw types blocks n6" data-focus="blocks">
      <div class="step-kicker">Step 6 · arithmetic on the disk</div>
      <h4>4200 bytes do not fit into one block</h4>
      <p>4200 is more than 4096, so a second block is needed. The second block holds the remaining 104 bytes, and the other 3992 bytes of space stay occupied but empty: a block cannot be shared between two files.</p>
      <p>One command is enough to check: <code>stat</code> shows Size 4200 and Blocks 16, that is, sixteen sectors of 512 bytes.</p>
    </div>
    <div class="step-panel" data-on="l1 l2 l3 l4 l5 hw types blocks waste n7" data-focus="waste">
      <div class="step-kicker">Step 7 · how expensive it is</div>
      <h4>Internal fragmentation</h4>
      <p>On one file almost half is lost. The system average is lower but noticeable: in the <code>/etc</code> directory of the same machine, 302 files contain 5 672 383 bytes and occupy 6 541 312. Thirteen percent of the occupied space is empty.</p>
      <p>A smaller block means smaller losses, but the number of disk accesses and the size of the tables grow. 4 KiB was chosen as a compromise.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  The rule for computing the occupied space is the same for all files: the size is rounded up to a whole number of blocks.
</p>

<div class="math-display" data-tex="\text{on disk} \;=\; \left\lceil \frac{S}{B} \right\rceil \cdot B \;=\; \left\lceil \frac{4200}{4096} \right\rceil \cdot 4096 \;=\; 2 \cdot 4096 \;=\; 8192\ \text{B}"></div>

<p>
  This gives the loss of 3992 bytes, almost half of the useful size. On one file it is nothing, but the <code>/etc</code> directory of this machine holds 302 files with 5 672 383 bytes of content in total, and they occupy 6 541 312 on disk, 13.3% more. The smaller the files, the more noticeable the effect, and this is one of the reasons why file systems for huge numbers of small files are tuned separately.
</p>

<div class="term" id="tm3" data-first="stat notes.txt">
  <div class="term-head">Console 3 · the file, the disk, and types of file systems</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Command input"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="stat notes.txt">stat notes.txt</button>
    <button type="button" data-cmd="df -h /">df -h /</button>
    <button type="button" data-cmd="lsblk">lsblk</button>
    <button type="button" data-cmd="cat /proc/filesystems | head -20">cat /proc/filesystems</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">On Windows you can see the same in the file properties and in the Disk Management tool, on macOS in Finder and Disk Utility.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the file system translates a file name into block numbers, level by level. At the top there are a name and permissions, at the bottom numbered blocks of equal size, and between them the VFS layer, thanks to which the application does not care what the file is stored on.
</div>

---

## Part 8. The memory manager

<p>
  While the file was being saved, the editor kept the text in memory. Someone had to give it that memory, keep track of it, and later take it back.
</p>

<p>
  The tasks of the memory management subsystem are to allocate memory to processes and free it, keep track of what is used, fight <strong>fragmentation</strong> (when free space is scattered in small non-adjacent pieces and cannot be used), make sure main memory and caches are used correctly, and keep processes from corrupting each other's data.
</p>

<p>
  The memory of a process consists of several sections with different rules. The <strong>code section</strong> (Text) contains executable instructions and is usually read-only. The <strong>data section</strong> (Data) stores variables that are created before launch and live the whole time the program runs. The <strong>heap</strong> (Heap) is for whatever is requested along the way and whose size is not known in advance. The <strong>stack</strong> (Stack) stores temporary data: function arguments, return addresses, local variables. Between the heap and the stack lies a <strong>free area</strong>: the heap grows up, the stack grows down, and this gap lets them expand without getting in each other's way.
</p>

<p>
  You can see all of this in a running program. Below is a real map of the address space of a tiny C program.
</p>

<div class="stage" id="stageMm" tabindex="0">
  <div class="stage-figure">
<svg id="mm" viewBox="0 0 960 580" role="img" aria-label="A map of the process address space with the code section, data section, heap, stack, and free area, and a table that translates virtual pages into physical frames">
  <style>
    #mm { font-family: Helvetica, Arial, sans-serif; }
    #mm .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #mm .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #mm .bn { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.3; stroke-dasharray: 7 5; }
    #mm .bf { fill: #F4F2EC; stroke: #C8C3B6; stroke-width: 1.3; }
    #mm .ok { fill: none; stroke: #73B222; stroke-width: 2.2; }
    #mm .lbl { font-size: 15px; fill: #111111; }
    #mm .sm { font-size: 13px; fill: #5E5850; }
    #mm .mono { font-size: 12.5px; fill: #5E5850; font-family: "Courier New", Courier, monospace; }
    #mm .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #mm .edge { stroke: #5E5850; stroke-width: 1.5; fill: none; }
    #mm .redge { stroke: #C30B0A; stroke-width: 1.8; fill: none; stroke-dasharray: 6 4; }
    #mm .gtx { font-size: 13px; fill: #5A8C1C; }
    #mm .ytx { font-size: 14px; fill: #111111; }
    #mm .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #mm .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #mm .stripval { font-size: 14px; fill: #111111; }
    #mm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="mm-rarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>

  <text x="280" y="58" class="band" text-anchor="middle">PROCESS ADDRESS SPACE</text>
  <text x="132" y="84" class="sm" text-anchor="end">high</text>
  <text x="132" y="478" class="sm" text-anchor="end">low</text>

  <g data-key="kern">
    <rect x="140" y="70" width="280" height="44" rx="8" class="by"/>
    <text x="280" y="98" class="lbl" text-anchor="middle">Kernel space</text>
  </g>

  <g data-key="stack">
    <rect x="140" y="124" width="280" height="54" rx="8" class="bx"/>
    <text x="280" y="148" class="lbl" text-anchor="middle">Stack</text>
    <text x="280" y="168" class="sm" text-anchor="middle">132 KiB, grows down</text>
    <text x="430" y="146" class="mono">7fff1a65d000</text>
    <text x="430" y="170" class="mono">7fff1a63c000</text>
  </g>

  <g data-key="gap">
    <rect x="140" y="188" width="280" height="130" rx="8" class="bn"/>
    <text x="280" y="242" class="lbl" text-anchor="middle">Free area</text>
    <text x="280" y="268" class="lbl" text-anchor="middle">≈ 128 TiB</text>
    <line x1="200" y1="196" x2="200" y2="222" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="360" y1="310" x2="360" y2="284" class="edge" marker-end="url(#mm-arw)"/>
  </g>

  <g data-key="heap">
    <rect x="140" y="328" width="280" height="54" rx="8" class="bx"/>
    <text x="280" y="352" class="lbl" text-anchor="middle">Heap</text>
    <text x="280" y="372" class="sm" text-anchor="middle">132 KiB, grows up</text>
    <text x="430" y="350" class="mono">0b21f000</text>
    <text x="430" y="374" class="mono">0b1fe000</text>
  </g>

  <g data-key="data">
    <rect x="140" y="392" width="280" height="44" rx="8" class="bx"/>
    <text x="280" y="420" class="lbl" text-anchor="middle">Data · rw-</text>
    <text x="430" y="420" class="mono">00404000-00405000</text>
  </g>

  <g data-key="textg">
    <rect x="140" y="446" width="280" height="44" rx="8" class="bx"/>
    <text x="280" y="474" class="lbl" text-anchor="middle">Program code · r-x</text>
    <text x="430" y="474" class="mono">00401000-00402000</text>
  </g>

  <g data-key="perm" data-only="1">
    <rect x="136" y="388" width="288" height="52" rx="10" class="ok"/>
    <rect x="136" y="442" width="288" height="52" rx="10" class="ok"/>
    <text x="600" y="440" class="gtx">r-x: may execute, may not write</text>
    <text x="600" y="462" class="gtx">rw-: may write, may not execute</text>
  </g>

  <g data-key="pages">
    <text x="600" y="58" class="band">PROCESS PAGES AND MEMORY FRAMES</text>
    <rect x="600" y="80" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="104" class="sm" text-anchor="middle">page 0</text>
    <rect x="600" y="126" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="150" class="sm" text-anchor="middle">page 1</text>
    <rect x="600" y="172" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="196" class="sm" text-anchor="middle">page 2</text>
    <rect x="600" y="218" width="110" height="36" rx="6" class="bx"/>
    <text x="655" y="242" class="sm" text-anchor="middle">page 3</text>
    <rect x="810" y="80" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="104" class="sm" text-anchor="middle">frame 7</text>
    <rect x="810" y="126" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="150" class="sm" text-anchor="middle">frame 2</text>
    <rect x="810" y="172" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="196" class="sm" text-anchor="middle">frame 19</text>
    <rect x="810" y="218" width="110" height="36" rx="6" class="bf"/>
    <text x="865" y="242" class="sm" text-anchor="middle">not given yet</text>
    <line x1="710" y1="98" x2="806" y2="144" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="710" y1="144" x2="806" y2="98" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="710" y1="190" x2="806" y2="190" class="edge" marker-end="url(#mm-arw)"/>
    <line x1="710" y1="236" x2="806" y2="236" class="redge" marker-end="url(#mm-rarw)"/>
    <text x="600" y="276" class="sm">a page is 4096 bytes;</text>
    <text x="600" y="294" class="sm">each process has its own page table</text>
  </g>

  <g data-key="lazy" data-only="1">
    <rect x="600" y="310" width="320" height="96" rx="9" class="by"/>
    <text x="760" y="338" class="ytx" text-anchor="middle">mmap of 1 GiB: 3.0 µs</text>
    <text x="760" y="364" class="ytx" text-anchor="middle">first touch of a page: 1.5 µs</text>
    <text x="760" y="390" class="ytx" text-anchor="middle">writing there again: 14 ns</text>
  </g>

  <g data-key="mmapnote" data-only="1">
    <rect x="600" y="310" width="320" height="96" rx="9" class="by"/>
    <text x="760" y="338" class="ytx" text-anchor="middle">malloc(1 MiB) missed the heap:</text>
    <text x="760" y="364" class="ytx" text-anchor="middle">glibc takes large blocks as</text>
    <text x="760" y="390" class="ytx" text-anchor="middle">a separate area through mmap</text>
  </g>

  <rect x="40" y="500" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="527" class="striplab">DATA</text>

  <g data-key="n1" data-only="1"><text x="106" y="527" class="stripval">addresses are from a real run: 00401000 is code, 00404000 is data</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="527" class="stripval">the code page is marked r-x, the data page rw-, so the processor refuses to execute data</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="527" class="stripval">the heap in this run took 132 KiB: from 0b1fe000 to 0b21f000</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="527" class="stripval">the stack also took 132 KiB: from 7fff1a63c000 to 7fff1a65d000, and it grows down</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="527" class="stripval">between the top of the heap and the bottom of the stack: 140 733 449 359 360 bytes, exactly 128 TiB</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="527" class="stripval">getconf PAGE_SIZE on this machine answers 4096</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="527" class="stripval">allocating 1 GiB: 3.0 µs; first touch of a page: 1.5 µs; writing again: 14 ns</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="527" class="stripval">malloc(1 MiB) in this run went not to [heap] but to a separate area through mmap</text></g>

  <text x="40" y="566" class="legend">blue: process memory · yellow: what the kernel manages · gray: free and physical · green: page permissions</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="kern textg data n1" data-focus="textg data">
      <div class="step-kicker">Step 1 · how a process begins</div>
      <h4>Code and data come from the file</h4>
      <p>The bottom of the map holds what was loaded straight from the executable file: instructions and variables known in advance. The addresses are real, taken from the <code>/proc/self/maps</code> output of an actual program.</p>
    </div>
    <div class="step-panel" data-on="kern textg data perm n2" data-focus="perm">
      <div class="step-kicker">Step 2 · page permissions</div>
      <h4>Separating code and data protects the program</h4>
      <p>Every area has its own permissions, and the processor checks them. Code may be executed but not changed; data may be changed but not executed.</p>
      <p>A huge class of attacks works by slipping data to a program and making it run that data as code. The ban at the page table level does not let this happen.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap n3" data-focus="heap">
      <div class="step-kicker">Step 3 · what is requested along the way</div>
      <h4>The heap</h4>
      <p>Everything whose size and lifetime are not known in advance goes here: the text you type, open documents, buffers. This is the area that <code>malloc()</code> grows by asking the kernel for new pages.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack n4" data-focus="stack">
      <div class="step-kicker">Step 4 · what does not live long</div>
      <h4>The stack</h4>
      <p>Function arguments, return addresses, local variables. You call a function and the stack grows; you return and it shrinks. Everything is automatic, with no requests to the kernel.</p>
      <p>The stack grows toward lower addresses, that is, toward the heap.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap n5" data-focus="gap">
      <div class="step-kicker">Step 5 · why they will not meet</div>
      <h4>128 terabytes between them</h4>
      <p>The gap between the top of the heap and the bottom of the stack in this run is 140 733 449 359 360 bytes. No one has that much main memory, and that is fine: the addresses are virtual, and there is no physical memory behind them yet.</p>
      <p>The classic picture “the heap grows up, the stack grows down, one day they will collide” describes machines whose address space was comparable to the amount of memory. With 64 bits there is enough room for everyone.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap pages n6" data-focus="pages">
      <div class="step-kicker">Step 6 · how it works</div>
      <h4>Pages and frames</h4>
      <p>The address space is cut into pages of 4096 bytes, and physical memory into frames of the same size. Each process has its own translation table, which is why the same address in two processes points to different bytes.</p>
      <p>This also solves fragmentation: a page does not care which frame it lands in, so nobody needs a contiguous piece of physical memory.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap pages lazy n7" data-focus="lazy">
      <div class="step-kicker">Step 7 · the main saving</div>
      <h4>Memory is given out lazily</h4>
      <p>Requesting a gigabyte costs 3.0 µs: the kernel simply marks a range of addresses as yours. Not a single byte of physical memory is given out.</p>
      <p>A frame appears at the moment of the first access: the processor raises a page fault, the kernel finds a free frame, fills it with zeros, and updates the table. This takes 1.5 µs per page. Writing to the same page again takes 14 ns, a hundred times faster: the kernel is no longer involved.</p>
    </div>
    <div class="step-panel" data-on="kern textg data heap stack gap pages mmapnote n8" data-focus="mmapnote">
      <div class="step-kicker">Step 8 · an unexpected detail</div>
      <h4>malloc takes memory not only from the heap</h4>
      <p>In this run the program asked for a megabyte, and it did not appear in the <code>[heap]</code> area: the library took it as a separate region through <code>mmap</code>, because for large blocks this makes it easier to return the memory to the system later.</p>
      <p>“Heap” is a notion of the library, not of the kernel. The kernel knows only about address ranges and their permissions.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="term" id="tm4" data-first="/home/claude/maps">
  <div class="term-head">Console 4 · the memory map of a live process</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Command input"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="/home/claude/maps">./maps</button>
    <button type="button" data-cmd="getconf PAGE_SIZE">getconf PAGE_SIZE</button>
    <button type="button" data-cmd="free -h">free -h</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">The <code>maps</code> program prints the addresses of its variables and then reads its own <code>/proc/self/maps</code> file. The addresses of the heap and the stack change between runs: the kernel shifts them on purpose to make attacks harder.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a process works with its own map of addresses. The kernel gives out ranges instantly and almost for free, and puts physical pages under them one at a time, at the moment of first access.
</div>

---

<script type="application/json" id="term-data">
{
 "ps -eo pid,ppid,stat,comm | head -8": "  PID  PPID STAT COMMAND\n    1     0 SLl  process_api\n    2     0 S    kthreadd\n    3     2 S    pool_workqueue_release\n    4     2 I\u003c   kworker/R-rcu_gp\n    5     2 I\u003c   kworker/R-sync_wq\n    6     2 I\u003c   kworker/R-kvfree_rcu_reclaim\n    7     2 I\u003c   kworker/R-slub_flushwq",
 "ldd /bin/cat": "\tlinux-vdso.so.1 (0x00007ff0a15fa000)\n\tlibc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007ff0a1200000)\n\t/lib64/ld-linux-x86-64.so.2 (0x00007ff0a15fc000)",
 "ls -l /bin/cat": "-rwxr-xr-x 1 root root 39384 Jan 23  2026 /bin/cat",
 "stat notes.txt": "  File: notes.txt\n  Size: 4200      \tBlocks: 16         IO Block: 4096   regular file\nDevice: 254,0\tInode: 622607      Links: 1\nAccess: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)\nAccess: 2026-08-27 06:52:44.502055606 +0000\nModify: 2026-08-27 06:52:56.504916725 +0000\nChange: 2026-08-27 06:52:56.504916725 +0000\n Birth: 2026-08-27 06:52:44.502055606 +0000",
 "df -h /": "Filesystem      Size  Used Avail Use% Mounted on\n/dev/vda        252G  8.6G   10G  47% /",
 "lsblk": "NAME  MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS\nzram0 253:0    0    0B  0 disk \nvda   254:0    0  256G  0 disk /\nvdb   254:16   0  9.8M  1 disk /opt/rclone\nvdc   254:32   0  676K  1 disk /mnt/skills/public\nvdd   254:48   0  5.5M  1 disk /mnt/skills/examples",
 "cat /proc/filesystems | head -20": "nodev\tsysfs\nnodev\ttmpfs\nnodev\tproc\nnodev\tcgroup\nnodev\tcgroup2\nnodev\tcpuset\nnodev\tdevtmpfs\nnodev\tbinfmt_misc\nnodev\tdebugfs\nnodev\ttracefs\nnodev\tsecurityfs\nnodev\tsockfs\nnodev\tbpf\nnodev\tpipefs\nnodev\tramfs\nnodev\thugetlbfs\nnodev\tdevpts\n\text3\n\text2\n\text4",
 "free -h": "               total        used        free      shared  buff/cache   available\nMem:           3.9Gi       229Mi       3.8Gi       5.0Mi        89Mi       3.7Gi\nSwap:             0B          0B          0B",
 "getconf PAGE_SIZE": "4096",
 "ls -l /dev/vda /dev/tty /dev/null /dev/zero": "crw-rw-rw- 1 root root   1, 3 Aug 27 04:57 /dev/null\ncrw-rw-rw- 1 root root   5, 0 Aug 27 04:57 /dev/tty\nbrw------- 1 root root 254, 0 Aug 27 04:57 /dev/vda\ncrw-rw-rw- 1 root root   1, 5 Aug 27 04:57 /dev/zero",
 "cat /proc/interrupts": "           CPU0       \n 24:          1  IO-APIC   5-edge      ACPI:Ged\n 25:          1  IO-APIC   6-edge      ACPI:Ged\n 26:          0  IO-APIC   4-edge      ttyS0\n 29:          0 PCI-MSIX-0000:00:01.0   0-edge      virtio0-config\n 30:          0 PCI-MSIX-0000:00:01.0   1-edge      virtio0-inflate\n 31:          0 PCI-MSIX-0000:00:01.0   2-edge      virtio0-deflate\n 32:         26 PCI-MSIX-0000:00:01.0   3-edge      virtio0-stats\n 33:          1 PCI-MSIX-0000:00:01.0   4-edge      virtio0-reporting_vq\n 34:          0 PCI-MSIX-0000:00:08.0   0-edge      virtio7-config\n 35:         14 PCI-MSIX-0000:00:08.0   1-edge      virtio7-input\n 36:          1 PCI-MSIX-0000:00:02.0   0-edge      virtio1-config\n 37:        750 PCI-MSIX-0000:00:02.0   1-edge      virtio1-req.0\n 38:          1 PCI-MSIX-0000:00:03.0   0-edge      virtio2-config\n 39:         72 PCI-MSIX-0000:00:03.0   1-edge      virtio2-req.0\n 40:          1 PCI-MSIX-0000:00:04.0   0-edge      virtio3-config\n 41:          8 PCI-MSIX-0000:00:04.0   1-edge      virtio3-req.0\n 42:          1 PCI-MSIX-0000:00:05.0   0-edge      virtio4-config\n 43:          8 PCI-MSIX-0000:00:05.0   1-edge      virtio4-req.0\n 44:          0 PCI-MSIX-0000:00:06.0   0-edge      virtio5-config\n 45:         79 PCI-MSIX-0000:00:06.0   1-edge      virtio5-input.0\n 46:         70 PCI-MSIX-0000:00:06.0   2-edge      virtio5-output.0\n 47:          0 PCI-MSIX-0000:00:07.0   0-edge      virtio6-config\n 48:         20 PCI-MSIX-0000:00:07.0   1-edge      virtio6-rx\n 49:        276 PCI-MSIX-0000:00:07.0   2-edge      virtio6-tx\n 50:          1 PCI-MSIX-0000:00:07.0   3-edge      virtio6-event\nNMI:          0   Non-maskable interrupts\nLOC:       4649   Local timer interrupts\nSPU:          0   Spurious interrupts\nPMI:          0   Performance monitoring interrupts\nIWI:          0   IRQ work interrupts\nRTR:          0   APIC ICR read retries\nRES:          0   Rescheduling interrupts\nCAL:          0   Function call interrupts\nTLB:          0   TLB shootdowns\nTRM:          0   Thermal event interrupts\nHYP:          2   Hypervisor callback interrupts\nERR:          0\nMIS:          0",
 "ls /sys/class/net": "eth0\nifb0\nifb1\nlo",
 "nproc": "1",
 "/home/claude/maps": "PID 521\nmain code  0x401256\n.data      0x404060\n.bss       0x404074\nheap       0x7ffb4c8a5010\nstack      0x7fff1a65b47f\n---- /proc/self/maps ----\n00400000-00401000 r--p 00000000 fe:00 622609                             /home/claude/maps\n00401000-00402000 r-xp 00001000 fe:00 622609                             /home/claude/maps\n00402000-00403000 r--p 00002000 fe:00 622609                             /home/claude/maps\n00403000-00404000 r--p 00002000 fe:00 622609                             /home/claude/maps\n00404000-00405000 rw-p 00003000 fe:00 622609                             /home/claude/maps\n0b1fe000-0b21f000 rw-p 00000000 00:00 0                                  [heap]\n7ffb4c600000-7ffb4c628000 r--p 00000000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c628000-7ffb4c7b0000 r-xp 00028000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c7b0000-7ffb4c7ff000 r--p 001b0000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c7ff000-7ffb4c803000 r--p 001fe000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c803000-7ffb4c805000 rw-p 00202000 fe:00 191494                     /usr/lib/x86_64-linux-gnu/libc.so.6\n7ffb4c805000-7ffb4c812000 rw-p 00000000 00:00 0 \n7ffb4c8a5000-7ffb4c9a9000 rw-p 00000000 00:00 0 \n7ffb4c9b6000-7ffb4c9b8000 rw-p 00000000 00:00 0 \n7ffb4c9b8000-7ffb4c9bc000 r--p 00000000 00:00 0                          [vvar]\n7ffb4c9bc000-7ffb4c9be000 r--p 00000000 00:00 0                          [vvar_vclock]\n7ffb4c9be000-7ffb4c9c0000 r-xp 00000000 00:00 0                          [vdso]\n7ffb4c9c0000-7ffb4c9c1000 r--p 00000000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9c1000-7ffb4c9ec000 r-xp 00001000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9ec000-7ffb4c9f6000 r--p 0002c000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9f6000-7ffb4c9f8000 r--p 00036000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7ffb4c9f8000-7ffb4c9fa000 rw-p 00038000 fe:00 191474                     /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2\n7fff1a63c000-7fff1a65d000 rw-p 00000000 00:00 0                          [stack]\nffffffffff600000-ffffffffff601000 --xp 00000000 00:00 0                  [vsyscall]",
 "cat /proc/539/status": "Name:\tpython3\nState:\tR (running)\nTgid:\t539\nPid:\t539\nPPid:\t538\nVmRSS:\t    9380 kB\nThreads:\t1\nvoluntary_ctxt_switches:\t1\nnonvoluntary_ctxt_switches:\t230",
 "python3 sched_exp.py": "counts ['18038000', '18313000', '17630000']\nwall 3.041 HZ 100\npid 599 cpu_s 0.88 nonvol 227 vol 0 avg_slice_ms 3.877\npid 600 cpu_s 0.88 nonvol 228 vol 0 avg_slice_ms 3.86\npid 601 cpu_s 0.88 nonvol 226 vol 0 avg_slice_ms 3.894"
}
</script>

## Part 9. The device subsystem

<p>
  One subsystem is left, the one that really talks to the hardware. It consists of three parts that complement each other: the input/output interface, the network interface, and the drivers.
</p>

<div class="callout-blue">
  A <strong>driver</strong> is a program that knows which commands a particular device understands and translates the operating system's requests into its language and back. Drivers are usually written in C and C++: they need both high-level code and direct work with memory and hardware registers.
</div>

<p>
  Devices differ, but the kernel reduces them to three types of streams. <strong>Block I/O</strong> serves everything that works in blocks of a fixed size: disks, SSDs, USB sticks, memory cards. <strong>Character I/O</strong> serves streams of single characters and events: keyboard, mouse, monitor, printer, sound, camera. <strong>Network I/O</strong> serves packets: Ethernet cards, Bluetooth, modems, VPN interfaces.
</p>

<p>
  Input/output and networking are similar, but they developed in parallel and are usually drawn separately: their data is different in nature, files and packets.
</p>

<p>
  Let's trace two scenarios: a key press and a packet arriving from the network. We have already covered block devices in the part about the file system.
</p>

<div class="stage" id="stageIo" tabindex="0">
  <div class="stage-figure">
<svg id="io" viewBox="0 0 960 580" role="img" aria-label="Two input/output scenarios: the path of a pressed key and the path of a network packet from the hardware through an interrupt and a driver to the application, plus the three types of I/O streams">
  <style>
    #io { font-family: Helvetica, Arial, sans-serif; }
    #io .bx { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #io .by { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #io .bh { fill: #F2F0EA; stroke: #5E5850; stroke-width: 1.5; }
    #io .br { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.6; }
    #io .lbl { font-size: 13.5px; fill: #111111; }
    #io .big { font-size: 15px; fill: #111111; }
    #io .sm { font-size: 13px; fill: #5E5850; }
    #io .band { font-size: 12.5px; fill: #5E5850; letter-spacing: .08em; }
    #io .edge { stroke: #5E5850; stroke-width: 1.6; fill: none; }
    #io .dash { stroke: #5E5850; stroke-width: 1.6; fill: none; stroke-dasharray: 7 5; }
    #io .rtx { font-size: 13.5px; fill: #C30B0A; }
    #io .strip { fill: #F8FBFE; stroke: #D9E4F0; stroke-width: 1.2; }
    #io .striplab { font-size: 12px; fill: #2A5E9B; letter-spacing: .07em; }
    #io .stripval { font-size: 14px; fill: #111111; }
    #io .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="io-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="seps">
    <text x="185" y="70" class="band" text-anchor="middle">HARDWARE</text>
    <text x="555" y="70" class="band" text-anchor="middle">KERNEL</text>
    <text x="855" y="70" class="band" text-anchor="middle">APPLICATION</text>
    <line x1="330" y1="80" x2="330" y2="310" class="dash"/>
    <line x1="780" y1="80" x2="780" y2="310" class="dash"/>
  </g>

  <g data-key="kb1">
    <text x="40" y="94" class="band">SCENARIO 1 · THE W KEY IS PRESSED</text>
    <rect x="40" y="100" width="130" height="64" rx="8" class="bh"/>
    <text x="105" y="126" class="lbl" text-anchor="middle">W key</text>
    <text x="105" y="146" class="sm" text-anchor="middle">scan code</text>
    <line x1="170" y1="132" x2="184" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="190" y="100" width="130" height="64" rx="8" class="bh"/>
    <text x="255" y="126" class="lbl" text-anchor="middle">Chipset</text>
    <text x="255" y="146" class="sm" text-anchor="middle">interrupt</text>
  </g>

  <g data-key="kb2">
    <line x1="320" y1="132" x2="336" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="340" y="100" width="130" height="64" rx="8" class="by"/>
    <text x="405" y="126" class="lbl" text-anchor="middle">Driver</text>
    <text x="405" y="146" class="sm" text-anchor="middle">code → letter w</text>
    <line x1="470" y1="132" x2="484" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="490" y="100" width="130" height="64" rx="8" class="by"/>
    <text x="555" y="126" class="lbl" text-anchor="middle">Character</text>
    <text x="555" y="146" class="sm" text-anchor="middle">I/O</text>
  </g>

  <g data-key="kb3">
    <line x1="620" y1="132" x2="634" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="640" y="100" width="130" height="64" rx="8" class="by"/>
    <text x="705" y="126" class="lbl" text-anchor="middle">Event</text>
    <text x="705" y="146" class="sm" text-anchor="middle">to window queue</text>
    <line x1="770" y1="132" x2="786" y2="132" class="edge" marker-end="url(#io-arw)"/>
    <rect x="790" y="100" width="130" height="64" rx="8" class="bx"/>
    <text x="855" y="126" class="lbl" text-anchor="middle">notes</text>
    <text x="855" y="146" class="sm" text-anchor="middle">prints w</text>
  </g>

  <g data-key="net1">
    <text x="40" y="224" class="band">SCENARIO 2 · NETWORK PACKET</text>
    <rect x="40" y="230" width="130" height="64" rx="8" class="bh"/>
    <text x="105" y="256" class="lbl" text-anchor="middle">Packet</text>
    <text x="105" y="276" class="sm" text-anchor="middle">network card</text>
    <line x1="170" y1="262" x2="184" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="190" y="230" width="130" height="64" rx="8" class="bh"/>
    <text x="255" y="256" class="lbl" text-anchor="middle">Chipset</text>
    <text x="255" y="276" class="sm" text-anchor="middle">interrupt</text>
    <line x1="320" y1="262" x2="336" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="340" y="230" width="130" height="64" rx="8" class="by"/>
    <text x="405" y="256" class="lbl" text-anchor="middle">Driver</text>
    <text x="405" y="276" class="sm" text-anchor="middle">parses the frame</text>
  </g>

  <g data-key="net2">
    <line x1="470" y1="262" x2="484" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="490" y="230" width="130" height="64" rx="8" class="by"/>
    <text x="555" y="256" class="lbl" text-anchor="middle">Network</text>
    <text x="555" y="276" class="sm" text-anchor="middle">I/O</text>
    <line x1="620" y1="262" x2="634" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="640" y="230" width="130" height="64" rx="8" class="by"/>
    <text x="705" y="256" class="lbl" text-anchor="middle">Socket buffer</text>
    <text x="705" y="276" class="sm" text-anchor="middle">waits for a reader</text>
    <line x1="770" y1="262" x2="786" y2="262" class="edge" marker-end="url(#io-arw)"/>
    <rect x="790" y="230" width="130" height="64" rx="8" class="bx"/>
    <text x="855" y="256" class="lbl" text-anchor="middle">Browser</text>
    <text x="855" y="276" class="sm" text-anchor="middle">recv() or read()</text>
  </g>

  <g data-key="coal" data-only="1">
    <rect x="620" y="306" width="300" height="36" rx="7" class="br"/>
    <text x="770" y="330" class="rtx" text-anchor="middle">83 333 interrupts per second</text>
  </g>

  <g data-key="types">
    <rect x="40" y="350" width="280" height="64" rx="9" class="by"/>
    <text x="180" y="380" class="big" text-anchor="middle">Block I/O</text>
    <text x="180" y="402" class="sm" text-anchor="middle">Block I/O Path</text>
    <text x="40" y="438" class="sm">HDD, SSD, NVMe, USB sticks,</text>
    <text x="40" y="458" class="sm">CD and DVD, memory cards</text>
    <rect x="340" y="350" width="280" height="64" rx="9" class="by"/>
    <text x="480" y="380" class="big" text-anchor="middle">Character I/O</text>
    <text x="480" y="402" class="sm" text-anchor="middle">Char I/O Path</text>
    <text x="340" y="438" class="sm">keyboard, mouse, monitor,</text>
    <text x="340" y="458" class="sm">printer, sound, camera</text>
    <rect x="640" y="350" width="280" height="64" rx="9" class="by"/>
    <text x="780" y="380" class="big" text-anchor="middle">Network I/O</text>
    <text x="780" y="402" class="sm" text-anchor="middle">Network I/O Path</text>
    <text x="640" y="438" class="sm">Ethernet card, Bluetooth,</text>
    <text x="640" y="458" class="sm">modems, VPN interfaces</text>
  </g>

  <rect x="40" y="490" width="880" height="44" rx="8" class="strip"/>
  <text x="54" y="517" class="striplab">DATA</text>

  <g data-key="n1" data-only="1"><text x="106" y="517" class="stripval">in /dev character devices are marked with the letter c, block devices with the letter b</text></g>
  <g data-key="n2" data-only="1"><text x="106" y="517" class="stripval">an interrupt makes the processor drop its current task and enter the driver's handler</text></g>
  <g data-key="n3" data-only="1"><text x="106" y="517" class="stripval">drivers are written in C and C++: they need both abstractions and device registers</text></g>
  <g data-key="n4" data-only="1"><text x="106" y="517" class="stripval">the application decides what to do with an event: a letter in an editor, an action in a game</text></g>
  <g data-key="n5" data-only="1"><text x="106" y="517" class="stripval">/proc/interrupts shows interrupt counters for each device separately</text></g>
  <g data-key="n6" data-only="1"><text x="106" y="517" class="stripval">the browser takes data from the socket buffer with recv() or read()</text></g>
  <g data-key="n7" data-only="1"><text x="106" y="517" class="stripval">a keyboard gives about 10 interrupts per second, a 1 Gbit/s network gives 83 333</text></g>
  <g data-key="n8" data-only="1"><text x="106" y="517" class="stripval">if entering the handler cost as much as a system call, it would be 9.7 ms of processor per second</text></g>

  <text x="40" y="556" class="legend">gray: hardware · yellow: kernel and drivers · blue: application · red: a load that cannot be handled this way</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="seps types n1" data-focus="types">
      <div class="step-kicker">Step 1 · three queues</div>
      <h4>The kernel reduces all devices to three types of streams</h4>
      <p>There are very many devices but only three sets of processing rules: for blocks, characters, and packets. Within each stream the kernel works the same way no matter whose chip is in the computer.</p>
      <p>The difference is visible even in the listing of device files: on Linux <code>ls -l /dev</code> marks character devices with the letter <code>c</code> and block devices with the letter <code>b</code>.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 n2" data-focus="kb1">
      <div class="step-kicker">Step 2 · a signal from below</div>
      <h4>A key produces an interrupt</h4>
      <p>A key press becomes a scan code, which goes to the chipset. The chipset raises an <strong>interrupt</strong>: a signal that makes the processor drop its current work and go to the handler.</p>
      <p>Here the application does not ask, the device reports. This is the second way into the kernel, besides the system call.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 n3" data-focus="kb2">
      <div class="step-kicker">Step 3 · translation</div>
      <h4>The driver turns the code into a character</h4>
      <p>The number that came from the keyboard means nothing by itself: layouts differ, devices differ. The driver knows this particular keyboard and passes a meaningful character up.</p>
      <p>From there it enters a path common to all character devices, where events line up in a queue.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 n4" data-focus="kb3">
      <div class="step-kicker">Step 4 · delivery</div>
      <h4>The event reaches the application</h4>
      <p>The kernel puts the event into the queue of the window that is active now. The program itself decides what to do with it: in an editor a letter appears, in a game the action bound to the key fires.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 n5" data-focus="net1">
      <div class="step-kicker">Step 5 · the same, but from the network</div>
      <h4>A packet arrives at the network card</h4>
      <p>The beginning is identical: data reached the device, the chipset raised an interrupt, the processor went into the driver. The driver parses the frame and passes the contents on.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 net2 n6" data-focus="net2">
      <div class="step-kicker">Step 6 · up to the application</div>
      <h4>Data waits in the socket buffer</h4>
      <p>The network path puts the parsed data into the buffer of an already open connection. The browser takes it with a <code>recv()</code> or <code>read()</code> system call when its own loop gets to it.</p>
      <p>If it asks before the data arrives, it goes into the “waiting” state, and the scheduler gives the processor to another process.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 net2 coal n7" data-focus="coal">
      <div class="step-kicker">Step 7 · a difference in scale</div>
      <h4>Where the mechanism stops working</h4>
      <p>Very fast typing gives about ten key presses per second. A 1 Gbit/s connection with frames of 1500 bytes gives 83 333 packets per second, eight thousand times more events.</p>
      <p>Even if we assume that entering the handler costs as much as a system call on this machine, that is 116 ns, we get 9.7 ms of processor time every second. And that is only the entry, without any processing.</p>
    </div>
    <div class="step-panel" data-on="seps types kb1 kb2 kb3 net1 net2 coal n8" data-focus="coal types">
      <div class="step-kicker">Step 8 · how it is fixed</div>
      <h4>Interrupts are combined</h4>
      <p>An interrupt for every event suits a keyboard well but is too expensive for a network. So after the first interrupt, network drivers turn interrupts off for a while and process the accumulated packets in a batch.</p>
      <p>Every mechanism has a range of loads in which it works well. Outside that range it is replaced with another one.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  Where 83 thousand comes from. An Ethernet frame is 1500 bytes, that is, 12 000 bits; a gigabit channel passes a billion bits per second:
</p>

<div class="math-display" data-tex="\frac{10^{9}\ \text{bit/s}}{1500 \cdot 8\ \text{bits}} \;\approx\; 83\,333\ \text{frames per second}"></div>

<div class="term" id="tm5" data-first="ls -l /dev/vda /dev/tty /dev/null /dev/zero">
  <div class="term-head">Console 5 · devices and interrupts</div>
  <div class="term-screen" aria-live="polite"></div>
  <div class="term-line"><span class="term-ps">$</span><input class="term-in" type="text" spellcheck="false" autocomplete="off" aria-label="Command input"></div>
  <div class="term-cmds">
    <button type="button" data-cmd="ls -l /dev/vda /dev/tty /dev/null /dev/zero">ls -l /dev/…</button>
    <button type="button" data-cmd="cat /proc/interrupts">cat /proc/interrupts</button>
    <button type="button" data-cmd="ls /sys/class/net">ls /sys/class/net</button>
    <button type="button" data-cmd="help">help</button>
  </div>
</div>
<p class="term-hint">The first letter in the permissions shows the device type: <code>b</code> for block devices, <code>c</code> for character devices. On Windows you can see the same in Device Manager, on macOS in System Information.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a device reports an event with an interrupt, without waiting to be asked. The driver translates its signal into the language of the kernel, and the kernel sorts everything into three streams built the same way: blocks, characters, packets.
</div>

---

## Part 10. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>Why an OS is needed:</strong> an application program is physically forbidden to access the hardware. The operating system is the only intermediary, and it also distributes resources among those who want them.</li>
  <li><strong>Two processor modes:</strong> ring 0 (kernel mode) can do everything, ring 3 (user mode) almost nothing. Rings 1 and 2 are not used in mainstream operating systems. The address space is divided accordingly: kernel space and user space.</li>
  <li><strong>System call:</strong> the only gate through which a program asks the kernel. The operation number goes into a register, the arguments into the next ones, then the <code>syscall</code> instruction is executed. The processor changes the ring and jumps to an address set in advance. The price is about 116 ns, against 2.8 ns for an ordinary function call.</li>
  <li><strong>User space:</strong> the application, the shell, and the libraries equally have no special rights. The shell launches programs through <code>fork</code> and <code>exec</code>, and the library only hides routine work.</li>
  <li><strong>Process scheduler:</strong> keeps a control block for every process (state, PID, program counter, registers, memory, priority, accounting), gives out time slices, and switches the context. The measured slice is 3.87 ms, a switch is 1.22 µs, the overhead is 0.03%.</li>
  <li><strong>Interprocess communication:</strong> messages (two copies and system calls, synchronization built in) or shared memory (zero copies, you build the synchronization yourself). The second way adds the risk of a deadlock.</li>
  <li><strong>File system:</strong> five levels from the file name to numbered blocks, with VFS in the middle. A block is indivisible, so a 4200-byte file takes 8192.</li>
  <li><strong>Memory manager:</strong> a process is divided into code, data, heap, free area, and stack. Memory is virtual, cut into pages of 4 KiB, and given out lazily: a range of addresses instantly, a physical frame on first access.</li>
  <li><strong>Device subsystem:</strong> three streams (block, character, network) and drivers that translate kernel commands into the language of the hardware. Besides the system call, an interrupt from a device also leads into the kernel.</li>
  <li><strong>General principle:</strong> every kernel mechanism has a range of loads where it works well. A slice of milliseconds, a block of 4 KiB, and an interrupt per event were all chosen as compromises.</li>
</ol>

<p>
  The easiest thing to remember is the vertical from the first scene: person, application, library, system call gate, five subsystems, driver, hardware, and the answer coming back. The other parts explain what happens on each step of it. The next article is about programming languages, in which everything is written, including operating systems themselves.
</p>

<p class="tiny">
  About the numbers. All measurements were made on one machine: Linux 6.18.44, x86-64, one Intel Xeon core at 2.1 GHz, 3.9 GiB of memory, an ext4 file system with 4096-byte blocks. Call and switch times were obtained with loops of 1–2 million repetitions in C compiled with <code>-O2</code>; the medians of three runs are given, and the spread between runs did not exceed 5%. The scheduler time slice was computed as processor time divided by the number of preemptions from <code>/proc/PID/status</code>. Numbers are rounded to three significant digits. The addresses in the memory map come from one particular run; next time they will be different, because the kernel shifts the areas randomly. The output of the commands in the consoles was recorded on the same machine word for word; the output of <code>/proc/PID/status</code> is cut down to the fields discussed. The article is based on the section “Why we need an operating system and how it works” of the Yandex handbook on introduction to computer science, in Russian; the examples, measurements, and diagrams were added here.
</p>

<script>
(function () {
  'use strict';
  function initTerms() {
    document.querySelectorAll('.term').forEach(function (term) {
      if (term.dataset.ready === '1') return;
      var holder = document.getElementById('term-data');
      if (!holder) return;
      var data = JSON.parse(holder.textContent);
      var screen = term.querySelector('.term-screen');
      var input = term.querySelector('.term-in');
      if (!screen || !input) return;
      var known = Array.prototype.slice.call(term.querySelectorAll('.term-cmds button'))
        .map(function (b) { return b.getAttribute('data-cmd'); })
        .filter(function (c) { return c && c !== 'help'; });

      function put(cls, text) {
        var line = document.createElement('div');
        if (cls) line.className = cls;
        line.textContent = text;
        screen.appendChild(line);
        screen.scrollTop = screen.scrollHeight;
      }

      function run(raw) {
        var cmd = (raw || '').trim();
        if (!cmd) return;
        put('cmd', '$ ' + cmd);
        if (cmd === 'clear') { screen.textContent = ''; return; }
        if (cmd === 'help' || cmd === '?') {
          put('note', 'This lab has recorded output for these commands:');
          known.forEach(function (c) { put('note', '  ' + c); });
          put('note', 'there is also clear, to clear the screen');
          return;
        }
        if (Object.prototype.hasOwnProperty.call(data, cmd)) { put('', data[cmd]); return; }
        put('bad', 'bash: ' + cmd.split(' ')[0] + ': the output of this command is not recorded here');
        put('note', 'type help and I will show what is available');
      }

      term.querySelectorAll('.term-cmds button').forEach(function (button) {
        button.addEventListener('click', function () { run(button.getAttribute('data-cmd')); });
      });
      input.addEventListener('keydown', function (event) {
        if (event.key === 'Enter') { run(input.value); input.value = ''; }
      });
      var first = term.getAttribute('data-first');
      if (first) run(first);
      term.dataset.ready = '1';
    });
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', initTerms);
  else initTerms();
})();
</script>
