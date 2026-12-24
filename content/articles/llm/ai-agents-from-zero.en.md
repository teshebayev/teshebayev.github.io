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
  .prose .stage-figure .is-dim { display: none; }
  .prose .dt-table { position: relative; }
  .prose .sv-btns button[disabled] { opacity: .45; cursor: default; }
  .prose .sv-btns button.is-on { border-color: #3576C0; background: rgba(53, 118, 192, .12); font-weight: 700; }
  .prose .ag-q { display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: 12px; align-items: center; padding: 9px 12px; border: 1px solid #E0DDD3; border-radius: 9px; margin: 8px 0; font-size: 14.5px; }
  .prose .ag-q.is-dec { border-color: #111111; }
  .prose .ag-seg { display: inline-flex; border: 1px solid #D8D4C8; border-radius: 8px; overflow: hidden; }
  .prose .ag-seg button { font: inherit; font-size: 13.5px; padding: 5px 13px; border: 0; background: #FFFFFF; color: #5E5850; cursor: pointer; }
  .prose .ag-seg button + button { border-left: 1px solid #D8D4C8; }
  .prose .ag-seg button.is-on { background: #111111; color: #FFFFFF; font-weight: 700; }
  .prose .ag-verdict { border-left: 4px solid; border-radius: 0 9px 9px 0; padding: 10px 14px; margin: 12px 0; font-size: 15px; }
  .prose .ag-verdict b { display: block; font-size: 17px; }
  .prose .ag-verdict.ok { background: rgba(115, 178, 34, .10); border-color: #73B222; }
  .prose .ag-verdict.no { background: rgba(53, 118, 192, .10); border-color: #3576C0; }
  .prose .ag-verdict.bad { background: rgba(195, 11, 10, .08); border-color: #C30B0A; }
  .prose .ag-tab { width: 100%; border-collapse: collapse; font-size: 14px; margin: 0; }
  .prose .ag-tab th, .prose .ag-tab td { text-align: left; padding: 6px 9px; border-bottom: 1px solid #EFEDE5; }
  .prose .ag-tab th { font-size: 12px; color: #5E5850; font-weight: 600; }
  .prose .ag-tab tr.is-hit td { background: rgba(53, 118, 192, .10); font-weight: 700; }
  .prose .ag-cells { display: flex; flex-wrap: wrap; gap: 5px; margin: 4px 0 12px; }
  .prose .ag-cell { width: 30px; height: 30px; border-radius: 6px; display: grid; place-items: center; font-size: 12px; font-weight: 700; background: rgba(53, 118, 192, .12); border: 1px solid transparent; font-variant-numeric: tabular-nums; }
  .prose .ag-cell.rep { background: rgba(194, 158, 8, .16); }
  .prose .ag-cell.win { background: rgba(115, 178, 34, .16); border-color: #73B222; }
  .prose .ag-cell.stop { border: 2px solid #C30B0A; }
  .prose .ag-cell.more { width: auto; padding: 0 5px; background: none; color: #5E5850; font-weight: 400; }
  .prose .ag-meter { margin: 8px 0; }
  .prose .ag-meter div:first-child { display: flex; justify-content: space-between; font-size: 13px; color: #5E5850; font-variant-numeric: tabular-nums; }
  .prose .ag-track { height: 10px; border-radius: 5px; background: #EFEDE5; overflow: hidden; }
  .prose .ag-fill { height: 100%; background: #3576C0; border-radius: 5px; }
  .prose .ag-fill.over { background: #C30B0A; }
  .prose .ag-log { width: 0; min-width: 100%; box-sizing: border-box; max-height: 250px; overflow: auto; border: 1px solid #EFEDE5; border-radius: 8px; margin-top: 10px; }
  .prose .ag-log td { font-size: 12.5px; font-variant-numeric: tabular-nums; }
  .prose .ag-log code { white-space: normal; overflow-wrap: anywhere; }
  .prose .ag-check { display: flex; gap: 8px; align-items: center; font-size: 14px; }
</style>

<p class="lead">
  An AI agent is a program that calls a language model in a loop: the model writes which tool to call, the program calls it, the result goes back to the model, and so on until there is an answer. On one task (how many days it takes to close auth bugs in a repository) we will go step by step through what an agent consists of, how it calls tools, where it keeps memory, how ReAct differs from Plan-Execute, and why an agent needs limits.
</p>

<p>
  In <a href="article.html?slug=language-models-intro">the introductory article on language models</a>, <a href="article.html?slug=gpt-pretraining-finetuning">the GPT article</a> and <a href="article.html?slug=decoding-strategies">the decoding article</a> the model was a text generator: given a context, it outputs a distribution over the next token, and the decoder builds an answer from it. Nothing changes inside the model here. What changes is the program around it: the model is called many times, and the program executes some of its answers as commands. We will go in order: from why people build a system around an LLM to the agent loop and the conditions for leaving it.
</p>

<p>
  The running example: an agent studies the open repository openclaw and answers how long it takes on average to close auth bugs. The agent is never actually run in this article. The issue dates, label names and context sizes are made up; every number derived from them is computed by a script, and the code in Part 11 runs on the same data.
</p>

<div class="semantic-key">
  <span><i class="sk-blue"></i>actions and calls</span> <span><i class="sk-yellow"></i>observations and data</span> <span><i class="sk-red"></i>failure, limit, wrong answer</span> <span><i class="sk-green"></i>model, thought, success</span>
</div>

<div class="callout-blue">
  <strong>Colors:</strong> in the diagrams green marks the model and its thoughts, blue marks actions and tool calls, yellow marks observations (what the tools and the environment returned), gray marks the program around the model and system messages, red marks failures, limits and wrong answers.
</div>

<div class="callout-blue">
  <strong>How to use the interactives:</strong> click “Next” and watch the bright part of the diagram. Below it is a description of the step with the numbers. The ← → keys work when the scene is in focus. In the live blocks, click the buttons and drag the sliders.
</div>

---


## Part 1. From a prompt to a task

<p>
  At first people worked with LLMs like this: a person writes a prompt, the model writes an answer. The model is trained on a large corpus of text and does atomic things well: it understands what is written, picks out the main point, writes an SQL query or code in any language, explains the same thing in other words. Over a few years models learned to reason step by step, to work with images and sound, and to call tools.
</p>

<p>
  But a single model call has limits, and no amount of model quality removes them. Its knowledge is frozen at the training date. It has no access to the network, to APIs or to a company’s private systems: the model can only write text. It does not remember past conversations. So people started to build a system around the LLM: tools for atomic actions, search over company data, memory. We will see step by step how such a system grows out of a model.
</p>


<div class="stage" id="stageSystem" tabindex="0">
  <div class="stage-figure">
<svg id="sys" viewBox="0 0 960 480" role="img" aria-label="A system is built around the LLM: tools, data and memory turn the model into an agent"><style>#sys { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="sys-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="sys-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="sys-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="sys-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="sys-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame" data-only="1"><rect x="140" y="16" width="680" height="396" rx="16" fill="none" stroke="#B8B2A6" stroke-width="1.5" stroke-dasharray="7 5"/><text x="160" y="42" font-size="14" fill="#5E5850" text-anchor="start" font-weight="700" letter-spacing="2">AGENT</text></g><g data-key="io"><line x1="172" y1="217" x2="376" y2="217" stroke="#5E5850" stroke-width="1.8" marker-end="url(#sys-arw)"/><line x1="584" y1="217" x2="786" y2="217" stroke="#5E5850" stroke-width="1.8" marker-end="url(#sys-arw)"/></g><g data-key="io-a" data-only="1"><rect x="20" y="197" width="150" height="40" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="95" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Prompt</text><rect x="790" y="197" width="150" height="40" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="865" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Answer</text></g><g data-key="io-b" data-only="1"><rect x="20" y="197" width="150" height="40" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="95" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Task</text><rect x="790" y="197" width="150" height="40" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="865" y="222.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Solution</text></g><g data-key="llm"><rect x="380" y="175" width="200" height="84" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="480" y="214" font-size="22" fill="#111111" text-anchor="middle" font-weight="700">LLM</text><text x="480" y="235" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">knowledge up to a cutoff</text></g><g data-key="links"><line x1="480" y1="98" x2="480" y2="171" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/><line x1="300" y1="328" x2="420" y2="262" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/><line x1="660" y1="328" x2="540" y2="262" stroke="#B8B2A6" stroke-width="1.6" stroke-dasharray="5 4"/></g><g data-key="lim" data-only="1"><circle cx="480" cy="135" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="475" y1="130" x2="485" y2="140" stroke="#C30B0A" stroke-width="2.2"/><line x1="475" y1="140" x2="485" y2="130" stroke="#C30B0A" stroke-width="2.2"/><text x="500" y="140" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">no network or API</text><circle cx="360" cy="295" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="355" y1="290" x2="365" y2="300" stroke="#C30B0A" stroke-width="2.2"/><line x1="355" y1="300" x2="365" y2="290" stroke="#C30B0A" stroke-width="2.2"/><text x="340" y="300" font-size="14" fill="#9C0908" text-anchor="end" font-weight="700">no company data</text><circle cx="600" cy="295" r="12" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><line x1="595" y1="290" x2="605" y2="300" stroke="#C30B0A" stroke-width="2.2"/><line x1="595" y1="300" x2="605" y2="290" stroke="#C30B0A" stroke-width="2.2"/><text x="620" y="300" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">no memory of the past</text></g><g data-key="tools"><rect x="380" y="32" width="200" height="64" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="480" y="61" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Tools</text><text x="480" y="82" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">search, API, code</text><line x1="480" y1="98" x2="480" y2="171" stroke="#3576C0" stroke-width="1.8" marker-end="url(#sys-arb)"/></g><g data-key="data"><rect x="160" y="330" width="220" height="64" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="270" y="359" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Data (RAG)</text><text x="270" y="380" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">company documents</text><line x1="300" y1="328" x2="418" y2="263" stroke="#8F7406" stroke-width="1.8" marker-end="url(#sys-ary)"/></g><g data-key="mem"><rect x="580" y="330" width="220" height="64" rx="10" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.5"/><text x="690" y="359" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Memory</text><text x="690" y="380" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">past steps and findings</text><line x1="660" y1="328" x2="542" y2="263" stroke="#C30B0A" stroke-width="1.8" marker-end="url(#sys-arr)"/></g><g data-key="cap1" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">a prompt and an answer in natural language, one model call</text></g><g data-key="cap2" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">the model knows only what was in its training texts</text></g><g data-key="cap3" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">the model writes the text of a call, the program executes it</text></g><g data-key="cap4" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">search finds the relevant documents and puts them in the prompt</text></g><g data-key="cap5" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">short-term: the current task; long-term: past experience</text></g><g data-key="cap6" data-only="1"><text x="480" y="452" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">a task goes in, a model plus its harness works, a solution comes out</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="io io-a llm cap1" data-focus="llm">
      <div class="step-kicker">Step 1 · the prompt</div>
      <h4>How it started: prompt, model, answer</h4>
      <p>The first way to use an LLM: a prompt in natural language and an answer in natural language. The model has packed in knowledge from a large corpus of text and solves atomic tasks well: understand a text, pick out the main point, write an SQL query or code, explain the same thing in other words.</p><p>One model call, text in, text out. Everything the model knows about the question is either in its parameters or in the prompt.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm links lim cap2" data-focus="lim">
      <div class="step-kicker">Step 2 · the limits</div>
      <h4>What the model cannot do on its own</h4>
      <p>The model’s knowledge is frozen at the training date: it does not know about yesterday’s commit. It does not go online or call APIs, because it can only write text. It cannot see a company’s private systems: databases, documents, tickets. And it does not remember past conversations unless they are put in the prompt.</p><p>Three red crosses mark the places where the missing pieces will be connected to the model.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools cap3" data-focus="tools">
      <div class="step-kicker">Step 3 · tools</div>
      <h4>The model asks for a tool call, the program runs it</h4>
      <p>Besides answers, the model has been trained to write a request for an action: “call search with these parameters”. The program around the model finds this request, carries it out and returns the result as text. This is how the model gets fresh data and changes things in the outside world while remaining a text generator.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools data cap4" data-focus="data">
      <div class="step-kicker">Step 4 · data</div>
      <h4>Company data arrives through search</h4>
      <p>A company’s documents do not fit into the prompt as a whole. They are cut into chunks, a few relevant ones are found for the question and inserted into the prompt before it. This technique is called RAG (retrieval-augmented generation): the answer relies on the retrieved text as well as on the model’s memory.</p>
    </div>
    <div class="step-panel" data-on="io io-a llm tools data mem cap5" data-focus="mem">
      <div class="step-kicker">Step 5 · memory</div>
      <h4>Memory links steps and sessions</h4>
      <p>Short-term memory holds the current task: what has been done, what the tools returned. Long-term memory stores what will be useful another time: user preferences, findings from past runs. Both end up in the prompt, because the model has no other input.</p>
    </div>
    <div class="step-panel" data-on="frame io io-b llm tools data mem cap6" data-focus="frame io-b">
      <div class="step-kicker">Step 6 · the agent</div>
      <h4>Task, agent, solution</h4>
      <p>Together this gives a system that receives a task instead of a prompt and returns a solution instead of an answer. Inside is the same LLM, but it is called many times: it decides which tool is needed, reads the result, decides again.</p><p>The task is split into atomic pieces, each of which the model can already do: find, read, compute, write. Next we will see when such a system is called an agent.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a single LLM call turns a prompt into an answer and knows only what was in the training texts. Tools, search over data (RAG) and memory connect the outside world to the model, and then you can give the system a task and get a solution. Inside it is still a text generator that is called many times.
</div>

---


## Part 2. What an agent is

<p>
  The word “agent” is older than LLMs. In the 1990s it meant autonomous programs that solve their task on their own, and they were defined by three parts: perception (the agent observes the environment), reasoning (it makes a decision) and action (it changes the environment). The definition still fits today: an LLM agent receives observations as text, the model writes the decision, and tools carry out the actions.
</p>

<p>
  A neighboring concept is RPA (robotic process automation), scripted automation without reasoning. The difference is easy to see on a heating system with an outdoor sensor. RPA works by a rule: the temperature dropped, raise the power; reached the maximum, hold the maximum. An agent takes more than one input into account and can change its behavior when it sees something the rule did not foresee.
</p>



### Working it out by hand: an RPA rule

<p>
  Suppose a boiler house gets the temperature <span class="math-inline" data-tex="T"></span> (in degrees Celsius) from an outdoor sensor and sets the heating power <span class="math-inline" data-tex="P"></span> in percent by this rule: a base of 30 %, plus 3 % for every degree below zero, but no more than 100 %. The rule is written once, and then it works on its own.
</p>


<div class="worked-example">
<div class="worked-label">Power by the rule for three readings</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="P = \min(100,\ 30 - 3T)"></div><div class="worked-trace-note">minus before <span class="math-inline" data-tex="3T"></span>: below zero <span class="math-inline" data-tex="T &lt; 0"></span>, so <span class="math-inline" data-tex="-3T"></span> is positive</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -5</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-5) = 30 + 15 = 45"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -8</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-8) = 30 + 24 = 54"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">T = -12</div><div class="math-display worked-trace-math" data-tex="P = 30 - 3\cdot(-12) = 30 + 36 = 66"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">limit</div><div class="math-display worked-trace-math" data-tex="30 - 3T = 100 \;\Rightarrow\; T = -\tfrac{70}{3} \approx -23.3"></div><div class="worked-trace-note">from this temperature down the rule always gives the maximum</div></div>
</div>
<p class="worked-reading">The rule does not know that a window is open, that −20 is forecast for the night, or that nobody is home. It responds to one input with one formula.</p>
</div>

<p>
  In place of the rule, an agent would receive the weather forecast, the room sensors and the residents’ schedule, and would decide for itself what to do: heat the house ahead of a cold night or turn the heating down in an empty house. Reasoning is needed where one formula is not enough.
</p>

<p>
  There is no strict border between “agent” and “not an agent”, so an agency scale is more convenient: from a static model answer (level 0) to an autonomous system (level 3). We will see step by step what the same auth bug task looks like at each level.
</p>


<div class="stage" id="stageLevels" tabindex="0">
  <div class="stage-figure">
<svg id="lvl" viewBox="0 0 960 490" role="img" aria-label="The agency scale: each level on its own step, all four side by side with the metric at the end"><style>#lvl { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lvl-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lvl-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lvl-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="lvl-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="lvl-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="v0" data-only="1"><g data-key="v0f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="110" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="129" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">question</text><line x1="107" y1="139" x2="107" y2="170" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="172" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="191" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="201" x2="107" y2="232" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="234" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="253" font-size="10.92" fill="#111111" text-anchor="middle" font-weight="400">answer</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">level 0</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Static answer</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ON OUR TASK</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Cannot see the repository:</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">gives a plausible number</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">or refuses to answer</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">steps without a human</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">no steps</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="70" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">0</text><text x="60" y="486" font-size="12.5" fill="#111111" text-anchor="start" font-weight="700">Static answer</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Tools</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Reasoning loop</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Autonomous system</text></g><g data-key="v1" data-only="1"><g data-key="v1f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">question</text><line x1="107" y1="125" x2="107" y2="134" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="136" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="155" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="165" x2="107" y2="174" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="176" width="160" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="107" y="195" font-size="12.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues</text><line x1="107" y1="205" x2="107" y2="214" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="216" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="235" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="107" y1="245" x2="107" y2="254" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="256" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="275" font-size="10.92" fill="#111111" text-anchor="middle" font-weight="400">answer</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">level 1</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Tools</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ON OUR TASK</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">One search, one answer.</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Got the label wrong:</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">the answer is wrong</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">steps without a human</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1 call</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Static answer</text><circle cx="343.3" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="343.3" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="343.3" y="486" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">Tools</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Reasoning loop</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Autonomous system</text></g><g data-key="v2" data-only="1"><g data-key="v2f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">question</text><line x1="107" y1="125" x2="107" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="17" y="150" width="180" height="106" rx="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><rect x="37" y="162" width="140" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="107" y="181" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">thought</text><rect x="37" y="214" width="140" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="107" y="233" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">action</text><line x1="77" y1="191" x2="77" y2="211" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><line x1="137" y1="213" x2="137" y2="193" stroke="#3576C0" stroke-width="1.4" marker-end="url(#lvl-arb)"/><text x="191" y="205" font-size="13" fill="#3576C0" text-anchor="end" font-weight="700">×N</text><line x1="107" y1="257" x2="107" y2="278" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="282" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="301" font-size="10.92" fill="#111111" text-anchor="middle" font-weight="400">answer</text></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">level 2</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Reasoning loop</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ON OUR TASK</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Searches, reads the result,</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">changes the query, computes,</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">decides when it has enough</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">steps without a human</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3–10 steps</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Static answer</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Tools</text><circle cx="616.6" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="616.6" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="616.6" y="486" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">Reasoning loop</text><circle cx="889.9" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="889.9" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="899.9" y="486" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">Autonomous system</text></g><g data-key="v3" data-only="1"><g data-key="v3f"></g><g transform="translate(40, -108.4) scale(1.6)"><rect x="0" y="84" width="214" height="240" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><rect x="27" y="96" width="160" height="28" rx="7" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="107" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">schedule</text><line x1="107" y1="125" x2="107" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="150" width="160" height="46" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><text x="107" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">level 2 agent</text><line x1="107" y1="197" x2="107" y2="218" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="222" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="241" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">report, tickets</text><line x1="107" y1="251" x2="107" y2="272" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="27" y="276" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="107" y="295" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">next run</text><path d="M 189 290 C 211 250, 211 150, 189 110" fill="none" stroke="#3576C0" stroke-width="1.5" marker-end="url(#lvl-arb)"/></g><text x="420" y="56" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400" letter-spacing="1">level 3</text><text x="420" y="90" font-size="28" fill="#111111" text-anchor="start" font-weight="700">Autonomous system</text><rect x="420" y="112" width="500" height="190" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="440" y="142" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ON OUR TASK</text><text x="440" y="182" font-size="19" fill="#111111" text-anchor="start" font-weight="400">Runs on a schedule:</text><text x="440" y="216" font-size="19" fill="#111111" text-anchor="start" font-weight="400">once a week it computes</text><text x="440" y="250" font-size="19" fill="#111111" text-anchor="start" font-weight="400">metrics, writes a report</text><rect x="420" y="322" width="500" height="92" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="440" y="356" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">steps without a human</text><text x="440" y="390" font-size="24" fill="#111111" text-anchor="start" font-weight="700">hundreds of steps</text><line x1="70" y1="458" x2="890" y2="458" stroke="#D8D4C8" stroke-width="2"/><circle cx="70" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="70" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">0</text><text x="60" y="486" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">Static answer</text><circle cx="343.3" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="343.3" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="343.3" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Tools</text><circle cx="616.6" cy="458" r="8" fill="#FFFFFF" stroke="#B8B2A6" stroke-width="1.3"/><text x="616.6" y="462" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="616.6" y="486" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Reasoning loop</text><circle cx="889.9" cy="458" r="13" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="889.9" y="463" font-size="12" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="899.9" y="486" font-size="12.5" fill="#111111" text-anchor="end" font-weight="700">Autonomous system</text></g><g data-key="all" data-only="1"><rect x="26" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="133" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">level 0</text><text x="133" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Static answer</text><rect x="53" y="110" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="133" y="129" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">question</text><line x1="133" y1="139" x2="133" y2="170" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="53" y="172" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="133" y="191" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="133" y1="201" x2="133" y2="232" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="53" y="234" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="133" y="253" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">answer</text><text x="42" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Cannot see the repository:</text><text x="42" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">gives a plausible number</text><text x="42" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">or refuses to answer</text><rect x="250" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="357" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">level 1</text><text x="357" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Tools</text><rect x="277" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="357" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">question</text><line x1="357" y1="125" x2="357" y2="134" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="136" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="357" y="155" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="357" y1="165" x2="357" y2="174" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="176" width="160" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="357" y="195" font-size="12.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues</text><line x1="357" y1="205" x2="357" y2="214" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="216" width="160" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="357" y="235" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">LLM</text><line x1="357" y1="245" x2="357" y2="254" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="277" y="256" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="357" y="275" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">answer</text><text x="266" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">One search, one answer.</text><text x="266" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Got the label wrong:</text><text x="266" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">the answer is wrong</text><rect x="474" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="581" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">level 2</text><text x="581" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Reasoning loop</text><rect x="501" y="96" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="581" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">question</text><line x1="581" y1="125" x2="581" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="491" y="150" width="180" height="106" rx="12" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><rect x="511" y="162" width="140" height="28" rx="7" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="581" y="181" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">thought</text><rect x="511" y="214" width="140" height="28" rx="7" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="581" y="233" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">action</text><line x1="551" y1="191" x2="551" y2="211" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><line x1="611" y1="213" x2="611" y2="193" stroke="#3576C0" stroke-width="1.4" marker-end="url(#lvl-arb)"/><text x="665" y="205" font-size="13" fill="#3576C0" text-anchor="end" font-weight="700">×N</text><line x1="581" y1="257" x2="581" y2="278" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="501" y="282" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="581" y="301" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">answer</text><text x="490" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Searches, reads the result,</text><text x="490" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">changes the query, computes,</text><text x="490" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">decides when it has enough</text><rect x="698" y="14" width="214" height="410" rx="12" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="805" y="44" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400" letter-spacing="1">level 3</text><text x="805" y="68" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Autonomous system</text><rect x="725" y="96" width="160" height="28" rx="7" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="805" y="115" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">schedule</text><line x1="805" y1="125" x2="805" y2="146" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="150" width="160" height="46" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.4" stroke-dasharray="5 4"/><text x="805" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">level 2 agent</text><line x1="805" y1="197" x2="805" y2="218" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="222" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="805" y="241" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">report, tickets</text><line x1="805" y1="251" x2="805" y2="272" stroke="#5E5850" stroke-width="1.4" marker-end="url(#lvl-arw)"/><rect x="725" y="276" width="160" height="28" rx="7" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.3"/><text x="805" y="295" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">next run</text><path d="M 887 290 C 909 250, 909 150, 887 110" fill="none" stroke="#3576C0" stroke-width="1.5" marker-end="url(#lvl-arb)"/><text x="714" y="330" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Runs on a schedule:</text><text x="714" y="351" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">once a week it computes</text><text x="714" y="372" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">metrics, writes a report</text><g data-key="met"><rect x="26" y="438" width="886" height="40" rx="9" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="133" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">no steps</text><text x="357" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">1 call</text><text x="581" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">3–10 steps</text><text x="805" y="464" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">hundreds of steps</text></g></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="v0 v0f" data-focus="v0f">
      <div class="step-kicker">Step 1 · level 0</div>
      <h4>A static LLM answer</h4>
      <p>We give every level the same task: how many days it takes to close auth bugs in openclaw. Level 0 is a model without a harness. It cannot see the repository, so it either honestly refuses or gives a plausible number based on nothing.</p>
    </div>
    <div class="step-panel" data-on="v1 v1f" data-focus="v1f">
      <div class="step-kicker">Step 2 · level 1</div>
      <h4>One tool call</h4>
      <p>The model has been given issue search. It writes one <code>search_issues</code> call, gets a list and answers from it. This is already useful, but the path is rigid: if the model guessed the label wrong and the search returned an empty list, the answer will be “no bugs”, and nobody is there to fix the query.</p>
    </div>
    <div class="step-panel" data-on="v2 v2f" data-focus="v2f">
      <div class="step-kicker">Step 3 · level 2</div>
      <h4>A loop of thoughts and actions</h4>
      <p>The model is called in a loop: it thought, called a tool, read the result, thought again. An empty list becomes a reason to check the labels and repeat the search. The number of steps is not known in advance: the model itself decides when there is enough data to answer. Part 8 covers this loop in detail.</p>
    </div>
    <div class="step-panel" data-on="v3 v3f" data-focus="v3f">
      <div class="step-kicker">Step 4 · level 3</div>
      <h4>Autonomous system</h4>
      <p>The level 2 loop starts without a human: on a schedule or on an event. Once a week the agent computes the repository metrics, writes a report, opens tickets for suspicious bugs. A person reads the result but does not sit beside every step.</p>
    </div>
    <div class="step-panel" data-on="all met" data-focus="met">
      <div class="step-kicker">Step 5 · all levels</div>
      <h4>How many steps the system takes without a human</h4>
      <p>One metric makes the levels easy to compare: how many steps (or how much time) the system works on its own before a human steps in. Level 0 has no steps, level 1 has one call, level 2 as many as the task needs, level 3 hundreds between human checks.</p><p>The numbers in the bottom row are approximate: the metric describes a type of system and is not an exact value.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  In practice it does not matter which level you start calling an agent. A more useful question is which level your task needs. The next part is about that.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> an agent perceives the environment, reasons and acts; RPA acts by a rigid rule such as <span class="math-inline" data-tex="P = \min(100,\ 30 - 3T)"></span> and does not reason. Agency is measured by the number of steps the system takes without a human: 0 for a static answer, 1 call for a model with a tool, as many as the task needs for a reasoning loop, hundreds for an autonomous system.
</div>

---


## Part 3. Agent, workflow or pipeline

<p>
  In real projects an LLM is more often built into a workflow than into an agent. A workflow fits when you know both what you want to get and how: the steps are drawn in advance as a graph, and the LLM sits in individual nodes (classify a request, write a reply). An agent is needed when you know what you want but not always how to get there. Four types of systems differ in who chooses the next step and when everything ends:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>type</th><th>who chooses the next step</th><th>when it stops</th></tr>
  <tr><td>chatbot</td><td>the user</td><td>end of the session</td></tr>
  <tr><td>pipeline</td><td>nobody: a fixed list of steps</td><td>end of the list</td></tr>
  <tr><td>workflow</td><td>a condition in a graph node</td><td>end of the graph</td></tr>
  <tr><td>agent</td><td>the LLM at every step</td><td>rules: budget, quality</td></tr>
</table></div>

<p>
  This gives three questions that decide whether you need an agent. Can the order of steps be described in advance? If yes, you do not need an agent: a pipeline or a workflow is enough. Does the next step depend unpredictably on the result of the previous one? If yes, this is a task for an agent. Is there a clear stopping condition? Without one, the agent will work until the budget runs out.
</p>


<div class="sv-live" id="decLive">
  <div class="sv-live-head"><strong>Interactive: agent or not?</strong>
    <p>Choose a task or answer the three questions yourself. The frame marks the question that settled the matter, blue marks the table row with the right type of system.</p></div>
  <div class="sv-btns" id="decTasks" style="margin-top:14px"></div>
  <div id="decQs" style="margin-top:10px"><div class="ag-q" data-q="0"><span>1. Can the order of steps be described in advance?</span><span class="ag-seg"><button type="button" data-v="1">yes</button><button type="button" data-v="0">no</button></span></div><div class="ag-q" data-q="1"><span>2. Does the next step depend unpredictably on the result of the previous one?</span><span class="ag-seg"><button type="button" data-v="1">yes</button><button type="button" data-v="0">no</button></span></div><div class="ag-q" data-q="2"><span>3. Is there a clear stopping condition?</span><span class="ag-seg"><button type="button" data-v="1">yes</button><button type="button" data-v="0">no</button></span></div></div>
  <div class="ag-verdict" id="decVerdict"></div>
  <div class="dt-table" style="margin:0"><table class="ag-tab"><tr><th>type</th><th>how it works</th><th>when it stops</th></tr><tr data-t="chat"><td>Chatbot</td><td>The user drives the flow</td><td>End of the session</td></tr><tr data-t="pipe"><td>Pipeline</td><td>A fixed list of steps</td><td>End of the list</td></tr><tr data-t="flow"><td>Workflow</td><td>A graph with conditions</td><td>End of the graph</td></tr><tr data-t="agent"><td>Agent</td><td>The LLM chooses an action at every step</td><td>Rules: budget, quality</td></tr></table></div>
</div>
<script>
(function () {
  var root = document.getElementById('decLive'); if (!root) return;
  var T = [["Answer a student’s question about a lecture", [1, 0, 1], "chat", "One question, one answer; the person asks the next question."], ["Export sales every morning and send a report to the chat", [1, 0, 1], "pipe", "The steps are always the same and go one after another: export, compute, send."], ["Process an incoming request: determine its type and pass it to the right department", [1, 0, 1], "flow", "The order is known, but there are branches: the request type chooses the branch of the graph. An LLM can sit in the “determine the type” node."], ["Find out why a test in the repository fails", [0, 1, 1], "agent", "What to read next depends on what the previous file contained. The stopping point is clear: the test passes."], ["Study the openclaw repository: common problems and time to close auth bugs", [0, 1, 1], "agent", "The running task of this article: what to search for becomes clear along the way, and the stopping point is when both numbers are there."], ["Improve the code until it becomes perfect", [0, 1, 0], "bad", "“Perfect” cannot be checked with code or a test."]];
  var cur = 4, ans = T[4][1].slice();
  var tasks = document.getElementById('decTasks');
  T.forEach(function (x, i) { var b = document.createElement('button'); b.type = 'button'; b.textContent = x[0];
    b.addEventListener('click', function () { cur = i; ans = x[1].slice(); draw(); }); tasks.appendChild(b); });
  root.querySelectorAll('.ag-q').forEach(function (row) { var q = +row.getAttribute('data-q');
    row.querySelectorAll('button').forEach(function (b) { b.addEventListener('click', function () { ans[q] = +b.getAttribute('data-v'); cur = -1; draw(); }); }); });
  function decide(a) {
    if (a[0]) return ['no', 0, null, 'Not an agent', 'The order of steps is known in advance. A fixed list (pipeline) or a graph with conditions (workflow) is enough; an LLM can sit inside individual steps.'];
    if (!a[1]) return ['no', 1, 'chat', 'Probably not an agent', 'The steps cannot be written down in advance, but they do not depend on the results either. Usually this means that a person drives the flow: a chatbot is enough.'];
    if (!a[2]) return ['bad', 2, null, 'An agent with no stopping condition', 'The steps depend on the results, but it is unclear when to finish. Such a loop spins until the budget runs out. First define a success check.'];
    return ['ok', 2, 'agent', 'An agent', 'The steps cannot be written down in advance, each one depends on the previous result, and the stopping point can be checked. This is a task for an agent loop.'];
  }
  var NAME = {chat: 'Not an agent: a chatbot', pipe: 'Not an agent: a pipeline', flow: 'Not an agent: a workflow'};
  function draw() {
    Array.prototype.forEach.call(tasks.children, function (b, i) { b.classList.toggle('is-on', i === cur); });
    var d = decide(ans);
    root.querySelectorAll('.ag-q').forEach(function (row, i) { row.classList.toggle('is-dec', i === d[1]);
      row.querySelectorAll('button').forEach(function (b) { b.classList.toggle('is-on', +b.getAttribute('data-v') === ans[i]); }); });
    var type = cur >= 0 ? T[cur][2] : d[2];
    var title = (cur >= 0 && NAME[type]) ? NAME[type] : d[3];
    var v = document.getElementById('decVerdict'); v.className = 'ag-verdict ' + d[0];
    v.innerHTML = '<b>' + title + '</b>' + d[4] + (cur >= 0 ? ' ' + T[cur][3] : '');
    root.querySelectorAll('tr[data-t]').forEach(function (tr) { tr.classList.toggle('is-hit', tr.getAttribute('data-t') === type); });
  }
  draw();
})();
</script>

<div class="callout">
  <strong>Key point of this part:</strong> an agent is justified when the order of steps cannot be described in advance, the next step depends on the result of the previous one, and there is a stopping condition you can check. If the order is known, a pipeline or a workflow with an LLM inside its nodes is more reliable and cheaper.
</div>

---


## Part 4. Anatomy of an agent

<p>
  An agent is a system of several parts around a model. This layout is called the reference agent: an LLM in the center, tools, memory and actions, including planning. Outside the agent is the environment it interacts with. We will see step by step how the parts come together and what they look like on our task.
</p>


<div class="stage" id="stageAnatomy" tabindex="0">
  <div class="stage-figure">
<svg id="ana" viewBox="0 0 960 430" role="img" aria-label="The reference agent: LLM, tools, memory, actions and environment"><style>#ana { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ana-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ana-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ana-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ana-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ana-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="20" y="20" width="620" height="385" rx="14" fill="none" stroke="#B8B2A6" stroke-width="1.5" stroke-dasharray="6 5"/><text x="40" y="46" font-size="14" fill="#5E5850" text-anchor="start" font-weight="700" letter-spacing="2">AGENT</text></g><g data-key="llm"><rect x="220" y="50" width="220" height="70" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="330" y="82" font-size="22" fill="#111111" text-anchor="middle" font-weight="700">LLM</text><text x="330" y="103" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">reads text, writes text</text></g><g data-key="tools"><path d="M 262 122 L 182 166" stroke="#5E5850" stroke-width="1.6" marker-start="url(#ana-arw)" marker-end="url(#ana-arw)"/><rect x="40" y="170" width="250" height="120" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="165" y="196" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Tools</text><g data-key="tools-gen" data-only="1"><text x="165" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">web search, database</text><text x="165" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">our API, external API</text><text x="165" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">console, files, code</text></g><g data-key="tools-ex" data-only="1"><text x="165" y="228" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">list_labels()</text><text x="165" y="254" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(…)</text><text x="165" y="280" font-size="13.5" fill="#1F47B0" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(code)</text></g></g><g data-key="mem"><path d="M 398 122 L 478 166" stroke="#5E5850" stroke-width="1.6" marker-start="url(#ana-arw)" marker-end="url(#ana-arw)"/><rect x="370" y="170" width="250" height="120" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="495" y="196" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Memory</text><g data-key="mem-gen" data-only="1"><text x="495" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">short-term: context</text><text x="495" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">long-term: knowledge,</text><text x="495" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">preferences, experience</text></g><g data-key="mem-ex" data-only="1"><text x="495" y="224" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">step history of the task</text><text x="495" y="248" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">note from the last run:</text><text x="495" y="272" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">label “authentication”</text></g></g><g data-key="act"><line x1="330" y1="122" x2="330" y2="316" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ana-arw)"/><rect x="220" y="320" width="220" height="70" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="330" y="348" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Actions</text><g data-key="act-gen" data-only="1"><text x="330" y="372" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">plan, decision, adaptation</text></g><g data-key="act-ex" data-only="1"><text x="330" y="372" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">GitHub query, calculation</text></g></g><g data-key="env"><rect x="700" y="50" width="240" height="340" rx="12" fill="#FBFAF7" stroke="#8A8A95" stroke-width="1.3" stroke-dasharray="5 4"/><text x="820" y="80" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Environment</text><line x1="698" y1="85" x2="444" y2="85" stroke="#3576C0" stroke-width="1.8" marker-end="url(#ana-arb)"/><text x="570" y="76" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="400">observation</text><line x1="442" y1="355" x2="696" y2="355" stroke="#C30B0A" stroke-width="1.8" marker-end="url(#ana-arr)"/><text x="570" y="346" font-size="13" fill="#C30B0A" text-anchor="middle" font-weight="400">action</text><g data-key="env-gen" data-only="1"><text x="820" y="130" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">everything the agent</text><text x="820" y="154" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">works with: files, sites,</text><text x="820" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">databases, people</text><text x="820" y="300" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">feedback:</text><text x="820" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">are we closer</text><text x="820" y="344" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">to the goal</text></g><g data-key="env-ex" data-only="1"><text x="820" y="130" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">openclaw repository:</text><text x="820" y="154" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">issues, labels, open</text><text x="820" y="178" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">and close dates</text><text x="820" y="300" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">feedback:</text><text x="820" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">5 issues found,</text><text x="820" y="344" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="400">number computed</text></g></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame llm tools-gen mem-gen act-gen env-gen" data-focus="llm">
      <div class="step-kicker">Step 1 · the core</div>
      <h4>An LLM reads text and writes text</h4>
      <p>At the center of the agent is the same model as in the articles on GPT and decoding: given a context, it outputs the next token. On its own it does not see files, does not go online and does not remember the last conversation. Everything it knows about the task has to be in its context.</p><p>The other four parts of the diagram turn this text in and text out into work with the outside world.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools tools-gen mem-gen act-gen env-gen" data-focus="tools">
      <div class="step-kicker">Step 2 · tools</div>
      <h4>Tools: functions the model asks to call</h4>
      <p>A tool is described by a name, a purpose and parameters. The model writes text like “call search_issues with label X”, the program around the model makes the call and returns the result as text. Anything with a clear input and output can be a tool: web search, a database query, your own or someone else’s API, a console in an isolated environment.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem tools-gen mem-gen act-gen env-gen" data-focus="mem">
      <div class="step-kicker">Step 3 · memory</div>
      <h4>Memory: short-term in the context, long-term outside</h4>
      <p>Short-term memory is the context: the task, past steps, tool results. The context window is finite, and a long task will sooner or later not fit into it (Part 6). Long-term memory lies outside the model, in a file or a database, and is loaded into the context by search.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act tools-gen mem-gen act-gen env-gen" data-focus="act">
      <div class="step-kicker">Step 4 · actions</div>
      <h4>Actions: plan, decide, execute, adapt</h4>
      <p>At every step the model decides what to do next: write or fix a plan, call a tool, answer the user. Adapting means changing what you do after feedback: the tool returned an empty list, so the query has to be rewritten.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act env tools-gen mem-gen act-gen env-gen" data-focus="env">
      <div class="step-kicker">Step 5 · the environment</div>
      <h4>The environment responds to actions with observations</h4>
      <p>The environment is everything the agent works with. The agent takes an action, the environment changes or responds, the response enters the context as an observation, and it shows whether the agent is closer to the goal.</p><p>In reinforcement learning these three things are called observation, action and reward. For an LLM agent the reward is usually a check and not a number: the tests passed, the answer was found.</p>
    </div>
    <div class="step-panel" data-on="frame llm tools mem act env tools-ex mem-ex act-ex env-ex" data-focus="tools-ex mem-ex act-ex env-ex">
      <div class="step-kicker">Step 6 · on our task</div>
      <h4>The same five parts on the auth bug question</h4>
      <p>The task: how many days on average it takes to close auth bugs in openclaw. Tools: <code>list_labels</code>, <code>search_issues</code>, <code>python</code>. Environment: a repository with issues and dates. Memory: the step history of this task and a note from the last run about the name of the label.</p><p>The labels inside the boxes have changed, but the diagram is the same. That is what the reference agent means: the set of parts does not depend on the task, only their content changes.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> an agent consists of an LLM, tools, memory and actions and interacts with the environment in an “observation, action, feedback” loop. The set of parts is the same for any task: here the tools are <code>list_labels</code>, <code>search_issues</code>, <code>python</code>, the environment is the repository, and memory holds the step history and the name of the label.
</div>

---


## Part 5. How a model calls a tool

<p>
  Beginners are usually puzzled by how a text generator sends an HTTP request. It does not send one: the model writes text that describes a call, and an ordinary program around the model executes it. We will go step by step through one <code>search_issues</code> call: who writes what, and what ends up in the model’s context.
</p>


<div class="stage" id="stageCall" tabindex="0">
  <div class="stage-figure">
<svg id="cal" viewBox="0 0 960 520" role="img" aria-label="One tool call: the model writes the text of the call, the program validates and executes it, the result returns to the context"><style>#cal { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="cal-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cal-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cal-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="cal-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="cal-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="lanes"><rect x="50" y="16" width="200" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="150" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Model</text><text x="150" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM</text><line x1="150" y1="74" x2="150" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="lanes"><rect x="380" y="16" width="200" height="56" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="480" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Program</text><text x="480" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">harness</text><line x1="480" y1="74" x2="480" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="lanes"><rect x="710" y="16" width="200" height="56" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="810" y="41" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">GitHub API</text><text x="810" y="62" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">environment</text><line x1="810" y1="74" x2="810" y2="300" stroke="#B8B2A6" stroke-width="1.4" stroke-dasharray="5 4"/></g><g data-key="a1"><line x1="476" y1="98" x2="154" y2="98" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="315" y="90" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">tool descriptions and the task</text></g><g data-key="a2"><line x1="154" y1="140" x2="476" y2="140" stroke="#3576C0" stroke-width="1.8" marker-end="url(#cal-arb)"/><text x="315" y="132" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">text with a call</text></g><g data-key="a3"><line x1="484" y1="182" x2="806" y2="182" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="645" y="174" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">HTTP request</text></g><g data-key="a4"><line x1="806" y1="224" x2="484" y2="224" stroke="#8F7406" stroke-width="1.8" marker-end="url(#cal-ary)"/><text x="645" y="216" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">JSON: 5 issues</text></g><g data-key="a5"><line x1="476" y1="266" x2="154" y2="266" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cal-arw)"/><text x="315" y="258" font-size="13.5" fill="#111111" text-anchor="middle" font-weight="400">a tool message in the context</text></g><g data-key="panel"><rect x="30" y="316" width="900" height="190" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TOOL DESCRIPTION IN THE SYSTEM MESSAGE</text><text x="50" y="374" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;name&quot;: &quot;search_issues&quot;,</text><text x="50" y="400" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;description&quot;: &quot;Search repository issues by label&quot;,</text><text x="50" y="426" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;parameters&quot;: {&quot;label&quot;: &quot;string: label name&quot;,</text><text x="50" y="452" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">                &quot;state&quot;: &quot;open or closed&quot;}}</text></g><g data-key="p2" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE MODEL’S ANSWER</text><text x="50" y="374" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">{&quot;tool&quot;: &quot;search_issues&quot;,</text><text x="50" y="400" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> &quot;args&quot;: {&quot;label&quot;: &quot;authentication&quot;,</text><text x="50" y="426" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">          &quot;state&quot;: &quot;closed&quot;}}</text><text x="560" y="374" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">Ordinary text that the model</text><text x="560" y="398" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">generated token by token,</text><text x="560" y="422" font-size="14.5" fill="#5E5850" text-anchor="start" font-weight="400">like any other answer.</text></g><g data-key="p3" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">VALIDATION AND EXECUTION</text><text x="50" y="374" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ the tool search_issues is on the list</text><text x="50" y="399" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ label: a string</text><text x="50" y="424" font-size="14.5" fill="#5F9420" text-anchor="start" font-weight="400">✓ state: one of open, closed</text><text x="50" y="470" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">GET /repos/openclaw/openclaw/issues?labels=authentication&amp;state=closed</text></g><g data-key="p4" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">GITHUB RESPONSE (SHORTENED)</text><text x="50" y="374" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">[{&quot;number&quot;: 101, &quot;created_at&quot;: &quot;2026-03-03&quot;, &quot;closed_at&quot;: &quot;2026-03-05&quot;, …},</text><text x="50" y="400" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> {&quot;number&quot;: 118, &quot;created_at&quot;: &quot;2026-03-10&quot;, &quot;closed_at&quot;: &quot;2026-03-19&quot;, …},</text><text x="50" y="426" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre"> … 3 more issues …]</text><text x="50" y="470" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">The full API response is dozens of times longer: texts, authors, links. The program keeps the fields it needs.</text></g><g data-key="p5" data-only="1"><text x="50" y="342" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">CONTEXT BEFORE THE NEXT MODEL CALL</text><text x="50" y="374" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">system:    role, tool descriptions</text><text x="50" y="400" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">user:      task</text><text x="50" y="426" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, …}</text><text x="50" y="452" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool:      5 issues: number, opened, closed</text></g><g data-key="p6" data-only="1"><text x="50" y="342" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">AN ERROR IS ALSO AN OBSERVATION</text><text x="50" y="374" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, &quot;args&quot;: {&quot;label&quot;: &quot;auth&quot;, &quot;state&quot;: &quot;done&quot;}}</text><text x="50" y="404" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">tool:      error: state must be open or closed</text><text x="50" y="434" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">assistant: {&quot;tool&quot;: &quot;search_issues&quot;, &quot;args&quot;: {&quot;label&quot;: &quot;auth&quot;, &quot;state&quot;: &quot;closed&quot;}}</text><text x="50" y="478" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">The program does not crash, it returns the error text to the model. At the next step the model fixes the call.</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lanes a1 panel p1" data-focus="a1">
      <div class="step-kicker">Step 1 · the description</div>
      <h4>The program tells the model about the tools</h4>
      <p>There are three participants: the model, the program around it (called the harness) and an external system, here the GitHub API. The model talks only to the program.</p><p>Before the first call the program puts a description of each tool into the system message: its name, what it does and what parameters it has. The description format is JSON: text made of “key: value” pairs in curly braces. From this description the model learns that such a tool exists.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 panel p2" data-focus="a2">
      <div class="step-kicker">Step 2 · the call</div>
      <h4>The model answers with the text of a call</h4>
      <p>The model cannot press buttons or send requests. It writes an answer, and this answer turns out to be JSON with a tool name and arguments. Modern models are specially fine-tuned to write such calls, and provider APIs return them in a separate field, but it is still generated text.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 panel p3" data-focus="a3">
      <div class="step-kicker">Step 3 · execution</div>
      <h4>The program validates the call and executes it</h4>
      <p>The program parses the JSON, checks that the tool exists and the arguments have the right types, and only then makes a real HTTP request to GitHub. Permissions are checked here too: the program decides what the model may call and what it may not (for example, deleting repositories).</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 panel p4" data-focus="a4">
      <div class="step-kicker">Step 4 · the result</div>
      <h4>The external system responds</h4>
      <p>GitHub returns JSON with a list of issues. In the API response each issue takes kilobytes: title, body, author, links. A good tool gives the model only the fields it needs, otherwise five issues will eat thousands of context tokens.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 a5 panel p5" data-focus="a5">
      <div class="step-kicker">Step 5 · into the context</div>
      <h4>The result becomes a message in the context</h4>
      <p>The program appends the result to the context as a message with the role <code>tool</code> and calls the model again. The model will read the whole context anew, including its own call and the result, and decide what to do next.</p><p>This completes one agent step: the text of a call from the model, execution by the program, the text of the result back.</p>
    </div>
    <div class="step-panel" data-on="lanes a1 a2 a3 a4 a5 panel p6" data-focus="p6">
      <div class="step-kicker">Step 6 · an error</div>
      <h4>A bad call does not break the agent</h4>
      <p>The model can make a mistake: mix up a parameter, invent a value. If the program crashes on such a mistake, the agent stops. So the error is returned to the model in the same <code>tool</code> message: “state must be open or closed”. The model reads it and writes a corrected call at the next step.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  Here are the roles in one table: of the four fields the model writes only one.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>field</th><th>who writes it</th><th>what it is</th></tr>
  <tr><td><code>name</code>, <code>description</code>, <code>parameters</code></td><td>developer</td><td>tool description: name, purpose, parameters with types; it sits in the system message</td></tr>
  <tr><td><code>tool</code>, <code>args</code></td><td>model</td><td>text of the call: which tool and with which parameter values</td></tr>
  <tr><td>validation, HTTP request</td><td>program</td><td>parses the call, checks types and permissions, makes the real request</td></tr>
  <tr><td><code>tool</code> message</td><td>program</td><td>the result or the error text, appended to the context for the next model call</td></tr>
</table></div>

<div class="callout-blue">
<p><b>Reference: JSON and API</b></p>
<p>JSON (JavaScript Object Notation) stores data as text: pairs <code>"key": value</code> in curly braces, lists in square brackets. It is equally easy for a model to write and for a program to read, so tool descriptions, calls and GitHub responses are all written in JSON. An API (application programming interface) is a set of requests that a program can send to a service: GitHub has a request “give me the repository issues with this label”.</p>
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a tool is described by a name, a purpose and parameters in the system message; the model writes JSON with a name and arguments; the program validates the call, executes it and appends the result to the context as a <code>tool</code> message. An error is also returned to the model as text, and at the next step it fixes the call.
</div>

---


## Part 6. Memory

<p>
  A model has no memory in the usual sense: it keeps nothing between calls. Everything the agent “remembers” is in two places. Short-term memory is the context: the system message, the task, all past thoughts, calls and observations. The program sends all of them to the model on every call. Long-term memory lies outside, in a file or a database: knowledge about the project, user preferences, findings from past runs. It gets into the context when the program puts it there.
</p>

<p>
  Short-term memory has a limit: the model’s context window. Every agent step fills it, and a long task will sooner or later not fit. We will see step by step how the context fills up, what to do when the window runs out, and where long-term memory is stored.
</p>


<div class="stage" id="stageMemory" tabindex="0">
  <div class="stage-figure">
<svg id="mem" viewBox="0 0 960 470" role="img" aria-label="The agent’s context as a bar of tokens: growth by step, window overflow and three ways to free up space"><style>#mem { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="mem-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="mem-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="mem-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="mem-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="mem-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="axis"><line x1="40" y1="138" x2="852" y2="138" stroke="#B8B2A6" stroke-width="1"/><line x1="40" y1="134" x2="40" y2="142" stroke="#5E5850" stroke-width="1"/><text x="40" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="230" y1="134" x2="230" y2="142" stroke="#5E5850" stroke-width="1"/><text x="230" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">2 000</text><line x1="420" y1="134" x2="420" y2="142" stroke="#5E5850" stroke-width="1"/><text x="420" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">4 000</text><line x1="610" y1="134" x2="610" y2="142" stroke="#5E5850" stroke-width="1"/><text x="610" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">6 000</text><line x1="800" y1="134" x2="800" y2="142" stroke="#5E5850" stroke-width="1"/><text x="800" y="158" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">8 000</text><line x1="800" y1="52" x2="800" y2="142" stroke="#111111" stroke-width="2" stroke-dasharray="6 4"/><text x="800" y="46" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">window: 8 000 tokens</text><text x="40" y="46" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">the context the model reads at this step</text></g><g data-key="b1" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">system</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">task</text><rect x="133.5" y="74" width="666.5" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="466.75" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">free</text></g><g data-key="b2" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">system</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">task</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="600.95" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="499.52" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">free</text></g><g data-key="b3" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">system</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">task</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="789" y="74" width="11" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/></g><g data-key="b4" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">system</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">task</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="789" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="797.55" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="826.05" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="800" y="70" width="56.55" height="64" rx="4" fill="none" stroke="#C30B0A" stroke-width="2.4"/><text x="862.55" y="107" font-size="13" fill="#C30B0A" text-anchor="start" font-weight="700">does not fit</text></g><g data-key="b5" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">system</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">task</text><rect x="133.5" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="142.05" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="170.55" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="199.05" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="207.6" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="236.1" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="264.6" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="273.15" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="301.65" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">4</text><rect x="330.15" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="338.7" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="367.2" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">5</text><rect x="395.7" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="404.25" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="432.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">6</text><rect x="461.25" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="469.8" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="498.3" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">7</text><rect x="526.8" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="535.35" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="563.85" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">8</text><rect x="592.35" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="600.9" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="629.4" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="657.9" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="666.45" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="694.95" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="723.45" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="732" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="760.5" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="789" y="74" width="11" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="852" y="176" font-size="12.5" fill="#9C0908" text-anchor="end" font-weight="700">step 1 dropped</text></g><g data-key="b6" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">system</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="129.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">task</text><rect x="133.5" y="74" width="12.75" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="141.75" y="176" font-size="12" fill="#5F9420" text-anchor="middle" font-weight="700">summary</text><rect x="147.75" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="156.3" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="184.8" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">9</text><rect x="213.3" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="221.85" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="250.35" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">10</text><rect x="278.85" y="74" width="7.05" height="56" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><rect x="287.4" y="74" width="55.5" height="56" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.3"/><text x="315.9" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">11</text><rect x="344.4" y="74" width="455.6" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="572.2" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">free</text></g><g data-key="b7" data-only="1"><rect x="40" y="74" width="84" height="56" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.3"/><text x="82.75" y="107" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">system</text><rect x="125.5" y="74" width="6.5" height="56" rx="3" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.3"/><text x="129.5" y="176" font-size="12" fill="#9C0908" text-anchor="middle" font-weight="700">note</text><rect x="133.5" y="74" width="6.5" height="56" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="137.5" y="66" font-size="12" fill="#3576C0" text-anchor="middle" font-weight="700">task</text><rect x="141.5" y="74" width="658.5" height="56" rx="3" fill="none" stroke="#B8B2A6" stroke-width="1.2" stroke-dasharray="4 3"/><text x="470.75" y="107" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">free</text></g><g data-key="formula"><rect x="40" y="214" width="270" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="58" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">SHORT-TERM MEMORY</text><foreignObject x="50" y="252" width="250" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400"><span><span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span></span></div></foreignObject><rect x="58" y="305" width="18" height="18" rx="3" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.2"/><text x="86" y="319" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">system: role, tools</text><rect x="58" y="335" width="18" height="18" rx="3" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.2"/><text x="86" y="349" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">the user’s task</text><rect x="58" y="365" width="18" height="18" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1.2"/><text x="86" y="379" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">thought and call</text><rect x="58" y="395" width="18" height="18" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.2"/><text x="86" y="409" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">observation (step number)</text></g><g data-key="opts"><rect x="330" y="214" width="300" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="348" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">WHEN THE WINDOW RUNS OUT</text></g><g data-key="opt1"><text x="348" y="270" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">1. do nothing</text><text x="366" y="291" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">the request is too long,</text><text x="366" y="309" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">the API returns an error</text></g><g data-key="opt2"><text x="348" y="330" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">2. drop old steps</text><text x="366" y="351" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">system and task</text><text x="366" y="369" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">are pinned</text></g><g data-key="opt3"><text x="348" y="390" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">3. compress to a summary</text><text x="366" y="411" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">facts from old steps</text><text x="366" y="429" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">in a few lines</text></g><g data-key="ltm"><rect x="650" y="214" width="270" height="236" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="668" y="240" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">LONG-TERM MEMORY</text><rect x="668" y="258" width="234" height="96" rx="8" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><text x="682" y="280" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">notes.md</text><text x="682" y="306" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">auth bug label:</text><text x="682" y="326" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">authentication</text><text x="668" y="386" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">a file outside the model;</text><text x="668" y="405" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">on a new run its text goes</text><text x="668" y="424" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">into the system message</text></g><g data-key="ltm-up" data-only="1"><path d="M 890 256 L 890 172 L 162 172" fill="none" stroke="#C30B0A" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#mem-arr)"/></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="axis b1 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">Step 1 · the start</div>
      <h4>Before the first step the window holds the system message and the task</h4>
      <p>The bar shows everything the model will read on the next call, in tokens. Before the first step it holds the system message (the role and the tool descriptions, 900 tokens) and the task (60). Together <span class="math-inline" data-tex="c_0 = 900 + 60 = 960"></span> tokens out of 8 000: the window is almost empty.</p><p>The lower panels are dimmed for now: we will need the growth formula, the ways to free up space and long-term memory at the next steps.</p>
    </div>
    <div class="step-panel" data-on="axis b2 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">Step 2 · one step</div>
      <h4>Every step appends a thought and an observation</h4>
      <p>An agent step leaves two pieces in the context: a thought with a tool call (90 tokens, green) and an observation (600, yellow). Together <span class="math-inline" data-tex="\Delta = 90 + 600 = 690"></span>. After the first step <span class="math-inline" data-tex="c_1 = 960 + 690 = 1 650"></span>.</p><p>Nothing is removed on its own: at the second step the model will again read the system message, the task and the whole first step.</p>
    </div>
    <div class="step-panel" data-on="axis b3 formula opts opt1 opt2 opt3 ltm" data-focus="formula">
      <div class="step-kicker">Step 3 · 10 steps</div>
      <h4>Ten steps still fit</h4>
      <p>By the formula <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>: <span class="math-inline" data-tex="c_{10} = 960 + 10\cdot690 = 7 860"></span>. There are 140 tokens left before the edge of the window, less than one step.</p>
    </div>
    <div class="step-panel" data-on="axis b4 formula opts opt1 opt2 opt3 ltm" data-focus="opt1">
      <div class="step-kicker">Step 4 · overflow</div>
      <h4>The eleventh step does not fit</h4>
      <p><span class="math-inline" data-tex="c_{11} = 960 + 11\cdot690 = 8 550 > 8 000"></span>. The red frame crosses the dashed edge of the window. If we do nothing, the API will reject the request, and the agent will stop with an error in the middle of the task. So part of the context has to go.</p>
    </div>
    <div class="step-panel" data-on="axis b5 formula opts opt1 opt2 opt3 ltm" data-focus="opt2">
      <div class="step-kicker">Step 5 · drop</div>
      <h4>Drop the oldest step, keep the task</h4>
      <p>The first way: pin the system message and the task and drop the oldest steps. Without step 1 the window holds 7 860 tokens again.</p><p>Pinning the beginning is required. If you simply cut from the start, the tool descriptions go first and the task goes after them: the agent keeps working without knowing what it is doing. You can see this in the widget below with the option “cut the oldest”.</p>
    </div>
    <div class="step-panel" data-on="axis b6 formula opts opt1 opt2 opt3 ltm" data-focus="opt3">
      <div class="step-kicker">Step 6 · compress</div>
      <h4>Compress old steps into a summary</h4>
      <p>The second way: ask the model to retell steps 1–8 briefly and replace them with a summary of 150 tokens: “found 5 issues, the label is authentication, the dates are such and such”. The window now holds the system message, the task, the summary and the last three steps: <span class="math-inline" data-tex="960 + 150 + 3\cdot690 = 3 180"></span>.</p><p>The details of old steps are lost, so the summary is asked to keep what will be needed later: facts found, decisions made, open questions.</p>
    </div>
    <div class="step-panel" data-on="axis b7 formula opts opt1 opt2 opt3 ltm ltm-up" data-focus="ltm ltm-up">
      <div class="step-kicker">Step 7 · a new run</div>
      <h4>Long-term memory is stored outside the window</h4>
      <p>When the task is solved, the whole context is thrown away. So that the next run does not have to look for the label again, the harness saves the finding to a notes file and puts its text into the system message on a new run. The note takes about 40 tokens and saves the agent the step with the list of labels.</p><p>Rules files of coding agents work this way: a short text about the project that the agent reads at the start of every session.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


### Working it out by hand: when the window runs out

<p>
  We take the sizes from Part 8: the system message and the task take <span class="math-inline" data-tex="c_0 = 960"></span> tokens, and each agent step appends a thought with a call (90) and an observation (600), <span class="math-inline" data-tex="\Delta = 690"></span> in total. Let the model’s window be <span class="math-inline" data-tex="W = 8 000"></span> tokens: real models have windows dozens of times larger, but their observations are longer too.
</p>


<div class="worked-example">
<div class="worked-label">Context length after k steps</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="c_k = c_0 + k\,\Delta"></div><div class="worked-trace-note">every step adds the same number of tokens</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="c_k = 960 + 690\,k"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 10</div><div class="math-display worked-trace-math" data-tex="c_{10} = 960 + 690\cdot 10 = 7\,860 \le 8\,000"></div><div class="worked-trace-note">still fits</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">k = 11</div><div class="math-display worked-trace-math" data-tex="c_{11} = 960 + 690\cdot 11 = 8\,550 > 8\,000"></div><div class="worked-trace-note">does not fit</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">limit</div><div class="math-display worked-trace-math" data-tex="k \le \frac{W - c_0}{\Delta} = \frac{8\,000 - 960}{690} = \frac{7\,040}{690} \approx 10.2"></div><div class="worked-trace-note">10 whole steps fit</div></div>
</div>
<p class="worked-reading">At step 11 something has to be dropped. The widget below shows three ways to do it and what each of them breaks.</p>
</div>

<div class="sv-live" id="winLive">
  <div class="sv-live-head"><strong>Interactive: the context window</strong>
    <p>The agent takes steps, and each one appends a thought with a call (90 tokens) and an observation (600) to the context. The model’s window is 8 000 tokens. Choose what to do when the context no longer fits.</p></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-live-figure"><svg id="winSvg" viewBox="0 0 720 150" role="img" aria-label="What the agent’s context consists of and the edge of the window"></svg></div>
    <div class="sv-controls">
      <div class="sv-control"><label for="winK"><span>agent steps</span> <output id="winKOut"></output></label><input id="winK" type="range" min="0" max="20" value="8" step="1"></div>
      <div class="sv-btns" id="winMode" style="grid-column: span 2"></div>
      <div class="sv-metrics">
        <div class="sv-metric"><span>tokens in the context</span><strong id="winLen">—</strong></div>
        <div class="sv-metric"><span>whole steps kept</span><strong id="winSteps">—</strong></div>
        <div class="sv-metric"><span>steps lost</span><strong id="winGone">—</strong></div>
        <div class="sv-metric"><span>tools visible</span><strong id="winSys">—</strong></div>
        <div class="sv-metric"><span>task visible</span><strong id="winTask">—</strong></div>
        <div class="sv-metric"><span>model call</span><strong id="winOk">—</strong></div>
      </div>
      <p class="sv-note" id="winNote"></p>
    </div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('winSvg'); if (!svg) return;
  var WIN = 8000, SYS = 900, TASK = 60, TH = 90, OB = 600, SUM = 150, KEEP = 3;
  var MODES = [['none', 'do nothing'], ['cut', 'cut the oldest'], ['pin', 'cut old steps, keep the task'], ['sum', 'compress old steps into a summary']];
  var mode = 'pin', k = document.getElementById('winK'), out = document.getElementById('winKOut');
  var mb = document.getElementById('winMode');
  MODES.forEach(function (m) { var b = document.createElement('button'); b.type = 'button'; b.textContent = m[1]; b.dataset.m = m[0];
    b.addEventListener('click', function () { mode = m[0]; draw(); }); mb.appendChild(b); });
  k.addEventListener('input', draw);
  function el(n, a, t) { var e = document.createElementNS('http://www.w3.org/2000/svg', n); for (var q in a) e.setAttribute(q, a[q]); if (t !== undefined) e.textContent = t; return e; }
  function th(n) { return String(n).replace(/\B(?=(\d{3})+(?!\d))/g, '\u00a0'); }
  function build(n) {
    var seg = [{t: 'sys', n: SYS}, {t: 'task', n: TASK}], gone = 0, sums = 0;
    for (var i = 1; i <= n; i++) {
      seg.push({t: 'step', n: TH + OB, i: i});
      var tot = seg.reduce(function (s, x) { return s + x.n; }, 0);
      if (tot <= WIN || mode === 'none') continue;
      if (mode === 'cut') { while (tot > WIN) { var x = seg.shift(); tot -= x.n; if (x.t === 'step') gone++; } }
      if (mode === 'pin') { while (tot > WIN) { var j = seg.findIndex(function (x) { return x.t === 'step'; }); tot -= seg[j].n; seg.splice(j, 1); gone++; } }
      if (mode === 'sum') {
        var steps = seg.filter(function (x) { return x.t === 'step'; }), old = steps.slice(0, steps.length - KEEP);
        sums += old.length;
        seg = seg.filter(function (x) { return x.t !== 'step' && x.t !== 'sum' || (x.t === 'step' && old.indexOf(x) < 0); });
        seg.splice(2, 0, {t: 'sum', n: SUM, c: sums});
      }
    }
    return {seg: seg, gone: gone, sums: sums};
  }
  var COL = {sys: ['#EFEDE5', '#B8B2A6'], task: ['#E6EEF8', '#3576C0'], step: ['#F3E8B8', '#C29E08'], sum: ['#E6F2D8', '#73B222']};
  function draw() {
    var n = +k.value; out.textContent = n;
    Array.prototype.forEach.call(mb.children, function (b) { b.classList.toggle('is-on', b.dataset.m === mode); });
    var r = build(n), tot = r.seg.reduce(function (s, x) { return s + x.n; }, 0);
    var scale = 640 / Math.max(WIN, tot), x = 40;
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 720, height: 150, fill: '#FFFFFF'}));
    r.seg.forEach(function (s) { var w = s.n * scale;
      svg.appendChild(el('rect', {x: x, y: 40, width: Math.max(w - 1.5, 1), height: 46, fill: COL[s.t][0], stroke: COL[s.t][1], 'stroke-width': 1.2, rx: 3}));
      var lab = s.t === 'sys' ? 'system' : s.t === 'task' ? '' : s.t === 'sum' ? 'summary' : (w > 22 ? String(s.i) : '');
      if (lab && w > 18) svg.appendChild(el('text', {x: x + w / 2, y: 68, 'font-size': 12.5, 'text-anchor': 'middle', fill: '#111111'}, lab));
      x += w; });
    var wx = 40 + WIN * scale, over = tot > WIN;
    svg.appendChild(el('line', {x1: wx, y1: 26, x2: wx, y2: 100, stroke: over ? '#C30B0A' : '#111111', 'stroke-width': 2, 'stroke-dasharray': '5 3'}));
    svg.appendChild(el('text', {x: wx, y: 18, 'font-size': 12.5, 'text-anchor': wx > 640 ? 'end' : 'middle', fill: over ? '#C30B0A' : '#111111'}, 'window ' + th(WIN)));
    svg.appendChild(el('text', {x: 40, y: 122, 'font-size': 12.5, fill: '#5E5850'}, 'gray: system and tools · blue: task · yellow: steps (number inside) · green: summary'));
    var steps = r.seg.filter(function (s) { return s.t === 'step'; }).length;
    var hasSys = r.seg.some(function (s) { return s.t === 'sys'; }), hasTask = r.seg.some(function (s) { return s.t === 'task'; });
    document.getElementById('winLen').textContent = th(tot);
    document.getElementById('winSteps').textContent = steps + ' of ' + n;
    document.getElementById('winGone').textContent = mode === 'sum' ? r.sums + ' (in the summary)' : String(r.gone);
    document.getElementById('winSys').textContent = hasSys ? 'yes' : 'no';
    document.getElementById('winTask').textContent = hasTask ? 'yes' : 'no';
    document.getElementById('winOk').textContent = over ? 'error' : 'passes';
    var note = over ? 'The context is longer than the window: the API will reject this request, and the agent will stop with an error.' :
      !hasSys ? 'The beginning is cut off: the model no longer sees the tool descriptions' + (hasTask ? '' : ' or the task itself') + '. The steps go on, but the agent is working blind.' :
      mode === 'sum' && r.sums ? 'Old steps are replaced with a short summary: their facts are kept in ' + SUM + ' tokens, the details are lost.' :
      r.gone ? 'The task and the tools are in place, the oldest steps are dropped completely.' : 'Everything fits: the context grows by ' + (TH + OB) + ' tokens per step.';
    document.getElementById('winNote').textContent = note;
  }
  draw();
})();
</script>

<p>
  Drag the slider to 11 steps and compare the options. If you do nothing, the request will not go through. If you cut the oldest part, the tool descriptions go first and the task after them, and the agent keeps working without knowing what it is doing. That is why the system message and the task are pinned and old steps are dropped. Compressing into a summary keeps the main facts from old steps (5 issues found, the label is called authentication) in a few hundred tokens.
</p>

<p>
  Long-term memory solves a different problem: carrying knowledge from one run to the next. If last time the agent found out that the label is called <code>authentication</code> and not <code>auth</code>, this line can be written to a notes file and put into the system message on the next run. Rules files of coding agents work this way (Part 11): a short text about the project that the agent reads at the start of every session.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> an agent’s short-term memory is its context, and it grows at every step: <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>, here <span class="math-inline" data-tex="c_k = 960 + 690\,k"></span>, and a window of 8 000 tokens runs out at step 11. Then you drop or compress old steps, but never the system message or the task. Long-term memory is stored outside the model and enters the context as text.
</div>

---


## Part 7. The harness: everything around the model

<p>
  Agent demos promise that an agent will solve any task and write any code. In practice it does not always succeed, and not on every task, and a lot has to be reworked. What people usually rework is the program around the model rather than the model. This program is called the harness (agentic harness), literally the gear put on a horse.
</p>

<p>
  An agent equals a model plus a harness. The model decides what to do; the harness builds the window, sends it to the model, executes tool calls and decides when the loop is over. We will see step by step how they work together, what the harness cannot do by default, and how these gaps are closed.
</p>


<div class="stage" id="stageHarness" tabindex="0">
  <div class="stage-figure">
<svg id="har" viewBox="0 0 960 500" role="img" aria-label="An agent as a model plus a harness: the loop of tool calls, the exit on an answer without a call, and the gaps in the harness"><style>#har { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="har-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="har-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="har-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="har-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="har-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frame"><rect x="170" y="40" width="570" height="384" rx="4" fill="none" stroke="#111111" stroke-width="1.5" stroke-dasharray="6 4"/><rect x="186" y="30" width="252" height="22" rx="3" fill="#111111" stroke="#111111" stroke-width="0"/><text x="312" y="46" font-size="12.5" fill="#FFFFFF" text-anchor="middle" font-weight="700">AGENT = MODEL + HARNESS</text></g><g data-key="you"><circle cx="80" cy="200" r="34" fill="#FFFFFF" stroke="#111111" stroke-width="2"/><text x="80" y="206" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">you</text></g><g data-key="h"><rect x="230" y="150" width="210" height="100" rx="10" fill="#EFEDE5" stroke="#111111" stroke-width="1.5"/><text x="335" y="197" font-size="19" fill="#111111" text-anchor="middle" font-weight="700">Harness</text><text x="335" y="218" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">harness</text></g><g data-key="m"><circle cx="625" cy="200" r="66" fill="#E6F2D8" stroke="#73B222" stroke-width="2"/><text x="625" y="198" font-size="19" fill="#111111" text-anchor="middle" font-weight="700">Model</text><text x="625" y="220" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">LLM</text></g><g data-key="tool"><rect x="240" y="330" width="190" height="60" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="335" y="365.6" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">tool</text></g><g data-key="ans"><rect x="785" y="166" width="155" height="68" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="862.5" y="197" font-size="18" fill="#111111" text-anchor="middle" font-weight="700">Answer</text><text x="862.5" y="218" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">text without a call</text><rect x="822" y="246" width="82" height="24" rx="3" fill="#111111" stroke="#111111" stroke-width="0"/><text x="863" y="263" font-size="12.5" fill="#FFFFFF" text-anchor="middle" font-weight="700">EXIT</text></g><g data-key="a1"><line x1="116" y1="200" x2="226" y2="200" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="126" y="172" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="135" y="186" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">1</text><text x="150" y="186" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">task</text></g><g data-key="a2"><line x1="442" y1="172" x2="557" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="448" y="146" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="457" y="160" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">2</text><text x="472" y="160" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">whole window</text></g><g data-key="a3"><line x1="557" y1="230" x2="444" y2="230" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="448" y="238" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="457" y="252" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">3</text><text x="472" y="252" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">call</text><rect x="452" y="260" width="140" height="24" rx="3" fill="#F3E8B8" stroke="#8F7406" stroke-width="1"/><text x="522" y="277" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(…)</text></g><g data-key="a4"><line x1="290" y1="252" x2="290" y2="326" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="252" y="282" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="261" y="296" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">4</text><text x="246" y="292" font-size="13" fill="#111111" text-anchor="end" font-weight="400">runs</text></g><g data-key="a5"><line x1="380" y1="326" x2="380" y2="254" stroke="#5E5850" stroke-width="1.8" marker-end="url(#har-arw)"/><rect x="390" y="304" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="399" y="318" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">5</text><text x="414" y="314" font-size="13" fill="#111111" text-anchor="start" font-weight="400">result to window</text></g><g data-key="loop"><rect x="470" y="380" width="250" height="26" rx="4" fill="#F3E8B8" stroke="#8F7406" stroke-width="1"/><text x="595" y="398" font-size="13" fill="#111111" text-anchor="middle" font-weight="700">↻ repeat while the model makes calls</text></g><g data-key="a6"><line x1="692" y1="200" x2="782" y2="200" stroke="#73B222" stroke-width="2" marker-end="url(#har-arg)"/><rect x="702" y="172" width="18" height="18" rx="2" fill="#C29E08" stroke="#C29E08" stroke-width="0"/><text x="711" y="186" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">6</text></g><g data-key="gap" data-only="1"><circle cx="430" cy="330" r="12" fill="#C30B0A"/><text x="430" y="335" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="290" cy="286" r="12" fill="#C30B0A"/><text x="290" y="291" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="940" cy="166" r="12" fill="#C30B0A"/><text x="940" y="171" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text></g><g data-key="fix" data-only="1"><circle cx="430" cy="330" r="12" fill="#73B222"/><text x="430" y="335" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="290" cy="286" r="12" fill="#73B222"/><text x="290" y="291" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="940" cy="166" r="12" fill="#73B222"/><text x="940" y="171" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text></g><g data-key="cap1" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">you write the task; the harness builds the window: role, tool descriptions, task</text></g><g data-key="cap2" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">the harness sends the model the whole window; the model has no other memory</text></g><g data-key="cap3" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">the model answers with the text of a call; it runs nothing itself</text></g><g data-key="cap4" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">the harness runs the tool, appends the result to the window, then step 2 again</text></g><g data-key="cap5" data-only="1"><text x="480" y="466" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">an answer without a tool call means the end of the loop</text></g><g data-key="band-gap" data-only="1"><rect x="20" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="40" cy="466" r="12" fill="#C30B0A"/><text x="40" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="60" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">no tool</text><text x="60" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">the API call is written from memory</text><rect x="332" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="352" cy="466" r="12" fill="#C30B0A"/><text x="352" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="372" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">auto mode</text><text x="372" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">a risky command gets through</text><rect x="644" y="440" width="296" height="52" rx="7" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><circle cx="664" cy="466" r="12" fill="#C30B0A"/><text x="664" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="684" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">no check</text><text x="684" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">stops when it “seems done”</text></g><g data-key="band-fix" data-only="1"><rect x="20" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="40" cy="466" r="12" fill="#73B222"/><text x="40" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><text x="60" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">tools</text><text x="60" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">search_issues with the right fields</text><rect x="332" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="352" cy="466" r="12" fill="#73B222"/><text x="352" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><text x="372" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">permissions</text><text x="372" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">reading is allowed, closing is not</text><rect x="644" y="440" width="296" height="52" rx="7" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><circle cx="664" cy="466" r="12" fill="#73B222"/><text x="664" y="471" font-size="13" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><text x="684" y="461" font-size="13.5" fill="#111111" text-anchor="start" font-weight="700">checks</text><text x="684" y="481" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">the answer has a number and issues</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frame you h m tool ans a1 cap1" data-focus="a1 h">
      <div class="step-kicker">Step 1 · the task</div>
      <h4>You write the task, the harness builds the window</h4>
      <p>The agent diagram comes down to two parts: the model and the harness around it. Every coding agent, for example Claude Code or Codex, has such a harness built in. You write a task, and the harness adds a system message with the role and the tool descriptions. All of this together is called the window: it is the context the model will see.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 cap2" data-focus="a2 m">
      <div class="step-kicker">Step 2 · the window</div>
      <h4>The model receives the whole window</h4>
      <p>The harness sends the model the whole window. The model does not remember past calls, so everything it needs to know about the task has to be in the window: the task, past steps, tool results.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 cap3" data-focus="a3">
      <div class="step-kicker">Step 3 · the call</div>
      <h4>The model answers with a tool call</h4>
      <p>The model’s answer is a call and not text for a person: “call <code>search_issues</code> with the label authentication”. It is still text that the model generated; it cannot run anything. Part 5 covers how such a call is built field by field.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop cap4" data-focus="a4 a5 tool loop">
      <div class="step-kicker">Step 4 · execution</div>
      <h4>The harness runs the tool and returns the result</h4>
      <p>The harness finds the call in the answer, runs the tool and appends the result to the window. Then step 2 again: the model receives the whole window, now with the result. Steps 2–5 repeat as long as the model answers with calls. This repetition is the agent loop.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 cap5" data-focus="a6 ans">
      <div class="step-kicker">Step 5 · the exit</div>
      <h4>An answer without a call ends the loop</h4>
      <p>When the model answers with ordinary text without a tool call, the harness considers the task solved and gives you the answer. In our task this happened on the third model call (Part 8).</p><p>The model decides what to do, the harness carries out its decisions.</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 gap band-gap" data-focus="gap band-gap">
      <div class="step-kicker">Step 6 · the gaps</div>
      <h4>What the harness cannot do by default</h4>
      <p>A ready-made harness does not know your project. If there is no tool for the system you need, the agent writes a call to its API from memory and guesses addresses and parameters (mark 1). In automatic mode commands are approved by a rule or another model and not by a person, and a risky command can get through (mark 2). Nobody checks the result, so the agent stops when it thinks everything is done (mark 3).</p>
    </div>
    <div class="step-panel" data-on="frame you h m tool ans a1 a2 a3 a4 a5 loop a6 fix band-fix" data-focus="fix band-fix">
      <div class="step-kicker">Step 7 · harness engineering</div>
      <h4>The gaps are closed with tools, permissions and checks</h4>
      <p>Work on the harness (harness engineering) closes these gaps. A tool for the system: <code>search_issues</code> returns the number and the dates, and there is no need to guess the API. Permissions: reading issues is allowed, closing and deleting them is not, however often the model asks. Checking the result: an answer is accepted only if it contains a number and the list of issues it was computed from.</p><p>None of the three fixes changes the model. That is why people look for an agent’s weak points in the harness more often than in the model.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  The parts of the harness and what they look like in our task:
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>part of the harness</th><th>what it does</th><th>in our task</th></tr>
  <tr><td>system prompt</td><td>role, rules, answer format</td><td>“you analyze a repository, answer with numbers and a source”</td></tr>
  <tr><td>tool descriptions</td><td>what the model can call</td><td><code>list_labels</code>, <code>search_issues</code>, <code>python</code></td></tr>
  <tr><td>loop</td><td>calls the model again until the task is done</td><td>ReAct from Part 8 or Plan-Execute from Part 9</td></tr>
  <tr><td>call executor</td><td>argument validation, permissions, sandbox</td><td>reading issues is allowed, closing is not</td></tr>
  <tr><td>memory</td><td>what to keep between steps and runs</td><td>step history, the note about the <code>authentication</code> label</td></tr>
  <tr><td>stop controller</td><td>limits and a progress check</td><td>Part 10: steps, tokens, time, repeats</td></tr>
  <tr><td>result checks</td><td>tests, cross-checks, answer validation</td><td>the answer has a number and the list of issues it was computed from</td></tr>
</table></div>

<p>
  The smarter the model, the thinner the harness can be, and vice versa. A weak model needs a rigid workflow with a check at every step and narrow tools. For a strong one a loop, tools and limits are enough: it writes the plan and the checks itself.
</p>

<p>
  Besides a harness, the model needs to be able to solve the task at all. That takes three things. Access to data: without <code>search_issues</code> no model will learn the closing dates. A model that is strong enough for hard tasks. And domain knowledge: knowing that in this repository the label is called <code>authentication</code>, that auth bugs sometimes come without the <code>bug</code> label. Agents have started to work in recent years for two reasons: models got smarter, and it turned out that many tasks can be described so that a model solves them.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> an agent equals a model plus a harness: the prompt, tool descriptions, the loop, a call executor with permissions, memory, a stop controller and result checks. A strong model allows a thin harness, a weak one requires a thick one. Without access to data and domain knowledge neither helps.
</div>

---


## Part 8. ReAct: think, act, look

<p>
  There are two main approaches to how an agent chooses actions. ReAct decides the next step on the spot, Plan-Execute plans first and acts later. We start with ReAct. Each iteration consists of a thought, an action and an observation, and after the observation comes another thought. Planning is online: at each step the model decides only what to do now. The state is not stored separately anywhere, it is encoded in the context. Such an agent is controlled with limits: <code>max_steps</code> and stopping rules.
</p>

<p>
  We will see step by step how a ReAct agent answers the auth bug question and what its context holds at each step.
</p>


<div class="stage" id="stageReact" tabindex="0">
  <div class="stage-figure">
<svg id="rea" viewBox="0 0 960 490" role="img" aria-label="The ReAct loop on the auth bug task and the model’s growing context"><style>#rea { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="rea-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="rea-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="rea-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="rea-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="rea-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="th"><rect x="135" y="24" width="190" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="230" y="49" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Thought</text><text x="230" y="69" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">thought</text></g><g data-key="ac"><line x1="300" y1="82" x2="338" y2="142" stroke="#5E5850" stroke-width="1.8" marker-end="url(#rea-arw)"/><rect x="250" y="146" width="180" height="56" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="340" y="171" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Action</text><text x="340" y="191" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">action</text></g><g data-key="ob"><line x1="248" y1="174" x2="214" y2="174" stroke="#5E5850" stroke-width="1.8" marker-end="url(#rea-arw)"/><rect x="30" y="146" width="180" height="56" rx="10" fill="#F3E8B8" stroke="#8F7406" stroke-width="1.5"/><text x="120" y="171" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Observation</text><text x="120" y="191" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">observation</text></g><g data-key="back"><line x1="118" y1="144" x2="158" y2="84" stroke="#3576C0" stroke-width="2" marker-end="url(#rea-arb)"/><text x="104" y="108" font-size="12.5" fill="#3576C0" text-anchor="end" font-weight="400">think again</text></g><g data-key="stop"><circle cx="232" cy="128" r="24" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.5"/><text x="232" y="133" font-size="12.5" fill="#111111" text-anchor="middle" font-weight="700">stop?</text></g><g data-key="box"><rect x="30" y="232" width="400" height="238" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="b1" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TASK FROM THE USER</text><text x="50" y="300" font-size="17" fill="#111111" text-anchor="start" font-weight="400">How many days on average</text><text x="50" y="326" font-size="17" fill="#111111" text-anchor="start" font-weight="400">does it take to close</text><text x="50" y="352" font-size="17" fill="#111111" text-anchor="start" font-weight="400">auth bugs in openclaw?</text><text x="50" y="414" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">Tools available to the agent</text><text x="50" y="438" font-size="13.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues, python</text></g><g data-key="b2" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THOUGHT 1</text><text x="50" y="290" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">I need closed issues with an</text><text x="50" y="312" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">auth label and their dates.</text><text x="50" y="356" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ACTION 1</text><text x="50" y="384" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(</text><text x="50" y="406" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  label=&quot;authentication&quot;,</text><text x="50" y="428" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  state=&quot;closed&quot;)</text></g><g data-key="b3" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">OBSERVATION 1</text><text x="50" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">issue</text><text x="160" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">opened</text><text x="285" y="292" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">closed</text><text x="50" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#101</text><text x="160" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 3</text><text x="285" y="322" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 5</text><text x="50" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#118</text><text x="160" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 10</text><text x="285" y="350" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 19</text><text x="50" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#124</text><text x="160" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 12</text><text x="285" y="378" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 16</text><text x="50" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#131</text><text x="160" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 20</text><text x="285" y="406" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 21</text><text x="50" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">#140</text><text x="160" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Mar 22</text><text x="285" y="434" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Apr 5</text></g><g data-key="b4" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THOUGHT 2</text><text x="50" y="290" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">I will count days between dates,</text><text x="50" y="312" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">then the mean and the median.</text><text x="50" y="356" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ACTION 2</text><text x="50" y="384" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">python(</text><text x="50" y="406" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  d = [closed − opened for 5 issues]</text><text x="50" y="428" font-size="14" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">  mean(d), median(d))</text></g><g data-key="b5" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">OBSERVATION 2</text><text x="50" y="300" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">days to close</text><text x="50" y="332" font-size="21" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">2, 9, 4, 1, 14</text><text x="50" y="382" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">mean</text><text x="200" y="382" font-size="15" fill="#5E5850" text-anchor="start" font-weight="400">median</text><text x="50" y="420" font-size="27" fill="#111111" text-anchor="start" font-weight="700">6.0</text><text x="200" y="420" font-size="27" fill="#111111" text-anchor="start" font-weight="700">4</text></g><g data-key="b6" data-only="1"><text x="50" y="262" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">STOP CHECK</text><text x="50" y="292" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Is the task solved? Yes: there is</text><text x="50" y="314" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">a number and the data behind it.</text><text x="50" y="358" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ANSWER</text><text x="50" y="386" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">6 days on average (5 bugs).</text><text x="50" y="410" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Half were closed in 4 days</text><text x="50" y="434" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">or less, #140 took 14 days.</text></g><g data-key="ctx"><rect x="460" y="24" width="475" height="446" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/><text x="480" y="52" font-size="14.5" fill="#111111" text-anchor="start" font-weight="700">Model context</text><text x="610" y="52" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">reread at every step</text></g><g data-key="c0"><rect x="480" y="66" width="435" height="40" rx="7" fill="#EFEDE5" stroke="none" stroke-width="0"/><text x="494" y="91" font-size="14" fill="#111111" text-anchor="start" font-weight="400">system: role and tool descriptions</text><text x="901" y="91" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">900</text></g><g data-key="c1"><rect x="480" y="112" width="435" height="40" rx="7" fill="#EFEDE5" stroke="none" stroke-width="0"/><text x="494" y="137" font-size="14" fill="#111111" text-anchor="start" font-weight="400">user: the task</text><text x="901" y="137" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">60</text></g><g data-key="c2"><rect x="480" y="158" width="435" height="40" rx="7" fill="#E6F2D8" stroke="none" stroke-width="0"/><text x="494" y="183" font-size="14" fill="#111111" text-anchor="start" font-weight="400">thought 1 and action 1</text><text x="901" y="183" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">90</text></g><g data-key="c3"><rect x="480" y="204" width="435" height="40" rx="7" fill="#F3E8B8" stroke="none" stroke-width="0"/><text x="494" y="229" font-size="14" fill="#111111" text-anchor="start" font-weight="400">observation 1: 5 issues with dates</text><text x="901" y="229" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">600</text></g><g data-key="c4"><rect x="480" y="250" width="435" height="40" rx="7" fill="#E6F2D8" stroke="none" stroke-width="0"/><text x="494" y="275" font-size="14" fill="#111111" text-anchor="start" font-weight="400">thought 2 and action 2</text><text x="901" y="275" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">110</text></g><g data-key="c5"><rect x="480" y="296" width="435" height="40" rx="7" fill="#F3E8B8" stroke="none" stroke-width="0"/><text x="494" y="321" font-size="14" fill="#111111" text-anchor="start" font-weight="400">observation 2: days, mean, median</text><text x="901" y="321" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">60</text></g><g data-key="c6"><rect x="480" y="342" width="435" height="40" rx="7" fill="#E6EEF8" stroke="none" stroke-width="0"/><text x="494" y="367" font-size="14" fill="#111111" text-anchor="start" font-weight="400">answer to the user</text><text x="901" y="367" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">40</text></g><g data-key="t1" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">in context ≈ 960 tokens</text></g><g data-key="t2" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">in context ≈ 1 050 tokens</text></g><g data-key="t3" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">in context ≈ 1 650 tokens</text></g><g data-key="t4" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">in context ≈ 1 760 tokens</text></g><g data-key="t5" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">in context ≈ 1 820 tokens</text></g><g data-key="t6" data-only="1"><text x="480" y="444" font-size="15" fill="#111111" text-anchor="start" font-weight="700">in context ≈ 1 860 tokens</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="th ac ob back box ctx b1 t1 c0 c1" data-focus="c1">
      <div class="step-kicker">Step 1 · the input</div>
      <h4>The context holds only the tools and the task</h4>
      <p>ReAct (reasoning + acting, Yao et al., 2022) is a loop of three steps: thought, action, observation. Before the first step the model sees two messages: the system message (who it is and which tools it has) and the user’s task.</p><p>On the right each message has a made-up size in tokens, with the sum below: 900 + 60 = 960. The loop on the left has not started yet, so it is dimmed.</p>
    </div>
    <div class="step-panel" data-on="th ac box ctx b2 t2 c0 c1 c2" data-focus="th ac">
      <div class="step-kicker">Step 2 · thought and action</div>
      <h4>The model writes its reasoning and a tool call</h4>
      <p>The model writes the thought and the action in one answer: first the text “I need closed issues with an auth label”, then a <code>search_issues</code> call with parameters. The thought is for the model itself, not for the program: the next token is written from the context, and reasoning written down before the call makes the call more accurate.</p><p>The model’s answer is appended to the context: 960 + 90 = 1 050 tokens.</p>
    </div>
    <div class="step-panel" data-on="th ac ob box ctx b3 t3 c0 c1 c2 c3" data-focus="ob">
      <div class="step-kicker">Step 3 · the observation</div>
      <h4>The result of the call returns to the context</h4>
      <p>The program made the call, and GitHub returned five closed issues with dates. This response is appended to the context as a <code>tool</code> message, and the model will read it at the next step.</p><p>The observation is the largest piece: 1 050 + 600 = 1 650 tokens. This is almost always the case: tool results are longer than the model’s thoughts.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back box ctx b4 t4 c0 c1 c2 c3 c4" data-focus="th back">
      <div class="step-kicker">Step 4 · the second round</div>
      <h4>The model rereads everything and chooses the next action</h4>
      <p>The second model call receives the whole context: the system message, the task, the first thought, the first call and the five issues. The model knows nothing else about the past: the state of a ReAct agent is encoded entirely in the text of the context.</p><p>The dates are there, so the next step is to compute: the model writes code and calls <code>python</code>. The context: 1 650 + 110 = 1 760.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back box ctx b5 t5 c0 c1 c2 c3 c4 c5" data-focus="ob">
      <div class="step-kicker">Step 5 · observation 2</div>
      <h4>Days to close, mean and median</h4>
      <p>Python returned the days to close 2, 9, 4, 1, 14, the mean 6 and the median 4. The same calculation by hand is below.</p><p>The context: 1 760 + 60 = 1 820 tokens.</p>
    </div>
    <div class="step-panel" data-on="th ac ob back stop box ctx b6 t6 c0 c1 c2 c3 c4 c5 c6" data-focus="stop c6">
      <div class="step-kicker">Step 6 · the exit</div>
      <h4>The task is solved, the loop stops</h4>
      <p>After every observation the agent checks whether it is time to stop. There is an answer, and it relies on data, so the model writes an answer to the user instead of a new call.</p><p>The path took two tool calls and three model calls. The model read the context three times: 960 + 1 650 + 1 820 = 4 430 tokens, although the final context is 1 860. Part 10 explains why this happens and what it means for long tasks.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


### Working it out by hand: mean and median

<p>
  Days to close are the difference between two dates. For the first four issues both dates are in March, so subtracting the days of the month is enough. For #140 the dates are in different months: from March 22 to March 31 is 9 days, plus 5 days to April 5, 14 in total.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>issue</th><th>opened</th><th>closed</th><th>days</th></tr>
  <tr><td>#101</td><td>2026-03-03</td><td>2026-03-05</td><td>2</td></tr>
  <tr><td>#118</td><td>2026-03-10</td><td>2026-03-19</td><td>9</td></tr>
  <tr><td>#124</td><td>2026-03-12</td><td>2026-03-16</td><td>4</td></tr>
  <tr><td>#131</td><td>2026-03-20</td><td>2026-03-21</td><td>1</td></tr>
  <tr><td>#140</td><td>2026-03-22</td><td>2026-04-05</td><td>14</td></tr>
</table></div>

<div class="worked-example">
<div class="worked-label">Mean and median of five numbers</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">mean</div><div class="math-display worked-trace-math" data-tex="\bar d = \frac{1}{n}\sum_{i=1}^{n} d_i"></div><div class="worked-trace-note">the sum divided by the count</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="\bar d = \frac{2 + 9 + 4 + 1 + 14}{5} = \frac{30}{5} = 6"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">median</div><div class="math-display worked-trace-math" data-tex="\operatorname{med} = d_{(3)}\ \text{of 5 sorted values}"></div><div class="worked-trace-note">the middle of the list after sorting</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="1, 2,\ \mathbf{4},\ 9, 14 \;\Rightarrow\; \operatorname{med} = 4"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">without #140</div><div class="math-display worked-trace-math" data-tex="\frac{2 + 9 + 4 + 1}{4} = \frac{16}{4} = 4"></div><div class="worked-trace-note">one slow bug shifts the mean by 2 days</div></div>
</div>
<p class="worked-reading">The mean is larger than the median because of one slow bug. A good agent answer gives both numbers: they show that a “typical” bug is closed in 4 days, not in 6.</p>
</div>

<div class="callout">
  <strong>Key point of this part:</strong> ReAct repeats “thought, action, observation” until the model decides that the task is solved. The whole state is stored in the context, and the model rereads it before every step: on our task three model calls read 4 430 tokens while the final context is 1 860. The answer: <span class="math-inline" data-tex="\bar d = 30/5 = 6"></span> days on average, the median is 4.
</div>

---


## Part 9. Plan-Execute and replanning

<p>
  The second approach separates the roles. The planner (an LLM) first writes the whole plan, and the executor goes through it step by step. The state is explicit: the plan, the progress and the current step are stored in program variables. Execution is deterministic: the executor does not reason, it performs the next step of the plan. On an error the plan goes back to the planner, which rewrites the remaining steps (replan).
</p>

<p>
  The main weakness of this approach is that it stops working when the plan is bad. And a plan written before the first observation is often bad: the planner has not seen the environment yet. We will go through it step by step on the same task.
</p>


<div class="stage" id="stagePlan" tabindex="0">
  <div class="stage-figure">
<svg id="pex" viewBox="0 0 960 480" role="img" aria-label="Plan-Execute: the planner, the executor, the plan table, an empty step and replanning"><style>#pex { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pex-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pex-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pex-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pex-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pex-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="pl"><rect x="30" y="40" width="220" height="66" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="140" y="70" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Planner</text><text x="140" y="91" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">the LLM writes the plan</text><line x1="110" y1="108" x2="110" y2="246" stroke="#5E5850" stroke-width="1.8" marker-end="url(#pex-arw)"/><text x="98" y="182" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">plan</text></g><g data-key="ex"><rect x="30" y="250" width="220" height="66" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="140" y="280" font-size="17" fill="#111111" text-anchor="middle" font-weight="700">Executor</text><text x="140" y="301" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">does steps one by one</text></g><g data-key="rp"><line x1="172" y1="246" x2="172" y2="110" stroke="#3576C0" stroke-width="2" marker-end="url(#pex-arb)"/><text x="184" y="170" font-size="13" fill="#3576C0" text-anchor="start" font-weight="400">progress</text><text x="184" y="188" font-size="13" fill="#3576C0" text-anchor="start" font-weight="400">and observation</text></g><g data-key="state"><rect x="30" y="340" width="220" height="126" rx="10" fill="#FBFAF7" stroke="#D8D4C8" stroke-width="1.3"/><text x="46" y="364" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">EXPLICIT STATE</text></g><g data-key="st1" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 0 of 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 1</text></g><g data-key="st2" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 1 of 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 2</text></g><g data-key="st3" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 2 of 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 3</text></g><g data-key="st4" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v1</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 4 of 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = end</text></g><g data-key="st5" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v2</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 1 of 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = 2</text></g><g data-key="st6" data-only="1"><text x="46" y="394" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">plan     = v2</text><text x="46" y="419" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">progress = 4 of 4</text><text x="46" y="444" font-size="14" fill="#111111" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">step     = end</text></g><g data-key="tab"><text x="300" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">#</text><text x="336" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">PLAN STEP</text><text x="812" y="58" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">STATUS</text><rect x="290" y="70" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="101" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">1</text><rect x="290" y="128" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="159" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">2</text><rect x="290" y="186" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="217" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">3</text><rect x="290" y="244" width="640" height="52" rx="7" fill="#FBFAF7" stroke="none" stroke-width="0"/><text x="304" y="275" font-size="16" fill="#5E5850" text-anchor="start" font-weight="700">4</text><text x="336" y="101" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Get the list of repository labels</text><text x="336" y="217" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Count the days to close for each</text><text x="336" y="275" font-size="15" fill="#111111" text-anchor="start" font-weight="400">Compute the mean and answer</text></g><g data-key="pa" data-only="1"><text x="336" y="159" font-size="15" fill="#111111">Find closed issues with label <tspan font-family="Menlo, Consolas, monospace" style="white-space:pre" fill="#1F47B0">auth</tspan></text></g><g data-key="pb" data-only="1"><rect x="290" y="128" width="640" height="52" rx="7" fill="none" stroke="#3576C0" stroke-width="2"/><text x="336" y="159" font-size="15" fill="#111111">Find closed issues with label <tspan font-family="Menlo, Consolas, monospace" style="white-space:pre" fill="#1F47B0">authentication</tspan></text></g><g data-key="s1" data-only="1"><text x="812" y="101" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text><text x="812" y="159" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text></g><g data-key="s2" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ done</text><text x="812" y="159" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text></g><g data-key="s3" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ done</text><text x="812" y="159" font-size="13.5" fill="#8F7406" text-anchor="start" font-weight="700">empty: 0</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text></g><g data-key="s4" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ done</text><text x="812" y="159" font-size="13.5" fill="#8F7406" text-anchor="start" font-weight="700">empty: 0</text><text x="812" y="217" font-size="13.5" fill="#9C0908" text-anchor="start" font-weight="700">✓ on empty</text><text x="812" y="275" font-size="13.5" fill="#9C0908" text-anchor="start" font-weight="700">✓ on empty</text></g><g data-key="s5" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ done</text><text x="812" y="159" font-size="13.5" fill="#3576C0" text-anchor="start" font-weight="700">new</text><text x="812" y="217" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text><text x="812" y="275" font-size="13.5" fill="#8A8A95" text-anchor="start" font-weight="700">waiting</text></g><g data-key="s6" data-only="1"><text x="812" y="101" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ done</text><text x="812" y="159" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ 5 issues</text><text x="812" y="217" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ done</text><text x="812" y="275" font-size="13.5" fill="#5F9420" text-anchor="start" font-weight="700">✓ done</text></g><g data-key="obs"><rect x="290" y="320" width="640" height="146" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="o1" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">WHAT IS KNOWN</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">The plan was written before touching the repository.</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">The planner guessed the label “auth” from the task,</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">it has not looked into the repository yet.</text></g><g data-key="o2" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">OBSERVATION FROM STEP 1</text><text x="310" y="380" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">list_labels()</text><text x="310" y="412" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">→ bug, authentication, ui, docs, question</text><text x="310" y="440" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">there is no “auth” label, but the plan is already written</text></g><g data-key="o3" data-only="1"><text x="310" y="348" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">OBSERVATION FROM STEP 2</text><text x="310" y="380" font-size="14.5" fill="#1F47B0" text-anchor="start" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">search_issues(label=&quot;auth&quot;, state=&quot;closed&quot;)</text><text x="310" y="412" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">→ 0 issues</text><text x="310" y="440" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">no error: the tool honestly returned an empty list</text></g><g data-key="o4" data-only="1"><rect x="290" y="320" width="640" height="146" rx="10" fill="#FBE4E4" stroke="#EBA6A6" stroke-width="1.3"/><text x="310" y="348" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">WITHOUT REPLANNING</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Steps 3 and 4 run on an empty list.</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Answer: “there are no closed auth bugs”</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">every step is marked as done, the answer is wrong</text></g><g data-key="o5" data-only="1"><text x="310" y="348" font-size="12.5" fill="#3576C0" text-anchor="start" font-weight="400" letter-spacing="1">REPLANNING</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">The planner gets the progress (1 of 4) and the</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">step 1 observation. It changes only step 2: authentication.</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">step 1 is not repeated, it is already in the state</text></g><g data-key="o6" data-only="1"><rect x="290" y="320" width="640" height="146" rx="10" fill="#E6F2D8" stroke="#A9D47E" stroke-width="1.3"/><text x="310" y="348" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">PLAN v2 IS DONE</text><text x="310" y="380" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">5 issues → days 2, 9, 4, 1, 14</text><text x="310" y="407" font-size="15.5" fill="#111111" text-anchor="start" font-weight="400">Answer: 6 days on average</text><text x="310" y="438" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">the same number as ReAct in Part 8</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="pl ex state tab obs st1 pa s1 o1" data-focus="pl">
      <div class="step-kicker">Step 1 · the plan</div>
      <h4>The planner writes the whole plan before the first action</h4>
      <p>In Plan-Execute the roles are separated. The planner (an LLM call) reads the task once and outputs a list of steps. The executor goes through the steps in order and records where it is: the plan, the progress, the current step. This state is stored explicitly in program variables, while ReAct keeps it only in the text of the context.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st2 pa s2 o2" data-focus="ex">
      <div class="step-kicker">Step 2 · step 1</div>
      <h4>Step 1 is done: the labels are here</h4>
      <p>The executor calls <code>list_labels()</code> and gets five labels. <code>authentication</code> is among them, and there is no <code>auth</code> label. The executor does not question the plan: its job is to perform the step and mark progress 1 of 4.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st3 pa s3 o3" data-focus="ex">
      <div class="step-kicker">Step 3 · step 2</div>
      <h4>Step 2 of the old plan returns zero issues</h4>
      <p>The search by the label <code>auth</code> ran without an error and returned an empty list. For the program this is a normal response: no exception, code 200. Only someone who compares it with the task can see that zero is suspicious.</p>
    </div>
    <div class="step-panel" data-on="pl ex state tab obs st4 pa s4 o4" data-focus="obs">
      <div class="step-kicker">Step 4 · the antipattern</div>
      <h4>Without replanning the agent gives a wrong answer</h4>
      <p>If the executor simply moves on, step 3 counts days for an empty list and step 4 reports that there are no bugs. All four steps are marked as done, and the answer is wrong.</p><p>The plan became outdated right after the first observation: there is no <code>auth</code> label, and nobody was there to revise the plan.</p>
    </div>
    <div class="step-panel" data-on="pl ex rp state tab obs st5 pb s5 o5" data-focus="rp pb">
      <div class="step-kicker">Step 5 · replan</div>
      <h4>The planner gets the progress and rewrites the tail of the plan</h4>
      <p>The replanning rule: if a step returned an empty or unexpected result, control goes back to the planner together with the explicit state. The planner sees that step 1 is done and that the label is called <code>authentication</code>, and it changes only step 2. The plan gets version v2.</p>
    </div>
    <div class="step-panel" data-on="pl ex rp state tab obs st6 pb s6 o6" data-focus="obs">
      <div class="step-kicker">Step 6 · the result</div>
      <h4>Plan v2 is done, the answer matches ReAct</h4>
      <p>Step 2 finds five issues, step 3 counts the days 2, 9, 4, 1, 14, step 4 gives the mean 30 / 5 = 6 days. The answer is the same as in Part 8, but the path is different: ReAct chose the next step on the fly, while Plan-Execute carried out a plan and corrected it once.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  Protection against a bad plan: check the plan against observations from time to time (every empty or unexpected result sends the plan back to the planner) and use a strong model for planning. When to choose which approach:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>approach</th><th>when it fits</th><th>antipattern</th></tr>
  <tr><td>ReAct</td><td>research, debugging, an unfamiliar environment</td><td>without a stop controller: an endless loop</td></tr>
  <tr><td>Plan-Execute</td><td>the task splits into steps, the structure is known</td><td>without replan: the plan is outdated after the first step</td></tr>
  <tr><td>+ REPL</td><td>you need to write and run code for the task</td><td>running code without a sandbox</td></tr>
</table></div>

<p>
  REPL (read-eval-print loop) here means that the agent gets an interpreter, for example Python, and solves part of the task with code: in Part 8 the mean and the median were computed this way. This tool combines with both approaches.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> Plan-Execute splits the work between a planner and an executor and stores the plan, the progress and the step explicitly. A plan written before any observations becomes outdated: the search by the guessed label <code>auth</code> returned 0 issues, and without replanning the agent answered “no bugs”. With replan the planner changed one step and got the same 6 days as ReAct.
</div>

---


## Part 10. The agent loop and exit conditions

<p>
  Both ReAct and Plan-Execute run inside one agent loop. In words: parse the user’s request, reason about a solution, call tools, control the data flow (what came back, what to put in the context), adapt to the result, form an answer. As a diagram: input, “think”, actions, and back to “think”.
</p>

<p>
  The main question about the loop is when to leave it. There are six exit conditions:
</p>

<ul>
  <li><b>Success:</b> the task is solved, the model writes an answer instead of a call;</li>
  <li><b>User feedback:</b> a person stopped the agent or answered its question;</li>
  <li><b>Max iterations:</b> the allowed steps ran out;</li>
  <li><b>Max tokens:</b> the token budget, that is, the money, ran out;</li>
  <li><b>Max time:</b> the time is up;</li>
  <li><b>No progress:</b> the agent repeats the same action with the same result.</li>
</ul>

<p>
  The first two conditions cover success and the human, and the other four make up the stop controller: they fire when the agent cannot stop by itself. We will see step by step which door the loop leaves through in three scenarios; you can then play with the same scenarios in the widget.
</p>



<div class="stage" id="stageExits" tabindex="0">
  <div class="stage-figure">
<svg id="ext" viewBox="0 0 960 480" role="img" aria-label="The agent loop and six exit conditions in three scenarios"><style>#ext { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ext-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ext-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ext-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ext-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ext-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="in"><rect x="24" y="150" width="120" height="56" rx="10" fill="#FBFAF7" stroke="#B8B2A6" stroke-width="1.5"/><text x="84" y="175" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Input</text><text x="84" y="196" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">task</text><line x1="146" y1="170" x2="208" y2="118" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/></g><g data-key="th"><rect x="210" y="70" width="160" height="56" rx="10" fill="#E6F2D8" stroke="#73B222" stroke-width="1.5"/><text x="290" y="95" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Think</text><text x="290" y="116" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">model call</text></g><g data-key="ac"><rect x="210" y="250" width="160" height="56" rx="10" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.5"/><text x="290" y="275" font-size="16" fill="#111111" text-anchor="middle" font-weight="700">Action</text><text x="290" y="296" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">tool</text><line x1="260" y1="128" x2="260" y2="246" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/></g><g data-key="back"><line x1="330" y1="246" x2="330" y2="130" stroke="#8F7406" stroke-width="1.8" marker-end="url(#ext-ary)"/><text x="342" y="192" font-size="13" fill="#8F7406" text-anchor="start" font-weight="400">observation</text></g><g data-key="chk"><rect x="420" y="160" width="130" height="56" rx="10" fill="#EFEDE5" stroke="#B8B2A6" stroke-width="1.5"/><text x="485" y="185" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">Check</text><text x="485" y="206" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">after a step</text><line x1="372" y1="268" x2="440" y2="218" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/><line x1="440" y1="158" x2="372" y2="112" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ext-arw)"/><text x="452" y="146" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">continue</text></g><g data-key="doors"><line x1="552" y1="188" x2="618" y2="50" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="26" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="638" y="47" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Success</text><text x="638" y="65" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">the task is solved</text><line x1="552" y1="188" x2="618" y2="112" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="88" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="638" y="109" font-size="15" fill="#111111" text-anchor="start" font-weight="700">User feedback</text><text x="638" y="127" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">a human stepped in</text><line x1="552" y1="188" x2="618" y2="174" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="150" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="171" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max iterations</text><text x="638" y="189" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">steps ran out</text><line x1="552" y1="188" x2="618" y2="236" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="212" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="233" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max tokens</text><text x="638" y="251" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">the budget ran out</text><line x1="552" y1="188" x2="618" y2="298" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="274" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="295" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max time</text><text x="638" y="313" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">the time is up</text><line x1="552" y1="188" x2="618" y2="360" stroke="#B8B2A6" stroke-width="1.2"/><rect x="620" y="336" width="316" height="48" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="638" y="357" font-size="15" fill="#111111" text-anchor="start" font-weight="700">No progress</text><text x="638" y="375" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">repeat, no change</text></g><g data-key="hit0" data-only="1"><rect x="620" y="26" width="316" height="48" rx="8" fill="#E6F2D8" stroke="#73B222" stroke-width="3"/><text x="638" y="47" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Success</text><text x="638" y="65" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">the task is solved</text><text x="924" y="56" font-size="13" fill="#73B222" text-anchor="end" font-weight="700">← exit</text></g><g data-key="hit1" data-only="1"><rect x="620" y="88" width="316" height="48" rx="8" fill="#E6F2D8" stroke="#73B222" stroke-width="3"/><text x="638" y="109" font-size="15" fill="#111111" text-anchor="start" font-weight="700">User feedback</text><text x="638" y="127" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">a human stepped in</text><text x="924" y="118" font-size="13" fill="#73B222" text-anchor="end" font-weight="700">← exit</text></g><g data-key="hit2" data-only="1"><rect x="620" y="150" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="171" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max iterations</text><text x="638" y="189" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">steps ran out</text><text x="924" y="180" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← exit</text></g><g data-key="hit3" data-only="1"><rect x="620" y="212" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="233" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max tokens</text><text x="638" y="251" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">the budget ran out</text><text x="924" y="242" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← exit</text></g><g data-key="hit4" data-only="1"><rect x="620" y="274" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="295" font-size="15" fill="#111111" text-anchor="start" font-weight="700">Max time</text><text x="638" y="313" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">the time is up</text><text x="924" y="304" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← exit</text></g><g data-key="hit5" data-only="1"><rect x="620" y="336" width="316" height="48" rx="8" fill="#FBE4E4" stroke="#C30B0A" stroke-width="3"/><text x="638" y="357" font-size="15" fill="#111111" text-anchor="start" font-weight="700">No progress</text><text x="638" y="375" font-size="12.5" fill="#111111" text-anchor="start" font-weight="400">repeat, no change</text><text x="924" y="366" font-size="13" fill="#C30B0A" text-anchor="end" font-weight="700">← exit</text></g><g data-key="off" data-only="1"><line x1="570" y1="40" x2="600" y2="390" stroke="#C30B0A" stroke-width="3"/><line x1="600" y1="40" x2="570" y2="390" stroke="#C30B0A" stroke-width="3"/><rect x="616" y="402" width="324" height="50" rx="8" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><text x="778" y="433" font-size="15" fill="#C30B0A" text-anchor="middle" font-weight="700">stop controller is off</text></g><g data-key="panel"><rect x="24" y="336" width="560" height="130" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="p1" data-only="1"><text x="44" y="362" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE LOOP</text><text x="44" y="398" font-size="15" fill="#111111" text-anchor="start" font-weight="400">input → think → action → observation → think …</text><text x="44" y="424" font-size="15" fill="#111111" text-anchor="start" font-weight="400">one model call and one tool call per step</text></g><g data-key="p2" data-only="1"><text x="44" y="362" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE CHECK</text><text x="44" y="398" font-size="15" fill="#111111" text-anchor="start" font-weight="400">after every step, in order: success, tokens,</text><text x="44" y="424" font-size="15" fill="#111111" text-anchor="start" font-weight="400">time, repeats, number of steps</text></g><g data-key="p3" data-only="1"><text x="44" y="362" font-size="12.5" fill="#5F9420" text-anchor="start" font-weight="400" letter-spacing="1">SCENARIO: AUTH BUGS</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">steps</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">tokens</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">5 760</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">time</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">18 s</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">repeats in a row</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p4" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">SCENARIO: STUCK LOOP, LABEL “AUTH”</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">steps</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">tokens</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">4 740</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">time</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">12 s</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">repeats in a row</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">3</text></g><g data-key="p5" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">SCENARIO: READING CODE, LIMIT 50 000</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">steps</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">5</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">tokens</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">68 250</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">time</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">40 s</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">repeats in a row</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p6" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">READING CODE, LIMIT 500 000</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">steps</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">10</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">tokens</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">290 250</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">time</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">80 s</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">repeats in a row</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">1</text></g><g data-key="p7" data-only="1"><text x="44" y="362" font-size="12.5" fill="#C30B0A" text-anchor="start" font-weight="400" letter-spacing="1">STUCK LOOP WITHOUT LIMITS</text><text x="44" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">steps</text><text x="44" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">60+</text><text x="180" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">tokens</text><text x="180" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">488 100</text><text x="316" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">time</text><text x="316" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">240 s</text><text x="452" y="400" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">repeats in a row</text><text x="452" y="438" font-size="24" fill="#111111" text-anchor="start" font-weight="700">60</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="in th ac back panel p1" data-focus="th ac back">
      <div class="step-kicker">Step 1 · the loop</div>
      <h4>Think, act, think again</h4>
      <p>The agent loop as a diagram: input, “think” (a model call), an action (a tool call), an observation and “think” again. ReAct and Plan-Execute run inside this loop and differ only in how the model chooses the next action.</p><p>The loop itself does not know when to stop. On the right are six exits, dimmed for now.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors p2" data-focus="chk doors">
      <div class="step-kicker">Step 2 · the exits</div>
      <h4>Six checks after every step</h4>
      <p>After every step the harness checks the exit conditions. The two green ones mean a normal end: the model answered without a call (success) or a person stepped in (user feedback). The four red ones make up the stop controller: they stop an agent that does not stop by itself.</p><p>The checks go in order: success, tokens, time, repeats, number of steps. The limits in the scenarios below are: 10 steps, 50 000 tokens, 120 seconds, 3 identical steps in a row.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit0 p3" data-focus="hit0">
      <div class="step-kicker">Step 3 · success</div>
      <h4>Auth bugs: the answer at step 3</h4>
      <p>Search, a calculation in Python, the answer: at step 3 the model writes text without a call, and the loop leaves through success. The model read and wrote 5 760 tokens in 18 seconds; no limit came close.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit5 p4" data-focus="hit5">
      <div class="step-kicker">Step 4 · no progress</div>
      <h4>A stuck loop: three identical steps in a row</h4>
      <p>The model searches by the nonexistent label <code>auth</code>, gets 0 issues and repeats the same call. The repeat check catches the third identical step with the same result: exit no progress at step 3, 4 740 tokens spent. Without this check the agent would have gone on to the step limit.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit3 p5" data-focus="hit3">
      <div class="step-kicker">Step 5 · max tokens</div>
      <h4>Reading code: the token budget ran out at step 5</h4>
      <p>Every step reads a file of 6000 tokens, and the context grows by 6150 per step. Over 5 steps the model read and wrote 68 250 tokens with a limit of 50 000: exit max tokens.</p><p>The agent gave no answer. The calculation of this sum is below, in the “Working it out by hand” block.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors hit2 p6" data-focus="hit2">
      <div class="step-kicker">Step 6 · max iterations</div>
      <h4>The budget is raised: now the steps ran out</h4>
      <p>With a limit of 500 000 tokens the same scenario runs into 10 steps: exit max iterations, 290 250 tokens. The answer is at step 12, and the agent will reach it only if both limits are raised. Limits are tuned to the task together, not one at a time.</p>
    </div>
    <div class="step-panel" data-on="in th ac back panel chk doors off p7" data-focus="off">
      <div class="step-kicker">Step 7 · the antipattern</div>
      <h4>Without a stop controller a stuck loop never ends</h4>
      <p>Now we turn off all four limits. The scenario with the label <code>auth</code> will never reach success: the model repeats the same search. Over 60 steps the agent will read and write 488 100 tokens and will go on until a person stops it or the money in the account runs out.</p><p>This is the first antipattern: ReAct without a stop controller. In the widget below you can turn it on with a checkbox.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  The least obvious limit is the token limit. At every step the model reads the whole context again, and the context grows with every step, so the sum grows faster than the number of steps.
</p>



### Working it out by hand: how many tokens the loop eats

<p>
  We take the “reading a large codebase” scenario from the widget. Before the first step the context holds <span class="math-inline" data-tex="c_0 = 1 200"></span> tokens. At every step the model reads the whole context and writes an answer of 150 tokens, then this answer and the file it read (6000) are added to the context. So the context grows by <span class="math-inline" data-tex="\Delta = 150 + 6000 = 6 150"></span> per step.
</p>


<div class="worked-example">
<div class="worked-label">Tokens over n steps</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">context</div><div class="math-display worked-trace-math" data-tex="c_k = c_0 + (k-1)\,\Delta = 1\,200 + (k-1)\cdot 6\,150"></div><div class="worked-trace-note">at step <span class="math-inline" data-tex="k"></span> the model reads <span class="math-inline" data-tex="c_k"></span> tokens</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="S_n = \sum_{k=1}^{n}(c_k + 150) = n\,(c_0 + 150) + \Delta\,\frac{n(n-1)}{2}"></div><div class="worked-trace-note">arithmetic progression: <span class="math-inline" data-tex="\sum_{k=1}^{n}(k-1) = \frac{n(n-1)}{2}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 4</div><div class="math-display worked-trace-math" data-tex="S_4 = 4\cdot 1\,350 + 6\,150\cdot\frac{4\cdot 3}{2} = 5\,400 + 36\,900 = 42\,300"></div><div class="worked-trace-note">below the limit of 50 000</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 5</div><div class="math-display worked-trace-math" data-tex="S_5 = 5\cdot 1\,350 + 6\,150\cdot\frac{5\cdot 4}{2} = 6\,750 + 61\,500 = 68\,250"></div><div class="worked-trace-note">above 50 000: stop by tokens</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">n = 12</div><div class="math-display worked-trace-math" data-tex="S_{12} = 12\cdot 1\,350 + 6\,150\cdot 66 = 422\,100"></div><div class="worked-trace-note">this is what the path to the answer would cost</div></div>
</div>
<p class="worked-reading">The last context at <span class="math-inline" data-tex="n = 12"></span> is 69 000 tokens, while 422 100 were read and written along the whole path: six times more. The term <span class="math-inline" data-tex="\Delta\,n(n-1)/2"></span> grows as the square of the number of steps.</p>
</div>

<div class="sv-live" id="loopLive">
  <div class="sv-live-head"><strong>Interactive: the agent loop and exit conditions</strong>
    <p>Three scenarios and four limits. After every step the loop checks the conditions in order: success, tokens, time, repeats, number of steps. The token counter adds up everything the model read and wrote.</p></div>
  <div class="sv-btns" id="loopScen" style="margin-top:14px"></div>
  <div class="sv-live-grid sv-stack">
    <div class="sv-controls" style="grid-template-columns: repeat(2, minmax(0, 1fr))">
      <div class="sv-control"><label for="lIter"><span>max iterations</span> <output id="lIterOut"></output></label><input id="lIter" type="range" min="1" max="30" value="10" step="1"></div>
      <div class="sv-control"><label for="lTok"><span>max tokens, thousands</span> <output id="lTokOut"></output></label><input id="lTok" type="range" min="5" max="500" value="50" step="5"></div>
      <div class="sv-control"><label for="lTime"><span>max time, seconds</span> <output id="lTimeOut"></output></label><input id="lTime" type="range" min="10" max="300" value="120" step="10"></div>
      <div class="sv-control"><label for="lRep"><span>no progress: same action in a row</span> <output id="lRepOut"></output></label><input id="lRep" type="range" min="2" max="6" value="3" step="1"></div>
      <label class="ag-check" style="grid-column: 1 / -1"><input type="checkbox" id="lOff"> turn off all limits (ReAct without a stop controller)</label>
      <div class="sv-btns" style="grid-column: 1 / -1"><button type="button" id="lPlay">play step by step</button><button type="button" id="lReset">default limits</button></div>
    </div>
  </div>
  <div class="ag-verdict" id="lVerdict"></div>
  <div class="ag-cells" id="lCells"></div>
  <div class="ag-meter"><div><span>tokens read and written</span><span id="lMTok"></span></div><div class="ag-track"><div class="ag-fill" id="lFTok"></div></div></div>
  <div class="ag-meter"><div><span>time</span><span id="lMTime"></span></div><div class="ag-track"><div class="ag-fill" id="lFTime"></div></div></div>
  <div class="ag-log"><table class="ag-tab"><thead><tr><th>step</th><th>action → observation</th><th>read</th><th>total</th></tr></thead><tbody id="lLog"></tbody></table></div>
</div>
<script>
(function () {
  var root = document.getElementById('loopLive'); if (!root) return;
  var OUT = 150;
  var S = {
    A: {name: 'auth bugs', c0: 1200, sec: 6, step: function (k) {
      if (k === 1) return ['search_issues(label="authentication")', '5 issues with dates', 600, false];
      if (k === 2) return ['python: days, mean', 'mean 6.0', 60, false];
      return ['answer to the user', 'done', 0, true]; }},
    B: {name: 'stuck loop: the label was guessed wrong', c0: 1200, sec: 4, step: function () { return ['search_issues(label="auth")', '0 issues', 80, false]; }},
    C: {name: 'reading a large codebase', c0: 1200, sec: 8, step: function (k) {
      if (k === 12) return ['answer to the user', 'cause found', 0, true];
      return ['read_file(file ' + k + ')', 'file text', 6000, false]; }}
  };
  var cur = 'C', timer = null, ids = ['lIter', 'lTok', 'lTime', 'lRep'], el = {};
  ids.forEach(function (i) { el[i] = document.getElementById(i); el[i].addEventListener('input', function () { stop(); draw(); }); });
  var off = document.getElementById('lOff'); off.addEventListener('change', function () { stop(); draw(); });
  var sc = document.getElementById('loopScen');
  Object.keys(S).forEach(function (k) { var b = document.createElement('button'); b.type = 'button'; b.textContent = S[k].name; b.dataset.k = k;
    b.addEventListener('click', function () { cur = k; stop(); draw(); }); sc.appendChild(b); });
  function th(n) { return String(Math.round(n)).replace(/\B(?=(\d{3})+(?!\d))/g, '\u00a0'); }
  function run() {
    var s = S[cur], L = {it: +el.lIter.value, tok: +el.lTok.value * 1000, tm: +el.lTime.value, rep: +el.lRep.value}, no = off.checked;
    var ctx = s.c0, tot = 0, t = 0, r = 0, prev = null, rows = [], why = 'cap';
    for (var k = 1; k <= 60; k++) {
      var st = s.step(k), read = ctx; tot += read + OUT; t += s.sec;
      var sig = st[0] + '|' + st[1]; r = sig === prev ? r + 1 : 1; prev = sig;
      rows.push({k: k, act: st[0], obs: st[1], read: read, tot: tot, t: t, rep: r, win: st[3]});
      ctx += OUT + st[2];
      if (st[3]) { why = 'win'; break; }
      if (no) continue;
      if (tot > L.tok) { why = 'tok'; break; }
      if (t > L.tm) { why = 'time'; break; }
      if (r >= L.rep) { why = 'rep'; break; }
      if (k >= L.it) { why = 'iter'; break; }
    }
    return {rows: rows, why: why, L: L, no: no};
  }
  var MSG = {win: ['ok', 'Success', 'The agent reached the answer before any limit.'], tok: ['bad', 'Max tokens', 'The token budget ran out before the agent reached the answer.'],
    time: ['bad', 'Max time', 'The time ran out before the agent reached the answer.'], rep: ['bad', 'No progress', 'The agent repeated the same action with the same result; there is nothing more to wait for.'],
    iter: ['bad', 'Max iterations', 'The allowed steps ran out.'], cap: ['bad', 'Did not stop', 'There are no limits, and the agent keeps going. The simulation is cut off at step 60; a real agent would spend money until a person stops it.']};
  function draw(upto) {
    var r = run(), n = upto == null ? r.rows.length : upto, rows = r.rows.slice(0, n), done = n === r.rows.length, last = rows[rows.length - 1];
    document.getElementById('lIterOut').textContent = el.lIter.value;
    document.getElementById('lTokOut').textContent = th(+el.lTok.value * 1000);
    document.getElementById('lTimeOut').textContent = el.lTime.value + ' s';
    document.getElementById('lRepOut').textContent = el.lRep.value + ' times';
    ids.forEach(function (i) { el[i].disabled = r.no; });
    Array.prototype.forEach.call(sc.children, function (b) { b.classList.toggle('is-on', b.dataset.k === cur); });
    var v = document.getElementById('lVerdict');
    if (done) { var m = MSG[r.why]; v.className = 'ag-verdict ' + m[0]; v.innerHTML = '<b>' + m[1] + ' at step ' + last.k + '</b>' + m[2]; }
    else { v.className = 'ag-verdict no'; v.innerHTML = '<b>Step ' + last.k + '</b>the loop is running, no exit condition has fired yet'; }
    var h = '';
    rows.slice(0, 40).forEach(function (x, i) { var c = 'ag-cell' + (x.rep > 1 ? ' rep' : '') + (x.win ? ' win' : '') + (done && i === rows.length - 1 && !x.win ? ' stop' : '');
      h += '<span class="' + c + '" title="step ' + x.k + ': ' + x.act + '">' + x.k + '</span>'; });
    if (rows.length > 40) h += '<span class="ag-cell more">… more: ' + (rows.length - 40) + '</span>';
    document.getElementById('lCells').innerHTML = h;
    var tc = r.no ? last.tot : r.L.tok, mc = r.no ? last.t : r.L.tm;
    document.getElementById('lMTok').textContent = th(last.tot) + (r.no ? '' : ' of ' + th(r.L.tok));
    document.getElementById('lMTime').textContent = last.t + ' s' + (r.no ? '' : ' of ' + r.L.tm + ' s');
    var ft = document.getElementById('lFTok'), fm = document.getElementById('lFTime');
    ft.style.width = Math.min(100, 100 * last.tot / tc) + '%'; ft.classList.toggle('over', !r.no && last.tot > r.L.tok);
    fm.style.width = Math.min(100, 100 * last.t / mc) + '%'; fm.classList.toggle('over', !r.no && last.t > r.L.tm);
    var lg = '';
    rows.forEach(function (x) { lg += '<tr><td>' + x.k + '</td><td><code>' + x.act + '</code> → ' + x.obs + (x.rep > 1 ? ' (repeat ' + x.rep + ')' : '') + '</td><td>' + th(x.read) + '</td><td>' + th(x.tot) + '</td></tr>'; });
    document.getElementById('lLog').innerHTML = lg;
  }
  function stop() { if (timer) { clearInterval(timer); timer = null; } }
  document.getElementById('lPlay').addEventListener('click', function () { stop(); var total = run().rows.length, i = 1; draw(i);
    timer = setInterval(function () { i++; if (i >= total) { stop(); draw(); } else draw(i); }, 260); });
  document.getElementById('lReset').addEventListener('click', function () { stop(); el.lIter.value = 10; el.lTok.value = 50; el.lTime.value = 120; el.lRep.value = 3; off.checked = false; draw(); });
  draw();
})();
</script>

<p>
  Check three things in the widget. The “stuck loop” scenario is stopped by the repeat check at step 3, or later if you allow more repeats. With the limits off it spins forever: this is the antipattern “ReAct without a stop controller”, over 60 steps it would read and write 488 100 tokens and still give no answer. The “reading a large codebase” scenario runs into the token limit at step 5; if you raise tokens to 500 000, it runs into 10 steps, and only when you raise the steps too does it reach the answer at step 12. The auth bugs scenario ends in success at step 3 under any reasonable limits.
</p>


<div class="callout">
  <strong>Key point of this part:</strong> the agent loop exits on success, on a person’s word or by the stop controller: steps, tokens, time, no progress. The tokens over <span class="math-inline" data-tex="n"></span> steps <span class="math-inline" data-tex="S_n = n(c_0 + 150)"></span> <span class="math-inline" data-tex="+\ \Delta\,n(n-1)/2"></span> grow as the square of <span class="math-inline" data-tex="n"></span>: in the code reading scenario 68 250 over 5 steps and 422 100 over 12.
</div>

---


## Part 11. From the diagram to code

<p>
  Below is an agent loop in a few dozen lines of Python. The real model is replaced by a stub, <code>ScriptedLLM</code>, which returns prerecorded answers: this way the code runs without API keys and shows the loop itself, not the quality of a model. The environment is a toy too: six issues in a list. The first block repeats ReAct from Part 8: two tool calls and an answer.
</p>


```python
import json
from datetime import date

# Environment (Part 4): closed issues of a repository. The dates are made up, as in Part 8.
ISSUES = [
    {"number": 101, "labels": ["bug", "authentication"], "opened": "2026-03-03", "closed": "2026-03-05"},
    {"number": 118, "labels": ["bug", "authentication"], "opened": "2026-03-10", "closed": "2026-03-19"},
    {"number": 120, "labels": ["docs"], "opened": "2026-03-11", "closed": "2026-03-12"},
    {"number": 124, "labels": ["bug", "authentication"], "opened": "2026-03-12", "closed": "2026-03-16"},
    {"number": 131, "labels": ["authentication"], "opened": "2026-03-20", "closed": "2026-03-21"},
    {"number": 140, "labels": ["bug", "authentication"], "opened": "2026-03-22", "closed": "2026-04-05"},
]


# Tools (Part 5): ordinary functions with a clear input and output.
def search_issues(label):
    return [{"number": i["number"], "opened": i["opened"], "closed": i["closed"]}
            for i in ISSUES if label in i["labels"]]


def python(code):
    # a real agent runs the model's code in an isolated environment, exec is enough here
    env = {"date": date}
    exec(code, env)
    return env["result"]


TOOLS = {"search_issues": search_issues, "python": python}


class ScriptedLLM:
    """A stub instead of a model: returns prerecorded answers one by one."""
    def __init__(self, replies):
        self.replies = list(replies)

    def __call__(self, messages):
        return self.replies.pop(0)


def short(x):
    return f"{len(x)} issues" if isinstance(x, list) else x


def run_agent(llm, task, max_steps=10):
    messages = [{"role": "system", "content": "You are an agent. Tools: " + ", ".join(TOOLS)},
                {"role": "user", "content": task}]
    for step in range(1, max_steps + 1):
        reply = llm(messages)                                   # thought and action (Part 8)
        messages.append({"role": "assistant", "content": json.dumps(reply, ensure_ascii=False)})
        if "answer" in reply:                                   # exit: success (Part 10)
            print(f"step {step}: answer")
            return reply["answer"], messages
        try:
            result = TOOLS[reply["tool"]](**reply["args"])      # the program executes the call (Part 5)
        except Exception as e:
            result = f"error: {e}"                              # an error is also an observation
        print(f"step {step}: {reply['tool']} -> {short(result)}")
        messages.append({"role": "tool", "content": json.dumps(result, ensure_ascii=False)})
    return "stopped: max_steps", messages


CODE = """
pairs = [("2026-03-03", "2026-03-05"), ("2026-03-10", "2026-03-19"), ("2026-03-12", "2026-03-16"),
         ("2026-03-20", "2026-03-21"), ("2026-03-22", "2026-04-05")]
d = [(date.fromisoformat(c) - date.fromisoformat(o)).days for o, c in pairs]
result = {"days": d, "mean": sum(d) / len(d), "median": sorted(d)[len(d) // 2]}
"""
llm = ScriptedLLM([
    {"thought": "I need closed auth issues", "tool": "search_issues", "args": {"label": "authentication"}},
    {"thought": "I will count the days between the dates", "tool": "python", "args": {"code": CODE}},
    {"answer": "6 days on average (5 bugs), median 4 days"},
])
answer, messages = run_agent(llm, "How many days on average does it take to close auth bugs?")
print(messages[-2]["content"])
print(answer)
print("messages in the context:", len(messages))

# output:
# step 1: search_issues -> 5 issues
# step 2: python -> {'days': [2, 9, 4, 1, 14], 'mean': 6.0, 'median': 4}
# step 3: answer
# {"days": [2, 9, 4, 1, 14], "mean": 6.0, "median": 4}
# 6 days on average (5 bugs), median 4 days
# messages in the context: 7
```


<p>
  In the second block the loop is wrapped in a class with the limits from Part 10. The stub searches by the nonexistent label <code>auth</code> every time, as in the “stuck loop” scenario. With the repeat check the agent stops at step 3, without it the agent goes on to <code>max_steps</code>.
</p>


```python
import json, time


class Agent:
    """The agent loop from Part 10: tools, limits and a progress check."""
    def __init__(self, llm, tools, max_steps=10, max_seconds=120, max_repeats=3):
        self.llm, self.tools = llm, tools
        self.max_steps, self.max_seconds, self.max_repeats = max_steps, max_seconds, max_repeats

    def run(self, task):
        messages = [{"role": "user", "content": task}]
        start, prev, repeats = time.time(), None, 0
        for step in range(1, self.max_steps + 1):
            reply = self.llm(messages)
            messages.append({"role": "assistant", "content": json.dumps(reply, ensure_ascii=False)})
            if "answer" in reply:
                return f"Success at step {step}: {reply['answer']}"
            result = self.tools[reply["tool"]](**reply["args"])
            messages.append({"role": "tool", "content": json.dumps(result, ensure_ascii=False)})
            sig = json.dumps([reply["tool"], reply["args"], result], ensure_ascii=False)
            repeats = repeats + 1 if sig == prev else 1           # the same action with the same result
            prev = sig
            print(f"  step {step}: {reply['tool']}{reply['args']} -> {result} (in a row: {repeats})")
            if time.time() - start > self.max_seconds:
                return f"Max time at step {step}"
            if repeats >= self.max_repeats:
                return f"No progress at step {step}"
        return f"Max iterations: {self.max_steps} steps"


class Stubborn:
    """A model stub that searches by the label auth every time (the "stuck loop" scenario from Part 10)."""
    def __call__(self, messages):
        return {"thought": "I will search again", "tool": "search_issues", "args": {"label": "auth"}}


tools = {"search_issues": lambda label: [] if label == "auth" else [101, 118, 124, 131, 140]}
print("max_repeats = 3")
print(Agent(Stubborn(), tools).run("Auth bugs?"))
print("max_repeats is off, max_steps = 5")
print(Agent(Stubborn(), tools, max_steps=5, max_repeats=10**9).run("Auth bugs?"))

# output:
# max_repeats = 3
#   step 1: search_issues{'label': 'auth'} -> [] (in a row: 1)
#   step 2: search_issues{'label': 'auth'} -> [] (in a row: 2)
#   step 3: search_issues{'label': 'auth'} -> [] (in a row: 3)
# No progress at step 3
# max_repeats is off, max_steps = 5
#   step 1: search_issues{'label': 'auth'} -> [] (in a row: 1)
#   step 2: search_issues{'label': 'auth'} -> [] (in a row: 2)
#   step 3: search_issues{'label': 'auth'} -> [] (in a row: 3)
#   step 4: search_issues{'label': 'auth'} -> [] (in a row: 4)
#   step 5: search_issues{'label': 'auth'} -> [] (in a row: 5)
# Max iterations: 5 steps
```


<p>
  The third block repeats Plan-Execute from Part 9. The planner is a stub too: it writes the first plan with the label <code>auth</code> blind, and when replanning it takes the label from the step 1 observation. Without replan the agent answers “no bugs”, with replan it finds 6 days.
</p>


```python
from datetime import date

LABELS = ["bug", "authentication", "ui", "docs", "question"]
DATES = {101: ("2026-03-03", "2026-03-05"), 118: ("2026-03-10", "2026-03-19"), 124: ("2026-03-12", "2026-03-16"),
         131: ("2026-03-20", "2026-03-21"), 140: ("2026-03-22", "2026-04-05")}

TOOLS = {
    "list_labels": lambda prev: LABELS,
    "search_issues": lambda prev, label: [DATES[n] for n in DATES] if label == "authentication" else [],
    "days": lambda prev: [(date.fromisoformat(c) - date.fromisoformat(o)).days for o, c in prev],
    "answer": lambda prev: f"{sum(prev) / len(prev)} days on average" if prev else "there are no closed auth bugs",
}


def planner(task, state=None):
    """A stub of the LLM planner. The first plan is written before any observations, the label is guessed from the task."""
    if state is None:
        return [("list_labels", {}), ("search_issues", {"label": "auth"}), ("days", {}), ("answer", {})]
    labels = state["observations"][0]                     # observation from step 1
    label = next(l for l in labels if l.startswith("auth"))
    return state["plan"][:1] + [("search_issues", {"label": label}), ("days", {}), ("answer", {})]


def plan_execute(task, replan=True):
    state = {"version": 1, "plan": planner(task), "progress": 0, "observations": []}
    while state["progress"] < len(state["plan"]):         # explicit state: plan, progress, step
        tool, args = state["plan"][state["progress"]]
        prev = state["observations"][-1] if state["observations"] else None
        result = TOOLS[tool](prev, **args)
        print(f"  v{state['version']} step {state['progress'] + 1}: {tool}{args} -> {result}")
        if result == [] and replan:                        # empty result: send the plan back to the planner
            state["plan"] = planner(task, state)
            state["version"] += 1
            continue
        state["observations"].append(result)
        state["progress"] += 1
    return state["observations"][-1]


print("without replan:", plan_execute("Auth bugs?", replan=False))
print("with replan:", plan_execute("Auth bugs?"))

# output:
#   v1 step 1: list_labels{} -> ['bug', 'authentication', 'ui', 'docs', 'question']
#   v1 step 2: search_issues{'label': 'auth'} -> []
#   v1 step 3: days{} -> []
#   v1 step 4: answer{} -> there are no closed auth bugs
# without replan: there are no closed auth bugs
#   v1 step 1: list_labels{} -> ['bug', 'authentication', 'ui', 'docs', 'question']
#   v1 step 2: search_issues{'label': 'auth'} -> []
#   v2 step 2: search_issues{'label': 'authentication'} -> [('2026-03-03', '2026-03-05'), ('2026-03-10', '2026-03-19'), ('2026-03-12', '2026-03-16'), ('2026-03-20', '2026-03-21'), ('2026-03-22', '2026-04-05')]
#   v2 step 3: days{} -> [2, 9, 4, 1, 14]
#   v2 step 4: answer{} -> 6.0 days on average
# with replan: 6.0 days on average
```


<p>
  Real coding agents, for example Claude Code and Cursor in agent mode, have the same parts. The model there is real, the tools read and edit files, search the code and run commands in the terminal, and the loop runs until the task is solved or a person steps in.
</p>


<div class="dt-table"><table class="shape-table">
  <tr><th>part of the agent</th><th>code of this article</th><th>Claude Code</th><th>Cursor (agent mode)</th></tr>
  <tr><td>LLM</td><td><code>ScriptedLLM</code> (a stub)</td><td>a Claude model</td><td>the model you choose</td></tr>
  <tr><td>tools</td><td><code>TOOLS</code>: functions</td><td>reading and editing files, search, terminal</td><td>reading and editing files, search, terminal</td></tr>
  <tr><td>loop</td><td><code>run_agent</code>, <code>Agent.run</code></td><td>agent loop until the answer</td><td>agent loop until the answer</td></tr>
  <tr><td>long-term memory</td><td>no</td><td>the <code>CLAUDE.md</code> file in the project</td><td>project rules (<code>.cursor/rules</code>)</td></tr>
  <tr><td>context compression</td><td>no</td><td>the <code>/compact</code> command and automatic compaction</td><td>summarization of a long chat</td></tr>
  <tr><td>permissions</td><td>the <code>TOOLS</code> list</td><td>asks for confirmation before running commands</td><td>asks for confirmation before running commands</td></tr>
</table></div>

<div class="callout">
  <strong>Key point of this part:</strong> in code the agent loop takes about ten lines: call the model; if the answer contains a call, execute it and append the result to the context; check the limits; repeat. Everything else (which tools, which permissions, how to store memory, when to stop) is decided by the harness, and the harness is what agent developers write.
</div>

---


## Part 12. What you should be able to reproduce from memory

<div class="end-list">
  <ol>
    <li>A single LLM call turns a prompt into an answer; its knowledge is frozen at the training date, and it has no access to the network or company data. Tools, RAG and memory turn the model into a system that you give a task.</li>
    <li>Agent = perception + reasoning + action. RPA acts by a rule without reasoning. Agency is measured by the number of steps without a human: levels 0–3.</li>
    <li>You need an agent if the order of steps cannot be described in advance, the next step depends on the result of the previous one, and there is a stopping condition. Otherwise use a pipeline or a workflow.</li>
    <li>The reference agent: LLM, tools, memory, actions; outside is the environment, with the loop “observation, action, feedback”.</li>
    <li>A tool call: a description in the system message, the model writes JSON with a name and arguments, the program validates and executes it, the result or the error comes back as a <code>tool</code> message.</li>
    <li>Short-term memory is the context: <span class="math-inline" data-tex="c_k = c_0 + k\,\Delta"></span>. On overflow you compress or drop old steps, but never the task. Long-term memory lies outside and is put into the context as text.</li>
    <li>The harness: prompt, tools, loop, permissions, memory, stop controller, checks. The stronger the model, the thinner the harness.</li>
    <li>ReAct: thought → action → observation, the state is in the context, the limit is <code>max_steps</code>. It suits research and an unfamiliar environment.</li>
    <li>Plan-Execute: a planner and an executor, explicit plan / progress / step, replan on an unexpected result. Without replan the plan is outdated after the first step.</li>
    <li>Exits from the loop: success, user feedback, max iterations, max tokens, max time, no progress. The tokens read and written, <span class="math-inline" data-tex="S_n = n(c_0 + 150)"></span> <span class="math-inline" data-tex="+\ \Delta\,n(n-1)/2"></span>, grow quadratically.</li>
  </ol>
</div>

<p>
  The model in an agent is the same as in the articles on GPT and decoding: it still writes the next token from the context. What makes it an agent is a program that executes part of this text and a loop that returns the result to the context. So when an agent makes a mistake, people look for the cause in two places: what the model saw in the context and what the program allowed it to do.
</p>

<p class="tiny">
  All numbers in the article are made up: the dates of the five issues (2, 9, 4, 1 and 14 days to close), the label names, the message sizes in tokens (system 900, observation 600), the window of 8 000 tokens, the step times and the widget scenarios were invented for illustration. The agent was not run, and not a single request was sent to GitHub; the issue numbers do not refer to the real openclaw repository. All derived numbers (the mean, the median, the context length, the token sums, the widget stops) were computed by a script, and the code of Part 11 was run on the same data. ReAct: S. Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models”, 2022. Plan-Execute: L. Wang et al., “Plan-and-Solve Prompting”, 2023.
</p>

