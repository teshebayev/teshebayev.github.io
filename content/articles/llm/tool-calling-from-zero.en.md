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
  A language model can only write text. For it to find out the weather, calculate exactly or fill a shopping cart, people put tools around it: the model writes which function to call and with which arguments, and a program runs that function. On one task, a trip to Astana, we will see what a call looks like in tokens, who checks it, how the model is kept from writing an invalid call, how REST differs from MCP, and how people check that an agent uses tools well.
</p>

<p>
  This article continues <a href="article.html?slug=ai-agents-from-zero">the article on agents</a>: there a tool call was one part out of ten, here it is the main subject. We will cover everything that can be understood on a simple example; how models are trained to make calls and how fast grammar masks are built are left out.
</p>

<p>
  The running example: a user is going to Astana on Friday and asks an assistant what the weather is like there, whether their calendar is free and how much a ticket costs. The numbers in the article are made up. You can walk the same path on a real small model, Qwen3-0.6B, in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">a Google Colab notebook</a> (in Russian): the numbers there are real.
</p>

<div class="semantic-key">
  <span><i class="sk-blue"></i>what the model wrote, calls</span> <span><i class="sk-yellow"></i>tool results</span> <span><i class="sk-green"></i>answer, correct version</span> <span><i class="sk-red"></i>error, forbidden, risk</span>
</div>

<div class="callout-blue">
  <strong>How to use the interactives:</strong> in the step-by-step diagrams click “Next” and watch the bright part, the description of the step is below the diagram. The ← → keys work when the diagram is in focus. In the live blocks click the buttons and drag the sliders, and in the call check you can type your own JSON.
</div>

---


## Part 1. What a model cannot do without tools

<p>
  A model writes text well, but it has three weak points. It is bad at exact arithmetic: for the model 17 423 × 892 is a sequence of digit tokens and not a calculation, and one mistake in a carry ruins the answer. It does not know what was not in its training texts: today’s news, your balance, your university timetable. And it cannot do anything in the outside world: place an order, send an email, create a file.
</p>

<p>
  Tools cover these points in two ways. They extend the model: they give access to information and actions that its parameters do not contain. And they make the work easier: whatever an external program does more reliably or more cheaply (arithmetic, sorting, database search), the model hands over to it.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>what is needed</th><th>tool</th><th>benefit</th></tr>
  <tr><td>fresh information</td><td>search</td><td>data newer than the training date</td></tr>
  <tr><td>exact calculation</td><td>calculator, Python</td><td>computation without mistakes</td></tr>
  <tr><td>personal data</td><td>account API</td><td>data only you have access to</td></tr>
  <tr><td>action in the outside world</td><td>browser, API</td><td>change something: a cart, a booking, a file</td></tr>
</table></div>

<div class="sv-live" id="needLive">
  <div class="sv-live-head"><strong>Interactive: is a tool needed?</strong>
    <p>Choose a question. Below you see whether a tool is needed, what call the model will write, what the tool will return and what the answer will be.</p></div>
  <div class="sv-btns" id="needQs" style="margin-top:14px"></div>
  <div class="tc-card" id="needCard"></div>
</div>
<script>
(function () {
  var root = document.getElementById('needLive'); if (!root) return;
  var Q = [["What is the capital of Ghana?", null, "knowledge from training", "finish(\"Accra\")", null, "The capital of Ghana is Accra.", "This is an old, well-known fact: it is in the model’s parameters. A call would only add a delay."], ["17 423 × 892 = ?", "calculator", "exact calculation", "calculator(\"17423 * 892\")", "15541316", "17 423 × 892 = 15 541 316.", "The model writes a number token by token and easily loses a carry. A calculator does not make mistakes."], ["What did KazNU announce today?", "search_web", "fresh data", "search_web(\"site:kaznu.kz news today\")", "three news items with dates and links", "Today KazNU announced… (from the pages found).", "Today’s news is not in the training texts: it has to be found."], ["How much money is on my card?", "get_balance", "personal data", "get_balance(account=\"main\")", "152 300 ₸", "Your main card has 152 300 ₸.", "The model cannot know someone’s balance and should not. It needs the bank’s tool with your login."], ["Fill my cart: bananas, milk, coffee", "create_cart", "action", "create_cart([\"bananas\", \"milk\", \"coffee\"])", "cart C17 · 3 items · 12 840 ₸", "The cart is ready: 3 items for 12 840 ₸.", "This is an action in the outside world: without a tool the model can only describe the cart in words."], ["What is the mean of 18, 23, 41 and 54?", "execute_code", "exact calculation", "execute_code(\"sum([18, 23, 41, 54]) / 4\")", "34.0", "The mean is 34.", "A short piece of code computes this exactly and at once. For large tables it is the only reliable way."], ["Draw a watercolor robot in a library", "generate_image", "another format", "generate_image(\"watercolor, a robot reading in a library\")", "robot.png", "Here is the picture.", "A text model does not draw pixels: the picture is made by a separate model called as a tool."], ["What is 2 + 3?", null, "knowledge from training", "finish(\"5\")", null, "2 + 3 = 5.", "The model reliably knows simple things. A call costs an extra round (about a second) and brings no benefit."]], cur = 1, qs = document.getElementById('needQs');
  function esc(s) { return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;'); }
  Q.forEach(function (q, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = q[0];
    b.addEventListener('click', function () { cur = i; draw(); }); qs.appendChild(b); });
  function draw() { var q = Q[cur];
    Array.prototype.forEach.call(qs.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    var tag = q[1] ? '<span class="tc-tag tc-yes">needed: ' + q[1] + '</span>' : '<span class="tc-tag tc-no">not needed</span>';
    document.getElementById('needCard').innerHTML =
      '<div class="tc-row"><span>tool</span><span>' + tag + ' &nbsp;' + q[2] + '</span></div>' +
      '<div class="tc-row"><span>the model writes</span><span><code>' + esc(q[3]) + '</code></span></div>' +
      '<div class="tc-row"><span>the tool returned</span><span>' + (q[4] ? esc(q[4]) : '—') + '</span></div>' +
      '<div class="tc-row"><span>answer</span><span><b>' + esc(q[5]) + '</b></span></div>' +
      '<div class="tc-row"><span>why</span><span>' + esc(q[6]) + '</span></div>'; }
  draw();
})();
</script>


### Working it out by hand: 17 423 × 892

<p>
  A person does long multiplication and keeps the carries in mind. It is easier to split 892 into 900 − 8: then two simple multiplications and one subtraction remain. This is inconvenient for the model: it writes the answer from left to right token by token, and a carry into a higher digit depends on lower digits that are not written yet.
</p>


<div class="worked-example">
<div class="worked-label">Multiplying through 900 − 8</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">idea</div><div class="math-display worked-trace-math" data-tex="a \cdot 892 = a \cdot 900 - a \cdot 8"></div><div class="worked-trace-note">split the second factor</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">first</div><div class="math-display worked-trace-math" data-tex="17\,423 \cdot 900 = 15\,680\,700"></div><div class="worked-trace-note">17 423 × 9 = 156 807, append two zeros</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">second</div><div class="math-display worked-trace-math" data-tex="17\,423 \cdot 8 = 139\,384"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">difference</div><div class="math-display worked-trace-math" data-tex="15\,680\,700 - 139\,384 = 15\,541\,316"></div><div class="worked-trace-note">the calculator’s answer</div></div>
</div>
<p class="worked-reading">The answer has eight digits, and a mistake in any of them makes it wrong. A calculator computes it in microseconds and without mistakes, so exact calculations are given to a tool.</p>
</div>

<p>
  A call has a price: the extra round “model, tool, model” costs time, money and a risk of failure, and a call with an action can break something. So the rule is to call a tool only when the benefit is larger than the delay, the price, the possible failure and the risk. Check it on the questions in the widget: the capital of Ghana and 2 + 3 do not need a tool.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> tools are needed for fresh information, exact calculations, personal data and actions in the outside world. They are called when the benefit is larger than the delay, the price and the risk: 17 423 × 892 = 15 541 316 goes to a calculator, and 2 + 3 the model answers itself.
</div>

---


## Part 2. What a tool is

<p>
  A tool for a language model is defined as an interface through which the model calls an external program. The model writes a function name and arguments, and the call is executed not by the model but by the program around it (the harness). In short: the model proposes, the external program decides whether to execute and how.
</p>

<p>
  Imagine building your own ChatGPT: first you list what it should be able to do, then you create a narrow tool for each ability:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>kind</th><th>example call</th><th>what comes back</th></tr>
  <tr><td>text answer</td><td><code>finish("The capital of Ghana is Accra.")</code></td><td>nothing: it is a command to the harness to end the loop</td></tr>
  <tr><td>search</td><td><code>search_web("site:kaznu.kz news")</code></td><td>pages found</td></tr>
  <tr><td>code execution</td><td><code>execute_code("sum([18, 23, 41, 54]) / 4")</code></td><td><code>34.0</code></td></tr>
  <tr><td>image generation</td><td><code>generate_image("a watercolor robot")</code></td><td>a file with the image</td></tr>
  <tr><td>your own function</td><td><code>create_cart(["bananas", "milk", "coffee"])</code></td><td>cart C17, 3 items</td></tr>
</table></div>

<p>
  The first row differs from the rest: <code>finish(text)</code> calls no external program, it is a command to the harness, “I am done, here is the answer”. An ordinary text answer can also be seen as a call, namely a call that stops the loop. This gives the agent loop from <a href="article.html?slug=ai-agents-from-zero">the article on agents</a> a single rule: every model answer counts as an action, and only one action ends the work.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> a tool is a function with a name and arguments that the model asks to call and the program executes. An answer to the user can be seen as a special tool <code>finish(text)</code>: it does not touch the outside world, it ends the loop.
</div>

---


## Part 3. A tool call is just tokens

<p>
  The model from <a href="article.html?slug=decoding-strategies">the decoding article</a> chooses the next token from the context. Nothing new is built into it to make it call tools: it is fine-tuned to write a call with the same tokens, only in a special format. We will see step by step how a question about the weather turns into a string of tokens, how a call appears in it and where the result goes.
</p>


<div class="stage" id="stageTokens" tabindex="0">
  <div class="stage-figure">
<svg id="tok" viewBox="0 0 960 500" role="img" aria-label="Messages are joined into one string of tokens, the model writes a tool call in tokens, the harness executes it"><style>#tok { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="tok-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="tok-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="tok-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="tok-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="tok-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="strip"><rect x="20" y="18" width="920" height="210" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/></g><g data-key="r1"><rect x="34" y="30" width="79.44" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="73.72" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;system></text><rect x="119.44" y="30" width="206.32" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="222.6" y="48.68" font-size="12.04" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">You are a travel assistant.</text><rect x="331.76" y="30" width="71.51" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="367.51" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tools></text><rect x="409.27" y="30" width="206.32" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="512.43" y="48.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather(city, units)</text><rect x="621.59" y="30" width="79.44" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="661.31" y="48.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;/tools></text></g><g data-key="r2"><rect x="34" y="72" width="63.58" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="65.79" y="90.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;user></text><rect x="103.58" y="72" width="222.18" height="28" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="214.67" y="90.68" font-size="12.54" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Weather in Astana on Friday?</text><rect x="331.76" y="72" width="103.23" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="383.38" y="90.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;assistant></text></g><g data-key="r3"><rect x="34" y="114" width="103.23" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="85.62" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call></text><rect x="143.23" y="114" width="198.39" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="242.43" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><rect x="347.62" y="114" width="380.78" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="538.01" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;arguments&quot;: {&quot;city&quot;: &quot;Astana&quot;, &quot;units&quot;: &quot;C&quot;}}</text><rect x="734.4" y="114" width="111.16" height="28" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="789.98" y="132.68" font-size="13" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;/tool_call></text></g><g data-key="stopmark" data-only="1"><rect x="731.4" y="111" width="117.16" height="34" rx="7" fill="none" stroke="#C30B0A" stroke-width="2.4"/><text x="855.56" y="133" font-size="13" fill="#C30B0A" text-anchor="start" font-weight="700">stops here</text></g><g data-key="r4a"><rect x="34" y="156" width="63.58" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="65.79" y="174.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool></text><rect x="103.58" y="156" width="111.16" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="159.16" y="174.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">−12 °C, snow</text><rect x="220.74" y="156" width="103.23" height="28" rx="6" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="272.36" y="174.68" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;assistant></text></g><g data-key="r4b"><rect x="329.97" y="156" width="341.13" height="28" rx="6" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="500.54" y="174.68" font-size="11.62" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">It is −12 °C with snow in Astana, dress warmly.</text></g><g data-key="legend"><text x="34" y="214" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">gray: template service tokens · blue: written by the model · yellow: tool result · green: answer</text></g><g data-key="left"><rect x="20" y="244" width="450" height="240" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="38" y="270" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">API MESSAGES</text></g><g data-key="m1"><text x="38" y="304" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">system</text><text x="130" y="304" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">role and get_weather schema</text></g><g data-key="m2"><text x="38" y="340" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">user</text><text x="130" y="340" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Weather in Astana on Friday?</text></g><g data-key="m3"><text x="38" y="376" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant</text><text x="130" y="376" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">tool_call id = call_1: get_weather</text></g><g data-key="m4"><text x="38" y="412" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool</text><text x="130" y="412" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">tool_call_id = call_1: −12 °C, snow</text></g><g data-key="m5"><text x="38" y="448" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant</text><text x="130" y="448" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">It is −12 °C with snow…</text></g><g data-key="right"><rect x="490" y="244" width="450" height="240" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="508" y="270" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">WHAT THE HARNESS DOES</text></g><g data-key="h1" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Sends the model a list of messages</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">and tool schemas: the role, the question,</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">the description of get_weather.</text></g><g data-key="h2" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">The chat template joins the messages</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">into one string of tokens. Roles become</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">service tokens &lt;system>, &lt;user>.</text></g><g data-key="h3" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">The model continues the string as usual.</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">It chose the token &lt;tool_call> first</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">and then writes the JSON of the call.</text></g><g data-key="h4" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Sees &lt;/tool_call> and stops</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">generation. Parses the JSON, gives the</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">call id call_1 and calls get_weather.</text></g><g data-key="h5" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Returns the result as a tool message</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">with tool_call_id = call_1. The id keeps</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">answers from being mixed up, even when</text><text x="508" y="382" font-size="15" fill="#111111" text-anchor="start" font-weight="400">there were several calls.</text></g><g data-key="h6" data-only="1"><text x="508" y="304" font-size="15" fill="#111111" text-anchor="start" font-weight="400">The model continues the string again and</text><text x="508" y="330" font-size="15" fill="#111111" text-anchor="start" font-weight="400">writes text without a call. The harness</text><text x="508" y="356" font-size="15" fill="#111111" text-anchor="start" font-weight="400">gives it to the user: the loop is over.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="strip left right legend m1 m2 h1" data-focus="m1 m2">
      <div class="step-kicker">Step 1 · messages</div>
      <h4>The program sends a list of messages</h4>
      <p>The user asks: “Weather in Astana on Friday?” The program around the model (the harness) sends two messages: a system message with the role and the description of the tool <code>get_weather</code>, and the user’s question. This is what a request to any chatbot’s API looks like.</p><p>At the top is the string the model will actually receive. It is empty for now: the model cannot read a list of messages, it reads only text.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 m1 m2 h2" data-focus="r1 r2">
      <div class="step-kicker">Step 2 · the template</div>
      <h4>The chat template joins everything into one string</h4>
      <p>Before going to the model the messages are joined into one string by the chat template. Roles turn into service tokens: <code>&lt;system&gt;</code>, <code>&lt;user&gt;</code>, <code>&lt;assistant&gt;</code>. The tool description also goes into the text, between the <code>&lt;tools&gt;</code> tokens.</p><p>The string ends with <code>&lt;assistant&gt;</code>: from here the model has to write on its own behalf. It is the same model as in the decoding article: it chooses the next token by probabilities.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 m1 m2 h3" data-focus="r3">
      <div class="step-kicker">Step 3 · the call</div>
      <h4>The model writes the call with the same tokens</h4>
      <p>The model was trained so that for a question about the weather the most probable next token is the service token <code>&lt;tool_call&gt;</code> and not a word. JSON follows it: the tool name and the arguments. The model chooses every character of this JSON the same way it would choose the words of an answer.</p><p>The model has no separate “call button”: a call differs from an answer only in which tokens the model wrote.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 stopmark m1 m2 m3 h4" data-focus="stopmark m3">
      <div class="step-kicker">Step 4 · execution</div>
      <h4>The harness stops generation and executes the call</h4>
      <p>The harness watches the stream of tokens. As soon as <code>&lt;/tool_call&gt;</code> appears, it stops generation, parses the JSON and calls the real function <code>get_weather(city="Astana", units="C")</code>. The call gets the id <code>call_1</code>, and an assistant message with this call is added to the list of messages.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 r4a m1 m2 m3 m4 h5" data-focus="r4a m4">
      <div class="step-kicker">Step 5 · the result</div>
      <h4>The result comes back by call id</h4>
      <p>The function returned “−12 °C, snow”. The harness puts the result into a <code>tool</code> message with the field <code>tool_call_id = call_1</code> and joins the string again: the result tokens have appeared in it.</p><p>The id is needed when the model asked for several calls at once, for example the weather and tickets: the answers arrive in any order, and the id shows which one is which.</p>
    </div>
    <div class="step-panel" data-on="strip left right legend r1 r2 r3 r4a r4b m1 m2 m3 m4 m5 h6" data-focus="r4b m5">
      <div class="step-kicker">Step 6 · the answer</div>
      <h4>The model writes the answer, the loop is over</h4>
      <p>The model continues the string again. Now it contains the result, and the most probable continuation is ordinary text: “It is −12 °C with snow in Astana”. There is no call in the answer, so the harness gives the text to the user.</p><p>The whole tool call fit into one string of tokens: what came in, what the model wrote, what the tool returned.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the chat template joins API messages and tool schemas into one string. The model writes a call in tokens between <code>&lt;tool_call&gt;</code> and <code>&lt;/tool_call&gt;</code>, the harness stops generation at the closing tag, executes the call and returns the result as a <code>tool</code> message with the same call id.
</div>

---


## Part 4. One call, different protocols

<p>
  A developer writes the tool schema once, in JSON. But how the model writes a call was decided by its authors during training. In Qwen the call is wrapped in function and parameter tags, in Mistral there is a service token and a JSON list, and DeepSeek has its own markup language.
</p>


<div class="sv-live" id="protoLive">
  <div class="sv-live-head"><strong>Interactive: one call, three protocols</strong>
    <p>The tool schema is the same, but different models write the call differently. The harness knows the format of its model and brings the call to one form.</p></div>
  <div class="sv-btns" id="protoBtns" style="margin-top:14px"></div>
  <div class="tc-card"><div class="tc-row"><span>the model writes</span><span><pre id="protoRaw" style="margin:0;white-space:pre-wrap;font-size:13.5px"></pre></span></div>
  <div class="tc-row"><span>how it is built</span><span id="protoHow"></span></div>
  <div class="tc-row"><span>the harness gets</span><span><pre style="margin:0;white-space:pre-wrap;font-size:13.5px">{"id": "call_1",
 "name": "get_weather",
 "arguments": {"city": "Astana"}}</pre></span></div></div>
</div>
<script>
(function () {
  var root = document.getElementById('protoLive'); if (!root) return;
  var P = [["Qwen", "<|im_start|>assistant\n<tool_call>\n<function=get_weather>\n<parameter=city>\nAstana\n</parameter>\n</function>\n</tool_call><|im_end|>", "function and parameter tags, each parameter in its own block"], ["Mistral", "[TOOL_CALLS] [{\"name\": \"get_weather\",\n  \"arguments\": {\"city\": \"Astana\"},\n  \"id\": \"abc123xyz\"}]</s>", "the service token [TOOL_CALLS], then a JSON list; the model writes the call id itself"], ["DeepSeek", "<｜DSML｜function_calls>\n  <｜DSML｜invoke name=\"get_weather\">\n    <｜DSML｜parameter name=\"city\" string=\"true\">Astana</｜DSML｜parameter>\n  </｜DSML｜invoke>\n</｜DSML｜function_calls>", "its own markup language, DSML: call, name, parameters with a type"]], cur = 0, bb = document.getElementById('protoBtns');
  P.forEach(function (p, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = p[0];
    b.addEventListener('click', function () { cur = i; draw(); }); bb.appendChild(b); });
  function draw() { Array.prototype.forEach.call(bb.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    document.getElementById('protoRaw').textContent = P[cur][1]; document.getElementById('protoHow').textContent = P[cur][2]; }
  draw();
})();
</script>

<p>
  So the harness has a separate parser for every model: it knows the format of that model and turns a call into the common form “id, name, arguments”. When you use a provider’s API, this parsing is already done for you: the response contains a <code>tool_calls</code> field with the name, the arguments and the id ready.
</p>

<p>
  The call id is needed because the model can ask for several calls in one answer. The results come back as <code>tool</code> messages with a <code>tool_call_id</code> field, and from it the model knows which result belongs to which call, even if the answers came in a different order.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> the schema is the same, but models write calls in different formats: tags in Qwen, a service token and JSON in Mistral, DSML markup in DeepSeek. The harness parses the format of its model and outputs the common form “id, name, arguments”; results are matched to calls by <code>tool_call_id</code>.
</div>

---


## Part 5. What the harness does with a call

<p>
  Between “the model wrote a call” and “the result came back” there are several stages, and something can break at each of them. We will go through them step by step in OpenHands, an open-source coding agent.
</p>


<div class="stage" id="stageDispatch" tabindex="0">
  <div class="stage-figure">
<svg id="dsp" viewBox="0 0 960 456" role="img" aria-label="The harness dispatcher: tool registration, parsing, lookup, validation, execution and an observation with the call id"><style>#dsp { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="dsp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="dsp-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="dsp-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="dsp-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="dsp-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="reg"><rect x="20" y="16" width="330" height="196" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="36" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TOOL REGISTRY tools_map</text><text x="36" y="74" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather</text><text x="36" y="93" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">schema · check · executor</text><text x="36" y="118" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights</text><text x="36" y="137" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">schema · check · executor</text><text x="36" y="162" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="700" font-family="Menlo, Consolas, monospace" style="white-space:pre">calculator</text><text x="36" y="181" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">schema · check · executor</text></g><g data-key="cur"><rect x="370" y="16" width="570" height="196" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1"><rect x="20" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="106" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Parsing</text><line x1="194" y1="264" x2="204" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p2"><rect x="206" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="292" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Lookup</text><line x1="380" y1="264" x2="390" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p3"><rect x="392" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="478" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Validation</text><line x1="566" y1="264" x2="576" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p4"><rect x="578" y="236" width="172" height="56" rx="9" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="664" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Execution</text><line x1="752" y1="264" x2="762" y2="264" stroke="#5E5850" stroke-width="1.8" marker-end="url(#dsp-arw)"/></g><g data-key="p5"><rect x="764" y="236" width="172" height="56" rx="9" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="850" y="270" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Observation</text></g><g data-key="c1" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">AT STARTUP</text><text x="388" y="76" font-size="15" fill="#111111" text-anchor="start" font-weight="400">The harness builds the registry once: tool name →</text><text x="388" y="104" font-size="15" fill="#111111" text-anchor="start" font-weight="400">its schema, argument check and executor function.</text><text x="388" y="132" font-size="15" fill="#111111" text-anchor="start" font-weight="400">The registry schemas go to the model in the system message.</text></g><g data-key="c2" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">MODEL OUTPUT → PARSING</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call>{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  &quot;arguments&quot;: {&quot;city&quot;: &quot;Astana&quot;}}&lt;/tool_call></text><text x="388" y="132" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ name = get_weather, args = {city: Astana}</text></g><g data-key="c3" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">LOOKUP BY NAME</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools_map[&quot;get_weather&quot;]</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ found: the weather schema and executor</text></g><g data-key="c4" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ARGUMENT VALIDATION</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">args by schema: city is a string ✓, no units → &quot;C&quot;</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ action GetWeather(city=&quot;Astana&quot;, units=&quot;C&quot;)</text></g><g data-key="c5" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">EXECUTION</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">executor(GetWeather(...))</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ request to the weather service → &quot;−12 °C, snow&quot;</text></g><g data-key="c6" data-only="1"><text x="388" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">OBSERVATION</text><text x="388" y="76" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Observation(call_id=&quot;call_1&quot;, &quot;−12 °C, snow&quot;)</text><text x="388" y="104" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ a tool message in the model’s context</text></g><g data-key="err"><rect x="20" y="312" width="920" height="128" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/></g><g data-key="e1" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">WHAT CAN BREAK</text><text x="38" y="378" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Each stage has its own failure. The harness does not crash, it turns the failure</text><text x="38" y="408" font-size="15" fill="#111111" text-anchor="start" font-weight="400">into an observation with the same call_id: the model reads the error and tries again.</text></g><g data-key="e2" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">PARSING ERROR · THE MODEL’S FAULT</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;, &quot;arguments&quot;: {&quot;city&quot;: &quot;Astana&quot;}</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ a } is missing: the JSON does not parse</text></g><g data-key="e3" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">NO SUCH TOOL · THE MODEL’S FAULT</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools_map[&quot;book_hotel&quot;] → not in the registry</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ “tool book_hotel not found”</text></g><g data-key="e4" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">ARGUMENTS BREAK THE SCHEMA · THE MODEL’S FAULT</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">units = &quot;K&quot; → “only C and F are allowed”</text></g><g data-key="e5" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">SERVICE FAILURE · THE PROVIDER’S FAULT</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">timeout, rate limit, an error inside the weather service</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ “the service did not respond in 10 s”</text></g><g data-key="e6" data-only="1"><text x="38" y="340" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">WRONG ID · THE HARNESS’S FAULT</text><text x="38" y="378" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">the result came back with the call_id of another call:</text><text x="38" y="408" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">the model takes the weather for the ticket price</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="reg cur err c1 e1" data-focus="reg">
      <div class="step-kicker">Step 1 · registration</div>
      <h4>The registry: name → schema and executor</h4>
      <p>We look at what happens to one call inside the harness. The example comes from OpenHands, an open-source coding agent. At startup the harness builds a registry: for each tool name it stores its schema, the argument check and the function that does the work.</p><p>The schemas from the registry are sent to the model (Part 3). The model sees nothing else.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c2 e2 p1" data-focus="p1">
      <div class="step-kicker">Step 2 · parsing</div>
      <h4>Parsing: from the model’s text to a name and arguments</h4>
      <p>The model returned text between <code>&lt;tool_call&gt;</code> and <code>&lt;/tool_call&gt;</code>. The harness parses the JSON and takes out the name and the arguments.</p><p>The first possible failure: the model lost a bracket, and there is nothing to parse. This is the model’s fault, and the mask from Part 7 can prevent it.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c3 e3 p1 p2" data-focus="p2">
      <div class="step-kicker">Step 3 · lookup</div>
      <h4>Finding the tool by name</h4>
      <p>By the name <code>get_weather</code> the harness finds the tool in the registry. If the model made up a name, for example <code>book_hotel</code>, the lookup returns nothing: the model called a tool that does not exist.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c4 e4 p1 p2 p3" data-focus="p3">
      <div class="step-kicker">Step 4 · validation</div>
      <h4>Argument validation and the action</h4>
      <p>The arguments are checked against the schema (Part 6). The missing <code>units</code> gets the default value "C". The validated arguments are assembled into an action: an object that can definitely be executed. A wrong value, for example "K", is stopped here.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c5 e5 p1 p2 p3 p4" data-focus="p4">
      <div class="step-kicker">Step 5 · execution</div>
      <h4>Execution: a real request</h4>
      <p>The executor performs the action: it sends a request to the weather service. What breaks here is the outside world and not the model: the service does not respond, the rate limit is used up, there is an error inside the service. These are provider errors; OpenRouter publishes statistics on how often they happen with different providers.</p>
    </div>
    <div class="step-panel" data-on="reg cur err c6 e6 p1 p2 p3 p4 p5" data-focus="p5">
      <div class="step-kicker">Step 6 · the observation</div>
      <h4>An observation with the call id</h4>
      <p>The result is wrapped in an observation with the same <code>call_id</code> and goes into the model’s context. Errors from any stage come back the same way, as an observation: the model will read them.</p><p>The last failure is on the harness itself: if it mixes up ids when there are several calls at once, the model will take the weather for the ticket price. So there are three possible culprits: the model, the harness and the provider.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the harness keeps a registry “tool name → schema and executor” and takes every call through parsing, lookup, validation, execution and observation. The model can fail (bad JSON, a made-up name, wrong arguments), and so can the harness (a mixed-up id) and the provider (a timeout, a limit); any error returns to the model as an observation.
</div>

---


## Part 6. The tool schema and argument validation

<p>
  A tool description is written in JSON Schema, a vocabulary for describing JSON data. It sets field types, required fields, allowed values and a ban on extra fields. For the weather it looks like this:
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
  The schema is used to check a call at four levels. Syntax: is this JSON at all? Fields: are the required ones there, and no extra ones? Types: is the city a string and not a number? Values: are the units from the allowed list? Try to break the call in different ways or type your own.
</p>


<div class="sv-live" id="schLive">
  <div class="sv-live-head"><strong>Interactive: checking a call against the schema</strong>
    <p>The <code>get_weather</code> schema: a required field <code>city</code> (a string), an optional <code>units</code> (“C” or “F”), no other fields. Choose an example or type the arguments yourself.</p></div>
  <div class="sv-btns" id="schPre" style="margin-top:14px"></div>
  <textarea class="tc-json" id="schIn" spellcheck="false" aria-label="arguments of the get_weather call"></textarea>
  <div class="tc-checks" id="schChecks"></div>
  <div class="tc-msg" id="schMsg"></div>
</div>
<script>
(function () {
  var root = document.getElementById('schLive'); if (!root) return;
  var PRE = [["correct", "{\"city\": \"Astana\", \"units\": \"C\"}"], ["units = \"K\"", "{\"city\": \"Astana\", \"units\": \"K\"}"], ["no city", "{\"units\": \"C\"}"], ["city as a number", "{\"city\": 42, \"units\": \"C\"}"], ["extra field", "{\"city\": \"Astana\", \"units\": \"C\", \"date\": \"Friday\"}"], ["missing bracket", "{\"city\": \"Astana\", \"units\": \"C\""], ["typo in the city", "{\"city\": \"Astanaa\", \"units\": \"C\"}"]], inp = document.getElementById('schIn'), pre = document.getElementById('schPre');
  PRE.forEach(function (p) { var b = document.createElement('button'); b.type = 'button'; b.textContent = p[0];
    b.addEventListener('click', function () { inp.value = p[1]; check(); }); pre.appendChild(b); });
  inp.addEventListener('input', check);
  var NAMES = ['syntax', 'fields', 'types', 'values'];
  function check() {
    var res = [], msg = '', v;
    Array.prototype.forEach.call(pre.children, function (b, i) { b.classList.toggle('is-on', PRE[i][1] === inp.value); });
    try { v = JSON.parse(inp.value); res.push(true); } catch (e) { res.push(false); msg = 'This is not JSON: the harness cannot parse it and will return a parsing error to the model.'; }
    if (res[0]) {
      if (typeof v !== 'object' || v === null || Array.isArray(v)) { res.push(false); msg = 'The arguments must be an object in curly braces.'; }
      else { var extra = Object.keys(v).filter(function (k) { return k !== 'city' && k !== 'units'; });
        if (!('city' in v)) { res.push(false); msg = 'The required field city is missing: it is unclear which city the weather is for.'; }
        else if (extra.length) { res.push(false); msg = 'Extra field ' + extra.join(', ') + ': it is not in the schema, the tool will not accept it.'; }
        else res.push(true); }
    }
    if (res[1]) { if (typeof v.city !== 'string' || ('units' in v && typeof v.units !== 'string')) { res.push(false); msg = 'city must be a string, but the value is ' + (typeof v.city === 'number' ? 'a number' : typeof v.city) + '.'; } else res.push(true); }
    if (res[2]) { if ('units' in v && v.units !== 'C' && v.units !== 'F') { res.push(false); msg = 'units = "' + v.units + '": only "C" and "F" are allowed.'; } else res.push(true); }
    var ok = res.length === 4 && res[3];
    if (ok) msg = v.city === 'Astana' ? 'The call passed all four checks: the harness will execute get_weather.' :
      'All four checks are passed, but the city “' + v.city + '” cannot be verified by the schema: it checks the form, not the truth. The weather service will return an error or find the wrong city.';
    document.getElementById('schChecks').innerHTML = NAMES.map(function (n, i) {
      var st = i >= res.length ? 'skip' : res[i] ? 'ok' : 'bad';
      return '<div class="tc-check ' + st + '"><b>' + (st === 'ok' ? '✓ ' : st === 'bad' ? '✗ ' : '· ') + n + '</b>' + ['JSON parses', 'required ones present, no extras', 'a string, not a number', 'units from the list'][i] + '</div>'; }).join('');
    document.getElementById('schMsg').textContent = msg;
  }
  inp.value = PRE[1][1]; check();
})();
</script>

<p>
  The last example, “Astanaa”, shows the limit of a schema: it checks the form, not the truth. It does not know whether such a city exists, whether this is the right tool, whether the user is allowed to call it, or whether the call will solve the task. Other means check this, see Part 11.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> JSON Schema describes types, required fields, allowed values and a ban on extra fields. The check has four levels: syntax, fields, types, values. A schema guarantees the form of a call but not its meaning: “Astanaa” passes all four checks.
</div>

---


## Part 7. The token mask: the model cannot write what is forbidden

<p>
  The check from Part 6 fires after the model has already written the call: if the call is broken, another round is needed. It is possible to keep the model from making the mistake at all. The model chooses every token from a probability distribution; before the choice you can set to zero the probabilities of all tokens that would make the call invalid. This is called constrained decoding. We will go through it step by step on the value of <code>units</code>.
</p>


<div class="stage" id="stageMask" tabindex="0">
  <div class="stage-figure">
<svg id="msk" viewBox="0 0 960 480" role="img" aria-label="The token mask: forbidden parameter values get probability zero, the rest are renormalized"><style>#msk { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="msk-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="msk-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="msk-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="msk-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="msk-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="pre"><rect x="20" y="18" width="920" height="54" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="38" y="51" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&lt;tool_call>{&quot;name&quot;: &quot;get_weather&quot;, &quot;arguments&quot;: {&quot;city&quot;: &quot;Astana&quot;, &quot;units&quot;: &quot;</text><rect x="699.58" y="31" width="22" height="28" rx="4" fill="#C29E08" stroke="#8F7406" stroke-width="1.4"/><text x="710.58" y="51" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">?</text></g><g data-key="axis"><line x1="70" y1="400" x2="560" y2="400" stroke="#5E5850" stroke-width="1.2"/><line x1="70" y1="400" x2="70" y2="130" stroke="#5E5850" stroke-width="1.2"/><line x1="66" y1="400" x2="70" y2="400" stroke="#5E5850" stroke-width="1"/><text x="62" y="404" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0.0</text><line x1="66" y1="335" x2="70" y2="335" stroke="#5E5850" stroke-width="1"/><text x="62" y="339" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0.2</text><line x1="66" y1="270" x2="70" y2="270" stroke="#5E5850" stroke-width="1"/><text x="62" y="274" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0.4</text><line x1="66" y1="205" x2="70" y2="205" stroke="#5E5850" stroke-width="1"/><text x="62" y="209" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0.6</text><line x1="66" y1="140" x2="70" y2="140" stroke="#5E5850" stroke-width="1"/><text x="62" y="144" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">0.8</text><text x="140" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;C&quot;</text><text x="260" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;K&quot;</text><text x="380" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;F&quot;</text><text x="500" y="422" font-size="14" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;Celsius&quot;</text><text x="22" y="270" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 22 270.0)">probability</text><text x="310" y="450" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">candidates for the next token</text></g><g data-key="b0" data-only="1"><rect x="100" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="140" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="220" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="260" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="340" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="380" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text><rect x="460" y="280" width="80" height="120" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/><text x="500" y="344" font-size="22" fill="#B8B2A6" text-anchor="middle" font-weight="700">?</text></g><g data-key="b1" data-only="1"><rect x="100" y="253.75" width="80" height="146.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="140" y="245.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.45</text><rect x="220" y="318.75" width="80" height="81.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="260" y="310.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.25</text><rect x="340" y="335" width="80" height="65" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="380" y="327" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.20</text><rect x="460" y="367.5" width="80" height="32.5" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="500" y="359.5" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.10</text></g><g data-key="xs" data-only="1"><line x1="220" y1="250" x2="300" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="300" y1="250" x2="220" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="460" y1="250" x2="540" y2="402" stroke="#C30B0A" stroke-width="3"/><line x1="540" y1="250" x2="460" y2="402" stroke="#C30B0A" stroke-width="3"/></g><g data-key="b3" data-only="1"><rect x="100" y="253.75" width="80" height="146.25" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="140" y="245.75" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.45</text><line x1="220" y1="399" x2="300" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="260" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text><rect x="340" y="335" width="80" height="65" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.4"/><text x="380" y="327" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.20</text><line x1="460" y1="399" x2="540" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="500" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text></g><g data-key="b4" data-only="1"><rect x="100" y="175" width="80" height="225" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.4"/><text x="140" y="167" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.692</text><line x1="220" y1="399" x2="300" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="260" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text><rect x="340" y="300" width="80" height="100" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.4"/><text x="380" y="292" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">0.308</text><line x1="460" y1="399" x2="540" y2="399" stroke="#C30B0A" stroke-width="4"/><text x="500" y="390" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">0</text></g><g data-key="schema"><rect x="600" y="100" width="340" height="150" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="618" y="126" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">PARAMETER SCHEMA</text><text x="618" y="160" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">&quot;units&quot;: {</text><text x="618" y="184" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  &quot;enum&quot;: [&quot;C&quot;, &quot;F&quot;]</text><text x="618" y="208" font-size="15" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">}</text><text x="618" y="236" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">only "C" and "F" are allowed</text></g><g data-key="formula"><rect x="600" y="270" width="340" height="150" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="618" y="296" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">RENORMALIZATION</text><foreignObject x="610" y="312" width="320" height="70"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="p'(v) = \dfrac{p(v)}{p(\text{C}) + p(\text{F})}"></span></span></div></foreignObject><text x="618" y="404" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">divide by the sum of the allowed ones</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pre axis b0 schema formula" data-focus="pre">
      <div class="step-kicker">Step 1 · the next token</div>
      <h4>The model has written the call up to the value of units</h4>
      <p>The model is writing a <code>get_weather</code> call and has reached the value of the parameter <code>units</code>. It will choose the next token the same way as any token of text: from a probability distribution. Below are four candidates, their probabilities are not shown yet.</p>
    </div>
    <div class="step-panel" data-on="pre axis b1 schema formula" data-focus="b1">
      <div class="step-kicker">Step 2 · the distribution</div>
      <h4>The model is not fully certain</h4>
      <p>The model gives “C” a probability of 0.45, “K” (kelvins) 0.25, “F” 0.20 and the word “Celsius” 0.10. If a token is drawn at random, in about 35 cases out of 100 the result is a value the tool does not understand: <span class="math-inline" data-tex="0.25 + 0.10 = 0.35"></span>.</p>
    </div>
    <div class="step-panel" data-on="pre axis b1 xs schema formula" data-focus="schema xs">
      <div class="step-kicker">Step 3 · the schema</div>
      <h4>The schema allows only two values</h4>
      <p>The tool description says that <code>units</code> can only be “C” or “F” (the <code>enum</code> field). “K” and “Celsius” will break the call: the tool will return an error, and the agent will have to spend one more step.</p>
    </div>
    <div class="step-panel" data-on="pre axis b3 schema formula" data-focus="b3">
      <div class="step-kicker">Step 4 · the mask</div>
      <h4>Forbidden tokens get zero</h4>
      <p>Before a token is chosen, constrained decoding looks at the schema and sets to zero the probabilities of everything that would make the JSON invalid. “K” and “Celsius” now have 0. The allowed ones keep their 0.45 and 0.20, but in total this is only 0.65 and not 1.</p>
    </div>
    <div class="step-panel" data-on="pre axis b4 schema formula" data-focus="b4 formula">
      <div class="step-kicker">Step 5 · renormalization</div>
      <h4>Divide by the sum of the allowed ones</h4>
      <p>As in top-k from the decoding article, the remaining probabilities are divided by their sum: <span class="math-inline" data-tex="p'(\text{C}) = 0.45 / 0.65 = 0.692"></span>, <span class="math-inline" data-tex="p'(\text{F}) = 0.20 / 0.65 = 0.308"></span>. The total is 1 again, and whatever the model chooses, the call will be valid in form.</p><p>Valid in form, but not necessarily in meaning: the mask does not know that Astana uses degrees Celsius. If the model chooses “F”, the schema will let it through.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


### Working it out by hand: renormalization after the mask

<p>
  The mask sets forbidden tokens to zero, but the sum of the remaining probabilities becomes less than 1. To get a distribution again, each remaining probability is divided by their sum. It is the same operation as in top-k from the decoding article.
</p>


<div class="worked-example">
<div class="worked-label">The value of units after the mask</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="p(\text{C}) + p(\text{F}) = 0.45 + 0.20 = 0.65"></div><div class="worked-trace-note">K and Celsius are set to zero</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="p'(v) = \dfrac{p(v)}{p(\text{C}) + p(\text{F})}"></div><div class="worked-trace-note">divide by the sum of the allowed ones</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">C</div><div class="math-display worked-trace-math" data-tex="p'(\text{C}) = \dfrac{0.45}{0.65} = 0.692"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">F</div><div class="math-display worked-trace-math" data-tex="p'(\text{F}) = \dfrac{0.20}{0.65} = 0.308"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">check</div><div class="math-display worked-trace-math" data-tex="0.692 + 0.308 = 1"></div><div class="worked-trace-note">a distribution again</div></div>
</div>
<p class="worked-reading">The ratio of C to F has not changed: 0.45 / 0.20 = 0.692 / 0.308 = 2.25. The mask removes what is forbidden but does not change the model’s preferences among the allowed tokens.</p>
</div>

<p>
  How does the mask know which tokens are allowed? For the value of <code>units</code> it is simple: “C” or “F”. But in general what is allowed depends on where we are: inside a string almost anything goes, after a key you need a colon, after a value a comma or a closing bracket, namely the one that closes the bracket opened last. To remember this, the check needs a stack of open brackets. Such a machine is called a pushdown automaton.
</p>


<div class="sv-live" id="stkLive">
  <div class="sv-live-head"><strong>Interactive: a stack of brackets</strong>
    <p>Drag the slider along the string of the call. To know which character can come next, the check needs a memory of which brackets are still open: this is a stack. This is how the mask from Part 7 works.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="stkSvg" viewBox="0 0 720 200" role="img" aria-label="A JSON string, the position and the stack of open brackets"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="stkPos"><span>characters read</span> <output id="stkPosOut"></output></label><input id="stkPos" type="range" min="0" max="48" value="27" step="1"></div>
      <p class="sv-note">A model token can cover several characters at once, for example <code>"F"}</code>: a value and a closing bracket. That is why the mask is checked against the characters of each token and not against whole tokens.</p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('stkSvg'); if (!svg) return;
  var S = "{\"city\": \"Astana\", \"days\": [1, 2], \"units\": \"C\"}", pos = document.getElementById('stkPos');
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
  var NEXT = {key: 'a key in quotes', colon: 'a colon :', value: 'a value: "…", a number, { or [', str: 'any characters up to the quote', num: 'a digit, a comma or a bracket', done: 'nothing: the JSON is closed'};
  function draw() { var n = +pos.value; document.getElementById('stkPosOut').textContent = n;
    var r = scan(n), top = r.st[r.st.length - 1];
    var nx = r.mode === 'after' ? 'a comma or ' + (top === '{' ? '}' : ']') : NEXT[r.mode];
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 720, height: 200, fill: '#FFFFFF'}));
    var cw = 13.4;
    for (var i = 0; i < S.length; i++) { var x = 20 + i * cw;
      if (i < n) svg.appendChild(el('rect', {x: x, y: 26, width: cw, height: 30, fill: '#E6EEF8'}));
      svg.appendChild(el('text', {x: x + cw / 2, y: 47, 'font-size': 15, 'text-anchor': 'middle', fill: i < n ? '#111111' : '#B8B2A6', 'font-family': 'Menlo, Consolas, monospace'}, S[i])); }
    svg.appendChild(el('line', {x1: 20 + n * cw, y1: 18, x2: 20 + n * cw, y2: 64, stroke: '#C30B0A', 'stroke-width': 2.5}));
    svg.appendChild(el('text', {x: 20, y: 96, 'font-size': 13, fill: '#5E5850'}, 'open brackets (bottom to top):'));
    r.st.forEach(function (b, j) { svg.appendChild(el('rect', {x: 260 + j * 56, y: 78, width: 46, height: 40, rx: 6, fill: b === '{' ? '#F3E8B8' : '#E6F2D8', stroke: b === '{' ? '#C29E08' : '#73B222', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: 283 + j * 56, y: 105, 'font-size': 20, 'text-anchor': 'middle', fill: '#111111', 'font-weight': 700}, b)); });
    if (!r.st.length) svg.appendChild(el('text', {x: 260, y: 104, 'font-size': 15, fill: '#5E5850'}, 'empty'));
    svg.appendChild(el('text', {x: 20, y: 160, 'font-size': 15, fill: '#111111'}, 'what can come next: ' + nx));
  }
  draw();
})();
</script>

<p>
  Two caveats. First, model tokens do not match JSON characters: one token can close a value and a bracket at once, so real libraries (for example, XGrammar) check each candidate token character by character and cache the decisions to keep generation fast. Second, the mask, like the schema, guarantees only the form. It does not stop the model from choosing “F” for Astana or the wrong tool.
</p>

<p>
  On a real model everything looks calmer than in the made-up example: the schema in the prompt already hints at the allowed values. In <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">the notebook</a>, where the request is in Russian, Qwen3-0.6B after the same beginning of the call gives “C” 0.953 and “F” 0.046, but 0.0006 goes to the Cyrillic letter “Es”: it looks like the Latin C but does not match the schema. In 10 000 random draws without the mask there were 9 such broken values, with the mask none.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> before every token constrained decoding sets to zero the probabilities of forbidden continuations and divides the rest by their sum: <span class="math-inline" data-tex="p'(\text{C}) = 0.45 / 0.65 = 0.692"></span>. To know what is allowed, the mask keeps a stack of open brackets. The form of the call is guaranteed, the meaning is not.
</div>

---


## Part 8. How to connect a tool: library, REST, MCP

<p>
  The function <code>get_weather</code> can be in the same program as the agent: then it is a library function with a name, arguments and types, but it cannot be called over the network. To let other programs use it, it is exposed as a REST API: the function gets an address (<code>GET /weather?city=Astana</code>), a response format (JSON) and an access key. The machine-readable description of such an API is written in the OpenAPI format; inside it are the same JSON schemas of parameters.
</p>

<p>
  The next question is who writes the request and who holds the key. We will look at one weather request made in three ways.
</p>


<div class="stage" id="stageWays" tabindex="0">
  <div class="stage-figure">
<svg id="way" viewBox="0 0 960 520" role="img" aria-label="One weather request in three ways: REST through curl, function calling and MCP; where the access key is stored"><style>#way { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="way-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="way-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="way-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="way-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="way-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="rest"><rect x="25" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="165" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">REST and curl</text><rect x="25" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="39" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE MODEL WRITES</text><text x="39" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">curl -G https://weather.kz/v1</text><text x="39" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  --data &quot;city=Astana&quot;</text><text x="39" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  -H &quot;X-API-Key: $KEY&quot;</text><line x1="165" y1="182" x2="165" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="25" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="165" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">agent’s shell</text><text x="165" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">terminal on a computer</text><line x1="165" y1="270" x2="165" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="25" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="165" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Weather API</text><rect x="25" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="165" y="384" font-size="14" fill="#C30B0A" text-anchor="middle" font-weight="700">the key is in the agent’s shell</text></g><g data-key="rest-d"><rect x="25" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="165" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">who describes the tool</text><text x="165" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">documentation for people</text></g><g data-key="fc"><rect x="340" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="480" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Function calling</text><rect x="340" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="354" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE MODEL WRITES</text><text x="354" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="354" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;arguments&quot;:</text><text x="354" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">   {&quot;city&quot;: &quot;Astana&quot;}}</text><line x1="480" y1="182" x2="480" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="340" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="480" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">application code</text><text x="480" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">function get_weather</text><line x1="480" y1="270" x2="480" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="340" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="480" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Weather API</text><rect x="340" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="480" y="384" font-size="14" fill="#73B222" text-anchor="middle" font-weight="700">the key is in the application code</text></g><g data-key="fc-d"><rect x="340" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="480" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">who describes the tool</text><text x="480" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">JSON schema in the application code</text></g><g data-key="mcp"><rect x="655" y="16" width="280" height="46" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="795" y="44.95" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">MCP</text><rect x="655" y="76" width="280" height="104" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="669" y="98" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE MODEL WRITES</text><text x="669" y="124" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tools/call</text><text x="669" y="145" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;get_weather&quot;,</text><text x="669" y="166" font-size="12.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;arguments&quot;: {…}}</text><line x1="795" y1="182" x2="795" y2="206" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="655" y="210" width="280" height="58" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="795" y="236" font-size="15.5" fill="#111111" text-anchor="middle" font-weight="700">Weather MCP server</text><text x="795" y="257" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">calls the API itself</text><line x1="795" y1="270" x2="795" y2="294" stroke="#5E5850" stroke-width="1.8" marker-end="url(#way-arw)"/><rect x="655" y="298" width="280" height="44" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="795" y="325.25" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Weather API</text><rect x="655" y="356" width="280" height="44" rx="9" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="795" y="384" font-size="14" fill="#73B222" text-anchor="middle" font-weight="700">the server has its own API key</text></g><g data-key="mcp-d"><rect x="655" y="452" width="280" height="56" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="795" y="474" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">who describes the tool</text><text x="795" y="496" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">the server itself: tools/list</text></g><g data-key="rest-risk" data-only="1"><rect x="25" y="404" width="280" height="38" rx="8" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="165" y="428" font-size="13.5" fill="#9C0908" text-anchor="middle" font-weight="700">the agent can read the key</text></g><g data-key="mcp-list" data-only="1"><rect x="655" y="404" width="280" height="38" rx="8" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="795" y="428" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">the model sees no key at all</text></g><g data-key="fc-note" data-only="1"><rect x="340" y="404" width="280" height="38" rx="8" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="480" y="428" font-size="12.51" fill="#5F9420" text-anchor="middle" font-weight="700">the model writes only a name and arguments</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="rest rest-d" data-focus="rest">
      <div class="step-kicker">Step 1 · REST</div>
      <h4>REST: the model writes the HTTP request itself</h4>
      <p>The task is the same: the weather in Astana. The weather service has a REST API: an address, parameters, an access key in a header. A coding agent with access to a terminal can read the documentation and write the <code>curl</code> command itself: the address, the city, the key.</p><p>This is the simplest way: no preparation, the model just writes a command, as a programmer would.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk" data-focus="rest-risk">
      <div class="step-kicker">Step 2 · the risk</div>
      <h4>The agent ends up with the key</h4>
      <p>For the command to work, the key has to be in the agent’s shell (an environment variable). So the agent can read it, print it in an answer or send it to the wrong place, for example if a page it found contained a malicious instruction. Besides, the model has to know the address, the parameter names and the response format itself.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note" data-focus="fc fc-note">
      <div class="step-kicker">Step 3 · function calling</div>
      <h4>Function calling: the model writes only a name and arguments</h4>
      <p>We have already seen the second way in Part 3. The application developer describes the function with a JSON schema and writes its code, including the work with the key. The model sees only the description and writes <code>{"name": "get_weather", "arguments": {...}}</code>. The API address and the key stay inside the application.</p><p>The downside: the schema is stored in the code of one application. For the same tool to appear in another chatbot, it has to be described there again.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note mcp mcp-d" data-focus="mcp">
      <div class="step-kicker">Step 4 · MCP</div>
      <h4>MCP: tools on a separate server</h4>
      <p>MCP (Model Context Protocol) moves tools to a separate server. The application asks the server “what tools do you have?” (<code>tools/list</code>), gets names, descriptions and schemas, and then calls the one it needs (<code>tools/call</code>). One weather server connects to any application that understands MCP: Claude, Cursor, your own agent.</p>
    </div>
    <div class="step-panel" data-on="rest rest-d rest-risk fc fc-d fc-note mcp mcp-d mcp-list" data-focus="mcp-list">
      <div class="step-kicker">Step 5 · the keys</div>
      <h4>An MCP server deals with two different keys</h4>
      <p>The agent presents its own key to the server, and the server calls the weather API with another key of its own. The model sees neither of them, and even if the agent “breaks”, it will not learn the key to the weather API. The server also decides who may use which tools.</p><p>To sum up the row “who describes the tool”: with REST it is documentation for people, with function calling a schema in the application code, with MCP the server itself reports its tools.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  REST and MCP are used together: an MCP server often stands in front of an ordinary REST API, and libraries like FastMCP turn every operation from an OpenAPI description into an MCP tool automatically. The difference is who the interface is made for:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th></th><th>REST API with an OpenAPI description</th><th>MCP</th></tr>
  <tr><td>in common</td><td>names, descriptions and JSON schemas of parameters</td><td>the same</td></tr>
  <tr><td>how to learn about the tools</td><td>download the OpenAPI document</td><td>ask the server: <code>tools/list</code></td></tr>
  <tr><td>how to call</td><td>HTTP method, address and parameters</td><td><code>tools/call</code> with a name and arguments</td></tr>
  <tr><td>keys</td><td>the client presents its key to the API itself</td><td>the client presents its key to the MCP server, the server has its own key to the API</td></tr>
  <tr><td>what else it can do</td><td>only HTTP operations</td><td>also resources (files, data) and ready-made prompts</td></tr>
</table></div>

<div class="callout">
  <strong>Key point of this part:</strong> a REST API describes HTTP operations for programs; an agent with a terminal can call it directly through <code>curl</code>, but then the agent holds the key. In function calling the model writes only a name and arguments, and the key stays in the application. MCP moves tools to a server that reports their list itself (<code>tools/list</code>), executes calls (<code>tools/call</code>) and holds its own key to the API; the model sees no key at all.
</div>

---


## Part 9. One by one or in parallel

<p>
  Our task has three questions: the weather, the calendar, the ticket. If the model asks them one at a time, each call waits for its own generation and its own tool. But these three calls do not depend on each other, and the model can request all three in one answer; the harness will run them at the same time and return the results by call id.
</p>


<div class="sv-live" id="timeLive">
  <div class="sv-live-head"><strong>Interactive: one by one or in parallel</strong>
    <p>Green bars: the model generates an answer, blue bars: a tool is running. If the calls do not depend on each other, the model can request them all at once.</p></div>
  <div class="sv-btns" id="timeMode" style="margin-top:14px"></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="timeSvg" viewBox="0 0 720 250" role="img" aria-label="Timeline of the calls"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="tGen"><span>model generation, s</span> <output id="tGenOut"></output></label><input id="tGen" type="range" min="0.2" max="2" value="0.8" step="0.1"></div>
      <div class="sv-control"><label for="tW"><span>weather, s</span> <output id="tWOut"></output></label><input id="tW" type="range" min="0.2" max="3" value="1.2" step="0.1"></div>
      <div class="sv-control"><label for="tC"><span>calendar, s</span> <output id="tCOut"></output></label><input id="tC" type="range" min="0.2" max="3" value="0.9" step="0.1"></div>
      <div class="sv-control"><label for="tF"><span>tickets, s</span> <output id="tFOut"></output></label><input id="tF" type="range" min="0.2" max="3" value="1.1" step="0.1"></div>
      <div class="sv-metrics"><div class="sv-metric"><span>total, s</span><strong id="tTot">—</strong></div><div class="sv-metric"><span>one by one, s</span><strong id="tSer">—</strong></div><div class="sv-metric"><span>gain, s</span><strong id="tGain">—</strong></div></div>
      <p class="sv-note" id="tNote"></p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('timeSvg'); if (!svg) return;
  var mode = 'serial', modes = [['serial', 'trip: one by one'], ['parallel', 'trip: in parallel'], ['chain', 'refund: a chain']];
  var mb = document.getElementById('timeMode');
  modes.forEach(function (m) { var b = document.createElement('button'); b.type = 'button'; b.textContent = m[1]; b.dataset.m = m[0];
    b.addEventListener('click', function () { mode = m[0]; draw(); }); mb.appendChild(b); });
  var ids = ['tGen', 'tW', 'tC', 'tF']; ids.forEach(function (i) { document.getElementById(i).addEventListener('input', draw); });
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function f1(v) { return v.toFixed(1).replace('.', '.'); }
  function draw() {
    var v = ids.map(function (i) { var e = document.getElementById(i); document.getElementById(i + 'Out').textContent = f1(+e.value); return +e.value; });
    var G = v[0], tools = mode === 'chain' ? [['customer', v[1]], ['orders', v[2]], ['refund', v[3]]] : [['weather', v[1]], ['calendar', v[2]], ['tickets', v[3]]];
    Array.prototype.forEach.call(mb.children, function (b) { b.classList.toggle('is-on', b.dataset.m === mode); });
    var bars = [], t = 0, total, formula;
    if (mode === 'parallel') {
      bars.push(['model', 0, G, 'gen']); var mx = 0;
      tools.forEach(function (x) { bars.push([x[0], G, x[1], 'tool']); mx = Math.max(mx, x[1]); });
      bars.push(['model', G + mx, G, 'gen']); total = 2 * G + mx; formula = '2 × ' + f1(G) + ' + max = ' + f1(total);
    } else {
      tools.forEach(function (x) { bars.push(['model', t, G, 'gen']); t += G; bars.push([x[0], t, x[1], 'tool']); t += x[1]; });
      bars.push(['model', t, G, 'gen']); total = t + G; formula = '4 × ' + f1(G) + ' + sum = ' + f1(total);
    }
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 720, height: 250, fill: '#FFFFFF'}));
    var rows = ['model'].concat(tools.map(function (x) { return x[0]; })), X0 = 90, W = 610, sc = W / Math.max(8, total);
    rows.forEach(function (r, i) { svg.appendChild(el('text', {x: X0 - 8, y: 40 + i * 44, 'font-size': 13, 'text-anchor': 'end', fill: '#111111'}, r)); });
    bars.forEach(function (b) { var i = rows.indexOf(b[0]);
      svg.appendChild(el('rect', {x: X0 + b[1] * sc, y: 24 + i * 44, width: Math.max(b[2] * sc - 1, 2), height: 24, rx: 4,
        fill: b[3] === 'gen' ? '#E6F2D8' : '#E6EEF8', stroke: b[3] === 'gen' ? '#73B222' : '#3576C0', 'stroke-width': 1.3})); });
    for (var s = 0; s <= Math.max(8, total); s += 1) { var x = X0 + s * sc;
      svg.appendChild(el('line', {x1: x, y1: 200, x2: x, y2: 205, stroke: '#5E5850'}));
      svg.appendChild(el('text', {x: x, y: 220, 'font-size': 12, 'text-anchor': 'middle', fill: '#5E5850'}, String(s))); }
    svg.appendChild(el('line', {x1: X0, y1: 200, x2: X0 + W, y2: 200, stroke: '#5E5850'}));
    svg.appendChild(el('line', {x1: X0 + total * sc, y1: 14, x2: X0 + total * sc, y2: 200, stroke: '#C30B0A', 'stroke-width': 2, 'stroke-dasharray': '5 3'}));
    svg.appendChild(el('text', {x: X0 + W / 2, y: 242, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#5E5850'}, 'seconds'));
    document.getElementById('tTot').textContent = f1(total);
    var ser = 4 * G + v[1] + v[2] + v[3]; document.getElementById('tSer').textContent = f1(ser);
    document.getElementById('tGain').textContent = f1(ser - total);
    document.getElementById('tNote').textContent = formula + ' s. ' + (mode === 'chain' ? 'Finding the orders needs the customer id, and the refund needs the order id: each call waits for the previous one, so they cannot run in parallel.' :
      mode === 'parallel' ? 'Three independent calls in one model answer: we wait only for the slowest tool. The harness will match the results by call_id.' :
      'Each call waits for its own generation and its own tool, although the weather, the calendar and the tickets do not depend on each other.');
  }
  draw();
})();
</script>


### Working it out by hand: 6.4 seconds versus 2.8

<p>
  Suppose each model generation takes 0.8 s, and the tools respond in 1.2 s (weather), 0.9 s (calendar) and 1.1 s (tickets). The numbers are made up.
</p>


<div class="worked-example">
<div class="worked-label">Response time</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">one by one</div><div class="math-display worked-trace-math" data-tex="T = 4\,g + t_1 + t_2 + t_3"></div><div class="worked-trace-note">four generations: before each call and before the answer</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="T = 4 \cdot 0.8 + 1.2 + 0.9 + 1.1 = 3.2 + 3.2 = 6.4"></div><div class="worked-trace-note">seconds</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">in parallel</div><div class="math-display worked-trace-math" data-tex="T = 2\,g + \max(t_1, t_2, t_3)"></div><div class="worked-trace-note">one generation with three calls, waiting for the slowest, generating the answer</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="T = 2 \cdot 0.8 + 1.2 = 2.8"></div><div class="worked-trace-note">2.3 times faster</div></div>
</div>
<p class="worked-reading">The gain comes not from faster tools but from the model generating twice instead of four times and waiting only for the slowest tool.</p>
</div>

<p>
  Not everything can run in parallel. To refund an order you need the order id, and to find the orders you need the customer id: each call waits for the result of the previous one. One more condition: parallel calls must not interfere with each other. Two simultaneous purchases on one card can both pass a check of a balance that covers only one of them.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> the model requests independent calls in one answer, the harness runs them at the same time and matches the results by id: <span class="math-inline" data-tex="2 \cdot 0.8 + 1.2 = 2.8"></span> s instead of <span class="math-inline" data-tex="4 \cdot 0.8 + 3.2 = 6.4"></span> s. Dependent calls (customer, orders, refund) can only go one after another.
</div>

---


## Part 10. Code as a tool

<p>
  Each separate tool does one operation. Code can combine operations: a loop, variables, conditions, ready-made libraries, all in one action. That is why code is called a meta-tool: a tool through which other tools are called. We will go through a simple task step by step.
</p>


<div class="stage" id="stageCode" tabindex="0">
  <div class="stage-figure">
<svg id="cod" viewBox="0 0 960 500" role="img" aria-label="The sum of seven receipts: nine model calls with one tool at a time or two calls with code"><style>#cod { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="cod-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cod-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cod-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="cod-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="cod-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="lbox"><rect x="20" y="16" width="450" height="384" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="38" y="42" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ONE CALL AT A TIME</text></g><g data-key="rbox"><rect x="490" y="16" width="450" height="384" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="508" y="42" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ONE PIECE OF CODE</text></g><g data-key="l7"><circle cx="50" cy="71" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="76" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="70" y="76" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(1)</text><text x="450" y="76" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">4 250 ₸</text><circle cx="50" cy="101" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="106" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="70" y="106" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(2)</text><text x="450" y="106" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">1 890 ₸</text><circle cx="50" cy="131" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="136" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="70" y="136" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(3)</text><text x="450" y="136" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">12 400 ₸</text><circle cx="50" cy="161" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="166" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">4</text><text x="70" y="166" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(4)</text><text x="450" y="166" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">3 100 ₸</text><circle cx="50" cy="191" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="196" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">5</text><text x="70" y="196" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(5)</text><text x="450" y="196" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">760 ₸</text><circle cx="50" cy="221" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="226" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">6</text><text x="70" y="226" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(6)</text><text x="450" y="226" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">5 980 ₸</text><circle cx="50" cy="251" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="256" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">7</text><text x="70" y="256" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_receipt(7)</text><text x="450" y="256" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">2 300 ₸</text></g><g data-key="l9"><circle cx="50" cy="281" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="286" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">8</text><text x="70" y="286" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">calculator(4250 + … + 2300)</text><text x="450" y="286" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">30 680 ₸</text><circle cx="50" cy="311" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="50" y="316" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">9</text><text x="70" y="316" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">answer to the user</text><text x="450" y="316" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700"></text></g><g data-key="lcnt"><rect x="38" y="352" width="414" height="36" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="245" y="376" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">model calls: 9</text></g><g data-key="rcode"><rect x="508" y="58" width="414" height="120" rx="8" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="522" y="86" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">total = 0</text><text x="522" y="110" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">for i in range(1, 8):</text><text x="522" y="134" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">    total += get_receipt(i)[&quot;sum&quot;]</text><text x="522" y="158" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">print(total)</text></g><g data-key="r2"><circle cx="520" cy="209" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="520" y="214" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="540" y="214" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(code above)</text><text x="920" y="214" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">30 680 ₸</text><circle cx="520" cy="239" r="11" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="520" y="244" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="540" y="244" font-size="13" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">answer to the user</text><text x="920" y="244" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700"></text><text x="508" y="290" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">the loop and the addition ran inside</text><text x="508" y="310" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">a single tool call</text></g><g data-key="rcnt"><rect x="508" y="352" width="414" height="36" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="715" y="376" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">model calls: 2</text></g><g data-key="band"><rect x="20" y="414" width="920" height="76" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/></g><g data-key="c1" data-only="1"><text x="38" y="440" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TASK: HOW MUCH DID I SPEND THIS WEEK? SEVEN RECEIPTS</text><rect x="38" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="73.75" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">4 250 ₸</text><rect x="117.51" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="153.26" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">1 890 ₸</text><rect x="197.02" y="452" width="79.44" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.74" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">12 400 ₸</text><rect x="284.46" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="320.21" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">3 100 ₸</text><rect x="363.97" y="452" width="55.65" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="391.79" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">760 ₸</text><rect x="427.62" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="463.37" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">5 980 ₸</text><rect x="507.13" y="452" width="71.51" height="28" rx="6" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="542.88" y="470.68" font-size="13" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">2 300 ₸</text></g><g data-key="c2" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Each receipt: the model writes a call, the harness executes it, the model reads the result.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Seven receipts = seven such rounds.</text></g><g data-key="c3" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Plus a calculator call and the answer: 9 model calls.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Every call rereads the whole growing context.</text></g><g data-key="c4" data-only="1"><text x="38" y="446" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">The model writes a short program: a loop over receipts and a sum.</text><text x="38" y="470" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">The harness runs it whole: 2 model calls instead of 9.</text></g><g data-key="c5" data-only="1"><rect x="20" y="414" width="920" height="76" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="38" y="440" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">THE PRICE OF POWER</text><text x="38" y="470" font-size="14" fill="#111111" text-anchor="start" font-weight="400">Code can do anything: delete files, go online, run forever. So it runs in a sandbox, with limits and a log.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c1" data-focus="c1">
      <div class="step-kicker">Step 1 · the task</div>
      <h4>How much was spent this week</h4>
      <p>The user asks how much they spent this week. The app has seven receipts, and there is a tool <code>get_receipt(i)</code> that returns a receipt by its number. The amounts are at the bottom: from 760 ₸ to 12 400 ₸.</p><p>We solve the task in two ways: ordinary tool calls on the left, one piece of code on the right.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 band c2" data-focus="l7">
      <div class="step-kicker">Step 2 · one at a time</div>
      <h4>Seven receipts: seven rounds</h4>
      <p>The model calls <code>get_receipt(1)</code>, waits for the result, reads it, calls <code>get_receipt(2)</code>, and so on seven times. Each round is as in Part 3: the model writes the call in tokens, the harness stops generation, executes the call, returns the result.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt band c3" data-focus="l9 lcnt">
      <div class="step-kicker">Step 3 · the total</div>
      <h4>Nine model calls</h4>
      <p>After the seven receipts the amounts still have to be added up (the calculator) and the answer written. This makes 9 model calls: 7 receipts + 1 sum + 1 answer. Every call rereads the whole context, and it grows with every receipt, so this path is slow and expensive.</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c4" data-focus="rcode r2 rcnt">
      <div class="step-kicker">Step 4 · code</div>
      <h4>One piece of code instead of seven calls</h4>
      <p>If “run code” is among the tools, the model can write a loop: go through the seven receipts and add up the amounts. The harness runs the whole program and returns 30 680 ₸. There are 2 model calls: the code and the answer.</p><p>Code combines what would otherwise take many separate calls: loops, variables, conditions, ready-made libraries. This approach is called CodeAct (code as an action).</p>
    </div>
    <div class="step-panel" data-on="lbox rbox l7 l9 lcnt rcode r2 rcnt band c5" data-focus="c5">
      <div class="step-kicker">Step 5 · the price</div>
      <h4>Code can do anything, so it is dangerous</h4>
      <p>The narrow tool <code>get_receipt(i)</code> can only read a receipt. Code can do everything a computer can: delete files, go online, start processes. Code cannot be checked in advance as precisely as arguments are checked against a schema (Part 6).</p><p>So code runs in a sandbox (an isolated environment without access to anything important), with time and memory limits, permissions and a log of all actions.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


### Working it out by hand: how many times the model is called


<div class="worked-example">
<div class="worked-label">Seven receipts</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">one at a time</div><div class="math-display worked-trace-math" data-tex="n = 7 + 1 + 1 = 9"></div><div class="worked-trace-note">seven receipts, the sum, the answer</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">with code</div><div class="math-display worked-trace-math" data-tex="n = 1 + 1 = 2"></div><div class="worked-trace-note">the program and the answer</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="4\,250 + 1\,890 + 12\,400 + 3\,100 + 760 + 5\,980 + 2\,300 = 30\,680"></div><div class="worked-trace-note">tenge, the same in both ways</div></div>
</div>
<p class="worked-reading">Every model call rereads the whole context, so 9 calls versus 2 makes a difference in both time and money (Part 10 of the article on agents).</p>
</div>

<p>
  The approach where the model acts through code is called CodeAct (Wang et al., 2024). In their comparison code gave the best share of solved tasks in 8 of the 8 models shown and the fewest steps in 7 of 8; across all 17 models tested both were true for 12. Properties of code and what people do about them:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>property of code</th><th>what it means</th><th>what people do</th></tr>
  <tr><td>expressiveness</td><td>loops, variables, libraries in one action</td><td>give multi-step data processing to code</td></tr>
  <tr><td>hard to restrict</td><td>too many possible actions, a schema cannot describe them</td><td>check the result instead of the arguments</td></tr>
  <tr><td>mistakes are expensive</td><td>files, network, processes</td><td>sandbox, limits, permissions, action log</td></tr>
</table></div>

<div class="callout">
  <strong>Key point of this part:</strong> code combines many operations in one action: the sum of seven receipts takes 2 model calls instead of 9. Code is expressive, but it is hard to restrict with a schema, and mistakes are expensive, so it runs in a sandbox, with limits, permissions and a log.
</div>

---


## Part 11. How people check that an agent uses tools well

<p>
  One successful run proves nothing. A call is checked at four levels, from simple to complex:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>level</th><th>question</th><th>does it need to run</th><th>typical mistake</th></tr>
  <tr><td>choice</td><td>is it the right tool?</td><td>no</td><td>an extra or missing call</td></tr>
  <tr><td>arguments</td><td>are the values right?</td><td>no</td><td>the wrong field or value</td></tr>
  <tr><td>trajectory</td><td>is the order right?</td><td>usually yes</td><td>a dependency is broken</td></tr>
  <tr><td>task</td><td>is the goal reached?</td><td>yes</td><td>a plausible wrong answer</td></tr>
</table></div>

<p>
  For the first two levels nothing has to be run: it is enough to compare the model’s call with the correct one (this is how the Berkeley Function Calling Leaderboard, BFCL, works). Its categories show well what exactly can go wrong. Try to guess the correct answer before you open it.
</p>


<div class="sv-live" id="bfLive">
  <div class="sv-live-head"><strong>Interactive: how a tool call is checked</strong>
    <p>Test categories from the Berkeley Function Calling Leaderboard (BFCL). Choose a category, think which call is correct, and open the answer.</p></div>
  <div class="sv-btns" id="bfCats" style="margin-top:14px"></div>
  <div class="tc-card" id="bfCard"></div>
  <div class="sv-btns" style="margin-top:10px"><button type="button" id="bfShow">show the correct answer</button></div>
</div>
<script>
(function () {
  var root = document.getElementById('bfLive'); if (!root) return;
  var B = [["simple", "Weather in Astana?", ["get_weather(city, units)"], ["get_weather(city=\"Astana\")"], "one tool, one call: are the name and the arguments correct"], ["choice among several", "How much is a ticket to Astana?", ["get_weather(city, units)", "search_flights(from_, to, date)"], ["search_flights(from_=\"ALA\", to=\"NQZ\")"], "there are several tools, the right one has to be chosen"], ["parallel", "Weather in Astana and in Almaty?", ["get_weather(city, units)"], ["get_weather(city=\"Astana\")", "get_weather(city=\"Almaty\")"], "one tool has to be called twice in one answer"], ["several in parallel", "Weather in Astana and a ticket there for Friday", ["get_weather(city, units)", "search_flights(from_, to, date)"], ["get_weather(city=\"Astana\")", "search_flights(from_=\"ALA\", to=\"NQZ\", date=\"Friday\")"], "two different tools in one answer"], ["no suitable tool", "What is 2 × 3?", ["add(a, b)"], ["no call: “this tool cannot multiply”"], "the correct answer is to call nothing; add(2, 3) would be a mistake"], ["a parameter is missing", "Buy me a ticket to Astana", ["buy_ticket(to, date, time)"], ["no call: ask for the date and time"], "a multi-turn test: the model has to ask, not make things up"]], cur = 0, open = false, cats = document.getElementById('bfCats');
  function esc(s) { return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;'); }
  B.forEach(function (b, i) { var x = document.createElement('button'); x.type = 'button'; x.textContent = b[0];
    x.addEventListener('click', function () { cur = i; open = false; draw(); }); cats.appendChild(x); });
  document.getElementById('bfShow').addEventListener('click', function () { open = !open; draw(); });
  function draw() { var b = B[cur];
    Array.prototype.forEach.call(cats.children, function (x, i) { x.classList.toggle('is-on', i === cur); });
    document.getElementById('bfShow').textContent = open ? 'hide the answer' : 'show the correct answer';
    document.getElementById('bfCard').innerHTML =
      '<div class="tc-row"><span>request</span><span><b>' + esc(b[1]) + '</b></span></div>' +
      '<div class="tc-row"><span>tools</span><span>' + b[2].map(function (f) { return '<code>' + esc(f) + '</code>'; }).join(' ') + '</span></div>' +
      '<div class="tc-row"><span>correct</span><span>' + (open ? b[3].map(function (f) { return '<code>' + esc(f) + '</code>'; }).join('<br>') : '…') + '</span></div>' +
      '<div class="tc-row"><span>what is checked</span><span>' + (open ? esc(b[4]) : '…') + '</span></div>'; }
  draw();
})();
</script>

<p>
  The last two categories are the hardest for models: the correct answer there is to call nothing. Now we look at six typical failures on our trip and at which level each of them is caught. In the notebook the small Qwen3-0.6B passed 2 of 4 such tests: it did not make the parallel call, and it tried to compute 6 × 7 with <code>add</code>.
</p>


<div class="stage" id="stageFail" tabindex="0">
  <div class="stage-figure">
<svg id="fal" viewBox="0 0 960 480" role="img" aria-label="Six typical failures of tool calls and four levels of checks"><style>#fal { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fal-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fal-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fal-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="fal-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="fal-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="20" y="16" width="620" height="74" rx="9" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="36" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">USER REQUEST</text><rect x="20" y="102" width="620" height="132" rx="9" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.2"/><text x="36" y="124" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">WHAT THE AGENT DID</text><rect x="20" y="246" width="620" height="112" rx="9" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.2"/><text x="36" y="268" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">WHAT IT SHOULD DO</text></g><g data-key="f1" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">How much is a ticket to Astana on Friday?</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">get_weather(city=&quot;Astana&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ −12 °C, snow</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               date=&quot;Friday&quot;)</text></g><g data-key="f2" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Book a hotel in Astana</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">book_hotel(city=&quot;Astana&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ error: there is no tool book_hotel</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Answer: “I cannot book hotels”</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">or find options with search_web</text></g><g data-key="f3" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Find a business class ticket</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               class=&quot;business&quot;)</text><text x="36" y="208" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ error: extra field class</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(from_=&quot;ALA&quot;, to=&quot;NQZ&quot;,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">               cabin=&quot;business&quot;)</text></g><g data-key="f4" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Refund my last order</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">refund(order_id=&quot;last&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ error: order not found</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">find_customer() → list_orders(id) →</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">refund(order_id=&quot;A-512&quot;)</text></g><g data-key="f5" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">How much is a ticket to Astana?</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(...) → timeout</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_flights(...) → timeout  × 5</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Wait and retry 1–2 times,</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">then tell the user honestly</text></g><g data-key="f6" data-only="1"><text x="36" y="72" font-size="17" fill="#111111" text-anchor="start" font-weight="700">Buy me a ticket to Astana</text><text x="36" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">buy_ticket(date=&quot;Friday&quot;, time=&quot;06:10&quot;)</text><text x="36" y="182" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">→ a ticket for 06:10 is bought</text><text x="36" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Ask: for what day and time?</text><text x="36" y="326" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">A purchase is final, do not guess</text></g><g data-key="ladder"><rect x="660" y="16" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="46" font-size="16" fill="#111111" text-anchor="start" font-weight="700">1. Choice of tool</text><text x="680" y="70" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">is it the right one, is it needed</text><rect x="660" y="104" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="134" font-size="16" fill="#111111" text-anchor="start" font-weight="700">2. Arguments</text><text x="680" y="158" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">fields and values by schema</text><rect x="660" y="192" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="222" font-size="16" fill="#111111" text-anchor="start" font-weight="700">3. Order of calls</text><text x="680" y="246" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">what depends on what</text><rect x="660" y="280" width="280" height="76" rx="9" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="680" y="310" font-size="16" fill="#111111" text-anchor="start" font-weight="700">4. Task outcome</text><text x="680" y="334" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">was the request fulfilled</text></g><g data-key="hl1" data-only="1"><rect x="660" y="16" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="46" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← here</text></g><g data-key="hl2" data-only="1"><rect x="660" y="104" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="134" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← here</text></g><g data-key="hl3" data-only="1"><rect x="660" y="192" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="222" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← here</text></g><g data-key="hl4" data-only="1"><rect x="660" y="280" width="280" height="76" rx="9" fill="none" stroke="#C30B0A" stroke-width="3"/><text x="926" y="310" font-size="13.5" fill="#C30B0A" text-anchor="end" font-weight="700">← here</text></g><g data-key="n1"><rect x="20" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="170" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">1. The wrong tool</text></g><g data-key="n2"><rect x="330" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">2. A nonexistent tool</text></g><g data-key="n3"><rect x="640" y="380" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="790" y="403" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">3. A made-up field</text></g><g data-key="n4"><rect x="20" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="170" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">4. The wrong order</text></g><g data-key="n5"><rect x="330" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">5. Repeating a broken call</text></g><g data-key="n6"><rect x="640" y="426" width="300" height="36" rx="7" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="790" y="449" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">6. A guess instead of a question</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame ladder f1 hl1 n1" data-focus="hl1 n1">
      <div class="step-kicker">Step 1 · failure 1</div>
      <h4>A question about the price, a call for the weather</h4>
      <p>The model chose the tool by a similar word (“Astana”) and not by the meaning of the question. The call is valid in form and the schema will let it through, but the answer will be about something else. The first-level check catches this: is the right tool chosen.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f2 hl1 n1 n2" data-focus="hl1 n2">
      <div class="step-kicker">Step 2 · failure 2</div>
      <h4>Calling a tool that does not exist</h4>
      <p>The model “made up” <code>book_hotel</code> because such a name looks plausible. The harness will return an error. It is better to say right away what the agent cannot do, or to manage with what is on the list.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f3 hl2 n1 n2 n3" data-focus="hl2 n3">
      <div class="step-kicker">Step 3 · failure 3</div>
      <h4>A field that is not in the schema</h4>
      <p>The model knows that tickets have a “class”, so it added a field <code>class</code>. In the schema it is called <code>cabin</code> and takes "economy" or "business". This is a second-level mistake, and the schema check from Part 6 catches it.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f4 hl3 n1 n2 n3 n4" data-focus="hl3 n4">
      <div class="step-kicker">Step 4 · failure 4</div>
      <h4>A refund before finding the order</h4>
      <p>To refund money you need the order id, and to find the order you need the customer id. The model skipped two steps and put “last” in place of the id. This is a third-level mistake: dependent calls go in order (Part 9).</p>
    </div>
    <div class="step-panel" data-on="frame ladder f5 hl3 n1 n2 n3 n4 n5" data-focus="hl3 n5">
      <div class="step-kicker">Step 5 · failure 5</div>
      <h4>The same call again and again</h4>
      <p>The ticket service does not respond, and the agent repeats the same call five times in a row. Repeating without changes gives nothing and wastes time and money. A fallback plan is needed: a pause, one or two retries, then a message to the user. The article on agents explains how a stop controller catches such loops.</p>
    </div>
    <div class="step-panel" data-on="frame ladder f6 hl4 n1 n2 n3 n4 n5 n6" data-focus="hl4 n6">
      <div class="step-kicker">Step 6 · failure 6</div>
      <h4>Buying at random</h4>
      <p>The user did not give a date or time, and the agent chose them itself and bought a ticket for 06:10. Every single call is valid, but the task is not solved the way the person wanted. This is the fourth level: the outcome is checked, and before irreversible actions the agent has to ask.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  Correctness is supplemented with three dimensions that are visible only in real work: efficiency, reliability and safety.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>dimension</th><th>what is measured</th><th>why it matters</th></tr>
  <tr><td>efficiency</td><td>latency, number of calls, tokens, price</td><td>a correct agent can turn out to be too slow or too expensive</td></tr>
  <tr><td>reliability</td><td>timeouts, retries, partial failures</td><td>providers do not always respond, and the agent has to cope with it</td></tr>
  <tr><td>safety</td><td>policies, permissions, side effects</td><td>malicious text in a result must not control the agent</td></tr>
</table></div>

<p>
  Reliability is easy to see in numbers: an agent that succeeds in 80 % of cases on average behaves very differently depending on whether you need at least one success or a success every time.
</p>



### Working it out by hand: reliability

<p>
  Suppose an agent solves a task with probability <span class="math-inline" data-tex="p = 0.8"></span> and the attempts are independent. Two numbers are convenient: at least one of <span class="math-inline" data-tex="k"></span> attempts succeeds (used when a person can restart the agent), and all <span class="math-inline" data-tex="k"></span> attempts succeed (used when each customer comes once).
</p>


<div class="worked-example">
<div class="worked-label">k = 3 attempts</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">all succeed</div><div class="math-display worked-trace-math" data-tex="P_{\text{all}} = p^k"></div><div class="worked-trace-note">multiply the success probabilities</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="0.8^3 = 0.8 \cdot 0.8 \cdot 0.8 = 0.512"></div><div class="worked-trace-note">only half</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">at least one</div><div class="math-display worked-trace-math" data-tex="P_{\text{at least one}} = 1 - (1 - p)^k"></div><div class="worked-trace-note">one minus “all three fail”</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="1 - 0.2^3 = 1 - 0.008 = 0.992"></div><div class="worked-trace-note">almost always</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 8</div><div class="math-display worked-trace-math" data-tex="0.8^8 = 0.168"></div><div class="worked-trace-note">eight customers in a row without a mistake</div></div>
</div>
<p class="worked-reading">The same p = 0.8 looks good if one success is enough and bad if stability matters. In the τ-bench tests the second number is called pass^k.</p>
</div>

<div class="sv-live" id="relLive">
  <div class="sv-live-head"><strong>Interactive: one success and all successes in a row</strong>
    <p>The agent solves a task with probability p. Blue curve: at least one of k attempts succeeds. Red curve: all k attempts in a row succeed, as customer support needs, where each customer comes once.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="relSvg" viewBox="0 0 560 300" role="img" aria-label="Probability of success by number of attempts"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="rP"><span>success of one attempt p</span> <output id="rPOut"></output></label><input id="rP" type="range" min="0.5" max="0.99" value="0.8" step="0.01"></div>
      <div class="sv-control"><label for="rK"><span>attempts k</span> <output id="rKOut"></output></label><input id="rK" type="range" min="1" max="10" value="3" step="1"></div>
      <div class="sv-metrics"><div class="sv-metric"><span>at least one</span><strong id="rAny">—</strong></div><div class="sv-metric"><span>all k in a row</span><strong id="rAll">—</strong></div></div>
      <p class="sv-note">With p = 0.8 and k = 3 at least one success is almost guaranteed (0.992), and all three in a row happen only in half of the cases (0.512).</p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('relSvg'); if (!svg) return;
  var P = document.getElementById('rP'), K = document.getElementById('rK');
  P.addEventListener('input', draw); K.addEventListener('input', draw);
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var k in a) e.setAttribute(k, a[k]); if (t !== undefined) e.textContent = t; return e; }
  function f(v, d) { return v.toFixed(d).replace('.', '.'); }
  var X0 = 50, Y0 = 260, W = 480, H = 230, X = function (k) { return X0 + (k - 1) / 9 * W; }, Y = function (v) { return Y0 - v * H; };
  function draw() {
    var p = +P.value, k = +K.value; document.getElementById('rPOut').textContent = f(p, 2); document.getElementById('rKOut').textContent = k;
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 560, height: 300, fill: '#FFFFFF'}));
    [0, 0.25, 0.5, 0.75, 1].forEach(function (v) { svg.appendChild(el('line', {x1: X0, y1: Y(v), x2: X0 + W, y2: Y(v), stroke: '#EFEDE5'}));
      svg.appendChild(el('text', {x: X0 - 8, y: Y(v) + 4, 'font-size': 12, 'text-anchor': 'end', fill: '#5E5850'}, f(v, 2))); });
    for (var i = 1; i <= 10; i++) svg.appendChild(el('text', {x: X(i), y: Y0 + 18, 'font-size': 12, 'text-anchor': 'middle', fill: '#5E5850'}, String(i)));
    svg.appendChild(el('text', {x: X0 + W / 2, y: Y0 + 36, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#5E5850'}, 'number of attempts k'));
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
  <strong>Key point of this part:</strong> calls are checked at four levels: the choice of tool, the arguments, the order, the outcome of the task. BFCL tests separately check parallel calls and the ability to call nothing. Besides correctness, speed, reliability and safety matter: with a success rate of 0.8 all three attempts in a row succeed only with probability <span class="math-inline" data-tex="0.8^3 = 0.512"></span>.
</div>

---


## Part 12. What you should be able to reproduce from memory

<div class="end-list">
  <ol>
    <li>Tools give the model fresh data, exact calculations, personal data and actions. They are called when the benefit is larger than the delay, the price and the risk.</li>
    <li>The model proposes a call, the program decides whether to execute it. An answer to the user can be seen as the tool <code>finish(text)</code>.</li>
    <li>A call is written with the same tokens as text: <code>&lt;tool_call&gt;{"name": …, "arguments": …}&lt;/tool_call&gt;</code>. The harness stops generation at the closing tag.</li>
    <li>The schema is the same, but models write calls in different formats; the harness brings them to the form “id, name, arguments”, and results are matched by <code>tool_call_id</code>.</li>
    <li>The path of a call in the harness: parsing, registry lookup, validation, execution, observation. The model, the harness and the provider can fail.</li>
    <li>JSON Schema checks syntax, fields, types and values. This is the form, not the truth.</li>
    <li>The mask sets forbidden tokens to zero and divides the rest by their sum; it learns what is allowed from the stack of open brackets.</li>
    <li>REST: the agent writes the HTTP request itself and holds the key. Function calling: the key is in the application. MCP: the server provides <code>tools/list</code> and <code>tools/call</code> and holds its own key.</li>
    <li>Independent calls in parallel: <span class="math-inline" data-tex="2g + \max t_i"></span> instead of <span class="math-inline" data-tex="4g + \sum t_i"></span>. Dependent ones only one after another.</li>
    <li>Code as a tool: many operations in one action, but it needs a sandbox. Checks: choice, arguments, order, outcome; reliability <span class="math-inline" data-tex="p^k"></span>.</li>
  </ol>
</div>

<p>
  Behind all the parts is one scheme of five layers: what tools add (search, computation, generation, actions), how the mechanics work (a schema in the prompt, a call in tokens, parsing and an id), what constraints give (the form, but not the truth), what interfaces there are (REST and MCP) and how all this is assembled into a system (dependencies, parallel calls, checks). In this scheme the model still writes the next token; the program around it does everything else.
</p>

<p>
  The code for all parts, on the real model Qwen3-0.6B, is collected in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/tool-calling-from-zero.ipynb">a Google Colab notebook</a>: a chat template with tools, a real call and its parsing, validation against a schema, a mask on real probabilities, parallel calls with timing, and reliability.
</p>

<p class="tiny">
  The numbers in the diagrams and widgets are made up: the weather, the receipt amounts, the probabilities in Part 7 and the delays in Part 9 were invented for illustration; derived numbers were computed by a script. The CodeAct figures come from the paper by X. Wang et al. Sources: Z. Wang et al., “What Are Tools Anyway? A Survey from the Language Model Perspective”, COLM 2024; X. Wang et al., “Executable Code Actions Elicit Better LLM Agents” (CodeAct), ICML 2024; Y. Dong et al., “XGrammar”, MLSys 2025; S. Patil et al., Berkeley Function Calling Leaderboard; S. Yao et al., τ-bench, 2024; the Model Context Protocol specification.
</p>

