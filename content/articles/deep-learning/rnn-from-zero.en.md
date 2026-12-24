<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .rnn-svg text { font-family: Helvetica, Arial, sans-serif; }
  .rnn-svg .v-title { font-size: 19px; font-weight: 700; fill: #111; }
  .rnn-svg .v-small { font-size: 13px; fill: #5E5850; }
  .rnn-svg .v-lbl13 { font-size: 13px; fill: #111; }
  .rnn-svg .v-lblb { font-size: 14px; fill: #2A5E9B; }
  .rnn-svg .v-lblr { font-size: 14px; fill: #A30908; }
  .rnn-svg .v-tlbl { font-size: 13px; fill: #C29E08; }
  .rnn-svg .v-wlbl { font-size: 14px; font-weight: 700; fill: #8C7106; }
  .rnn-svg .v-capy { font-size: 13px; fill: #8C7106; }
  .rnn-svg .tensor-name { font-size: 13px; font-style: italic; fill: #111; }
  .rnn-svg .box-blue   { fill:#EAF2FA; stroke:#3576C0; stroke-width:2; }
  .rnn-svg .box-yellow { fill:#FFF8D9; stroke:#C29E08; stroke-width:2; }
  .rnn-svg .box-green  { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
  .rnn-svg .box-red    { fill:#FDECEC; stroke:#C30B0A; stroke-width:2; }
  .rnn-svg .edge-green { stroke:#73B222; stroke-width:2; fill:none; }
  .rnn-svg .edge-red   { stroke:#C30B0A; stroke-width:2; fill:none; }
  .rnn-svg .thin       { stroke:#9A948C; stroke-width:1.4; fill:none; }
  .rnn-svg .dash-y     { fill:none; stroke:#C29E08; stroke-width:1.5; stroke-dasharray:6 4; }
  .rnn-svg .formula-bg { fill:#FAFAF8; stroke:#E4E1D7; stroke-width:1.5; }
</style>

<style>
/* ===== Добавленные PDF-интерактивы: стили из референсов, локально по id ===== */
#stage-pdf .svg-title, #stage-bptt .svg-title { font-size:28px; font-weight:400; fill:#111; font-family:Georgia,'Times New Roman',serif; }
#stage-pdf .svg-word, #stage-bptt .svg-word { font-size:18px; fill:#111; }
#stage-pdf .svg-small, #stage-bptt .svg-small { font-size:15px; fill:#555; }
#stage-pdf .svg-form, #stage-bptt .svg-form { font-size:18px; fill:#111; font-style:italic; }
#stage-pdf .svg-form-sm, #stage-bptt .svg-form-sm { font-size:20px; fill:#111; }
#stage-pdf .svg-big, #stage-bptt .svg-big { font-size:26px; fill:#111; font-style:italic; }
#stage-pdf .node-in { fill:#f6d89f; stroke:#b18f57; stroke-width:1.3; }
#stage-pdf .node-h { fill:#e7b7b7; stroke:#ad7d7d; stroke-width:1.3; }
#stage-pdf .node-y { fill:#f0d9a8; stroke:#b89655; stroke-width:1.3; }
#stage-pdf .connect { stroke:#8a8a8a; stroke-width:1.3; opacity:.95; }
#stage-pdf .layer-1 { fill:#F0F6FC; stroke:#3576C0; stroke-width:2.2; }
#stage-pdf .layer-2 { fill:#FFFBEB; stroke:#C29E08; stroke-width:2.2; }
#stage-pdf .layer-n { fill:#F0FAF0; stroke:#73B222; stroke-width:2.2; }
#stage-pdf .layer-fc { fill:#FFF4F4; stroke:#C30B0A; stroke-width:2.2; }
#stage-pdf .input-box { fill:#fff; stroke:#3576C0; stroke-width:1.8; }
#stage-pdf .output-chip { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#stage-pdf .param-box { fill:#FFFBEB; stroke:#C29E08; stroke-width:2; }
#stage-pdf .memory-box { fill:#F0F6FC; stroke:#3576C0; stroke-width:2; }
#stage-pdf .flow-gray, #stage-bptt .flow-gray { stroke:#5E5850; stroke-width:2.2; fill:none; }
#stage-pdf .flow-blue, #stage-bptt .flow-blue { stroke:#3576C0; stroke-width:2.4; fill:none; }
#stage-pdf .flow-yellow, #stage-bptt .flow-yellow { stroke:#C29E08; stroke-width:2.4; fill:none; }
#stage-pdf .flow-green, #stage-bptt .flow-green { stroke:#73B222; stroke-width:2.4; fill:none; }
#stage-pdf .flow-red, #stage-bptt .flow-red { stroke:#C30B0A; stroke-width:2.4; fill:none; }
#stage-pdf .flow-dashed { stroke-dasharray:7 6; }
#stage-pdf .formula-panel, #stage-bptt .formula-panel {
  width:100%; height:100%; display:flex; flex-direction:column; justify-content:center;
  padding:20px 24px; border:1.5px solid #D9E4F0; border-radius:14px;
  background:#F8FBFE; color:#111; font-family:Georgia,'Times New Roman',serif;
}
#stage-pdf .formula-panel .formula-caption, #stage-bptt .formula-panel .formula-caption {
  margin-bottom:14px; color:#5E5850; font-family:Helvetica,Arial,sans-serif; font-size:17px; line-height:1.35;
}
#stage-pdf .formula-grid { display:grid; grid-template-columns:max-content 22px minmax(0,1fr); align-items:baseline; column-gap:8px; row-gap:16px; font-size:25px; line-height:1.25; font-style:italic; }
#stage-pdf .formula-grid .lhs { text-align:right; white-space:nowrap; }
#stage-pdf .formula-grid .eq { text-align:center; font-style:normal; }
#stage-pdf .formula-grid .rhs { white-space:nowrap; }
#stage-pdf .formula-grid sub, #stage-pdf .formula-grid sup { font-size:.68em; line-height:0; }
#stage-pdf .time-axis-label { font-size:15px; fill:#5E5850; font-weight:700; letter-spacing:.03em; }
#stage-pdf .time-tick { font-size:14px; fill:#5E5850; }
#stage-pdf .layer-caption, #stage-bptt .layer-caption { font-size:14px; font-weight:700; letter-spacing:.04em; }
#stage-pdf .layer-caption.l1, #stage-bptt .layer-caption.l1 { fill:#2A5E9B; }
#stage-pdf .layer-caption.l2, #stage-bptt .layer-caption.l2 { fill:#8C7106; }
#stage-pdf .layer-caption.ln, #stage-bptt .layer-caption.ln { fill:#5A8C1C; }
#stage-pdf .state-label, #stage-bptt .state-label { font-size:19px; fill:#111; font-style:italic; }
#stage-pdf .output-label, #stage-bptt .output-label { font-size:17px; font-style:italic; }
#stage-pdf .output-label.l1, #stage-bptt .output-label.l1 { fill:#2A5E9B; }
#stage-pdf .output-label.l2, #stage-bptt .output-label.l2 { fill:#8C7106; }
#stage-pdf .output-label.ln, #stage-bptt .output-label.ln { fill:#5A8C1C; }
#stage-pdf .row-focus { fill:#F8FBFE; stroke:#D9E4F0; stroke-width:1.2; rx:12; }
#stage-pdf .row-focus-2 { fill:#FCFAF0; stroke:#E9DFA8; stroke-width:1.2; rx:12; }
#stage-pdf .row-focus-all { fill:#F6FAF2; stroke:#D7E9C1; stroke-width:1.2; rx:12; }
#stage-pdf .stage-figure svg text, #stage-bptt .stage-figure svg text { dominant-baseline:alphabetic; }

#stage-bptt .grad-arrow { stroke:#C30B0A; stroke-width:3.2; fill:none; }
#stage-bptt .grad-arrow-soft { stroke:#C30B0A; stroke-width:2.4; fill:none; stroke-dasharray:7 5; }
#stage-bptt .time-arrow { stroke:#5E5850; stroke-width:2.1; fill:none; }
#stage-bptt .state-t1 { fill:#F0F6FC; stroke:#3576C0; stroke-width:2.2; }
#stage-bptt .state-t2 { fill:#FFFBEB; stroke:#C29E08; stroke-width:2.2; }
#stage-bptt .state-t3 { fill:#F0FAF0; stroke:#73B222; stroke-width:2.2; }
#stage-bptt .state-t0 { fill:#F4F1EA; stroke:#8B857B; stroke-width:2; }
#stage-bptt .head-box, #stage-bptt .loss-box, #stage-bptt .layer-two, #stage-bptt .loss-chip { fill:#FFF4F4; stroke:#C30B0A; stroke-width:2; }
#stage-bptt .input-vector { fill:#fff; stroke:#3576C0; stroke-width:1.8; }
#stage-bptt .output-box { fill:#F0FAF0; stroke:#73B222; stroke-width:1.8; }
#stage-bptt .grad-label { fill:#A30908; font-size:16px; font-style:italic; font-family:Georgia,'Times New Roman',serif; }
#stage-bptt .axis-title { fill:#5E5850; font-size:15px; font-weight:800; letter-spacing:.05em; text-transform:uppercase; }
#stage-bptt .step-tag { fill:#5E5850; font-size:14px; font-weight:700; }
#stage-bptt .svg-note { fill:#5E5850; font-size:16px; }
#stage-bptt .svg-note-strong { fill:#111; font-size:17px; font-weight:750; }
#stage-bptt .formula-panel.bptt { justify-content:flex-start; padding:18px 22px; overflow:hidden; }
#stage-bptt .formula-panel.bptt .formula-caption { margin-bottom:10px; }
#stage-bptt .eqblock { display:flex; flex-direction:column; gap:13px; font-family:Georgia,'Times New Roman',serif; font-size:23px; line-height:1.25; font-style:italic; }
#stage-bptt .eqrow { display:flex; align-items:center; flex-wrap:wrap; gap:.34em; min-height:34px; }
#stage-bptt .eqrow.center { justify-content:center; }
#stage-bptt .eqrow.small { font-size:20px; }
#stage-bptt .eqrow.big { font-size:27px; }
#stage-bptt .eqrow .op { font-style:normal; }
#stage-bptt .frac { display:inline-flex; flex-direction:column; align-items:center; justify-content:center; vertical-align:middle; line-height:1.02; white-space:nowrap; }
#stage-bptt .frac > .num { padding:0 .15em .08em; border-bottom:1.55px solid currentColor; }
#stage-bptt .frac > .den { padding:.08em .15em 0; }
#stage-bptt .formula-card-red { border:1.5px solid #E9B9B9; background:#FFF7F7; border-radius:10px; padding:12px 14px; }
#stage-bptt .formula-card-blue { border:1.5px solid #D9E4F0; background:#F8FBFE; border-radius:10px; padding:12px 14px; }
#stage-bptt .formula-card-yellow { border:1.5px solid #E9DFA8; background:#FFFCF1; border-radius:10px; padding:12px 14px; }
#stage-bptt .formula-highlight { display:inline-flex; padding:.08em .18em; border:2px solid #C30B0A; border-radius:4px; color:#A30908; }
#stage-bptt .formula-explain { font-family:Helvetica,Arial,sans-serif; font-size:15px; line-height:1.42; font-style:normal; color:#5E5850; margin-top:4px; }
#stage-bptt .path-legend { display:flex; flex-wrap:wrap; gap:10px; margin-top:8px; font:14px/1.35 Helvetica,Arial,sans-serif; color:#5E5850; }
#stage-bptt .path-legend span { display:inline-flex; align-items:center; gap:6px; }
#stage-bptt .path-legend i { width:18px; height:3px; display:inline-block; border-radius:2px; }
#stage-bptt .sum-symbol { font-size:1.55em; line-height:.8; font-style:normal; }
#stage-bptt .loss-column { display:grid; grid-template-columns:max-content 26px minmax(0,1fr); gap:10px 7px; align-items:center; }
#stage-bptt .loss-column .eq { text-align:center; font-style:normal; }
#stage-bptt .stage-notes { min-height:330px; }
</style>


<style>
  .stage-figure #rc, .stage-figure #bp { display: block; width: 100%; max-width: 760px; margin: 0 auto; }

  .slider-stage { padding-bottom: 20px; }
  .slider-grid { display: grid; grid-template-columns: minmax(0, 1fr) 252px; gap: 20px; align-items: stretch; }
  .slider-panel { border-left: 1px solid #ECE9E0; padding: 10px 2px 10px 20px; display: flex; flex-direction: column; justify-content: center; }
  .range-label { font-size: 13px; color: #5E5850; text-transform: uppercase; letter-spacing: .06em; font-weight: 800; }
  input[type="range"] { width: 100%; accent-color: #3576C0; min-height: 44px; cursor: pointer; }
  .live-number { font-size: 34px; line-height: 1; font-weight: 800; margin: 10px 0 4px; color: #3576C0; }
  .live-number.small { font-size: 23px; }
  .live-caption { color: #5E5850; font-size: 14px; line-height: 1.45; }
  .live-caption code { font-size: 13px; }
  .toggle-row { display: flex; gap: 8px; margin: 12px 0 10px; flex-wrap: wrap; }
  .toggle-row button { min-height: 44px; padding: 8px 13px; border-radius: 9px; border: 1px solid #C9C2B8; background: #fff; font: inherit; font-weight: 750; cursor: pointer; }
  .toggle-row button.active { color: #fff; background: #1b1d26; border-color: #1b1d26; }
  .formula-strip { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin: 22px 0; }
  .formula-card { min-width: 0; background: #fff; border: 1px solid #E4E1D7; border-radius: 11px; padding: 13px 14px; }
  .formula-card span { display: block; font-size: 11px; color: #5E5850; font-weight: 800; text-transform: uppercase; letter-spacing: .06em; }
  .formula-card .math-display { margin: 8px 0 2px; font-size: 14px; }
  .numeric-stage { margin-top: 22px; }
  .numeric-stage .stage-notes { min-height: 240px; }
  .numeric-stage .step-panel .math-display { margin: 14px 0; }
  .rn-axis { stroke: #C9C2B8; stroke-width: 1.5; }
  .rn-grid { stroke: #ECE9E0; stroke-width: 1.4; }
  .rn-tick { font-size: 13px; fill: #5E5850; }
  .rn-cap { font-size: 13px; fill: #5E5850; letter-spacing: .04em; text-transform: uppercase; }
  .rn-title { font-size: 18px; fill: #111111; font-weight: 800; }
  .rn-node { fill: #ffffff; stroke: #C9C2B8; stroke-width: 1.6; }
  .rn-blue { fill: #F0F6FC; stroke: #3576C0; stroke-width: 2.2; }
  .rn-yellow { fill: #FFFBEB; stroke: #C29E08; stroke-width: 2.2; }
  .rn-green { fill: #F0FAF0; stroke: #73B222; stroke-width: 2.2; }
  .rn-red { fill: #FFF4F4; stroke: #C30B0A; stroke-width: 2.2; }
  .rn-mono { font: 600 16px/1.2 "Courier New", monospace; fill: #111111; }
  .rn-flow { fill: none; stroke: #5E5850; stroke-width: 2.2; }
  @media (max-width: 760px) {
    .slider-grid { grid-template-columns: 1fr; }
    .slider-panel { border-left: 0; border-top: 1px solid #ECE9E0; padding: 16px 4px 2px; }
    .slider-stage .stage-figure svg { min-width: 0; }
    .formula-strip { grid-template-columns: 1fr; }
    .numeric-stage .stage-notes { min-height: 0; }
    .numeric-stage .step-panel .math-display { font-size: 12.5px; overflow-x: auto; overflow-y: hidden; }
  }
</style>



<p class="lead">
  A recurrent network is built from the same fully connected layer, given a second input: its own result from the previous step. This one addition produces the memory, the unrolling in time, and a more complicated backward pass.
</p>

<p>
  We start with how a sequence is turned into numbers, build an RNN cell from the familiar linear layer, compute the loss over the whole sequence, and work through backpropagation through time on the unrolled graph. Then we look at why the gradient vanishes, collect the tensor shapes and the concatenation trick, and write the same network in code. Every symbol is introduced right before the place where it is needed.
</p>


<div class="semantic-key" aria-label="Color code of the article">
  <span><i style="background:#3576C0"></i>data and structure</span> <span><i style="background:#C29E08"></i>operation and parameter</span> <span><i style="background:#73B222"></i>forward pass result</span> <span><i style="background:#C30B0A"></i>error and gradient</span>
</div>


<div class="callout-blue">
  <strong>How to use the interactives:</strong> the article has two kinds. Step-by-step scenes with a “Next” button show the same diagram and dim everything except the part you need: look at the bright part of the picture. Sliders and switches change one number and recompute the result at once: try different values in them. The ← → keys work when the scene is in focus.
</div>

## Part 1. A sequence: data with a time axis

<p>
  A fully connected network takes an object as a whole: one row of features, one answer. But text, speech, sensor readings, and stock prices have a property that a table does not: <strong>order</strong>. “Dog bites man” and “man bites dog” consist of the same words but mean different things. So the model has to see a sequence, not a bag of features.
</p>

<p>
  First, text is turned into numbers. It is cut into <strong>tokens</strong> (for simplicity, one token is one word), the vocabulary assigns a number to each token, and the number is expanded into a vector. In the simplest case this is <strong>one-hot</strong>: a vector of length <code>V</code> with a one in the position of the token and zeros everywhere else.
</p>

<div class="math-display" data-tex="\langle \mathrm{BOS}\rangle\ \text{you will pass} \;\longrightarrow\; (1,2,3) \;\longrightarrow\; X \in \mathbb{R}^{T \times V}"></div>

<p>
  The special tokens <code>&lt;BOS&gt;</code> (begin of sentence) and <code>&lt;EOS&gt;</code> (end of sentence) mark the beginning and the end of a sentence: the first step has to start from something, and the model must be able to say “I am done”. It is best to fix the notation we will need right away.
</p>

<table class="shape-table">
  <tr><th>Symbol</th><th>Meaning</th><th>In our example</th></tr>
  <tr><td><code>B</code></td><td>batch size: how many sequences we process at once</td><td>1</td></tr>
  <tr><td><code>T</code></td><td>sequence length: how many time steps</td><td>3</td></tr>
  <tr><td><code>E</code></td><td>embedding size: the size of one token’s vector</td><td>4</td></tr>
  <tr><td><code>H</code></td><td>hidden size: the size of the hidden state (memory)</td><td>2</td></tr>
  <tr><td><code>O</code></td><td>output size: the size of the output at one step</td><td>4</td></tr>
  <tr><td><code>t</code></td><td>time step number, <code>t = 1 … T</code></td><td>1, 2, 3</td></tr>
</table>

<p>
  Here is, step by step, how a sentence becomes a tensor that can be fed to the network.
</p>

<div class="stage" id="stageSeq" tabindex="0">
  <div class="stage-figure">
<svg id="sq" viewBox="0 0 960 470" role="img" aria-label="Diagram: a sentence, a vocabulary, the one-hot matrix, and the cell input at step t">
  <style>
    #sq { font-family: Helvetica, Arial, sans-serif; }
    #sq .tok  { fill: #ffffff; stroke: #3576C0; stroke-width: 1.6; }
    #sq .cell { fill: #ffffff; stroke: #5E5850; stroke-width: 1.1; }
    #sq .cellon { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sq .box  { fill: #ffffff; stroke: #5E5850; stroke-width: 1.3; }
    #sq .boxg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #sq .boxb { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sq .lbl  { font-size: 17px; fill: #111111; }
    #sq .lblb { font-size: 17px; fill: #3576C0; }
    #sq .lblg { font-size: 17px; fill: #73B222; }
    #sq .num  { font-size: 15px; fill: #111111; }
    #sq .numy { font-size: 15px; fill: #C29E08; font-weight: 700; }
    #sq .cap  { font-size: 14px; fill: #5E5850; }
    #sq .capy { font-size: 14px; fill: #C29E08; }
    #sq .tax  { font-size: 14px; fill: #C29E08; }
    #sq .edge { stroke: #5E5850; stroke-width: 1.2; fill: none; }
    #sq .bra  { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #sq .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="sq-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
  </defs>

  <g data-key="sent">
    <text x="40" y="34" class="cap">one sequence, the order carries meaning</text>
    <text x="102" y="62" class="tax" text-anchor="middle">t = 1</text>
    <text x="252" y="62" class="tax" text-anchor="middle">t = 2</text>
    <text x="402" y="62" class="tax" text-anchor="middle">t = 3</text>
    <text x="552" y="62" class="tax" text-anchor="middle">t = 4</text>
    <rect x="40"  y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="102" y="103" class="lblb" text-anchor="middle">&lt;BOS&gt;</text>
    <rect x="190" y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="252" y="103" class="lblb" text-anchor="middle">you</text>
    <rect x="340" y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="402" y="103" class="lblb" text-anchor="middle">will</text>
    <rect x="490" y="74" width="124" height="44" rx="7" class="tok"/>
    <text x="552" y="103" class="lblb" text-anchor="middle">pass</text>
    <text x="640" y="103" class="cap">T = 4 steps</text>
  </g>

  <g data-key="vocab">
    <text x="40" y="168" class="cap">vocabulary: token → id</text>
    <rect x="40" y="182" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="207" class="lbl">&lt;BOS&gt;</text>
    <text x="234" y="207" class="lbl" text-anchor="end">1</text>
    <rect x="40" y="230" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="255" class="lbl">you</text>
    <text x="234" y="255" class="lbl" text-anchor="end">2</text>
    <rect x="40" y="278" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="303" class="lbl">will</text>
    <text x="234" y="303" class="lbl" text-anchor="end">3</text>
    <rect x="40" y="326" width="210" height="40" rx="6" class="box"/>
    <text x="56" y="351" class="lbl">pass</text>
    <text x="234" y="351" class="lbl" text-anchor="end">4</text>
    <text x="40" y="392" class="cap">vocabulary size V = 4</text>
  </g>

  <g data-key="onehot">
    <text x="300" y="168" class="cap">one-hot: id → row of length V</text>
    <path d="M 398 186 q -10 0 -10 10 L 388 348 q 0 10 10 10" class="bra"/>
    <path d="M 618 186 q 10 0 10 10 L 628 348 q 0 10 -10 10" class="bra"/>
    <rect x="404" y="192" width="52" height="40" class="cell"/>
    <rect x="456" y="192" width="52" height="40" class="cell"/>
    <rect x="508" y="192" width="52" height="40" class="cell"/>
    <rect x="560" y="192" width="52" height="40" class="cell"/>
    <rect x="404" y="232" width="52" height="40" class="cell"/>
    <rect x="456" y="232" width="52" height="40" class="cell"/>
    <rect x="508" y="232" width="52" height="40" class="cell"/>
    <rect x="560" y="232" width="52" height="40" class="cell"/>
    <rect x="404" y="272" width="52" height="40" class="cell"/>
    <rect x="456" y="272" width="52" height="40" class="cell"/>
    <rect x="508" y="272" width="52" height="40" class="cell"/>
    <rect x="560" y="272" width="52" height="40" class="cell"/>
    <rect x="404" y="312" width="52" height="40" class="cell"/>
    <rect x="456" y="312" width="52" height="40" class="cell"/>
    <rect x="508" y="312" width="52" height="40" class="cell"/>
    <rect x="560" y="312" width="52" height="40" class="cell"/>
    <text x="430" y="218" class="num" text-anchor="middle">1</text>
    <text x="482" y="218" class="num" text-anchor="middle">0</text>
    <text x="534" y="218" class="num" text-anchor="middle">0</text>
    <text x="586" y="218" class="num" text-anchor="middle">0</text>
    <text x="430" y="258" class="num" text-anchor="middle">0</text>
    <text x="482" y="258" class="num" text-anchor="middle">1</text>
    <text x="534" y="258" class="num" text-anchor="middle">0</text>
    <text x="586" y="258" class="num" text-anchor="middle">0</text>
    <text x="430" y="298" class="num" text-anchor="middle">0</text>
    <text x="482" y="298" class="num" text-anchor="middle">0</text>
    <text x="534" y="298" class="num" text-anchor="middle">1</text>
    <text x="586" y="298" class="num" text-anchor="middle">0</text>
    <text x="430" y="338" class="num" text-anchor="middle">0</text>
    <text x="482" y="338" class="num" text-anchor="middle">0</text>
    <text x="534" y="338" class="num" text-anchor="middle">0</text>
    <text x="586" y="338" class="num" text-anchor="middle">1</text>
    <text x="380" y="218" class="cap" text-anchor="end">&lt;BOS&gt;</text>
    <text x="380" y="258" class="cap" text-anchor="end">you</text>
    <text x="380" y="298" class="cap" text-anchor="end">will</text>
    <text x="380" y="338" class="cap" text-anchor="end">pass</text>
  </g>

  <g data-key="mat">
    <foreignObject x="322.7" y="371.3" width="371" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span>the whole sentence: matrix <span data-tex="X"></span> of shape <span data-tex="[T, V]"></span></span></div></foreignObject>
  </g>

  <g data-key="slice" data-only="1">
    <rect x="404" y="232" width="208" height="40" class="cellon" fill="none"/>
    <line x1="628" y1="252" x2="686" y2="252" class="edge" marker-end="url(#sq-arw)"/>
    <text x="508" y="418" class="capy" text-anchor="middle">at step t the cell receives exactly one row</text>
  </g>

  <g data-key="xt">
    <text x="700" y="168" class="cap">cell input at step t</text>
    <rect x="700" y="228" width="220" height="48" rx="8" class="boxb"/>
    <foreignObject x="708.4" y="231.9" width="203" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x_2"></div></foreignObject>
    <foreignObject x="713.4" y="279.3" width="193" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span>shape <span data-tex="[B, E]"></span></span></div></foreignObject>
  </g>

  <g data-key="batch">
    <rect x="716" y="344" width="196" height="44" rx="7" class="box"/>
    <rect x="708" y="336" width="196" height="44" rx="7" class="box"/>
    <rect x="700" y="328" width="196" height="44" rx="7" class="boxg"/>
    <text x="798" y="357" class="lblg" text-anchor="middle">[B, T, E]</text>
    <text x="810" y="410" class="cap" text-anchor="middle">batch = a stack of sequences</text>
  </g>

  <text x="40" y="452" class="legend">blue: data · yellow: what is selected at the current step · green: the final tensor</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="sent" data-focus="sent">
      <div class="step-kicker">Step 1 · data</div>
      <h4>One object is a chain of rows</h4>
      <p>
        In a fully connected network one object is one row of numbers. Here one object is a whole sequence of <code>T</code> elements, and each element has a step number <code>t</code>. The elements cannot be rearranged: that would be a different object.
      </p>
      <p>
        The token <code>&lt;BOS&gt;</code> comes first so that step <code>t = 1</code> has some input when the very first real word already has to be predicted.
      </p>
    </div>
    <div class="step-panel" data-on="sent vocab" data-focus="vocab">
      <div class="step-kicker">Step 2 · vocabulary</div>
      <h4>A token becomes a number</h4>
      <p>
        The vocabulary stores a “text → integer” lookup table. It is built once from the training corpus and does not change during training. In real models the vocabulary size <code>V</code> is tens of thousands. Ours is exactly four, so that everything fits on the screen.
      </p>
      <div class="callout-blue">
        <strong>Why not feed the number itself?</strong> In terms of language, the number 3 is not “one and a half times larger” than the number 2. An index would impose false arithmetic between words on the model, so the number is expanded into a vector.
      </div>
    </div>
    <div class="step-panel" data-on="vocab onehot" data-focus="onehot">
      <div class="step-kicker">Step 3 · encoding</div>
      <h4>One-hot: a one in its own place</h4>
      <p>
        The token with number <code>k</code> becomes a vector of length <code>V</code> whose <code>k</code>-th coordinate is one and all the others are zero. No token is “closer” to another: all the vectors are pairwise perpendicular.
      </p>
      <div class="math-display" data-tex="x_t \in \{0,1\}^{V},\qquad \sum_{k=1}^{V} x_t^k = 1"></div>
      <p>
        Here the embedding size equals the vocabulary size: <code>E = V = 4</code>. In real networks one-hot is almost immediately replaced with a trainable embedding table, but this changes nothing for understanding the mechanics.
      </p>
    </div>
    <div class="step-panel" data-on="onehot mat" data-focus="mat">
      <div class="step-kicker">Step 4 · tensor</div>
      <h4>The whole sequence forms a matrix</h4>
      <p>
        Stacking the rows one under another gives the matrix <code>X</code> of shape <code>[T, V]</code>. Row number <code>t</code> holds the token fed at step <code>t</code>. In our example it happened to be the identity matrix: every word occurs exactly once.
      </p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the same data all the way through</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Substitute</span>
            <div class="math-display worked-math" data-tex="\langle\mathrm{BOS}\rangle\ \text{you will pass}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Result</span>
            <div class="math-display worked-math" data-tex="X=\begin{pmatrix}1&amp;0&amp;0&amp;0\\0&amp;1&amp;0&amp;0\\0&amp;0&amp;1&amp;0\\0&amp;0&amp;0&amp;1\end{pmatrix}\in\mathbb R^{4\times4}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>How to read this:</strong> rows are time, columns are the vocabulary. The first row means “at step 1 token number 1 arrived”.</p>
      </div>
    </div>
    <div class="step-panel" data-on="onehot mat slice xt" data-focus="slice xt">
      <div class="step-kicker">Step 5 · input of one step</div>
      <h4>The cell works with one row at a time</h4><div class="math-display" data-tex="x_2=(0,\,1,\,0,\,0),\qquad [B,E]=[1,4]"></div>
      <p>
        This is the difference from a fully connected network. An RNN does not see the matrix <code>X</code> as a whole: it takes row <code>t = 1</code>, does something with it, then takes row <code>t = 2</code>, and so on. The input shape at one step is <code>[B, E]</code>, exactly as for an ordinary linear layer.
      </p>
      <div class="callout-blue">
        <strong>The whole design follows from this:</strong> since the steps are processed one after another, something has to be passed between them. Otherwise step <code>t = 2</code> will not know what happened at step <code>t = 1</code>. The hidden state serves this purpose.
      </div>
    </div>
    <div class="step-panel" data-on="xt batch" data-focus="batch">
      <div class="step-kicker">Step 6 · batch</div>
      <h4>A batch adds a third axis, the logic stays the same</h4>
      <p>
        In training, <code>B</code> sequences are processed at once. The tensor becomes <code>[B, T, E]</code>, but the <code>T</code> axis is still unrolled by a loop, and the <code>B</code> axis gives extra rows in every matrix multiplication.
      </p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the same data all the way through</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Substitute</span>
            <div class="math-display worked-math" data-tex="B=1,\quad T=3,\quad E=4"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Result</span>
            <div class="math-display worked-math" data-tex="X\in\mathbb R^{1\times3\times4},\quad x_t\in\mathbb R^{1\times4}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>How to read this:</strong> from here on we work with three steps: the inputs are <code>&lt;BOS&gt;</code>, <code>you</code>, <code>will</code>, and the targets are <code>you</code>, <code>will</code>, <code>pass</code>.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### What exactly enters the cell at time step t

<p>
  The matrix <code>X</code> stores the whole sentence, but the cell never sees all of it: at time step <code>t</code> it gets exactly one row. Switch the step and see which vector goes in and which token the model has to predict.
</p>

<div class="slider-stage" id="stageTimeStep" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnSeq" viewBox="0 0 680 392" role="img" aria-label="Three time steps: the token, its one-hot vector, and the target token">
<defs>
<marker id="rnSeqArrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M0,0 L10,5 L0,10 Z" fill="#5E5850"></path>
</marker>
</defs>
<text x="36" y="30" class="rn-title">One sentence, three time steps</text>
<foreignObject x="120.8" y="45.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\text{input}\ x_{t}"></div></foreignObject>
<text x="362" y="66" text-anchor="middle" class="rn-cap">row of X, V = 4</text>
<foreignObject x="525.8" y="45.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\text{target}\ y_{t}"></div></foreignObject>
<text x="293" y="90" text-anchor="middle" font-size="12" fill="#5E5850">&lt;BOS&gt;</text>
<text x="339" y="90" text-anchor="middle" font-size="12" fill="#5E5850">you</text>
<text x="385" y="90" text-anchor="middle" font-size="12" fill="#5E5850">will</text>
<text x="431" y="90" text-anchor="middle" font-size="12" fill="#5E5850">pass</text>
<g data-row="1">
<text x="66" y="133" text-anchor="middle" class="rn-cap">t = 1</text>
<rect x="100" y="100" width="130" height="52" rx="9" class="rn-blue"></rect>
<text x="165" y="133" text-anchor="middle" font-size="17" font-weight="700" fill="#3576C0">&lt;BOS&gt;</text>
<rect x="270" y="100" width="46" height="52" class="rn-node"></rect>
<rect x="316" y="100" width="46" height="52" class="rn-node"></rect>
<rect x="362" y="100" width="46" height="52" class="rn-node"></rect>
<rect x="408" y="100" width="46" height="52" class="rn-node"></rect>
<text x="293" y="133" text-anchor="middle" class="rn-mono">1</text>
<text x="339" y="133" text-anchor="middle" class="rn-mono">0</text>
<text x="385" y="133" text-anchor="middle" class="rn-mono">0</text>
<text x="431" y="133" text-anchor="middle" class="rn-mono">0</text>
<path d="M 466 126 L 496 126" class="rn-flow" marker-end="url(#rnSeqArrow)"></path>
<rect x="505" y="100" width="130" height="52" rx="9" class="rn-green"></rect>
<text x="570" y="133" text-anchor="middle" font-size="17" font-weight="700" fill="#5A8C1C">you</text>
</g>
<g data-row="2">
<text x="66" y="225" text-anchor="middle" class="rn-cap">t = 2</text>
<rect x="100" y="192" width="130" height="52" rx="9" class="rn-blue"></rect>
<text x="165" y="225" text-anchor="middle" font-size="17" font-weight="700" fill="#3576C0">you</text>
<rect x="270" y="192" width="46" height="52" class="rn-node"></rect>
<rect x="316" y="192" width="46" height="52" class="rn-node"></rect>
<rect x="362" y="192" width="46" height="52" class="rn-node"></rect>
<rect x="408" y="192" width="46" height="52" class="rn-node"></rect>
<text x="293" y="225" text-anchor="middle" class="rn-mono">0</text>
<text x="339" y="225" text-anchor="middle" class="rn-mono">1</text>
<text x="385" y="225" text-anchor="middle" class="rn-mono">0</text>
<text x="431" y="225" text-anchor="middle" class="rn-mono">0</text>
<path d="M 466 218 L 496 218" class="rn-flow" marker-end="url(#rnSeqArrow)"></path>
<rect x="505" y="192" width="130" height="52" rx="9" class="rn-green"></rect>
<text x="570" y="225" text-anchor="middle" font-size="17" font-weight="700" fill="#5A8C1C">will</text>
</g>
<g data-row="3">
<text x="66" y="317" text-anchor="middle" class="rn-cap">t = 3</text>
<rect x="100" y="284" width="130" height="52" rx="9" class="rn-blue"></rect>
<text x="165" y="317" text-anchor="middle" font-size="17" font-weight="700" fill="#3576C0">will</text>
<rect x="270" y="284" width="46" height="52" class="rn-node"></rect>
<rect x="316" y="284" width="46" height="52" class="rn-node"></rect>
<rect x="362" y="284" width="46" height="52" class="rn-node"></rect>
<rect x="408" y="284" width="46" height="52" class="rn-node"></rect>
<text x="293" y="317" text-anchor="middle" class="rn-mono">0</text>
<text x="339" y="317" text-anchor="middle" class="rn-mono">0</text>
<text x="385" y="317" text-anchor="middle" class="rn-mono">1</text>
<text x="431" y="317" text-anchor="middle" class="rn-mono">0</text>
<path d="M 466 310 L 496 310" class="rn-flow" marker-end="url(#rnSeqArrow)"></path>
<rect x="505" y="284" width="130" height="52" rx="9" class="rn-green"></rect>
<text x="570" y="317" text-anchor="middle" font-size="17" font-weight="700" fill="#5A8C1C">pass</text>
</g>
<text x="36" y="370" font-size="13" fill="#5E5850">dimmed rows belong to other time steps: the network will reach them in turn</text>
</svg>
</div>
<div class="slider-panel">
<div class="range-label">Time step</div>
<div class="toggle-row" role="group" aria-label="Time step">
<button type="button" data-seq-step="1" class="active" aria-pressed="true">t = 1</button>
<button type="button" data-seq-step="2" aria-pressed="false">t = 2</button>
<button type="button" data-seq-step="3" aria-pressed="false">t = 3</button>
</div>
<div id="rnSeqVec" class="live-number small">(1, 0, 0, 0)</div>
<div class="live-caption">the vector <code>x_t</code> that the cell receives</div>
<div id="rnSeqTarget" class="live-number small" style="color:#5A8C1C">you</div>
<div class="live-caption">the token it has to predict</div>
</div>
</div>
</div>
<p class="stage-hint">The diagram is not redrawn: only the active row changes, as it does inside the loop over time.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a sequence is ordinary matrices plus a time axis along which the network moves step by step. The rest of an RNN answers the question “what to pass between neighboring steps”.
</div>

---

## Part 2. The RNN cell: a fully connected layer that remembers

<p>
  Take one time step and set recurrence aside for now. A vector <code>x<sub>t</sub></code> of length <code>E</code> arrives at the input. We pass it through an ordinary linear layer and an activation and get a vector of length <code>H</code>. The first layer of a fully connected network does the same.
</p>

<div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + b_h\right)"></div>

<p>
  Such a network can already do something, but for sequences it has a serious flaw: the result at step <code>t</code> depends only on token number <code>t</code>. The word “bank” in “river bank” and in “bank account” would give exactly the same answer. We need a channel through which a step can pass something to the next step.
</p>

<p>
  The solution is simple: take <strong>the same vector <code>h</code></strong> that the layer produced at the previous step and feed it in together with <code>x<sub>t</sub></code>, through its own weight matrix <code>W<sub>hh</sub></code>. The vector <code>h<sub>t</sub></code> is called the <strong>hidden state</strong>: it is both the output of the layer and its memory.
</p>

<div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + h_{t-1} W_{hh} + b_h\right), \qquad h_0 = 0"></div>

<p>
  One more linear layer sits on top of the hidden state: it turns the memory of size <code>H</code> into an answer of size <code>O</code>. For the task “predict the next token” <code>O = V</code>, and softmax follows it.
</p>

<div class="math-display" data-tex="y_t = \mathrm{softmax}\left(h_t W_{hy} + b_y\right)"></div>

<div class="callout-blue">
  <strong>Why tanh is the usual choice.</strong> The hidden state is fed back into itself again and again, so it has to be kept within reasonable limits: without a bound the values diverge in about ten steps. The function <code>tanh</code> squeezes the state into <code>(−1, 1)</code>, is symmetric about zero, and its derivative has a maximum of 1. We will need the derivative for the gradient, which we return to in the part on the backward pass.
</div>

<p>
  Move the pre-activation. The green curve shows the state itself, and the yellow one shows <span class="math-inline" data-tex="1-h^2"></span>, the derivative of <code>tanh</code>. We will need it in Part four: the gradient is multiplied by it at every step back in time. Note that it is never greater than one.
</p>

<div class="slider-stage" id="stageTanh" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnTanh" viewBox="0 0 680 420" role="img" aria-label="Interactive plot of the hyperbolic tangent and its derivative">
<line x1="70" y1="210" x2="648" y2="210" class="rn-axis"></line>
<line x1="355" y1="52" x2="355" y2="370" class="rn-grid"></line>
<line x1="70" y1="70" x2="648" y2="70" class="rn-grid" stroke-dasharray="6 6"></line>
<text x="60" y="75" text-anchor="end" class="rn-tick">1</text>
<text x="60" y="215" text-anchor="end" class="rn-tick">0</text>
<text x="60" y="355" text-anchor="end" class="rn-tick">−1</text>
<text x="70" y="390" text-anchor="middle" class="rn-tick">−3</text>
<text x="355" y="390" text-anchor="middle" class="rn-tick">0</text>
<text x="640" y="390" text-anchor="middle" class="rn-tick">3</text>
<text x="648" y="412" text-anchor="end" class="rn-cap">pre-activation a</text>
<path id="rnTanhCurve" fill="none" stroke="#73B222" stroke-width="4" stroke-linecap="round"></path>
<path id="rnTanhDeriv" fill="none" stroke="#C29E08" stroke-width="3.5" stroke-linecap="round" stroke-dasharray="9 5"></path>
<line id="rnTanhGuide" x1="355" y1="210" x2="355" y2="210" stroke="#3576C0" stroke-width="2" stroke-dasharray="5 5"></line>
<circle id="rnTanhDot" cx="355" cy="210" r="9" fill="#3576C0" stroke="#fff" stroke-width="3"></circle>
<circle id="rnTanhDotD" cx="355" cy="70" r="7" fill="#C29E08" stroke="#fff" stroke-width="3"></circle>
<foreignObject x="482.0" y="96.6" width="117" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#5A8C1C;font-weight:800" data-tex="h=\tanh a"></div></foreignObject>
<foreignObject x="482.0" y="121.6" width="80" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#8C7106;font-weight:800" data-tex="1-h^2"></div></foreignObject>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnTanhRange">Pre-activation a</label>
<input id="rnTanhRange" type="range" min="-3" max="3" step="0.05" value="0.6">
<div id="rnTanhA" class="live-number">0.60</div>
<div class="live-caption">the sum of the token contribution, the memory contribution, and the bias</div>
<div id="rnTanhH" class="live-number" style="color:#5A8C1C">0.5370</div>
<div class="live-caption">state <code>h = tanh a</code></div>
<div id="rnTanhD" class="live-number" style="color:#8C7106">0.7116</div>
<div class="live-caption">factor <code>1 − h²</code> for the gradient</div>
</div>
</div>
</div>
<p class="stage-hint">The value 0.6 comes from the running example: it is the first coordinate of the pre-activation <code>a₁</code>, so the initial state on the plot is 0.5370.</p>

<div class="callout-yellow">
  <strong>The yellow curve shows what fraction of the gradient a time step lets through.</strong> While the state is close to zero, a step back hardly weakens the gradient. But if <code>h</code> moves toward ±1, the factor drops almost to zero: the output of a saturated cell hardly reacts to the input, and almost no gradient passes back.
</div>

<p>
  We take the cell apart piece by piece: first we build it as an ordinary layer, then we see what it lacks, and then we add the missing part.
</p>

<div class="stage" id="stageCell" tabindex="0">
  <div class="stage-figure">
<svg id="cl" viewBox="0 0 960 660" role="img" aria-label="Detailed diagram of the RNN cell: inputs, weight matrices, hidden state, output, and the recurrent connection">
  <style>
    #cl { font-family: Helvetica, Arial, sans-serif; }
    #cl .var  { fill: #ffffff; stroke: #3576C0; stroke-width: 1.6; }
    #cl .varh { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #cl .varo { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.7; }
    #cl .op   { fill: #ffffff; stroke: #C29E08; stroke-width: 1.7; }
    #cl .wbox { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.7; }
    #cl .lblb { font-size: 17px; fill: #3576C0; }
    #cl .lbly { font-size: 17px; fill: #8C7106; }
    #cl .lblg { font-size: 17px; fill: #5A8C1C; }
    #cl .wlbl { font-size: 16px; fill: #8C7106; font-weight: 700; }
    #cl .cap  { font-size: 14px; fill: #5E5850; }
    #cl .capr { font-size: 15px; fill: #C30B0A; }
    #cl .dots { font-size: 20px; fill: #5E5850; }
    #cl .edge { stroke: #9A948C; stroke-width: 0.9; fill: none; }
    #cl .edge2{ stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #cl .curve{ stroke: #C30B0A; stroke-width: 2; fill: none; }
    #cl .divl { stroke: #C29E08; stroke-width: 1.2; }
    #cl .loop { stroke: #C29E08; stroke-width: 2; fill: none; stroke-dasharray: 7 5; }
    #cl .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="cl-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/>
    </marker>
    <marker id="cl-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
  </defs>

  <text x="205" y="32" class="legend">E: size of the token vector</text>
  <text x="205" y="52" class="legend">H: size of the hidden state</text>
  <text x="205" y="72" class="legend">O: output size of one step</text>
  <text x="205" y="92" class="legend">t: time step number</text>

  <g data-key="xin">
    <text x="62" y="34" class="cap" text-anchor="middle">input of step t</text>
    <circle cx="62" cy="90"  r="26" class="var"/>
    <foreignObject x="39.5" y="70.9" width="45" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x^{1}"></div></foreignObject>
    <circle cx="62" cy="168" r="26" class="var"/>
    <foreignObject x="39.5" y="148.9" width="45" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x^{2}"></div></foreignObject>
    <text x="62" y="222" class="dots" text-anchor="middle">⋮</text>
    <circle cx="62" cy="262" r="26" class="var"/>
    <foreignObject x="39.5" y="242.9" width="45" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#3576C0;font-weight:400" data-tex="x^{E}"></div></foreignObject>
  </g>

  <g data-key="exh">
    <line x1="88" y1="90"  x2="314" y2="240" class="edge"/>
    <line x1="88" y1="90"  x2="314" y2="340" class="edge"/>
    <line x1="88" y1="90"  x2="314" y2="460" class="edge"/>
    <line x1="88" y1="168" x2="314" y2="240" class="edge"/>
    <line x1="88" y1="168" x2="314" y2="340" class="edge"/>
    <line x1="88" y1="168" x2="314" y2="460" class="edge"/>
    <line x1="88" y1="262" x2="314" y2="240" class="edge"/>
    <line x1="88" y1="262" x2="314" y2="340" class="edge"/>
    <line x1="88" y1="262" x2="314" y2="460" class="edge"/>
  </g>

  <g data-key="wxh">
    <rect x="110" y="286" width="80" height="36" rx="6" class="wbox"/>
    <foreignObject x="123.1" y="286.2" width="54" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106;font-weight:700" data-tex="W_{xh}"></div></foreignObject>
  </g>

  <g data-key="hsum">
    <circle cx="350" cy="240" r="36" class="op"/>
    <line x1="350" y1="205" x2="350" y2="275" class="divl"/>
    <foreignObject x="312.0" y="213.4" width="40" height="54"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="358,258 364,255 370,246 376,234 382,225 388,222" class="curve"/>
    <circle cx="350" cy="340" r="36" class="op"/>
    <line x1="350" y1="305" x2="350" y2="375" class="divl"/>
    <foreignObject x="312.0" y="313.4" width="40" height="54"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="358,358 364,355 370,346 376,334 382,325 388,322" class="curve"/>
    <circle cx="350" cy="460" r="36" class="op"/>
    <line x1="350" y1="425" x2="350" y2="495" class="divl"/>
    <foreignObject x="312.0" y="433.4" width="40" height="54"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="358,478 364,475 370,466 376,454 382,445 388,442" class="curve"/>
    <text x="350" y="530" class="cap" text-anchor="middle">sum + activation</text>
  </g>

  <g data-key="hout">
    <line x1="386" y1="240" x2="437" y2="240" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="386" y1="340" x2="437" y2="340" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="386" y1="460" x2="437" y2="460" class="edge2" marker-end="url(#cl-arw)"/>
    <circle cx="470" cy="240" r="27" class="varh"/>
    <foreignObject x="442.2" y="220.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106;font-weight:400" data-tex="h^{1}_{t}"></div></foreignObject>
    <circle cx="470" cy="340" r="27" class="varh"/>
    <foreignObject x="442.2" y="320.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106;font-weight:400" data-tex="h^{2}_{t}"></div></foreignObject>
    <text x="470" y="408" class="dots" text-anchor="middle">⋮</text>
    <circle cx="470" cy="460" r="27" class="varh"/>
    <foreignObject x="442.2" y="440.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106;font-weight:400" data-tex="h^{H}_{t}"></div></foreignObject>
    <text x="470" y="196" class="cap" text-anchor="middle">hidden state</text>
  </g>

  <g data-key="ehy">
    <line x1="497" y1="240" x2="626" y2="110" class="edge"/>
    <line x1="497" y1="240" x2="626" y2="220" class="edge"/>
    <line x1="497" y1="240" x2="626" y2="340" class="edge"/>
    <line x1="497" y1="340" x2="626" y2="110" class="edge"/>
    <line x1="497" y1="340" x2="626" y2="220" class="edge"/>
    <line x1="497" y1="340" x2="626" y2="340" class="edge"/>
    <line x1="497" y1="460" x2="626" y2="110" class="edge"/>
    <line x1="497" y1="460" x2="626" y2="220" class="edge"/>
    <line x1="497" y1="460" x2="626" y2="340" class="edge"/>
  </g>

  <g data-key="why">
    <rect x="556" y="150" width="80" height="36" rx="6" class="wbox"/>
    <foreignObject x="567.1" y="150.2" width="54" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106;font-weight:700" data-tex="W_{hy}"></div></foreignObject>
  </g>

  <g data-key="ysum">
    <circle cx="660" cy="110" r="34" class="op"/>
    <line x1="660" y1="77" x2="660" y2="143" class="divl"/>
    <foreignObject x="623.0" y="86.1" width="40" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:22px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="667,127 673,124 679,116 685,105 691,96 696,93" class="curve"/>
    <circle cx="660" cy="220" r="34" class="op"/>
    <line x1="660" y1="187" x2="660" y2="253" class="divl"/>
    <foreignObject x="623.0" y="196.1" width="40" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:22px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="667,237 673,234 679,226 685,215 691,206 696,203" class="curve"/>
    <circle cx="660" cy="340" r="34" class="op"/>
    <line x1="660" y1="307" x2="660" y2="373" class="divl"/>
    <foreignObject x="623.0" y="316.1" width="40" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:22px;color:#8C7106;font-weight:400" data-tex="\Sigma"></div></foreignObject>
    <polyline points="667,357 673,354 679,346 685,335 691,326 696,323" class="curve"/>
  </g>

  <g data-key="yout">
    <line x1="694" y1="110" x2="750" y2="110" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="694" y1="220" x2="750" y2="220" class="edge2" marker-end="url(#cl-arw)"/>
    <line x1="694" y1="340" x2="750" y2="340" class="edge2" marker-end="url(#cl-arw)"/>
    <circle cx="783" cy="110" r="27" class="varo"/>
    <foreignObject x="755.2" y="90.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C;font-weight:400" data-tex="y^{1}_{t}"></div></foreignObject>
    <circle cx="783" cy="220" r="27" class="varo"/>
    <foreignObject x="755.2" y="200.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C;font-weight:400" data-tex="y^{2}_{t}"></div></foreignObject>
    <text x="783" y="292" class="dots" text-anchor="middle">⋮</text>
    <circle cx="783" cy="340" r="27" class="varo"/>
    <foreignObject x="755.2" y="320.9" width="56" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C;font-weight:400" data-tex="y^{O}_{t}"></div></foreignObject>
    <text x="783" y="62" class="cap" text-anchor="middle">output of step t</text>
  </g>

  <g data-key="hprev">
    <circle cx="62" cy="370" r="27" class="varh"/>
    <foreignObject x="26.8" y="353.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{1}_{t-1}"></div></foreignObject>
    <circle cx="62" cy="452" r="27" class="varh"/>
    <foreignObject x="26.8" y="435.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{2}_{t-1}"></div></foreignObject>
    <text x="62" y="518" class="dots" text-anchor="middle">⋮</text>
    <circle cx="62" cy="566" r="27" class="varh"/>
    <foreignObject x="26.8" y="549.6" width="70" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="h^{H}_{t-1}"></div></foreignObject>
    <text x="95" y="596" class="cap">previous step memory</text>
  </g>

  <g data-key="ehh">
    <line x1="89" y1="370" x2="314" y2="240" class="edge"/>
    <line x1="89" y1="370" x2="314" y2="340" class="edge"/>
    <line x1="89" y1="370" x2="314" y2="460" class="edge"/>
    <line x1="89" y1="452" x2="314" y2="240" class="edge"/>
    <line x1="89" y1="452" x2="314" y2="340" class="edge"/>
    <line x1="89" y1="452" x2="314" y2="460" class="edge"/>
    <line x1="89" y1="566" x2="314" y2="240" class="edge"/>
    <line x1="89" y1="566" x2="314" y2="340" class="edge"/>
    <line x1="89" y1="566" x2="314" y2="460" class="edge"/>
  </g>

  <g data-key="whh">
    <rect x="110" y="430" width="80" height="36" rx="6" class="wbox"/>
    <foreignObject x="123.1" y="430.2" width="54" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106;font-weight:700" data-tex="W_{hh}"></div></foreignObject>
  </g>

  

  

  

  <g data-key="prob" data-only="1">
    <text x="530" y="500" class="capr">the output depends only on the current token</text>
    <foreignObject x="530.0" y="504.6" width="377" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#C30B0A;font-weight:400"><span>step <span data-tex="t = 2"></span> knows nothing about step <span data-tex="t = 1"></span></span></div></foreignObject>
  </g>

  

  <g data-key="loop" data-only="1">
    <path d="M 470 487 L 470 612 L 62 612 L 62 596" class="loop" marker-end="url(#cl-arwy)"/>
    <foreignObject x="342.9" y="581.3" width="314" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:700"><span><span data-tex="h_t"></span> becomes <span data-tex="h_{t-1}"></span> at the next step</span></div></foreignObject>
  </g>

  <text x="40" y="648" class="legend">circle: a value or an operation · yellow: parameters and memory · green: forward pass output</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="xin" data-focus="xin">
      <div class="step-kicker">Step 1 · input</div>
      <h4>One token arrives at the input</h4>
      <p>
        The vector <code>x<sub>t</sub></code> consists of <code>E</code> numbers. It can be the one-hot vector from Part one or a trainable embedding: the cell does not care, it sees a vector of fixed length.
      </p>
      <div class="math-display" data-tex="x_t = \left(x_t^1,\; x_t^2,\; \dots,\; x_t^E\right)"></div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hsum hout" data-focus="wxh hsum">
      <div class="step-kicker">Step 2 · the familiar linear layer</div>
      <h4><span class="math-inline" data-tex="W_{xh}"></span>: an ordinary weight matrix</h4>
      <p>
        Every input is connected to every summing node, so there are exactly <code>E × H</code> weights. A summing node adds up the weighted inputs, adds the bias, and passes the result through the activation. So far there is nothing recurrent in this diagram: it is the first layer of a fully connected network.
      </p>
      <div class="math-display" data-tex="h_t = f\left(x_t W_{xh} + b_h\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the same data all the way through</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Substitute</span>
            <div class="math-display worked-math" data-tex="x_1=(1,0,0,0),\quad W_{xh}=\begin{pmatrix}0.5&amp;-0.4\\0.2&amp;0.9\\-0.6&amp;0.3\\0.7&amp;0.1\end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Result</span>
            <div class="math-display worked-math" data-tex="x_1 W_{xh} = (0.5,\; -0.4)"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>How to read this:</strong> multiplying a one-hot vector by a matrix takes row number 1 out of it. This is why <code>W<sub>xh</sub></code> with one-hot input works as an embedding table.</p>
      </div>
    </div>
    <div class="step-panel" data-on="hout ehy why ysum yout" data-focus="why ysum yout">
      <div class="step-kicker">Step 3 · output layer</div>
      <h4>From memory of size H to an answer of size O</h4>
      <p>
        The hidden state is an internal representation, and its size <code>H</code> is chosen by the engineer. To get an answer in the required format, we put one more matrix <code>W<sub>hy</sub></code> of shape <code>[H, O]</code> on top. For a language model <code>O</code> equals the vocabulary size, and softmax is added on top.
      </p>
      <div class="math-display" data-tex="y_t = f\left(h_t W_{hy} + b_y\right)"></div>
      <p>
        <code>W<sub>hy</sub></code> looks only at <code>h<sub>t</sub></code>. The whole history of the sequence must already be packed into these <code>H</code> numbers.
      </p>
    </div>
    <div class="step-panel" data-on="xin hout yout prob" data-focus="prob">
      <div class="step-kicker">Step 4 · what is missing</div>
      <h4>This network has no memory</h4>
      <p>
        If we feed each token in turn to the same diagram, we get <code>T</code> independent predictions. The same input always gives the same output, no matter what came before it.
      </p>
      <div class="callout-red">
        <strong>What breaks:</strong> “he” and “she” at the beginning of a sentence do not affect the choice of the verb at the end; a closing bracket knows nothing about the opening one; the negation “not” does not change the meaning of the next word. A network without memory cannot solve such tasks.
      </div>
    </div>
    <div class="step-panel" data-on="xin hout hprev" data-focus="hprev">
      <div class="step-kicker">Step 5 · second line of inputs</div>
      <h4>The previous state is fed in as one more input</h4>
      <p>
        Add a second column on the left: the vector <code>h<sub>t−1</sub></code> that this same cell produced at the previous step. Its length is <code>H</code>, because it is the cell’s own past output.
      </p>
      <p>
        At the very first step there is no previous state yet, so we take <code>h<sub>0</sub> = 0</code>. Sometimes it is made a trainable parameter, but the zero vector is the standard choice.
      </p>
    </div>
    <div class="step-panel" data-on="xin hprev ehh whh hsum hout" data-focus="whh ehh">
      <div class="step-kicker">Step 6 · memory weights</div>
      <h4><span class="math-inline" data-tex="W_{hh}"></span> decides what to remember</h4>
      <p>
        The second line of inputs has its own weight matrix <code>W<sub>hh</sub></code> of shape <code>[H, H]</code>: it takes <code>H</code> numbers and gives <code>H</code> numbers to the same summing nodes. This matrix determines how the old state is mixed with the new information.
      </p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the same data all the way through</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Substitute</span>
            <div class="math-display worked-math" data-tex="h_1=(0.537,\,-0.462),\quad W_{hh}=\begin{pmatrix}0.4&amp;-0.2\\0.1&amp;0.5\end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Result</span>
            <div class="math-display worked-math" data-tex="h_1 W_{hh} = (0.1686,\; -0.3385)"></div>
          </div>
        </div>
        <div class="worked-trace">
          <div class="worked-trace-title">Expanding the multiplication</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">output 1</div>
            <div class="math-display worked-trace-math" data-tex="0.537\cdot0.4 + (-0.462)\cdot0.1 = 0.1686"></div>
            <div class="worked-trace-note">the first column of W<sub>hh</sub> collects the whole state into one number</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">output 2</div>
            <div class="math-display worked-trace-math" data-tex="0.537\cdot(-0.2) + (-0.462)\cdot0.5 = -0.3385"></div>
            <div class="worked-trace-note">the second column gives its own, independent combination of the same numbers</div>
          </div>
        </div>
        <p class="worked-reading"><strong>How to read this:</strong> the memory is recomputed, not copied: each coordinate of the new state depends on all coordinates of the old one.</p>
      </div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hprev ehh whh hsum hout ehy why ysum yout" data-focus="hsum">
      <div class="step-kicker">Step 7 · cell formula</div>
      <h4>Two inputs meet in one summing node</h4>
      <p>
        A summing node does not distinguish where a term came from. It adds the contribution of the current token, the contribution of the previous state, and the bias, and then applies the activation. This is how the whole Vanilla RNN cell works.
      </p>
      <div class="math-display" data-tex="h_t = \tanh\left(x_t W_{xh} + h_{t-1} W_{hh} + b_h\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the same data all the way through</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Substitute</span>
            <div class="math-display worked-math" data-tex="x_2 W_{xh}=(0.2,\,0.9),\;\; h_1 W_{hh}=(0.1686,\,-0.3385),\;\; b_h=(0.1,\,-0.1)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Result</span>
            <div class="math-display worked-math" data-tex="\begin{gathered}h_2=\tanh(0.4686,\;0.4615)\\=(0.4371,\;0.4313)\end{gathered}"></div>
          </div>
        </div>
        <p class="worked-reading"><strong>How to read this:</strong> the state <code>h₂</code> already mixes both tokens, <code>&lt;BOS&gt;</code> and <code>you</code>. This is the memory.</p>
      </div>
    </div>
    <div class="step-panel" data-on="xin exh wxh hprev ehh whh hsum hout ehy why ysum yout loop" data-focus="loop">
      <div class="step-kicker">Step 8 · closing the loop</div>
      <h4>The output of a step becomes the input of the next one</h4><div class="math-display" data-tex="\begin{gathered}[B,H]=[B,E]\,[E,H]+[B,H]\,[H,H]+[B,H]\\{}[B,O]=[B,H]\,[H,O]+[B,O]\end{gathered}"></div>
      <p>
        Only the dashed arrow distinguishes this diagram from two fully connected layers. The value <code>h<sub>t</sub></code> is not thrown away after the step but returns to the same cell in the role of <code>h<sub>t−1</sub></code>.
      </p>
      <p>
        The shapes of all tensors stay the same as in an ordinary network: both weight matrices give a result of shape <code>[B, H]</code>, so the products can simply be added.
      </p>
      <table class="shape-table">
        <tr><th>Object</th><th>Shape</th><th>In the example</th></tr>
        <tr><td><code>x<sub>t</sub></code></td><td>[B, E]</td><td>[1, 4]</td></tr>
        <tr><td><code>W<sub>xh</sub></code></td><td>[E, H]</td><td>[4, 2]</td></tr>
        <tr><td><code>h<sub>t−1</sub></code>, <code>h<sub>t</sub></code></td><td>[B, H]</td><td>[1, 2]</td></tr>
        <tr><td><code>W<sub>hh</sub></code></td><td>[H, H]</td><td>[2, 2]</td></tr>
        <tr><td><code>W<sub>hy</sub></code></td><td>[H, O]</td><td>[2, 4]</td></tr>
        <tr><td><code>y<sub>t</sub></code></td><td>[B, O]</td><td>[1, 4]</td></tr>
      </table>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
  <strong>Key point of this part:</strong> an RNN cell is a linear layer with two inputs instead of one. The neuron in it is an ordinary one, and the second input is the layer’s own output from the previous step.
</div>

---



### From a fully connected layer to a recurrent cell

<p>
  The same idea in one diagram: an ordinary fully connected layer, an RNN cell whose input also includes the memory of the previous time step, and the same cell unrolled over the three time steps of the running example.
</p>

<div class="stage-figure" style="margin-bottom:1.4em"><svg id="fig-cell" class="rnn-svg" viewBox="0 0 960 410" role="img" aria-label="A fully connected layer, an RNN cell with a memory loop, and its unrolling over three time steps"><style>#fig-cell text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fa-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="fa-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="fa-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker><marker id="fa-R" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="10" refY="7" orient="auto"><path d="M0,0 L14,7 L0,14 Z" fill="#C30B0A"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">From a fully connected layer to an RNN cell and its unrolling</text><text x="30" y="56" text-anchor="start" class="v-small">Blue: data, yellow: trainable operation, green: output. Dashed: memory that goes to the next time step.</text><path d="M232 84 V352" class="thin" stroke-dasharray="3 4"/><path d="M502 84 V352" class="thin" stroke-dasharray="3 4"/><text x="30" y="96" text-anchor="start" class="v-small" font-weight="700">1 · fully connected layer</text><text x="250" y="96" text-anchor="start" class="v-small" font-weight="700">2 · RNN cell</text><text x="520" y="96" text-anchor="start" class="v-small" font-weight="700">3 · the same cell at three steps</text><rect x="82" y="118" width="90" height="36" rx="10" class="box-green"/><foreignObject x="82" y="119" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="y"></div></foreignObject><path d="M127 208 L127 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="57" y="208" width="140" height="70" rx="10" class="box-yellow"/><foreignObject x="57" y="210" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="W,\ b"></div></foreignObject><foreignObject x="57" y="240" width="140" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="xW+b"></div></foreignObject><path d="M127 316 L127 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="82" y="316" width="90" height="34" rx="10" class="box-blue"/><foreignObject x="82" y="316" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:400" data-tex="x"></div></foreignObject><rect x="305" y="118" width="90" height="36" rx="10" class="box-green"/><foreignObject x="305" y="119" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="y_t"></div></foreignObject><path d="M350 208 L350 157" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="354" y="164" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{hy},\ b_y"></div></foreignObject><rect x="275" y="208" width="150" height="70" rx="10" class="box-yellow"/><foreignObject x="275" y="210" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="275" y="240" width="150" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_t"></div></foreignObject><path d="M425 226 H462 V262 H429" fill="none" stroke="#C29E08" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#fa-y)"/><foreignObject x="442" y="278" width="64" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#8C7106;font-weight:400" data-tex="h_t\to h_{t-1}"></div></foreignObject><path d="M350 316 L350 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="305" y="316" width="90" height="34" rx="10" class="box-blue"/><foreignObject x="305" y="316" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:400" data-tex="x_t"></div></foreignObject><rect x="555" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="555" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_1"></div></foreignObject><path d="M590 208 L590 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="540" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="590" y="228" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="540" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M590 316 L590 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="535" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="535" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><rect x="695" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="695" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_2"></div></foreignObject><path d="M730 208 L730 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="680" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="730" y="228" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="680" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M730 316 L730 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="675" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="675" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><rect x="835" y="118" width="70" height="36" rx="10" class="box-green"/><foreignObject x="835" y="119" width="70" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y_3"></div></foreignObject><path d="M870 208 L870 157" class="edge-green" marker-end="url(#fa-g)"/><rect x="820" y="208" width="100" height="70" rx="10" class="box-yellow"/><text x="870" y="228" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="820" y="238" width="100" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M870 316 L870 281" class="edge-green" marker-end="url(#fa-g)"/><rect x="815" y="316" width="110" height="34" rx="10" class="box-blue"/><foreignObject x="815" y="316" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M512 243 L538 243" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="506" y="210" width="34" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M640 243 L678 243" class="edge-green" marker-end="url(#fa-g)"/><path d="M780 243 L818 243" class="edge-green" marker-end="url(#fa-g)"/><foreignObject x="651" y="210" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><foreignObject x="791" y="210" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><foreignObject x="30" y="368" width="194" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="y=f\left(xW+b\right)"></div></foreignObject><foreignObject x="240" y="368" width="256" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right)"></div></foreignObject><foreignObject x="512" y="368" width="430" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:400"><span>the same <span data-tex="W_{xh},\ W_{hh},\ b_h,\ W_{hy},\ b_y"></span> at all time steps</span></div></foreignObject></svg></div>

<p>
  A fully connected layer has no memory: the input <span class="math-inline" data-tex="x"></span> arrived, the layer computed <span class="math-inline" data-tex="y=f(xW+b)"></span>, and it remembers nothing more about this input. An RNN cell has two inputs: the token <span class="math-inline" data-tex="x_t"></span> and the state of the previous time step <span class="math-inline" data-tex="h_{t-1}"></span>. From them it builds the new state <span class="math-inline" data-tex="h_t"></span>, and the output layer with <span class="math-inline" data-tex="W_{hy},\ b_y"></span> turns <span class="math-inline" data-tex="h_t"></span> into the output <span class="math-inline" data-tex="y_t"></span>. The dashed loop in the second panel shows that <span class="math-inline" data-tex="h_t"></span> becomes <span class="math-inline" data-tex="h_{t-1}"></span> at the next time step.
</p>

<p>
  The third panel shows the same loop unrolled in time. At the first time step the cell receives <span class="math-inline" data-tex="x_1"></span> (the token &lt;BOS&gt;) and <span class="math-inline" data-tex="h_0=0"></span>, at the second <span class="math-inline" data-tex="x_2"></span> (you) and <span class="math-inline" data-tex="h_1"></span>, at the third <span class="math-inline" data-tex="x_3"></span> (will) and <span class="math-inline" data-tex="h_2"></span>. So <span class="math-inline" data-tex="h_3"></span> depends on all three tokens: on <span class="math-inline" data-tex="x_3"></span> directly, on <span class="math-inline" data-tex="x_2"></span> through <span class="math-inline" data-tex="h_2"></span>, on <span class="math-inline" data-tex="x_1"></span> through the chain <span class="math-inline" data-tex="h_1\to h_2\to h_3"></span>.
</p>

<p>
  There are no extra matrices: the same <span class="math-inline" data-tex="W_{xh}"></span>, <span class="math-inline" data-tex="W_{hh}"></span>, <span class="math-inline" data-tex="b_h"></span>, <span class="math-inline" data-tex="W_{hy}"></span>, <span class="math-inline" data-tex="b_y"></span> work at all time steps. The unrolling draws the loop <code>for t in range(T)</code>, not three different layers. This has a consequence for training: each parameter is used <span class="math-inline" data-tex="T"></span> times, and its gradient will be a sum of <span class="math-inline" data-tex="T"></span> contributions.
</p>

### Types of recurrent networks: where the input is and where the answer is

<p>
  The same cell solves different problems. What changes is only the time steps at which it is given an input and the time steps at which an answer is taken. This determines where the loss is computed, so before Part 3 we go through five schemes and choose the one used in the running example.
</p>

<div class="stage" id="stageRnnTypes" tabindex="0" aria-label="Five schemes of a recurrent network">
  <div class="stage-figure"><svg id="fig-types" class="rnn-svg" viewBox="0 0 960 520" role="img" aria-label="Five schemes of a recurrent network: where the input is and at which time steps the answer is taken"><style>#fig-types text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ty-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="ty-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="ty-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">Where the input and the answer are: five schemes of a recurrent network</text><text x="30" y="56" text-anchor="start" class="v-small">Blue: input, yellow: cell, green: output, red: error. Dashed input: the network receives its own previous answer.</text><text x="24" y="154" text-anchor="start" class="v-small">error</text><text x="24" y="218" text-anchor="start" class="v-small">output</text><text x="24" y="310" text-anchor="start" class="v-small">cell</text><text x="24" y="414" text-anchor="start" class="v-small">input</text><rect x="30" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="182" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="334" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="486" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="638" y="72" width="140" height="30" rx="15" class="formula-bg"/><rect x="790" y="72" width="140" height="30" rx="15" class="formula-bg"/><g data-key="c1" data-only="1"><rect x="30" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c2" data-only="1"><rect x="182" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c3" data-only="1"><rect x="334" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c4" data-only="1"><rect x="486" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c5" data-only="1"><rect x="638" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><g data-key="c6" data-only="1"><rect x="790" y="72" width="140" height="30" rx="15" fill="#EAF2FA" stroke="#3576C0" stroke-width="2.2"/></g><text x="100.0" y="92" text-anchor="middle" class="v-lbl13">one-to-one</text><text x="252.0" y="92" text-anchor="middle" class="v-lbl13">many-to-one</text><text x="404.0" y="92" text-anchor="middle" class="v-lbl13">one-to-many</text><text x="556.0" y="92" text-anchor="middle" class="v-lbl13">many-to-many</text><text x="708.0" y="92" text-anchor="middle" class="v-lbl13">seq2seq</text><text x="860.0" y="92" text-anchor="middle" class="v-lbl13">our example</text><g data-key="t1" data-only="1"><rect x="405.0" y="392" width="150" height="34" rx="10" class="box-blue"/><foreignObject x="405.0" y="392" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x"></span> · photo</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="270" width="150" height="70" rx="10" class="box-yellow"/><foreignObject x="405.0" y="288" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="W,\ b"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="196" width="150" height="34" rx="10" class="box-green"/><foreignObject x="405.0" y="196" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y"></span> · cat</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="405.0" y="132" width="150" height="34" rx="10" class="box-red"/><foreignObject x="405.0" y="132" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Example: photo → class. One input, one answer, one error. No memory: this is an ordinary fully connected network.</span></div></foreignObject></g><g data-key="t2" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · film</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><text x="300" y="218" text-anchor="middle" class="v-small">output not used</text><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · was</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><text x="480" y="218" text-anchor="middle" class="v-small">output not used</text><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · great</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y"></span> · positive</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Example: the review “film was great” → positive. One answer, from the last state <span data-tex="h_3"></span>.</span></div></foreignObject></g><g data-key="t3" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x"></span> · photo</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · cat</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="\hat y_1"></span></span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · sleeps</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="\hat y_2"></span></span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · &lt;EOS&gt;</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Example: photo → caption “cat sleeps”. Each word produced goes to the input of the next time step.</span></div></foreignObject></g><g data-key="t4" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · cat</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · noun</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · sleeps</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · verb</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · here</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · adv.</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Example: part-of-speech tagging. Each input token gets its own answer and its own error.</span></div></foreignObject></g><g data-key="t5" data-only="1"><rect x="113.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="113.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · j’aime</span></div></foreignObject><path d="M165 392 L165 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="113.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="165" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="113.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><text x="165" y="218" text-anchor="middle" class="v-small">output not used</text><rect x="239.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="239.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · les</span></div></foreignObject><path d="M291 392 L291 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="239.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="291" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="239.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><text x="291" y="218" text-anchor="middle" class="v-small">output not used</text><rect x="365.0" y="392" width="104" height="34" rx="10" class="box-blue"/><foreignObject x="365.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · chats</span></div></foreignObject><path d="M417 392 L417 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="365.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="417" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="365.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><text x="417" y="218" text-anchor="middle" class="v-small">output not used</text><rect x="491.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="491.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>&lt;BOS&gt;</span></div></foreignObject><path d="M543 392 L543 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="543" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="491.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_1"></div></foreignObject><path d="M543 270 L543 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="491.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · I</span></div></foreignObject><path d="M543 196 L543 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="491.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="491.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="617.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="617.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>I</span></div></foreignObject><path d="M669 392 L669 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="669" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="617.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_2"></div></foreignObject><path d="M669 270 L669 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="617.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · love</span></div></foreignObject><path d="M669 196 L669 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="617.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="617.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="743.0" y="392" width="104" height="34" rx="10" class="box-blue" stroke-dasharray="6 4"/><foreignObject x="743.0" y="392" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span>love</span></div></foreignObject><path d="M795 392 L795 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="270" width="104" height="70" rx="10" class="box-yellow"/><text x="795" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="743.0" y="298" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="s_3"></div></foreignObject><path d="M795 270 L795 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="196" width="104" height="34" rx="10" class="box-green"/><foreignObject x="743.0" y="196" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · cats</span></div></foreignObject><path d="M795 196 L795 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="743.0" y="132" width="104" height="34" rx="10" class="box-red"/><foreignObject x="743.0" y="132" width="104" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M69.0 305 L111.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="67.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M217.0 305 L237.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M343.0 305 L363.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M469.0 305 L489.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M595.0 305 L615.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M721.0 305 L741.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M113 446 H459" class="thin"/><path d="M491 446 H847" class="thin"/><text x="286" y="464" text-anchor="middle" class="v-small">the encoder reads the sentence</text><text x="669" y="464" text-anchor="middle" class="v-small">the decoder writes the translation</text><foreignObject x="440.0" y="236" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:400" data-tex="s_0=h_3"></div></foreignObject><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Example: translation “j’aime les chats” → “I love cats”. The input and output lengths can differ.</span></div></foreignObject></g><g data-key="t6" data-only="1"><rect x="230.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="230.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><path d="M300 392 L300 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="300" y="290" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="230.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M300 270 L300 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="230.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_1"></span> · you</span></div></foreignObject><path d="M300 196 L300 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="230.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="230.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_1"></div></foreignObject><rect x="410.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="410.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M480 392 L480 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="480" y="290" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="410.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M480 270 L480 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="410.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_2"></span> · will</span></div></foreignObject><path d="M480 196 L480 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="410.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="410.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_2"></div></foreignObject><rect x="590.0" y="392" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="590.0" y="392" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M660 392 L660 342" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="270" width="140" height="70" rx="10" class="box-yellow"/><text x="660" y="290" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="590.0" y="298" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M660 270 L660 233" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="196" width="140" height="34" rx="10" class="box-green"/><foreignObject x="590.0" y="196" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="\hat y_3"></span> · pass</span></div></foreignObject><path d="M660 196 L660 169" class="edge-green" marker-end="url(#ty-g)"/><rect x="590.0" y="132" width="140" height="34" rx="10" class="box-red"/><foreignObject x="590.0" y="132" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L_3"></div></foreignObject><path d="M186.0 305 L228.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="184.0" y="272" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M370.0 305 L408.0 305" class="edge-green" marker-end="url(#ty-g)"/><path d="M550.0 305 L588.0 305" class="edge-green" marker-end="url(#ty-g)"/><foreignObject x="24" y="478" width="912" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>Our example: at every time step we predict the next token, <span data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></span>.</span></div></foreignObject></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="c1 t1" data-focus="c1"><div class="step-kicker">Step 1 · one-to-one</div><h4>One to one: the starting point</h4><p>An ordinary fully connected network from the previous articles: one input <span class="math-inline" data-tex="x"></span>, one answer <span class="math-inline" data-tex="\hat y"></span>, one error. The input has no order, so no hidden state is needed. The other schemes differ from it in two things: for how many time steps the network reads the input and at which time steps the answer is taken.</p><div class="math-display" data-tex="\hat y=\operatorname{softmax}(xW+b),\qquad \mathcal L=-\ln\hat y[\text{target}]"></div></div>
    <div class="step-panel" data-on="c2 t2" data-focus="c2"><div class="step-kicker">Step 2 · many-to-one</div><h4>Many to one: read everything, answer once</h4><p>The cell reads the review token by token, and the outputs of the first time steps are not used. The answer is built only from the last state <span class="math-inline" data-tex="h_T"></span>, which has seen the whole review. This is how text classification is done: sentiment, spam.</p><div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right),\ \ t=1,\dots,T"></div><div class="math-display" data-tex="\hat y=\operatorname{softmax}\left(h_TW_{hy}+b_y\right),\qquad \mathcal L=-\ln\hat y[\text{target}]"></div><p>There is one error, at the last time step. To reach the weights at the first token, its gradient travels back through all <span class="math-inline" data-tex="T"></span> cells.</p></div>
    <div class="step-panel" data-on="c3 t3" data-focus="c3"><div class="step-kicker">Step 3 · one-to-many</div><h4>One to many: from one vector to a sequence</h4><p>There is one input: for example, the feature vector of an image at the first time step. Then the network writes a caption: at each time step it outputs a word, and this word becomes the input of the next time step (dashed blocks). Generation stops at the token &lt;EOS&gt;. During training the correct previous word is usually fed in instead of the one the network produced: then an error at one time step does not throw off all the following ones.</p><div class="math-display" data-tex="x_t=\hat y_{t-1}\ \ (t\ge 2),\qquad \mathcal L=\frac1T\sum_{t=1}^{T}\mathcal L_t"></div></div>
    <div class="step-panel" data-on="c4 t4" data-focus="c4"><div class="step-kicker">Step 4 · many-to-many</div><h4>Many to many: an answer at every time step</h4><p>Each input token immediately gets its own answer: a part of speech or a type of named entity. The answer at time step <span class="math-inline" data-tex="t"></span> is built from <span class="math-inline" data-tex="h_t"></span>, and <span class="math-inline" data-tex="h_t"></span> has seen only the tokens from the first to number <span class="math-inline" data-tex="t"></span>. Each time step has its own error, and the total is their mean.</p><div class="math-display" data-tex="\hat y_t=\operatorname{softmax}\left(h_tW_{hy}+b_y\right),\qquad \mathcal L=\frac1T\sum_{t=1}^{T}\left(-\ln\hat y_t[\text{target}_t]\right)"></div></div>
    <div class="step-panel" data-on="c5 t5" data-focus="c5"><div class="step-kicker">Step 5 · seq2seq</div><h4>Encoder and decoder</h4><p>Two RNNs in a row. The encoder reads the whole sentence without outputs, as in the “many to one” scheme. Its last state becomes the initial memory of the decoder. The decoder writes the translation word by word, as in the “one to many” scheme, starting with &lt;BOS&gt;. Errors exist only at the decoder’s time steps, and the input and output lengths can differ: three words in, any number of words out. The two networks usually have separate weights.</p><div class="math-display" data-tex="s_0=h_T^{\text{enc}},\qquad \mathcal L=\frac1{T'}\sum_{t=1}^{T'}\mathcal L_t"></div></div>
    <div class="step-panel" data-on="c6 t6" data-focus="c6"><div class="step-kicker">Step 6 · our example</div><h4>From here on we compute the “many to many” scheme</h4><p>The running example of the article works as a language model: the input is &lt;BOS&gt; you will, and the targets are shifted one time step ahead: you will pass. This is the scheme from step 4: an answer and an error at every time step, and the total is the mean of the three errors.</p><div class="math-display" data-tex="\text{target}_t=x_{t+1}\ \ (\text{target}_3=\text{pass}),\qquad \mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></div><p>Because of this, in Part 4 every state <span class="math-inline" data-tex="h_t"></span> will have two sources of gradient: its own error <span class="math-inline" data-tex="\mathcal L_t"></span> and the next time step. And when a trained model generates text, the token it outputs is fed to the input of the next time step, as in step 3.</p></div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

---

## Part 3. The loss on a sequence

<p>
  In a fully connected network the loss was computed once: one prediction, one error. An RNN can have <code>T</code> predictions, and how many of them enter the loss function determines the whole form of the problem.
</p>

<p>
  We work with many-to-many (the last step of the scene above): there is an output at every step, and the target is the next token. The error of a step is the standard cross-entropy, and since <code>y<sub>t</sub></code> is a one-hot vector, the dot product picks the needed coordinate out of the prediction.
</p>

<div class="math-display" data-tex="\mathcal{L}\left(\hat{y}_1,\dots,\hat{y}_T\right) = -\frac{1}{B}\sum_{n=1}^{B}\Big(\log\left(y_1 \cdot \hat{y}_1\right) + \dots + \log\left(y_T \cdot \hat{y}_T\right)\Big)"></div>

<p>
  Division by <code>B</code> (and often by <code>T</code> too) has a purpose: without it the size of the gradient would depend on the batch size, and a tuned learning rate would stop working when the batch size changes.
</p>

<p>
  Within one step this is exactly the same cross-entropy as in classification: we take the probability of the correct token from the whole distribution and compute its negative logarithm. Move this probability and see how the error of the step and the error of the whole sequence react.
</p>

<div class="slider-stage" id="stageCE" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnCE" viewBox="0 0 680 420" role="img" aria-label="Curve of the negative logarithm of the probability of the correct token">
<line x1="75" y1="360" x2="648" y2="360" class="rn-axis"></line>
<line x1="75" y1="50" x2="75" y2="360" class="rn-axis"></line>
<line x1="75" y1="285" x2="648" y2="285" class="rn-grid"></line>
<line x1="75" y1="210" x2="648" y2="210" class="rn-grid"></line>
<line x1="75" y1="135" x2="648" y2="135" class="rn-grid"></line>
<line x1="75" y1="60" x2="648" y2="60" class="rn-grid"></line>
<text x="65" y="365" text-anchor="end" class="rn-tick">0</text>
<text x="65" y="290" text-anchor="end" class="rn-tick">1</text>
<text x="65" y="215" text-anchor="end" class="rn-tick">2</text>
<text x="65" y="140" text-anchor="end" class="rn-tick">3</text>
<text x="65" y="65" text-anchor="end" class="rn-tick">4</text>
<text x="75" y="386" text-anchor="middle" class="rn-tick">0</text>
<text x="355" y="386" text-anchor="middle" class="rn-tick">0.5</text>
<text x="635" y="386" text-anchor="middle" class="rn-tick">1</text>
<text x="648" y="410" text-anchor="end" class="rn-cap">probability of the correct token</text>
<text x="92" y="46" class="rn-cap">step error</text>
<path id="rnCECurve" fill="none" stroke="#C30B0A" stroke-width="4" stroke-linecap="round"></path>
<line id="rnCEGuide" x1="355" y1="360" x2="355" y2="210" stroke="#3576C0" stroke-width="2" stroke-dasharray="5 5"></line>
<circle id="rnCEDot" cx="355" cy="210" r="9" fill="#3576C0" stroke="#fff" stroke-width="3"></circle>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnCERange">Probability of the target at step 1</label>
<input id="rnCERange" type="range" min="0.02" max="0.98" step="0.005" value="0.145">
<div id="rnCEP" class="live-number">0.145</div>
<div class="live-caption">how much the model gave to the correct token</div>
<div id="rnCEStep" class="live-number" style="color:#A30908">1.931</div>
<div class="live-caption">step error <code>L_1 = −log p</code></div>
<div id="rnCETotal" class="live-number small" style="color:#A30908">1.521</div>
<div class="live-caption">sequence error; steps 2 and 3 are left as in the example</div>
</div>
</div>
</div>
<p class="stage-hint">A single step with a confident mistake raises the mean over the whole sentence, so one bad time step is visible in the loss even on a long sequence.</p>

<div class="callout-red">
  <strong>Asymmetry of the penalty.</strong> The difference between 0.9 and 0.7 costs about 0.25, and between 0.1 and 0.02 it is already more than one and a half. Cross-entropy gives almost no reward for extra confidence in the correct answer but punishes confidence in the wrong one sharply.
</div>

<div class="callout-yellow">
  <strong>About padding.</strong> Sequences in a batch usually have different lengths, and the short ones are padded with the special token <code>&lt;PAD&gt;</code>. The error at these positions must be zeroed with a mask, otherwise the model will learn to predict the filler. In PyTorch this is what <code>ignore_index</code> in <code>CrossEntropyLoss</code> is for.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the loss of an RNN is the sum of ordinary per-step losses: cross-entropy is computed separately at each step, and the results are added up. What is special about an RNN appears only in how the gradient of this sum travels back through time.
</div>

---

### Forward by hand: the whole sentence in numbers

<p>
  So far the cell, the unrolling, and the loss were diagrams. Now we take the running example all the way: first every operation in general form, then the same chain element by element, where a row is one time step, and finally concrete numbers up to <span class="math-inline" data-tex="\mathcal L = 1.5192"></span>.
</p>

### A network you can compute by hand

<p>
  Recall the running example. The vocabulary has four tokens: &lt;BOS&gt;, you, will, pass. Each token is written as a one-hot row of length 4. We feed in the sentence &lt;BOS&gt; you will and at every time step ask for the next token: you, will, pass. A time step has four operations: the cell adds the token contribution and the memory contribution and squeezes the sum with tanh, the output layer turns the state into four logits, softmax turns the logits into probabilities, and cross-entropy gives the error of the time step. The errors of the three time steps are averaged.
</p>
<div class="math-display" data-tex="h_0=0\;\xrightarrow{\;x_1\;}\;h_1\;\xrightarrow{\;x_2\;}\;h_2\;\xrightarrow{\;x_3\;}\;h_3,\qquad h_t\;\xrightarrow{\;W_{hy},\,b_y\;}\;z_t\in\mathbb{R}^{4}\;\to\;\hat y_t,\ \mathcal L_t\;\to\;\mathcal L"></div>

<div class="stage" id="stageArch" tabindex="0" aria-label="Architecture of a small recurrent network">
  <div class="stage-figure">
<svg id="ar-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Unrolled RNN: three time steps of one block">
<style>#ar-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ar-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">One block, three uses: parameters only in yellow</text>
<text x="30" y="56" text-anchor="start" class="v-small">Blue: data, yellow: trainable operation, green: probabilities, red: error.</text>
<g data-key="ar-x"><text x="24" y="482" text-anchor="start" class="v-small">input</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="164.6" y="460.0" width="111" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS></span></div></foreignObject><path d="M220 460 L220 425" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="423.3" y="460.0" width="93" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M470 460 L470 425" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="668.9" y="460.0" width="102" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M720 460 L720 425" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-c"><text x="24" y="350" text-anchor="start" class="v-small">cell</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="134.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="155.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="384.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="405.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="634.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="655.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject></g>
<g data-key="ar-h"><path d="M40 379 L133 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="49.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M305 379 L383 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="323.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1}"></div></foreignObject><path d="M555 379 L633 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="573.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2}"></div></foreignObject><path d="M805 379 L900 379" class="edge-green" marker-end="url(#ar-arrow)"/><foreignObject x="831.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<g data-key="ar-w"><rect x="140" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><foreignObject x="24.0" y="509.3" width="733" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8C7106;font-weight:400" data-tex="\text{the same}\ W_{xh},\ W_{hh},\ b_{h}\ \text{and}\ W_{hy},\ b_{y}\ \text{at all time steps:}\ 26\ \text{parameters for any length}\ T"></div></foreignObject></g>
<g data-key="ar-f"><text x="24" y="291" text-anchor="start" class="v-small">output</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="139.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><path d="M220 336 L220 309" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="389.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><path d="M470 336 L470 309" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="639.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><path d="M720 336 L720 309" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="143.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><path d="M220 266 L220 241" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="393.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><path d="M470 266 L470 241" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="643.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><path d="M720 266 L720 241" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-l"><text x="24" y="164" text-anchor="start" class="v-small">error</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · target you</span></div></foreignObject><path d="M220 204 L220 179" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · target will</span></div></foreignObject><path d="M470 204 L470 179" class="edge-green" marker-end="url(#ar-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · target pass</span></div></foreignObject><path d="M720 204 L720 179" class="edge-green" marker-end="url(#ar-arrow)"/></g>
<g data-key="ar-L"><text x="24" y="101" text-anchor="start" class="v-small">total</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="375.5" y="79.0" width="189" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M220 142 L410 116" class="thin"/><path d="M470 142 L470 116" class="thin"/><path d="M720 142 L530 116" class="thin"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ar-x" data-focus="ar-x"><div class="step-kicker">Step 1 · input</div><h4>Three tokens, three one-hot rows</h4><p>The input is the sentence &lt;BOS&gt; you will. Each token becomes a row <span class="math-inline" data-tex="x_t"></span> of length 4 with a one in the position of its vocabulary number. There is no other data: the network computes the rest from these rows and its weights.</p></div>
    <div class="step-panel" data-on="ar-x ar-c" data-focus="ar-c"><div class="step-kicker">Step 2 · cell</div><h4>Summing node and tanh</h4><div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right),\qquad h_0=0"></div><p>The cell adds the token contribution <span class="math-inline" data-tex="x_tW_{xh}"></span>, the memory contribution <span class="math-inline" data-tex="h_{t-1}W_{hh}"></span>, and the bias <span class="math-inline" data-tex="b_h"></span>, and then squeezes the sum with tanh. The output <span class="math-inline" data-tex="h_t"></span> is just two numbers. The block has 14 parameters: <span class="math-inline" data-tex="W_{xh}"></span> is 4×2, <span class="math-inline" data-tex="W_{hh}"></span> is 2×2, plus <span class="math-inline" data-tex="b_h"></span>.</p></div>
    <div class="step-panel" data-on="ar-x ar-c ar-h ar-w" data-focus="ar-h ar-w"><div class="step-kicker">Step 3 · unrolling</div><h4>One block, three uses</h4><p>The horizontal arrows pass the state on: <span class="math-inline" data-tex="h_t"></span> cannot be computed until <span class="math-inline" data-tex="h_{t-1}"></span> is computed. The three yellow rectangles are one and the same block drawn three times; the dashed line marks the shared weights.</p></div>
    <div class="step-panel" data-on="ar-c ar-h ar-w ar-f" data-focus="ar-f"><div class="step-kicker">Step 4 · output layer</div><h4>Two memory numbers → four logits</h4><p>At every time step <span class="math-inline" data-tex="z_t=h_tW_{hy}+b_y"></span>. The output layer knows nothing about time or history: it sees only <span class="math-inline" data-tex="h_t"></span>. This adds 12 more parameters, and they are also shared by all time steps.</p></div>
    <div class="step-panel" data-on="ar-f ar-s" data-focus="ar-s"><div class="step-kicker">Step 5 · softmax</div><h4>Logits → a distribution over the vocabulary</h4><div class="math-display" data-tex="\hat y_t=\operatorname{softmax}(z_t)"></div><p>The exponential and normalization turn the four logits into the probabilities <span class="math-inline" data-tex="\hat y_t"></span>. The correct tokens you, will, pass have numbers 1, 2, 3 when counting from zero.</p></div>
    <div class="step-panel" data-on="ar-s ar-l" data-focus="ar-l"><div class="step-kicker">Step 6 · error of a time step</div><h4>Each time step has its own cross-entropy</h4><div class="math-display" data-tex="\mathcal L_t=-\ln\hat y_t[\text{target}_t]"></div><p>The error <span class="math-inline" data-tex="\mathcal L_t"></span> looks at only one number from <span class="math-inline" data-tex="\hat y_t"></span>: the probability assigned to the correct token.</p></div>
    <div class="step-panel" data-on="ar-x ar-c ar-h ar-w ar-f ar-s ar-l ar-L" data-focus="ar-L"><div class="step-kicker">Step 7 · total error</div><h4>The whole unrolling comes down to one number</h4><div class="math-display" data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right)"></div><p>The three errors are averaged into the scalar <span class="math-inline" data-tex="\mathcal L"></span>. The derivatives of all 26 parameters are taken of this number, and each parameter enters <span class="math-inline" data-tex="\mathcal L"></span> three times, once per time step.</p></div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the arrow keys to navigate.</p>

<div class="callout">
  <strong>Twenty-six parameters, three uses.</strong> The cell has 14 parameters, the output layer has 12; tanh, softmax, and cross-entropy are not trained. Unroll a sentence of length 3 or 300, and the number of parameters stays the same. Next we pass the sentence through the whole chain and bring the gradient back through time.
</div>


### Forward in formulas

<p>
  First the general form of each operation, without numbers. The cell does a linear operation on two inputs and applies tanh; the output layer does a matrix multiplication; softmax and cross-entropy close the chain of each time step; averaging reduces the time steps to one number. All vectors here are rows, so the weight matrices stand on the right.
</p>

<div class="stage" id="stageFF" tabindex="0" aria-label="Forward pass of a recurrent network in formulas">
  <div class="stage-figure">
<svg id="ff-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Unrolled RNN: three time steps of one block">
<style>#ff-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ff-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Forward: the formula of every node of the unrolling</text>
<g data-key="ff-x"><text x="24" y="482" text-anchor="start" class="v-small">input</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="164.6" y="460.0" width="111" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS></span></div></foreignObject><path d="M220 460 L220 425" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="423.3" y="460.0" width="93" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><path d="M470 460 L470 425" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="668.9" y="460.0" width="102" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><path d="M720 460 L720 425" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-c"><text x="24" y="350" text-anchor="start" class="v-small">cell</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="134.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="155.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="384.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="405.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="634.2" y="359.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot \ W_{hh}\ \cdot \ b_{h}"></div></foreignObject><foreignObject x="655.6" y="385.3" width="129" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject></g>
<g data-key="ff-h"><path d="M40 379 L133 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="49.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_0"></div></foreignObject><path d="M305 379 L383 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="323.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1}"></div></foreignObject><path d="M555 379 L633 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="573.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2}"></div></foreignObject><path d="M805 379 L900 379" class="edge-green" marker-end="url(#ff-arrow)"/><foreignObject x="831.9" y="349.3" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<g data-key="ff-w"><rect x="140" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="367" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><text x="24" y="530" text-anchor="start" class="v-capy">dashed: shared parameters, the same matrix at every time step</text></g>
<g data-key="ff-f"><text x="24" y="291" text-anchor="start" class="v-small">output</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="139.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><path d="M220 336 L220 309" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="389.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><path d="M470 336 L470 309" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="639.5" y="270.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><path d="M720 336 L720 309" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="143.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><path d="M220 266 L220 241" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="393.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><path d="M470 266 L470 241" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="643.5" y="205.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><path d="M720 266 L720 241" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-l"><text x="24" y="164" text-anchor="start" class="v-small">error</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · target you</span></div></foreignObject><path d="M220 204 L220 179" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · target will</span></div></foreignObject><path d="M470 204 L470 179" class="edge-green" marker-end="url(#ff-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · target pass</span></div></foreignObject><path d="M720 204 L720 179" class="edge-green" marker-end="url(#ff-arrow)"/></g>
<g data-key="ff-L"><text x="24" y="101" text-anchor="start" class="v-small">total</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="375.5" y="79.0" width="189" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M220 142 L410 116" class="thin"/><path d="M470 142 L470 116" class="thin"/><path d="M720 142 L530 116" class="thin"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ff-x" data-focus="ff-x"><div class="step-kicker">Step 1 · input and parameters</div><h4>What is fixed during one forward</h4><div class="math-display" data-fwdf-tex="fx"></div><p>Three one-hot rows <span class="math-inline" data-tex="x_t"></span> and five parameter tensors. The parameters do not change within a time step or between time steps.</p></div>
    <div class="step-panel" data-on="ff-x ff-c ff-w" data-focus="ff-c"><div class="step-kicker">Step 2 · pre-activation</div><h4>Token contribution plus memory contribution</h4><div class="math-display" data-fwdf-tex="fa"></div><p>Multiplying a one-hot row by <span class="math-inline" data-tex="W_{xh}"></span> selects the matrix row with the token’s number. At the first time step the memory contribution is zero.</p></div>
    <div class="step-panel" data-on="ff-c ff-h" data-focus="ff-h"><div class="step-kicker">Step 3 · state</div><h4>tanh and passing sideways</h4><div class="math-display" data-fwdf-tex="fh"></div><p>The state <span class="math-inline" data-tex="h_t"></span> goes to two places: up, to the output layer, and right, into the pre-activation of the next time step. The derivative of tanh is expressed through the output itself, which we will need in backward.</p></div>
    <div class="step-panel" data-on="ff-h ff-f" data-focus="ff-f"><div class="step-kicker">Step 4 · output layer</div><h4>State → logits</h4><div class="math-display" data-fwdf-tex="fz"></div><p>The same pair <span class="math-inline" data-tex="W_{hy},\,b_y"></span> at every time step; the row <span class="math-inline" data-tex="h_t"></span> of two numbers becomes a row of four logits.</p></div>
    <div class="step-panel" data-on="ff-f ff-s" data-focus="ff-s"><div class="step-kicker">Step 5 · softmax</div><h4>Logits → probabilities</h4><div class="math-display" data-fwdf-tex="fs"></div><p>We subtract the maximum for stability and normalize the exponentials, separately in the row of each time step.</p></div>
    <div class="step-panel" data-on="ff-s ff-l" data-focus="ff-l"><div class="step-kicker">Step 6 · error of a time step</div><h4>Minus the logarithm of the correct probability</h4><div class="math-display" data-fwdf-tex="fl"></div><p>The targets are the same tokens shifted by one position. The closer the probability of the target is to one, the smaller the error of the time step.</p></div>
    <div class="step-panel" data-on="ff-x ff-c ff-h ff-w ff-f ff-s ff-l ff-L" data-focus="ff-L"><div class="step-kicker">Step 7 · loss</div><h4>Mean over time steps</h4><div class="math-display" data-fwdf-tex="fL"></div><p>Averaging makes the size of the gradient independent of the sentence length: sequences of 3 and of 300 tokens give errors of the same scale.</p></div>
  </div>
</div>
<p class="stage-hint">The formulas are given in general form; below, the same steps are done on concrete numbers.</p>

<div class="callout">
  <strong>The forward pass is written in five formulas.</strong> The cell and the output layer contain linear operations with parameters; tanh, softmax, and cross-entropy are fixed nonlinearities. Backward will go through this same unrolling from top to bottom and from right to left.
</div>

### The same forward, element by element

<p>The same full run, but element by element: <span class="math-inline" data-tex="x_{t,j}"></span> instead of numbers. All time steps are collected into matrices in which row t is one use of the block. The current step is shown at the top; “Next” adds the next matrix.</p>

<div class="stage" id="stageSF" tabindex="0" aria-label="The same forward, element by element">
  <div class="stage-figure">
<svg id="sf-svg" class="rnn-svg" viewBox="0 0 960 510" role="img" aria-label="Forward element by element: the whole unrolling">
<style>#sf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sf-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker><marker id="sf-ary" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C29E08"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="85.7" y="36" text-anchor="middle" font-size="12" fill="#5E5850">input X</text><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="217.1" y="36" text-anchor="middle" font-size="12" fill="#5E5850">pre-activation A</text><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="348.6" y="36" text-anchor="middle" font-size="12" fill="#5E5850">state H</text><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">logits Z</text><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="565.9" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="softmax\ \hat Y"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="697.4" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>errors <span data-tex="\mathcal L_t"></span></span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="840.0" y="16.7" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><foreignObject x="211.3" y="42.7" width="537" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>the whole unrolling by elements: <span data-tex="X\to A\to H\to Z\to\hat Y\to\mathcal L_t\to\mathcal L"></span>; row = time step</span></div></foreignObject>
<g data-key="sf-m0" data-only="1"><rect x="40" y="100" width="160" height="114" fill="#3576C0" fill-opacity="0.1"/><line x1="80" y1="100" x2="80" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="120" y1="100" x2="120" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="160" y1="100" x2="160" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="138" x2="200" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="176" x2="200" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 201 95 L 207 95 L 207 219 L 201 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="31.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="71.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="111.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,3}"></div></foreignObject><foreignObject x="151.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,4}"></div></foreignObject><foreignObject x="31.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="71.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="111.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,3}"></div></foreignObject><foreignObject x="151.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,4}"></div></foreignObject><foreignObject x="31.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="71.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><foreignObject x="111.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,3}"></div></foreignObject><foreignObject x="151.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,4}"></div></foreignObject><text x="120.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="77.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><text x="28" y="123" text-anchor="end" font-size="12" fill="#5E5850">t=1</text><text x="28" y="161" text-anchor="end" font-size="12" fill="#5E5850">t=2</text><text x="28" y="199" text-anchor="end" font-size="12" fill="#5E5850">t=3</text></g>
<g data-key="sf-a1" data-only="1"><path d="M208 157 L254 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m1" data-only="1"><rect x="262" y="100" width="112" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="318" y1="100" x2="318" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="262" y1="138" x2="374" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="262" y1="176" x2="374" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 261 95 L 255 95 L 255 219 L 261 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 375 95 L 381 95 L 381 219 L 375 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="261.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{1,1}"></div></foreignObject><foreignObject x="317.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{1,2}"></div></foreignObject><foreignObject x="261.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{2,1}"></div></foreignObject><foreignObject x="317.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{2,2}"></div></foreignObject><foreignObject x="261.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{3,1}"></div></foreignObject><foreignObject x="317.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="a_{3,2}"></div></foreignObject><text x="318.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="275.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="A"></span> · 3×2</span></div></foreignObject></g>
<g data-key="sf-a2" data-only="1"><path d="M382 157 L428 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m2" data-only="1"><rect x="436" y="100" width="112" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="492" y1="100" x2="492" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="436" y1="138" x2="548" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="436" y1="176" x2="548" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 435 95 L 429 95 L 429 219 L 435 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 549 95 L 555 95 L 555 219 L 549 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="435.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1,1}"></div></foreignObject><foreignObject x="491.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{1,2}"></div></foreignObject><foreignObject x="435.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2,1}"></div></foreignObject><foreignObject x="491.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{2,2}"></div></foreignObject><foreignObject x="435.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3,1}"></div></foreignObject><foreignObject x="491.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="h_{3,2}"></div></foreignObject><text x="492.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="432.3" y="214.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="H"></div></foreignObject></g>
<g data-key="sf-fb" data-only="1"><path d="M492 246 L492 264 L318 264 L318 249" stroke="#C29E08" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#sf-ary)"/><foreignObject x="251.6" y="264.7" width="307" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.97;font-size:12px;color:#8C7106;font-weight:400"><span>row t−1 of <span data-tex="H"></span> goes into row t of the matrix <span data-tex="A"></span> through <span data-tex="W_{hh}"></span></span></div></foreignObject></g>
<g data-key="sf-a3" data-only="1"><path d="M556 157 L602 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m3" data-only="1"><rect x="610" y="100" width="200" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="660" y1="100" x2="660" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="710" y1="100" x2="710" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="760" y1="100" x2="760" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="610" y1="138" x2="810" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="610" y1="176" x2="810" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 609 95 L 603 95 L 603 219 L 609 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 811 95 L 817 95 L 817 219 L 811 219" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="606.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,1}"></div></foreignObject><foreignObject x="656.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,2}"></div></foreignObject><foreignObject x="706.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,3}"></div></foreignObject><foreignObject x="756.9" y="102.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{1,4}"></div></foreignObject><foreignObject x="606.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,1}"></div></foreignObject><foreignObject x="656.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,2}"></div></foreignObject><foreignObject x="706.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,3}"></div></foreignObject><foreignObject x="756.9" y="140.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{2,4}"></div></foreignObject><foreignObject x="606.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,1}"></div></foreignObject><foreignObject x="656.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,2}"></div></foreignObject><foreignObject x="706.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,3}"></div></foreignObject><foreignObject x="756.9" y="178.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="z_{3,4}"></div></foreignObject><text x="710.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="632.9" y="214.0" width="154" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="Z"></div></foreignObject></g>
<g data-key="sf-c1" data-only="1"><path d="M818 157 L912 157 L912 304 L20 304 L20 407 L50 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m4" data-only="1"><rect x="60" y="350" width="200" height="114" fill="#73B222" fill-opacity="0.1"/><line x1="110" y1="350" x2="110" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="160" y1="350" x2="160" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="210" y1="350" x2="210" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="388" x2="260" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="426" x2="260" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 261 345 L 267 345 L 267 469 L 261 469" fill="none" stroke="#73B222" stroke-width="1.8"/><foreignObject x="56.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,1}"></div></foreignObject><foreignObject x="106.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,2}"></div></foreignObject><foreignObject x="156.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,3}"></div></foreignObject><foreignObject x="206.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{1,4}"></div></foreignObject><foreignObject x="56.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,1}"></div></foreignObject><foreignObject x="106.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,2}"></div></foreignObject><foreignObject x="156.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,3}"></div></foreignObject><foreignObject x="206.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{2,4}"></div></foreignObject><foreignObject x="56.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,1}"></div></foreignObject><foreignObject x="106.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,2}"></div></foreignObject><foreignObject x="156.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,3}"></div></foreignObject><foreignObject x="206.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="\hat y_{3,4}"></div></foreignObject><text x="160.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="87.2" y="464.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\hat Y"></div></foreignObject></g>
<g data-key="sf-a5" data-only="1"><path d="M268 407 L316 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m5" data-only="1"><rect x="324" y="350" width="64" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="324" y1="388" x2="388" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="324" y1="426" x2="388" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 323 345 L 317 345 L 317 469 L 323 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 389 345 L 395 345 L 395 469 L 389 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="335.3" y="351.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{1}"></div></foreignObject><foreignObject x="335.3" y="389.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{2}"></div></foreignObject><foreignObject x="335.3" y="427.6" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\mathcal L_{3}"></div></foreignObject><text x="356.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 1</text><foreignObject x="335.3" y="464.0" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L_{t}"></div></foreignObject></g>
<g data-key="sf-a6" data-only="1"><path d="M396 407 L444 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#sf-ar)"/></g>
<g data-key="sf-m6" data-only="1"><rect x="452" y="385" width="80" height="44" fill="#C30B0A" fill-opacity="0.12"/><path d="M 451 380 L 445 380 L 445 434 L 451 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 533 380 L 539 380 L 539 434 L 533 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="472.0" y="385.5" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111;font-weight:400" data-tex="\mathcal L"></div></foreignObject><text x="492.0" y="371" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">mean</text><foreignObject x="472.0" y="429.0" width="40" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="sf-tab0" data-only="1"><rect x="22.0" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab1" data-only="1"><rect x="153.4" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab2" data-only="1"><rect x="284.9" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab3" data-only="1"><rect x="416.3" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab4" data-only="1"><rect x="547.7" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab5" data-only="1"><rect x="679.1" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-tab6" data-only="1"><rect x="810.6" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sf-f0" data-only="1"><rect x="34" y="94" width="172" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f1" data-only="1"><rect x="256" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f2" data-only="1"><rect x="430" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f3" data-only="1"><rect x="604" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f4" data-only="1"><rect x="54" y="344" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f5" data-only="1"><rect x="318" y="344" width="76" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sf-f6" data-only="1"><rect x="446" y="379" width="92" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sf-m0 sf-tab0 sf-f0" data-focus="sf-f0"><div class="step-kicker">Step 1 · input</div><h4>Matrix X (symbolic)</h4><p>Three one-hot rows collected into <span class="math-inline" data-tex="X"></span> of size 3×4. Row t holds the input of time step t; the one stands in the column of its token.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-tab1 sf-f1" data-focus="sf-f1"><div class="step-kicker">Step 2 · pre-activation</div><h4>X → A</h4><p><span class="math-inline" data-tex="a_{t,i}=\sum_j x_{t,j}W^{xh}_{j,i}+\sum_k h_{t-1,k}W^{hh}_{k,i}+b_{h,i}"></span>. Row t of the matrix A depends on row t of the matrix X and on row t−1 of the matrix H.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-tab2 sf-f2" data-focus="sf-f2"><div class="step-kicker">Step 3 · state</div><h4>A → H</h4><p>Elementwise <span class="math-inline" data-tex="h_{t,i}=\tanh(a_{t,i})"></span>, the shape does not change. The dashed line shows the recurrence: row t−1 of the matrix H returns to row t of the matrix A, so the rows are computed strictly from top to bottom.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-tab3 sf-f3" data-focus="sf-f3"><div class="step-kicker">Step 4 · output layer</div><h4>H → Z</h4><p><span class="math-inline" data-tex="z_{t,k}=\sum_i h_{t,i}W^{hy}_{i,k}+b_{y,k}"></span>: a row of H times a column of <span class="math-inline" data-tex="W_{hy}"></span>. Here the rows are already independent of each other.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-tab4 sf-f4" data-focus="sf-f4"><div class="step-kicker">Step 5 · softmax</div><h4><span class="math-inline" data-tex="Z\to\hat Y"></span></h4><p><span class="math-inline" data-tex="\hat y_{t,k}=\dfrac{e^{z_{t,k}}}{\sum_j e^{z_{t,j}}}"></span>. This is done row by row: each row of <span class="math-inline" data-tex="\hat Y"></span> is a distribution over the vocabulary.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-a5 sf-m5 sf-tab5 sf-f5" data-focus="sf-f5"><div class="step-kicker">Step 6 · errors of the time steps</div><h4><span class="math-inline" data-tex="\hat Y\to\mathcal L_t"></span></h4><p><span class="math-inline" data-tex="\mathcal L_t=-\log \hat y_{t,c_t}"></span>. From each row we take one number, the probability of the target.</p></div>
    <div class="step-panel" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-fb sf-a3 sf-m3 sf-c1 sf-m4 sf-a5 sf-m5 sf-a6 sf-m6 sf-tab6 sf-f6" data-focus="sf-f6"><div class="step-kicker">Step 7 · loss</div><h4><span class="math-inline" data-tex="\mathcal L_t\to\mathcal L"></span></h4><p><span class="math-inline" data-tex="\mathcal L=\tfrac13(\mathcal L_1+\mathcal L_2+\mathcal L_3)"></span>. The whole unrolling is reduced to one number.</p></div>
  </div>
</div>
<p class="stage-hint">The full forward of the unrolling: X → A → H → Z → Ŷ → ℒₜ → ℒ; a matrix row is one time step.</p>


### Forward in numbers

<p>
  Now the same operations on our sentence. The parameters are small and set by hand, and the model is not trained yet. The matrix <span class="math-inline" data-tex="A"></span> shows the memory at work: at the first time step there is no memory, and <span class="math-inline" data-tex="a_1"></span> equals the first row of <span class="math-inline" data-tex="W_{xh}"></span> plus the bias, while from the second time step on, <span class="math-inline" data-tex="h_{t-1}W_{hh}"></span> is added to the selected row. In the matrix <span class="math-inline" data-tex="\hat Y"></span> the probabilities of the correct tokens are highlighted in green: only they will get into the loss.
</p>

<div class="stage numeric-stage" id="stageFN" tabindex="0" aria-label="Forward pass numbers">
  <div class="stage-figure">
<svg id="fn-svg" class="rnn-svg" viewBox="0 0 960 510" role="img" aria-label="Forward pass numbers by time step">
<style>#fn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="fn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"/></marker><marker id="fn-ary" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C29E08"/></marker></defs><rect x="24.0" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="85.7" y="36" text-anchor="middle" font-size="12" fill="#5E5850">input X</text><rect x="155.4" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="217.1" y="36" text-anchor="middle" font-size="12" fill="#5E5850">pre-activation A</text><rect x="286.9" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="348.6" y="36" text-anchor="middle" font-size="12" fill="#5E5850">state H</text><rect x="418.3" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">logits Z</text><rect x="549.7" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="565.9" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="softmax\ \hat Y"></div></foreignObject><rect x="681.1" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="697.4" y="16.7" width="91" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>errors <span data-tex="\mathcal L_t"></span></span></div></foreignObject><rect x="812.6" y="16" width="123.4" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="840.0" y="16.7" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="\mathcal L"></span></span></div></foreignObject><text x="480" y="62" text-anchor="middle" font-size="12" fill="#5E5850">each step adds a matrix; a matrix row: one time step, dashed: memory</text>
<g data-key="fn-m0" data-only="1"><rect x="40" y="100" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="100" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="138" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="138" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="80" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="120" y="176" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="176" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 201 95 L 207 95 L 207 219 L 201 219" fill="none" stroke="#3576C0" stroke-width="1.8"/><text x="60.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="100.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="140.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="180.0" y="123.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="60.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="100.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="140.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="180.0" y="161.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="60.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="100.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="140.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="180.0" y="199.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="120.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="77.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><text x="28" y="123" text-anchor="end" font-size="12" fill="#5E5850">t=1</text><text x="28" y="161" text-anchor="end" font-size="12" fill="#5E5850">t=2</text><text x="28" y="199" text-anchor="end" font-size="12" fill="#5E5850">t=3</text></g>
<g data-key="fn-a1" data-only="1"><path d="M208 157 L254 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m1" data-only="1"><rect x="262" y="100" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="100" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="262" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="262" y="176" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="318" y="176" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 261 95 L 255 95 L 255 219 L 261 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 375 95 L 381 95 L 381 219 L 375 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="318.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="275.6" y="214.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="A"></span> · 3×2</span></div></foreignObject></g>
<g data-key="fn-a2" data-only="1"><path d="M382 157 L428 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m2" data-only="1"><rect x="436" y="100" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="100" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="436" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="138" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="436" y="176" width="56" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="492" y="176" width="56" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 435 95 L 429 95 L 429 219 L 435 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 549 95 L 555 95 L 555 219 L 549 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="492.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="432.3" y="214.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="H"></div></foreignObject></g>
<g data-key="fn-fb" data-only="1"><path d="M492 246 L492 264 L318 264 L318 249" stroke="#C29E08" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#fn-ary)"/><foreignObject x="251.6" y="264.7" width="307" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.97;font-size:12px;color:#8C7106;font-weight:400"><span>row t−1 of <span data-tex="H"></span> goes into row t of the matrix <span data-tex="A"></span> through <span data-tex="W_{hh}"></span></span></div></foreignObject></g>
<g data-key="fn-a3" data-only="1"><path d="M556 157 L602 157" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m3" data-only="1"><rect x="610" y="100" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="100" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="100" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="100" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="610" y="138" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="138" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="610" y="176" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="176" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="176" width="50" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="176" width="50" height="38" fill="#E8F3DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 609 95 L 603 95 L 603 219 L 609 219" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 811 95 L 817 95 L 817 219 L 811 219" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="710.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="632.9" y="214.0" width="154" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="Z"></div></foreignObject></g>
<g data-key="fn-c1" data-only="1"><path d="M818 157 L912 157 L912 304 L20 304 L20 407 L50 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m4" data-only="1"><rect x="60" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="350" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="350" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="388" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="388" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="110" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="160" y="426" width="50" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="210" y="426" width="50" height="38" fill="#CDEBAA" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 261 345 L 267 345 L 267 469 L 261 469" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="160.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="87.2" y="464.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\hat Y"></div></foreignObject></g>
<g data-key="fn-a5" data-only="1"><path d="M268 407 L316 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m5" data-only="1"><rect x="324" y="350" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="324" y="388" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><rect x="324" y="426" width="64" height="38" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><path d="M 323 345 L 317 345 L 317 469 L 323 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 389 345 L 395 345 L 395 469 L 389 469" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="356.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 1</text><foreignObject x="335.3" y="464.0" width="41" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L_{t}"></div></foreignObject></g>
<g data-key="fn-a6" data-only="1"><path d="M396 407 L444 407" stroke="#73B222" stroke-width="2.2" fill="none" marker-end="url(#fn-ar)"/></g>
<g data-key="fn-m6" data-only="1"><rect x="452" y="385" width="80" height="44" fill="#FBE4E3" stroke="#C9C2B8" stroke-width="1"/><path d="M 451 380 L 445 380 L 445 434 L 451 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 533 380 L 539 380 L 539 434 L 533 434" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="492.0" y="371" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">mean</text><foreignObject x="472.0" y="429.0" width="40" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="fn-tab0" data-only="1"><rect x="22.0" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab1" data-only="1"><rect x="153.4" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab2" data-only="1"><rect x="284.9" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab3" data-only="1"><rect x="416.3" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab4" data-only="1"><rect x="547.7" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab5" data-only="1"><rect x="679.1" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-tab6" data-only="1"><rect x="810.6" y="14" width="127.4" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="fn-f0" data-only="1"><rect x="34" y="94" width="172" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f1" data-only="1"><rect x="256" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f2" data-only="1"><rect x="430" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f3" data-only="1"><rect x="604" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f4" data-only="1"><rect x="54" y="344" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f5" data-only="1"><rect x="318" y="344" width="76" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="fn-f6" data-only="1"><rect x="446" y="379" width="92" height="56" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fn-m0 fn-tab0 fn-f0" data-focus="fn-f0"><div class="step-kicker">Step 1 · input</div><h4>Three one-hot rows</h4><div class="math-display" data-fwdn-tex="fx"></div><div class="math-display" data-fwdn-tex="fw"></div><p>Multiplying by a one-hot row selects a row of <span class="math-inline" data-tex="W_{xh}"></span>: <span class="math-inline" data-tex="x_tW_{xh}"></span> equals the row with the token’s number.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-tab1 fn-f1" data-focus="fn-f1"><div class="step-kicker">Step 2 · pre-activation</div><h4>Memory switches on at the second time step</h4><div class="math-display" data-fwdn-tex="fa"></div><p><span class="math-inline" data-tex="a_1=(0.5;\,-0.4)+(0.1;\,-0.1)"></span>: there is no memory contribution. In the second row, <span class="math-inline" data-tex="h_1W_{hh}"></span> is added to the selected row of <span class="math-inline" data-tex="W_{xh}"></span>.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-tab2 fn-f2" data-focus="fn-f2"><div class="step-kicker">Step 3 · state</div><h4>tanh squeezes everything into (−1, 1)</h4><div class="math-display" data-fwdn-tex="fh"></div><p>The signs of the state change from one time step to the next: h₁ has mixed signs, h₂ is positive, h₃ has mixed signs again. The memory is overwritten, not accumulated.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-tab3 fn-f3" data-focus="fn-f3"><div class="step-kicker">Step 4 · output layer</div><h4>Two numbers → four logits</h4><div class="math-display" data-fwdn-tex="fz"></div><p>Each row of Z holds the scores of all four vocabulary tokens at its time step.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-tab4 fn-f4" data-focus="fn-f4"><div class="step-kicker">Step 5 · softmax</div><h4>Token probabilities</h4><div class="math-display" data-fwdn-tex="fs"></div><p>Green marks the probabilities of the correct tokens: 0.146, 0.269, and 0.267. At the first time step the model gave the target you less than any other token.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-a5 fn-m5 fn-tab5 fn-f5" data-focus="fn-f5"><div class="step-kicker">Step 6 · errors of the time steps</div><h4>Three numbers</h4><div class="math-display" data-fwdn-tex="fl"></div><p>The largest error is at the first time step, where the correct you got the smallest probability in the row.</p></div>
    <div class="step-panel" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-fb fn-a3 fn-m3 fn-c1 fn-m4 fn-a5 fn-m5 fn-a6 fn-m6 fn-tab6 fn-f6" data-focus="fn-f6"><div class="step-kicker">Step 7 · loss</div><h4>One number</h4><div class="math-display" data-fwdn-tex="fL"></div><p>A random model on a vocabulary of four tokens would give <span class="math-inline" data-tex="\log 4\approx1.386"></span>. The untrained weights are still worse than random guessing.</p></div>
  </div>
</div>
<p class="stage-hint">The numbers in the matrices and in the formulas agree: both were computed by one script, and rounding is applied only on output.</p>

<div class="callout">
  <strong>Three of the twelve probabilities get into the loss.</strong> Only <span class="math-inline" data-tex="\hat y_{1,\text{you}}"></span>, <span class="math-inline" data-tex="\hat y_{2,\text{will}}"></span>, and <span class="math-inline" data-tex="\hat y_{3,\text{pass}}"></span> enter <span class="math-inline" data-tex="\mathcal L"></span>, but every cell of <span class="math-inline" data-tex="\hat Y"></span> will receive a gradient through the softmax normalization. The row of <span class="math-inline" data-tex="W_{xh}"></span> for the token pass was not used at any time step: pass was never an input.
</div>


### What forward has to remember

<p>
  Backward applies the chain rule along the unrolling from top to bottom and from right to left. To compute the local derivative of each node, we need quantities computed in forward. There are more of them than in an ordinary network: everything is stored for every time step.
</p>

<table class="shape-table">
  <thead><tr><th>What we keep</th><th>Shape</th><th>What backward needs it for</th></tr></thead>
  <tbody>
    <tr><td><code>X</code> (one-hot inputs)</td><td><code>3×4</code></td><td>for <code>dW_xh = Xᵀ·Δ</code>; it also shows which rows of <code>W_xh</code> get a gradient at all</td></tr>
    <tr><td>states <code>h₀, h₁, h₂, h₃</code></td><td><code>4×2</code></td><td><code>h_(t−1)</code> for <code>dW_hh</code>, <code>h_t</code> for <code>dW_hy</code> and for the tanh derivative <code>1 − h_t²</code></td></tr>
    <tr><td><code>Ŷ</code> (softmax)</td><td><code>3×4</code></td><td>for <code>dZ = (Ŷ − Y)/T</code></td></tr>
    <tr><td>target numbers <code>c_t</code></td><td><code>3</code></td><td>build the one-hot <code>Y</code> for the same start</td></tr>
    <tr><td><code>W_hy</code> and <code>W_hh</code> themselves</td><td><code>2×4</code>, <code>2×2</code></td><td>send the gradient back: <code>dZ·W_hyᵀ</code> and <code>δ_(t+1)·W_hhᵀ</code></td></tr>
  </tbody>
</table>

<div class="math-display" data-tex="\delta_t=\bigl(dz_t\,W_{hy}^{\top}+\delta_{t+1}W_{hh}^{\top}\bigr)\odot\left(1-h_t^{2}\right),\qquad \frac{\partial \mathcal L}{\partial W_{hh}}=\sum_t h_{t-1}^{\top}\delta_t,\qquad \frac{\partial \mathcal L}{\partial W_{xh}}=\sum_t x_t^{\top}\delta_t"></div>

<div class="callout-blue">
  <strong>Memory grows with the number of time steps.</strong> Unlike the number of parameters, the amount of stored data grows linearly with the sentence length: backward needs all the states, all the predictions, and all the inputs. The pre-activations <span class="math-inline" data-tex="a_t"></span> do not have to be stored: the derivative of tanh is expressed through <span class="math-inline" data-tex="h_t"></span>.
</div>

---

## Part 4. Backpropagation through time: the unrolled graph and the way back for the error

<p>
  We need to train the same parameters that work in the forward pass: the matrices <span class="math-inline" data-tex="W_{xh}"></span>, <span class="math-inline" data-tex="W_{hh}"></span>, <span class="math-inline" data-tex="W_{hy}"></span> and the biases <span class="math-inline" data-tex="b_h"></span>, <span class="math-inline" data-tex="b_y"></span>. For each of them we have to answer the question “how much will the error change if we nudge this number”. The answer is assembled by the chain rule, but the chain gets a new dimension: time. The scene below repeats the unrolling from Part 3 and goes through it in reverse: from top to bottom, from the total error to the weights, and from right to left, from the third time step to the first.
</p>

<div class="stage" id="stageBptt" tabindex="0" aria-label="Backward pass through the unrolled RNN step by step">
  <div class="stage-figure"><svg id="fig-bptt" class="rnn-svg" viewBox="0 0 960 552" role="img" aria-label="Backward pass through the unrolled RNN step by step: from the error to the weights and from the third time step to the first"><style>#fig-bptt text { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="fb-g" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#73B222"/></marker><marker id="fb-r" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C30B0A"/></marker><marker id="fb-y" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#C29E08"/></marker><marker id="fb-R" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="10" refY="7" orient="auto"><path d="M0,0 L14,7 L0,14 Z" fill="#C30B0A"/></marker></defs><text x="30" y="34" text-anchor="start" class="v-title">The same graph in reverse: the gradient goes from top to bottom and from right to left</text><text x="30" y="56" text-anchor="start" class="v-small">The blocks are the same as in Part 3. Each step adds the next gradient; formulas and numbers are in the text below.</text><text x="24" y="101" text-anchor="start" class="v-small">total</text><text x="24" y="164" text-anchor="start" class="v-small">error</text><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><text x="24" y="291" text-anchor="start" class="v-small">output</text><text x="24" y="384" text-anchor="start" class="v-small">cell</text><text x="24" y="482" text-anchor="start" class="v-small">input</text><rect x="410" y="78" width="220" height="36" rx="10" class="box-red"/><foreignObject x="410" y="79" width="220" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="\mathcal L"></div></foreignObject><rect x="165" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="165" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · target you</span></div></foreignObject><rect x="165" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="165" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_1"></div></foreignObject><rect x="165" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="165" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_1"></div></foreignObject><rect x="165" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="250" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="165" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="165" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_1"></div></foreignObject><path d="M250 460 L250 424" class="thin"/><rect x="180" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="180" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_1"></span> · &lt;BOS&gt;</span></div></foreignObject><rect x="435" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="435" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · target will</span></div></foreignObject><rect x="435" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="435" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_2"></div></foreignObject><rect x="435" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="435" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_2"></div></foreignObject><rect x="435" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="520" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="435" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="435" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_2"></div></foreignObject><path d="M520 460 L520 424" class="thin"/><rect x="450" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="450" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_2"></span> · you</span></div></foreignObject><rect x="705" y="142" width="170" height="34" rx="10" class="box-red"/><foreignObject x="705" y="142" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · target pass</span></div></foreignObject><rect x="705" y="204" width="170" height="34" rx="10" class="box-green"/><foreignObject x="705" y="205" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="\hat y_3"></div></foreignObject><rect x="705" y="266" width="170" height="40" rx="10" class="box-yellow"/><foreignObject x="705" y="270" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="z_3"></div></foreignObject><rect x="705" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="790" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="705" y="359" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8C7106;font-weight:700" data-tex="W_{xh}\ \cdot\ W_{hh}\ \cdot\ b_h"></div></foreignObject><foreignObject x="705" y="386" width="170" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:400" data-tex="h_3"></div></foreignObject><path d="M790 460 L790 424" class="thin"/><rect x="720" y="460" width="140" height="34" rx="10" class="box-blue"/><foreignObject x="720" y="460" width="140" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#2A5E9B;font-weight:400"><span><span data-tex="x_3"></span> · will</span></div></foreignObject><foreignObject x="24" y="512" width="900" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>Each <span data-tex="\delta_t"></span> collects the gradient from its own error and from future time steps, so we compute from <span data-tex="t=3"></span> to <span data-tex="t=1"></span>.</span></div></foreignObject><g data-key="gL" data-only="1"><path d="M460 114 L250 140" class="edge-red" marker-end="url(#fb-r)"/><path d="M520 114 L520 140" class="edge-red" marker-end="url(#fb-r)"/><path d="M580 114 L790 140" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="320" y="100" width="40" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject><foreignObject x="526" y="112" width="40" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject><foreignObject x="680" y="100" width="40" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\tfrac13"></div></foreignObject></g><g data-key="gz" data-only="1"><path d="M250 176 L250 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M250 238 L250 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="260" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_1"></div></foreignObject><path d="M520 176 L520 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M520 238 L520 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="530" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_2"></div></foreignObject><path d="M790 176 L790 202" class="edge-red" marker-end="url(#fb-r)"/><path d="M790 238 L790 264" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="800" y="236" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dz_3"></div></foreignObject></g><g data-key="gout" data-only="1"><path d="M250 306 L250 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="260" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_1"></div></foreignObject><path d="M520 306 L520 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="530" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_2"></div></foreignObject><path d="M790 306 L790 334" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="800" y="302" width="90" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400" data-tex="dh^{\text{out}}_3"></div></foreignObject></g><g data-key="gwhy" data-only="1"><foreignObject x="338" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_1^{\top}dz_1"></div></foreignObject><foreignObject x="608" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_2^{\top}dz_2"></div></foreignObject><foreignObject x="878" y="270" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_3^{\top}dz_3"></div></foreignObject></g><g data-key="g3" data-only="1"><foreignObject x="796" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_3"></div></foreignObject><foreignObject x="883" y="384" width="60" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\delta_4=0"></div></foreignObject></g><g data-key="f3" data-only="1"><rect x="699" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="g2" data-only="1"><path d="M705 400 L607 400" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="607.0" y="364" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\delta_3W_{hh}^{\top}"></div></foreignObject><foreignObject x="526" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_2"></div></foreignObject></g><g data-key="f2" data-only="1"><rect x="429" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="g1" data-only="1"><path d="M435 400 L337 400" class="edge-red" marker-end="url(#fb-r)"/><foreignObject x="337.0" y="364" width="96" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\delta_2W_{hh}^{\top}"></div></foreignObject><foreignObject x="256" y="426" width="60" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#A30908;font-weight:400" data-tex="\delta_1"></div></foreignObject></g><g data-key="f1" data-only="1"><rect x="159" y="330" width="182" height="98" rx="14" fill="none" stroke="#C30B0A" stroke-width="2.6"/></g><g data-key="gw" data-only="1"><foreignObject x="166" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_1^{\top}\delta_1"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="73" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_0^{\top}\delta_1"></div></foreignObject></g><foreignObject x="436" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_2^{\top}\delta_2"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="343" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_1^{\top}\delta_2"></div></foreignObject></g><foreignObject x="706" y="428" width="80" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="x_3^{\top}\delta_3"></div></foreignObject><g transform="translate(0,0)"><foreignObject x="613" y="330" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:400" data-tex="h_2^{\top}\delta_3"></div></foreignObject></g></g></svg></div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="gL" data-focus="gL"><div class="step-kicker">Step 1 · start</div><h4>The total error is split equally between the time steps</h4><p>The forward pass is done: the sentence went through three time steps, and <span class="math-inline" data-tex="\mathcal L=1.5192"></span>. We need to find out how this error changes with each of the five parameters <span class="math-inline" data-tex="W_{xh},\ W_{hh},\ b_h,\ W_{hy},\ b_y"></span>. We start from the top. The total error is the mean of the three time-step errors, and the derivative of a mean with respect to each term is <span class="math-inline" data-tex="1/3"></span>: if <span class="math-inline" data-tex="\mathcal L_2"></span> grows by 0.3, then <span class="math-inline" data-tex="\mathcal L"></span> grows by 0.1.</p><div class="math-display" data-tex="\mathcal L=\tfrac13\left(\mathcal L_1+\mathcal L_2+\mathcal L_3\right),\qquad \frac{\partial\mathcal L}{\partial\mathcal L_t}=\frac13"></div></div>
    <div class="step-panel" data-on="gL gz" data-focus="gz"><div class="step-kicker">Step 2 · softmax and logits</div><h4>Prediction minus truth</h4><p>The derivatives of cross-entropy and softmax are taken together, and then the gradient with respect to the logits <span class="math-inline" data-tex="z_t"></span> reduces to the difference between the probabilities <span class="math-inline" data-tex="\hat y_t"></span> and the one-hot row of the target <span class="math-inline" data-tex="y_t"></span>. The three in the denominator came from the averaging in step 1.</p><div class="math-display" data-tex="dz_t=\frac{\partial\mathcal L}{\partial z_t}=\frac{\hat y_t-y_t}{3}"></div><p>At the first time step the target is you, the second token of the vocabulary, so <span class="math-inline" data-tex="y_1=(0,\,1,\,0,\,0)"></span>:</p><div class="math-display" data-tex="\begin{gathered}dz_1=\tfrac13\bigl[(0.3698;\ 0.1458;\ 0.2736;\ 0.2108)-(0;\ 1;\ 0;\ 0)\bigr]\\=(0.1233;\ -0.2847;\ 0.0912;\ 0.0703)\end{gathered}"></div><p>Only the coordinate of the correct token is negative: a training step will raise its logit and lower the others.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy" data-focus="gout gwhy"><div class="step-kicker">Step 3 · output layer</div><h4>The gradient returns to the state</h4><p>The logits are computed as <span class="math-inline" data-tex="z_t=h_tW_{hy}+b_y"></span>. From here the gradient goes two ways. It returns to the state <span class="math-inline" data-tex="h_t"></span> through the transposed matrix (red arrows down). To the parameters of the output layer each time step adds its own contribution <span class="math-inline" data-tex="h_t^{\top}dz_t"></span> (yellow labels), and the contributions are summed, because the same <span class="math-inline" data-tex="W_{hy}"></span> stands at all three time steps.</p><div class="math-display" data-tex="dh_t^{\text{out}}=dz_t\,W_{hy}^{\top},\qquad dW_{hy}=\sum_t h_t^{\top}dz_t,\qquad db_y=\sum_t dz_t"></div><div class="math-display" data-tex="\begin{gathered}dh_1^{\text{out}}=(0.2664;\ -0.2199)\\dh_2^{\text{out}}=(-0.1995;\ 0.0215)\\dh_3^{\text{out}}=(-0.0491;\ -0.0587)\end{gathered}"></div><p>For example, <span class="math-inline" data-tex="0.2664=0.1233\cdot0.3+(-0.2847)(-0.5)+0.0912\cdot0.8+0.0703\cdot0.2"></span>: the row <span class="math-inline" data-tex="dz_1"></span> is multiplied by the first row of <span class="math-inline" data-tex="W_{hy}"></span>.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 f3" data-focus="g3 f3"><div class="step-kicker">Step 4 · third time step</div><h4>The last time step has no future</h4><p>The state <span class="math-inline" data-tex="h_t"></span> is used twice: in its own output <span class="math-inline" data-tex="z_t"></span> and in the next cell. So the gradient with respect to <span class="math-inline" data-tex="h_t"></span> is a sum of two parts. The third time step has no next one, the second part is zero, and <span class="math-inline" data-tex="dh_3"></span> coincides with <span class="math-inline" data-tex="dh_3^{\text{out}}"></span>.</p><div class="math-display" data-tex="\begin{gathered}dh_t=dh_t^{\text{out}}+\delta_{t+1}W_{hh}^{\top}\\\delta_4=0\ \Rightarrow\ dh_3=dh_3^{\text{out}}=(-0.0491;\ -0.0587)\end{gathered}"></div><p>Next comes tanh. The state is <span class="math-inline" data-tex="h_t=\tanh(a_t)"></span>, the derivative of tanh is <span class="math-inline" data-tex="1-h_t^2"></span>, and each coordinate is multiplied by its own factor. The result <span class="math-inline" data-tex="\delta_t"></span> is the gradient with respect to the pre-activation <span class="math-inline" data-tex="a_t"></span>.</p><div class="math-display" data-tex="\begin{gathered}\delta_3=dh_3\odot\left(1-h_3^{2}\right)=(-0.0491;\ -0.0587)\odot(0.9245;\ 0.8995)\\=(-0.0454;\ -0.0528)\end{gathered}"></div></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 f2" data-focus="g2 f2"><div class="step-kicker">Step 5 · second time step</div><h4>The gradient arrives from the future</h4><p>Now the second part is not zero. <span class="math-inline" data-tex="h_2"></span> entered the third cell through <span class="math-inline" data-tex="W_{hh}"></span>, so <span class="math-inline" data-tex="\delta_3"></span> returns through <span class="math-inline" data-tex="W_{hh}^{\top}"></span> (the horizontal arrow) and is added to the gradient from the state’s own output.</p><div class="math-display" data-tex="\begin{gathered}\delta_3W_{hh}^{\top}=\bigl(-0.0454\cdot0.4+(-0.0528)(-0.2);\\-0.0454\cdot0.1+(-0.0528)\cdot0.5\bigr)\\=(-0.0076;\ -0.0309)\end{gathered}"></div><div class="math-display" data-tex="\begin{gathered}dh_2=dh_2^{\text{out}}+\delta_3W_{hh}^{\top}\\=(-0.1995;\ 0.0215)+(-0.0076;\ -0.0309)\\=(-0.2071;\ -0.0095)\end{gathered}"></div><div class="math-display" data-tex="\delta_2=dh_2\odot(0.8090;\ 0.8140)=(-0.1676;\ -0.0077)"></div></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 g1 f1" data-focus="g1 f1"><div class="step-kicker">Step 6 · first time step</div><h4>The same step once more</h4><p>The rule is the same: the gradient from the output plus what came from the second time step. <span class="math-inline" data-tex="\delta_1"></span> needs <span class="math-inline" data-tex="\delta_2"></span>, and <span class="math-inline" data-tex="\delta_2"></span> needs <span class="math-inline" data-tex="\delta_3"></span>, so the order of computation is the reverse of the forward pass.</p><div class="math-display" data-tex="\begin{gathered}\delta_2W_{hh}^{\top}=(-0.0655;\ -0.0206)\\dh_1=(0.2664;\ -0.2199)+(-0.0655;\ -0.0206)\\=(0.2009;\ -0.2405)\end{gathered}"></div><div class="math-display" data-tex="\delta_1=dh_1\odot(0.7116;\ 0.7864)=(0.1429;\ -0.1891)"></div><p>The contribution from the future is smaller here than the state’s own: the first coordinate is <span class="math-inline" data-tex="-0.0655"></span> against <span class="math-inline" data-tex="0.2664"></span>.</p></div>
    <div class="step-panel" data-on="gL gz gout gwhy g3 g2 g1 gw" data-focus="gw"><div class="step-kicker">Step 7 · cell weights</div><h4>The sum of contributions of three time steps</h4><p>The pre-activation is <span class="math-inline" data-tex="a_t=x_tW_{xh}+h_{t-1}W_{hh}+b_h"></span>. Each time step adds its contribution to the gradient of each matrix (yellow labels), and the contributions are summed. The input <span class="math-inline" data-tex="x_t"></span> is one-hot, so <span class="math-inline" data-tex="x_t^{\top}\delta_t"></span> puts <span class="math-inline" data-tex="\delta_t"></span> into the row of <span class="math-inline" data-tex="W_{xh}"></span> that belongs to its token. For <span class="math-inline" data-tex="h_0=0"></span> the contribution to <span class="math-inline" data-tex="dW_{hh}"></span> is zero.</p><div class="math-display" data-tex="dW_{xh}=\sum_t x_t^{\top}\delta_t,\qquad dW_{hh}=\sum_t h_{t-1}^{\top}\delta_t,\qquad db_h=\sum_t\delta_t"></div><div class="math-display" data-tex="dW_{xh}=\begin{bmatrix}0.1429&amp;-0.1891\\-0.1676&amp;-0.0077\\-0.0454&amp;-0.0528\\0&amp;0\end{bmatrix}\begin{matrix}\leftarrow \langle\text{BOS}\rangle\\ \leftarrow \text{you}\\ \leftarrow \text{will}\\ \leftarrow \text{pass}\end{matrix}"></div><div class="math-display" data-tex="db_h=\delta_1+\delta_2+\delta_3=(-0.0700;\ -0.2496)"></div><p>The row for pass is zero: this token was never at the input.</p></div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  If we expand the recursion, <span class="math-inline" data-tex="\delta_1"></span> turns out to have three terms: from <span class="math-inline" data-tex="\mathcal L_1"></span> directly, from <span class="math-inline" data-tex="\mathcal L_2"></span> through <span class="math-inline" data-tex="h_2"></span>, and from <span class="math-inline" data-tex="\mathcal L_3"></span> through <span class="math-inline" data-tex="h_3"></span> and <span class="math-inline" data-tex="h_2"></span>. Each step back along the horizontal arrow multiplies the contribution by <span class="math-inline" data-tex="W_{hh}^{\top}"></span> and by <span class="math-inline" data-tex="1-h^2"></span>. We will return to this product in Part 5 when we look at the vanishing gradient.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> BPTT is ordinary backpropagation on the unrolled graph. There is one difference: a parameter is used <code>T</code> times, so its gradient is a sum of <code>T</code> contributions, and the contribution of a distant step passes through a product of the factors <code>∂hᵗ/∂hᵗ⁻¹</code>.
</div>

---

### BPTT by hand: formulas, numbers, and a training step

<p>
  The unrolled graph showed where the gradient flows. Now we follow this path on the same sentence as in the forward pass: the general formula of each local derivative, then the gradient matrices element by element, then the numbers up to <span class="math-inline" data-tex="dW_{xh}"></span>, <span class="math-inline" data-tex="dW_{hh}"></span>, <span class="math-inline" data-tex="dW_{hy}"></span>. At the end we compare the result with a numerical gradient and take one training step.
</p>

### Backward in formulas

<p>
  We go from top to bottom and from right to left. Softmax with cross-entropy gives the familiar start, “prediction minus truth”, only divided by T because of the averaging. Then comes the output layer, and then the main difference from an ordinary network: two streams meet in <span class="math-inline" data-tex="dh_t"></span>, one from the state’s own output and one from the future time step. Then tanh and, finally, the shared weights, which collect the contributions of all time steps.
</p>

<div class="stage" id="stageBF" tabindex="0" aria-label="Backward pass of a recurrent network in formulas">
  <div class="stage-figure">
<svg id="bf-svg" class="rnn-svg" viewBox="0 0 960 548" role="img" aria-label="Backward pass through the unrolled RNN">
<style>#bf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bf-arrow" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#C30B0A"/></marker></defs>
<text x="30" y="34" text-anchor="start" class="v-title">Backward: the local derivative of every node</text>
<text x="30" y="56" text-anchor="start" class="v-small">The red arrows go from top to bottom and from right to left: the gradient runs back along the stored unrolling.</text>
<g data-key="bf-L"><text x="24" y="101" text-anchor="start" class="v-small">total</text><rect x="370" y="78" width="200" height="36" rx="10" class="box-red"/><foreignObject x="388.6" y="79.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400" data-tex="\partial\mathcal L/\partial\mathcal L_t"></div></foreignObject><path d="M410 116 L220 139" class="edge-red" marker-end="url(#bf-arrow)"/><path d="M470 116 L470 139" class="edge-red" marker-end="url(#bf-arrow)"/><path d="M530 116 L720 139" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-l"><text x="24" y="164" text-anchor="start" class="v-small">error</text><rect x="155" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="151.6" y="142.0" width="137" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_1"></span> · target you</span></div></foreignObject><path d="M220 176 L220 201" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="397.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_2"></span> · target will</span></div></foreignObject><path d="M470 176 L470 201" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="142" width="130" height="34" rx="10" class="box-red"/><foreignObject x="647.2" y="142.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#A30908;font-weight:400"><span><span data-tex="\mathcal L_3"></span> · target pass</span></div></foreignObject><path d="M720 176 L720 201" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-s"><text x="24" y="226" text-anchor="start" class="v-small">softmax</text><rect x="155" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="139.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_1"></div></foreignObject><path d="M220 238 L220 263" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="389.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_2"></div></foreignObject><path d="M470 238 L470 263" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="204" width="130" height="34" rx="10" class="box-green"/><foreignObject x="639.5" y="205.3" width="161" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="dz_3"></div></foreignObject><path d="M720 238 L720 263" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-f"><text x="24" y="291" text-anchor="start" class="v-small">output</text><rect x="145" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="143.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>contribution to <span data-tex="dW_{hy}"></span></span></div></foreignObject><path d="M220 306 L220 333" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="395" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="393.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>contribution to <span data-tex="dW_{hy}"></span></span></div></foreignObject><path d="M470 306 L470 333" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="645" y="266" width="150" height="40" rx="10" class="box-yellow"/><foreignObject x="643.5" y="270.3" width="153" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>contribution to <span data-tex="dW_{hy}"></span></span></div></foreignObject><path d="M720 306 L720 333" class="edge-red" marker-end="url(#bf-arrow)"/></g>
<g data-key="bf-h"><path d="M133 379 L40 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="41.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span><span data-tex="dh_0"></span></span></div></foreignObject><path d="M383 379 L307 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="299.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>to step <span data-tex="1"></span></span></div></foreignObject><path d="M633 379 L557 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="549.8" y="349.3" width="88" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>to step <span data-tex="2"></span></span></div></foreignObject><path d="M900 379 L807 379" class="edge-red" marker-end="url(#bf-arrow)"/><foreignObject x="815.8" y="349.3" width="72" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400"><span>no step 4</span></div></foreignObject></g>
<g data-key="bf-c"><text x="24" y="350" text-anchor="start" class="v-small">cell</text><rect x="135" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="220" y="356" text-anchor="middle" class="v-tlbl">t = 1</text><foreignObject x="121.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_1"></div></foreignObject><foreignObject x="127.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.881;font-size:13px;color:#111;font-weight:400" data-tex="\text{contribution to}\ dW_{xh},\ dW_{hh}"></div></foreignObject><rect x="385" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="470" y="356" text-anchor="middle" class="v-tlbl">t = 2</text><foreignObject x="371.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_2"></div></foreignObject><foreignObject x="377.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.881;font-size:13px;color:#111;font-weight:400" data-tex="\text{contribution to}\ dW_{xh},\ dW_{hh}"></div></foreignObject><rect x="635" y="336" width="170" height="86" rx="10" class="box-yellow"/><text x="720" y="356" text-anchor="middle" class="v-tlbl">t = 3</text><foreignObject x="621.2" y="359.0" width="198" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8C7106;font-weight:700" data-tex="\delta_3"></div></foreignObject><foreignObject x="627.4" y="385.3" width="185" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="zoom:0.881;font-size:13px;color:#111;font-weight:400" data-tex="\text{contribution to}\ dW_{xh},\ dW_{hh}"></div></foreignObject></g>
<g data-key="bf-w"><rect x="140" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="140" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="390" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="390" y="262" width="160" height="48" rx="12" class="dash-y"/><rect x="640" y="392" width="160" height="20" rx="6" class="dash-y"/><rect x="640" y="262" width="160" height="48" rx="12" class="dash-y"/><text x="24" y="530" text-anchor="start" class="v-capy">dashed: shared parameters, their gradient is summed over all three time steps</text></g>
<g data-key="bf-x"><text x="24" y="482" text-anchor="start" class="v-small">input</text><rect x="155" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="147.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_1"></div></foreignObject><path d="M220 423 L220 457" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="405" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="397.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_2"></div></foreignObject><path d="M470 423 L470 457" class="edge-red" marker-end="url(#bf-arrow)"/><rect x="655" y="460" width="130" height="34" rx="10" class="box-blue"/><foreignObject x="647.2" y="460.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#2A5E9B;font-weight:400" data-tex="dx_3"></div></foreignObject><path d="M720 423 L720 457" class="edge-red" marker-end="url(#bf-arrow)"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bf-L bf-l bf-s" data-focus="bf-s"><div class="step-kicker">Step 1 · softmax + CE</div><h4>Prediction minus truth, divided by T</h4><div class="math-display" data-bwdf-tex="bs"></div><p>The same start as in any classification, with its own copy at every time step. The factor 1/T came from averaging the errors of the time steps.</p></div>
    <div class="step-panel" data-on="bf-s bf-f" data-focus="bf-f"><div class="step-kicker">Step 2 · output layer</div><h4>Three derivatives from one vector</h4><div class="math-display" data-bwdf-tex="bf"></div><p><span class="math-inline" data-tex="dW_{hy}"></span> is the sum of outer products over the time steps, <span class="math-inline" data-tex="db_y"></span> is the sum of the <span class="math-inline" data-tex="dz_t"></span> themselves, and <span class="math-inline" data-tex="dh_t^{\text{out}}"></span> goes down into the cell.</p></div>
    <div class="step-panel" data-on="bf-f bf-h" data-focus="bf-h"><div class="step-kicker">Step 3 · through time</div><h4>Two streams meet in <span class="math-inline" data-tex="dh_t"></span></h4><div class="math-display" data-bwdf-tex="bh"></div><p>The state <span class="math-inline" data-tex="h_t"></span> was used twice: by the output layer and by the next time step. So the gradient is also a sum of two parts. We have to compute from right to left: <span class="math-inline" data-tex="\delta_{t+1}"></span> must be ready before <span class="math-inline" data-tex="\delta_t"></span>.</p></div>
    <div class="step-panel" data-on="bf-h bf-c" data-focus="bf-c"><div class="step-kicker">Step 4 · tanh</div><h4>Multiply by the derivative of tanh</h4><div class="math-display" data-bwdf-tex="bc"></div><p>The factor <span class="math-inline" data-tex="1-h_t^2"></span> is never greater than one: at every time step tanh weakens the signal a little, which is why the gradient vanishes on long sentences.</p></div>
    <div class="step-panel" data-on="bf-c bf-w" data-focus="bf-w"><div class="step-kicker">Step 5 · shared weights</div><h4>For a shared weight, the contributions of all time steps are summed</h4><div class="math-display" data-bwdf-tex="bw"></div><p>The same <span class="math-inline" data-tex="W_{hh}"></span> stood in three places of the unrolling, so its gradient is a sum of three contributions. Hence the name: backpropagation through time.</p></div>
    <div class="step-panel" data-on="bf-w bf-x" data-focus="bf-x"><div class="step-kicker">Step 6 · gradient with respect to the input</div><h4>If there are more layers below</h4><div class="math-display" data-bwdf-tex="bx"></div><p><span class="math-inline" data-tex="dx_t"></span> is needed if the input is a trainable embedding; <span class="math-inline" data-tex="dh_0"></span> is needed if the initial state comes from another network, for example from an encoder.</p></div>
  </div>
</div>
<p class="stage-hint">Each step gives one local derivative; below, the same steps are done on the numbers of our sentence.</p>

<div class="callout">
  <strong>Backward goes through the same unrolling in the opposite direction.</strong> The difference <span class="math-inline" data-tex="\hat y_t-y_t"></span> starts the gradient at each time step, and the recurrent connection carries it to the left: <span class="math-inline" data-tex="\delta_t"></span> depends on <span class="math-inline" data-tex="\delta_{t+1}"></span>. So the backward pass through time is as sequential as the forward pass.
</div>

### The same gradients, element by element

<p>The full backward pass element by element. A row is a time step; the current step is shown at the top; “Next” adds the next gradient matrix.</p>

<div class="stage" id="stageSB" tabindex="0" aria-label="The same gradients, element by element">
  <div class="stage-figure">
<svg id="sb-svg" class="rnn-svg" viewBox="0 0 960 545" role="img" aria-label="Backward element by element: the whole unrolling">
<style>#sb-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sb-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker><marker id="sb-arb" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="112.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dZ (output)</text><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="296.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dHᵒᵘᵗ (output layer)</text><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dH (+ future)</text><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="622.2" y="16.7" width="84" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\Delta\ (tanh)"></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="848.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dW, db</text><foreignObject x="125.8" y="42.7" width="708" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>the whole backward by elements: <span data-tex="dZ\to dH^{\text{out}}\to dH\to\Delta\to dW"></span>; the loop <span data-tex="\Delta\to dH"></span> carries the gradient through time</span></div></foreignObject>
<g data-key="sb-m0" data-only="1"><rect x="40" y="100" width="200" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="90" y1="100" x2="90" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="140" y1="100" x2="140" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="190" y1="100" x2="190" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="138" x2="240" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="40" y1="176" x2="240" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 241 95 L 247 95 L 247 219 L 241 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="34.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,1}"></div></foreignObject><foreignObject x="84.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,2}"></div></foreignObject><foreignObject x="134.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,3}"></div></foreignObject><foreignObject x="184.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{1,4}"></div></foreignObject><foreignObject x="34.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,1}"></div></foreignObject><foreignObject x="84.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,2}"></div></foreignObject><foreignObject x="134.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,3}"></div></foreignObject><foreignObject x="184.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{2,4}"></div></foreignObject><foreignObject x="34.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,1}"></div></foreignObject><foreignObject x="84.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,2}"></div></foreignObject><foreignObject x="134.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,3}"></div></foreignObject><foreignObject x="184.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dz_{3,4}"></div></foreignObject><text x="140.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="67.2" y="214.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dZ"></div></foreignObject></g>
<g data-key="sb-a1" data-only="1"><path d="M248 157 L296 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m1" data-only="1"><rect x="304" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="360" y1="100" x2="360" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="304" y1="138" x2="416" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="304" y1="176" x2="416" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 303 95 L 297 95 L 297 219 L 303 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 417 95 L 423 95 L 423 219 L 417 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="297.7" y="104.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{1,1}"></div></foreignObject><foreignObject x="353.7" y="104.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{1,2}"></div></foreignObject><foreignObject x="297.7" y="142.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{2,1}"></div></foreignObject><foreignObject x="353.7" y="142.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{2,2}"></div></foreignObject><foreignObject x="297.7" y="180.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{3,1}"></div></foreignObject><foreignObject x="353.7" y="180.3" width="69" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh^{o}_{3,2}"></div></foreignObject><text x="360.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="278.6" y="214.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dH^{\text{out}}"></div></foreignObject></g>
<g data-key="sb-a2" data-only="1"><path d="M424 157 L472 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m2" data-only="1"><rect x="480" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="536" y1="100" x2="536" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="480" y1="138" x2="592" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="480" y1="176" x2="592" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 479 95 L 473 95 L 473 219 L 479 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 593 95 L 599 95 L 599 219 L 593 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="477.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{1,1}"></div></foreignObject><foreignObject x="533.4" y="104.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{1,2}"></div></foreignObject><foreignObject x="477.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{2,1}"></div></foreignObject><foreignObject x="533.4" y="142.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{2,2}"></div></foreignObject><foreignObject x="477.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{3,1}"></div></foreignObject><foreignObject x="533.4" y="180.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dh_{3,2}"></div></foreignObject><text x="536.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><text x="536.0" y="236" text-anchor="middle" font-size="14" font-weight="700" fill="#111">dH</text></g>
<g data-key="sb-fb" data-only="1"><path d="M712 246 L712 264 L536 264 L536 249" stroke="#C30B0A" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#sb-ar)"/><foreignObject x="463.2" y="264.7" width="322" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#A30908;font-weight:400"><span>row t+1 of <span data-tex="\Delta"></span> goes into row t of the matrix <span data-tex="dH"></span> through <span data-tex="W_{hh}^{\top}"></span></span></div></foreignObject></g>
<g data-key="sb-a3" data-only="1"><path d="M600 157 L648 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m3" data-only="1"><rect x="656" y="100" width="112" height="114" fill="#C30B0A" fill-opacity="0.12"/><line x1="712" y1="100" x2="712" y2="214" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="656" y1="138" x2="768" y2="138" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="656" y1="176" x2="768" y2="176" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 655 95 L 649 95 L 649 219 L 655 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 769 95 L 775 95 L 775 219 L 769 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="657.1" y="104.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{1,1}"></div></foreignObject><foreignObject x="713.1" y="104.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{1,2}"></div></foreignObject><foreignObject x="657.1" y="142.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{2,1}"></div></foreignObject><foreignObject x="713.1" y="142.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{2,2}"></div></foreignObject><foreignObject x="657.1" y="180.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{3,1}"></div></foreignObject><foreignObject x="713.1" y="180.3" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="\delta_{3,2}"></div></foreignObject><text x="712.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="626.2" y="214.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\Delta"></div></foreignObject></g>
<g data-key="sb-c1" data-only="1"><path d="M776 157 L912 157 L912 304 L20 304 L20 426 L50 426" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#sb-ar)"/></g>
<g data-key="sb-m4" data-only="1"><rect x="60" y="350" width="112" height="152" fill="#C30B0A" fill-opacity="0.12"/><line x1="116" y1="350" x2="116" y2="502" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="388" x2="172" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="426" x2="172" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="60" y1="464" x2="172" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 59 345 L 53 345 L 53 507 L 59 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 173 345 L 179 345 L 179 507 L 173 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="57.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="113.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="57.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="113.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><foreignObject x="57.4" y="430.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{3,1}"></div></foreignObject><foreignObject x="113.4" y="430.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{3,2}"></div></foreignObject><foreignObject x="57.4" y="468.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{4,1}"></div></foreignObject><foreignObject x="113.4" y="468.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{4,2}"></div></foreignObject><text x="116.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="56.3" y="502.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><rect x="290" y="350" width="160" height="114" fill="#3576C0" fill-opacity="0.1"/><line x1="330" y1="350" x2="330" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="370" y1="350" x2="370" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="410" y1="350" x2="410" y2="464" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="290" y1="388" x2="450" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="290" y1="426" x2="450" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 289 345 L 283 345 L 283 469 L 289 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 451 345 L 457 345 L 457 469 L 451 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><foreignObject x="281.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="321.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="361.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,3}"></div></foreignObject><foreignObject x="401.9" y="352.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{1,4}"></div></foreignObject><foreignObject x="281.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="321.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="361.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,3}"></div></foreignObject><foreignObject x="401.9" y="390.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{2,4}"></div></foreignObject><foreignObject x="281.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="321.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><foreignObject x="361.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,3}"></div></foreignObject><foreignObject x="401.9" y="428.9" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111;font-weight:400" data-tex="x_{3,4}"></div></foreignObject><text x="370.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="327.6" y="464.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><path d="M280 407 L232 407" stroke="#3576C0" stroke-width="2.2" fill="none" marker-end="url(#sb-arb)"/><foreignObject x="231.1" y="378.7" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\cdot \Delta"></div></foreignObject><text x="186" y="373" font-size="12" fill="#5E5850">&lt;BOS&gt;</text><text x="186" y="411" font-size="12" fill="#5E5850">you</text><text x="186" y="449" font-size="12" fill="#5E5850">will</text><text x="186" y="487" font-size="12" fill="#5E5850">pass</text><rect x="500" y="350" width="112" height="76" fill="#C30B0A" fill-opacity="0.12"/><line x1="556" y1="350" x2="556" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="500" y1="388" x2="612" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 613 345 L 619 345 L 619 431 L 613 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="497.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="553.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="497.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="553.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text x="556.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 2</text><foreignObject x="470.2" y="426.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hh}"></div></foreignObject><rect x="660" y="350" width="200" height="76" fill="#C30B0A" fill-opacity="0.12"/><line x1="710" y1="350" x2="710" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="760" y1="350" x2="760" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="810" y1="350" x2="810" y2="426" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><line x1="660" y1="388" x2="860" y2="388" stroke="#FFFFFF" stroke-width="1" stroke-opacity="0.85"/><path d="M 659 345 L 653 345 L 653 431 L 659 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 861 345 L 867 345 L 867 431 L 861 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><foreignObject x="654.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="704.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="754.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,3}"></div></foreignObject><foreignObject x="804.4" y="354.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{1,4}"></div></foreignObject><foreignObject x="654.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="704.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><foreignObject x="754.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,3}"></div></foreignObject><foreignObject x="804.4" y="392.3" width="61" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111;font-weight:400" data-tex="dW_{2,4}"></div></foreignObject><text x="760.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 4</text><foreignObject x="678.6" y="426.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hy}"></div></foreignObject><foreignObject x="500.0" y="465.3" width="258" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_h"></span>: sum of the rows of <span data-tex="\Delta"></span></span></div></foreignObject><foreignObject x="500.0" y="487.3" width="274" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_y"></span>: sum of the rows of <span data-tex="dZ"></span></span></div></foreignObject></g>
<g data-key="sb-tab0" data-only="1"><rect x="22.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab1" data-only="1"><rect x="206.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab2" data-only="1"><rect x="390.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab3" data-only="1"><rect x="574.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-tab4" data-only="1"><rect x="758.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="sb-f0" data-only="1"><rect x="34" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f1" data-only="1"><rect x="298" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f2" data-only="1"><rect x="474" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f3" data-only="1"><rect x="650" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="sb-f4" data-only="1"><rect x="54" y="344" width="124" height="164" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="sb-m0 sb-tab0 sb-f0" data-focus="sb-f0"><div class="step-kicker">Step 1 · output</div><h4>dZ</h4><p>Each row: <span class="math-inline" data-tex="dz_t=(\hat y_t-y_t)/T"></span>. All time steps start independently of each other.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-tab1 sb-f1" data-focus="sb-f1"><div class="step-kicker">Step 2 · output layer</div><h4><span class="math-inline" data-tex="dZ\to dH^{\text{out}}"></span></h4><p><span class="math-inline" data-tex="dh^{\text{out}}_{t,i}=\sum_k dz_{t,k}W^{hy}_{i,k}"></span>: a row of dZ times a row of <span class="math-inline" data-tex="W_{hy}"></span>. Four numbers collapse into two.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-tab2 sb-f2" data-focus="sb-f2"><div class="step-kicker">Step 3 · through time</div><h4><span class="math-inline" data-tex="dH^{\text{out}}\to dH"></span></h4><p><span class="math-inline" data-tex="dh_{t,i}=dh^{\text{out}}_{t,i}+\sum_k \delta_{t+1,k}W^{hh}_{i,k}"></span>. The dashed line shows the contribution of the future time step: it will come from row t+1 of the matrix Δ, which appears at the next step. So the rows are computed from bottom to top: t = 3, 2, 1.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-a3 sb-m3 sb-tab3 sb-f3" data-focus="sb-f3"><div class="step-kicker">Step 4 · tanh</div><h4><span class="math-inline" data-tex="dH\to\Delta"></span></h4><p>Elementwise <span class="math-inline" data-tex="\delta_{t,i}=dh_{t,i}\,(1-h_{t,i}^2)"></span>. Now the loop is closed: row t of the matrix Δ returns to row t−1 of the matrix dH.</p></div>
    <div class="step-panel" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-fb sb-a3 sb-m3 sb-c1 sb-m4 sb-tab4 sb-f4" data-focus="sb-f4"><div class="step-kicker">Step 5 · shared weights</div><h4><span class="math-inline" data-tex="\Delta\to dW,\ db"></span></h4><p><span class="math-inline" data-tex="dW^{xh}_{j,i}=\sum_t x_{t,j}\,\delta_{t,i}"></span>: the columns of X times Δ. In the same way <span class="math-inline" data-tex="dW_{hh}=\sum_t h_{t-1}^{\top}\delta_t"></span>, <span class="math-inline" data-tex="dW_{hy}=\sum_t h_t^{\top}dz_t"></span>, and the bias gradients are sums of rows.</p></div>
  </div>
</div>
<p class="stage-hint">The full backward: dZ → dHᵒᵘᵗ → dH → Δ → dW, and the loop Δ → dH carries the gradient through time.</p>


### Backward in numbers

<p>
  Now the same chain in numbers. We start with <span class="math-inline" data-tex="dZ=(\hat Y-Y)/3"></span>: each row has one negative cell (the correct token) and three positive ones. The dashed loop adds the contribution of the future only to the first two rows of <span class="math-inline" data-tex="dH"></span>: the last time step has no future. And <span class="math-inline" data-tex="dW_{xh}"></span> has a whole zero row: the token pass is not in the input, and its row of weights receives no contribution at all.
</p>

<div class="stage numeric-stage" id="stageBN" tabindex="0" aria-label="Backward pass numbers">
  <div class="stage-figure">
<svg id="bn-svg" class="rnn-svg" viewBox="0 0 960 545" role="img" aria-label="Backward pass numbers by time step">
<style>#bn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bn-ar" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"/></marker><marker id="bn-arb" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"/></marker></defs><rect x="24.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="112.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dZ (output)</text><rect x="208.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="296.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dHᵒᵘᵗ (output layer)</text><rect x="392.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="480.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dH (+ future)</text><rect x="576.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="622.2" y="16.7" width="84" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\Delta\ (tanh)"></div></foreignObject><rect x="760.0" y="16" width="176.0" height="30" rx="6" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="848.0" y="36" text-anchor="middle" font-size="12" fill="#5E5850">dW, db</text><text x="480" y="62" text-anchor="middle" font-size="12" fill="#5E5850">the gradient goes down through the layers and up through the rows (time steps)</text>
<g data-key="bn-m0" data-only="1"><rect x="40" y="100" width="50" height="38" fill="rgb(255,204,204)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="100" width="50" height="38" fill="rgb(255,150,150)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="100" width="50" height="38" fill="rgb(255,215,215)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="100" width="50" height="38" fill="rgb(255,222,222)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="138" width="50" height="38" fill="rgb(255,224,224)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="138" width="50" height="38" fill="rgb(255,217,217)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="138" width="50" height="38" fill="rgb(255,164,164)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="138" width="50" height="38" fill="rgb(255,213,213)" stroke="#C9C2B8" stroke-width="1"/><rect x="40" y="176" width="50" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><rect x="90" y="176" width="50" height="38" fill="rgb(255,203,203)" stroke="#C9C2B8" stroke-width="1"/><rect x="140" y="176" width="50" height="38" fill="rgb(255,226,226)" stroke="#C9C2B8" stroke-width="1"/><rect x="190" y="176" width="50" height="38" fill="rgb(255,164,164)" stroke="#C9C2B8" stroke-width="1"/><path d="M 39 95 L 33 95 L 33 219 L 39 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 241 95 L 247 95 L 247 219 L 241 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="140.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="67.2" y="214.0" width="146" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dZ"></div></foreignObject></g>
<g data-key="bn-a1" data-only="1"><path d="M248 157 L296 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m1" data-only="1"><rect x="304" y="100" width="56" height="38" fill="rgb(255,156,156)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="100" width="56" height="38" fill="rgb(255,172,172)" stroke="#C9C2B8" stroke-width="1"/><rect x="304" y="138" width="56" height="38" fill="rgb(255,178,178)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="138" width="56" height="38" fill="rgb(255,238,238)" stroke="#C9C2B8" stroke-width="1"/><rect x="304" y="176" width="56" height="38" fill="rgb(255,229,229)" stroke="#C9C2B8" stroke-width="1"/><rect x="360" y="176" width="56" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><path d="M 303 95 L 297 95 L 297 219 L 303 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 417 95 L 423 95 L 423 219 L 417 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="360.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="278.6" y="214.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dH^{\text{out}}"></div></foreignObject></g>
<g data-key="bn-a2" data-only="1"><path d="M424 157 L472 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m2" data-only="1"><rect x="480" y="100" width="56" height="38" fill="rgb(255,178,178)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="100" width="56" height="38" fill="rgb(255,165,165)" stroke="#C9C2B8" stroke-width="1"/><rect x="480" y="138" width="56" height="38" fill="rgb(255,176,176)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="138" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="480" y="176" width="56" height="38" fill="rgb(255,229,229)" stroke="#C9C2B8" stroke-width="1"/><rect x="536" y="176" width="56" height="38" fill="rgb(255,225,225)" stroke="#C9C2B8" stroke-width="1"/><path d="M 479 95 L 473 95 L 473 219 L 479 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 593 95 L 599 95 L 599 219 L 593 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="536.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><text x="536.0" y="236" text-anchor="middle" font-size="14" font-weight="700" fill="#111">dH</text></g>
<g data-key="bn-fb" data-only="1"><path d="M712 246 L712 264 L536 264 L536 249" stroke="#C30B0A" stroke-width="2" fill="none" stroke-dasharray="6 4" marker-end="url(#bn-ar)"/><foreignObject x="463.2" y="264.7" width="322" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#A30908;font-weight:400"><span>row t+1 of <span data-tex="\Delta"></span> goes into row t of the matrix <span data-tex="dH"></span> through <span data-tex="W_{hh}^{\top}"></span></span></div></foreignObject></g>
<g data-key="bn-a3" data-only="1"><path d="M600 157 L648 157" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m3" data-only="1"><rect x="656" y="100" width="56" height="38" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="100" width="56" height="38" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="656" y="138" width="56" height="38" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="138" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="656" y="176" width="56" height="38" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="712" y="176" width="56" height="38" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><path d="M 655 95 L 649 95 L 649 219 L 655 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 769 95 L 775 95 L 775 219 L 769 219" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="712.0" y="86" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 2</text><foreignObject x="626.2" y="214.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="\Delta"></div></foreignObject></g>
<g data-key="bn-c1" data-only="1"><path d="M776 157 L912 157 L912 304 L20 304 L20 426 L50 426" stroke="#C30B0A" stroke-width="2.2" fill="none" marker-end="url(#bn-ar)"/></g>
<g data-key="bn-m4" data-only="1"><rect x="60" y="350" width="56" height="38" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="350" width="56" height="38" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="388" width="56" height="38" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="388" width="56" height="38" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="426" width="56" height="38" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="426" width="56" height="38" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><rect x="60" y="464" width="56" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="116" y="464" width="56" height="38" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><path d="M 59 345 L 53 345 L 53 507 L 59 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 173 345 L 179 345 L 179 507 L 173 507" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="116.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="56.3" y="502.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><rect x="290" y="350" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="350" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="290" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="388" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="388" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="290" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="330" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><rect x="370" y="426" width="40" height="38" fill="#CFE0F3" stroke="#C9C2B8" stroke-width="1"/><rect x="410" y="426" width="40" height="38" fill="#FFFFFF" stroke="#C9C2B8" stroke-width="1"/><path d="M 289 345 L 283 345 L 283 469 L 289 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><path d="M 451 345 L 457 345 L 457 469 L 451 469" fill="none" stroke="#3576C0" stroke-width="1.8"/><text x="310.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="350.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="390.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="430.0" y="373.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="310.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="350.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="390.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="430.0" y="411.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="310.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="350.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="390.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">1</text><text x="430.0" y="449.1" text-anchor="middle" font-size="12" fill="#111">0</text><text x="370.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">3 × 4</text><foreignObject x="327.6" y="464.0" width="85" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700"><span><span data-tex="X"></span> · 3×4</span></div></foreignObject><path d="M280 407 L232 407" stroke="#3576C0" stroke-width="2.2" fill="none" marker-end="url(#bn-arb)"/><foreignObject x="231.1" y="378.7" width="54" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\cdot \Delta"></div></foreignObject><text x="186" y="373" font-size="12" fill="#5E5850">&lt;BOS&gt;</text><text x="186" y="411" font-size="12" fill="#5E5850">you</text><text x="186" y="449" font-size="12" fill="#5E5850">will</text><text x="186" y="487" font-size="12" fill="#5E5850">pass</text><rect x="500" y="350" width="56" height="38" fill="rgb(255,208,208)" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="350" width="56" height="38" fill="rgb(255,236,236)" stroke="#C9C2B8" stroke-width="1"/><rect x="500" y="388" width="56" height="38" fill="rgb(255,226,226)" stroke="#C9C2B8" stroke-width="1"/><rect x="556" y="388" width="56" height="38" fill="rgb(255,239,239)" stroke="#C9C2B8" stroke-width="1"/><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 613 345 L 619 345 L 619 431 L 613 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="556.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 2</text><foreignObject x="470.2" y="426.0" width="172" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hh}"></div></foreignObject><rect x="660" y="350" width="50" height="38" fill="rgb(255,219,219)" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="350" width="50" height="38" fill="rgb(255,195,195)" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="350" width="50" height="38" fill="rgb(255,221,221)" stroke="#C9C2B8" stroke-width="1"/><rect x="810" y="350" width="50" height="38" fill="rgb(255,196,196)" stroke="#C9C2B8" stroke-width="1"/><rect x="660" y="388" width="50" height="38" fill="rgb(255,241,241)" stroke="#C9C2B8" stroke-width="1"/><rect x="710" y="388" width="50" height="38" fill="rgb(255,175,175)" stroke="#C9C2B8" stroke-width="1"/><rect x="760" y="388" width="50" height="38" fill="rgb(255,202,202)" stroke="#C9C2B8" stroke-width="1"/><rect x="810" y="388" width="50" height="38" fill="rgb(255,222,222)" stroke="#C9C2B8" stroke-width="1"/><path d="M 659 345 L 653 345 L 653 431 L 659 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 861 345 L 867 345 L 867 431 L 861 431" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="760.0" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">2 × 4</text><foreignObject x="678.6" y="426.0" width="163" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{hy}"></div></foreignObject><foreignObject x="500.0" y="465.3" width="274" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_h"></span>: sum of the rows of <span data-tex="\Delta"></span></span></div></foreignObject><foreignObject x="500.0" y="487.3" width="403" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="db_y"></span>: sum of the rows of <span data-tex="dZ"></span></span></div></foreignObject></g>
<g data-key="bn-tab0" data-only="1"><rect x="22.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab1" data-only="1"><rect x="206.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab2" data-only="1"><rect x="390.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab3" data-only="1"><rect x="574.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-tab4" data-only="1"><rect x="758.0" y="14" width="180.0" height="34" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.4"/></g>
<g data-key="bn-f0" data-only="1"><rect x="34" y="94" width="212" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f1" data-only="1"><rect x="298" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f2" data-only="1"><rect x="474" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f3" data-only="1"><rect x="650" y="94" width="124" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
<g data-key="bn-f4" data-only="1"><rect x="54" y="344" width="124" height="164" rx="8" fill="none" stroke="#D83BB9" stroke-width="2.6"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bn-m0 bn-tab0 bn-f0" data-focus="bn-f0"><div class="step-kicker">Step 1 · dZ</div><h4>Prediction minus truth</h4><div class="math-display" data-bwdn-tex="bz"></div><p>The model hardly distinguishes the tokens, so the corrections are small. But every row has exactly one negative cell, the one of the correct token: its probability has to go up and the others have to go down.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-tab1 bn-f1" data-focus="bn-f1"><div class="step-kicker">Step 2 · dHᵒᵘᵗ</div><h4>The output layer hands out the gradient</h4><div class="math-display" data-bwdn-tex="bo"></div><p>Each row is <span class="math-inline" data-tex="dz_t"></span> multiplied by <span class="math-inline" data-tex="W_{hy}^{\top}"></span>: four numbers collapse into two, one per memory coordinate.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-tab2 bn-f2" data-focus="bn-f2"><div class="step-kicker">Step 3 · dH</div><h4>The future is added to the present</h4><div class="math-display" data-bwdn-tex="bh"></div><p>The third row does not change: <span class="math-inline" data-tex="\delta_4=0"></span>. In the first row the contribution of the future, −0.065, shifts the first coordinate noticeably: <span class="math-inline" data-tex="h_1"></span> is responsible for its own output and for both following time steps.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-a3 bn-m3 bn-tab3 bn-f3" data-focus="bn-f3"><div class="step-kicker">Step 4 · Δ</div><h4>tanh weakens the signal</h4><div class="math-display" data-bwdn-tex="bd"></div><p>All factors <span class="math-inline" data-tex="1-h^2"></span> are less than one. The first coordinate of the first time step is damped the most (0.712), because <span class="math-inline" data-tex="|h|"></span> is largest there.</p></div>
    <div class="step-panel" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-fb bn-a3 bn-m3 bn-c1 bn-m4 bn-tab4 bn-f4" data-focus="bn-f4"><div class="step-kicker">Step 5 · dW and db</div><h4>Sum over time steps</h4><div class="math-display" data-bwdn-tex="bw"></div><div class="math-display" data-bwdn-tex="bw2"></div><p>The row of <span class="math-inline" data-tex="dW_{xh}"></span> for pass is all zeros: this token was never an input. The other three rows repeat the rows of Δ, because the rows of X are one-hot.</p></div>
  </div>
</div>
<p class="stage-hint">The zero row of dW_xh follows directly from the one-hot input: Xᵀ selects rows of Δ, and the row for pass has nothing to select.</p>

<div class="callout-red">
  <strong>The gradient weakens quickly through time.</strong> Just one time step back, the contribution of the future to <span class="math-inline" data-tex="dh_1"></span> is already noticeably smaller than the state’s own: <span class="math-inline" data-tex="-0.065\ \text{vs}\ 0.266"></span>. Every further time step back multiplies the signal by <span class="math-inline" data-tex="W_{hh}^{\top}"></span> and by <span class="math-inline" data-tex="1-h^2\le1"></span> again. On a sentence of three words you do not notice it, but on three hundred the first tokens receive almost no signal. This is the vanishing gradient, the main weakness of a simple RNN.
</div>


### Gradient check and a training step

<p>
  The analytic gradient is easy to compare with a numerical one: shift one parameter by a small <span class="math-inline" data-tex="\varepsilon"></span> in both directions and divide the difference of the losses by <span class="math-inline" data-tex="2\varepsilon"></span>. Agreement to the tenth decimal place means there is no mistake in the derivation.
</p>

<div class="worked-example">
  <div class="worked-label">Central difference check · ε = 10⁻⁶</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Largest discrepancy over dW_xh and dW_hh</span>
      <div class="math-display worked-math" data-tex="\max|dW-dW_{\text{num}}|\approx8.3\cdot10^{-11}"></div>
    </div>
    <div class="worked-cell">
      <span>Over db_h and db_y</span>
      <div class="math-display worked-math" data-tex="\max|db-db_{\text{num}}|\approx1.2\cdot10^{-10}"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Over dW_hy</span>
      <div class="math-display worked-math" data-tex="\max|dW_{hy}-dW_{hy,\text{num}}|\approx2.2\cdot10^{-10}"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> discrepancies of order <span class="math-inline" data-tex="10^{-10}"></span> come from rounding. The analytic BPTT, including the sum over time steps and the contribution of the future, is correct.</p>
</div>

<p>
  One gradient descent step is left. We subtract <span class="math-inline" data-tex="\eta\cdot\text{gradient}"></span> from each parameter and compute the loss on the same sentence again.
</p>

<div class="math-display" data-tex="W_{xh}\leftarrow W_{xh}-\eta\,dW_{xh},\quad W_{hh}\leftarrow W_{hh}-\eta\,dW_{hh},\quad W_{hy}\leftarrow W_{hy}-\eta\,dW_{hy},\quad b_h\leftarrow b_h-\eta\,db_h,\quad b_y\leftarrow b_y-\eta\,db_y"></div>

<div class="worked-example">
  <div class="worked-label">One step · η = 0.5</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Loss before the step</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 1.5192"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Loss after the step</span>
      <div class="math-display worked-math" data-tex="\mathcal L = 1.3478"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> one step along the correct gradient brought the error below <span class="math-inline" data-tex="\log 4\approx1.386"></span>: on this sentence the network is already better than random guessing.</p>
</div>

### What one step looks like for W<sub>xh</sub>

<p>
  The rule is simple: from each weight we subtract the learning rate times its gradient. Below is the same operation for the input matrix <span class="math-inline" data-tex="W_{xh}"></span> in numbers; the second step highlights the row of the token pass: the gradient there is zero, and the weights do not change.
</p>

<div class="stage numeric-stage" id="stageGD" tabindex="0" aria-label="One gradient descent step for the input matrix">
  <div class="stage-figure">
<svg id="gd-svg" class="rnn-svg" viewBox="0 0 960 420" role="img" aria-label="One gradient descent step for the input matrix">
<style>#gd-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="gd-arrow2" markerWidth="8" markerHeight="8" refX="6" refY="4.0" orient="auto"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"/></marker></defs><foreignObject x="30.0" y="5.2" width="566" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111;font-weight:700"><span>Gradient descent step for <span data-tex="W_{xh}"></span></span></div></foreignObject>
<foreignObject x="30.0" y="35.3" width="709" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>Shown for <span data-tex="W_{xh}"></span>; the other parameters are updated the same way.</span></div></foreignObject>
<g data-key="gd-base"><rect x="150" y="110" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="110" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="146" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="146" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="182" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="182" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="150" y="218" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><rect x="214" y="218" width="64" height="36" fill="#FFF8D9" stroke="#C9C2B8" stroke-width="1"/><path d="M 149 105 L 143 105 L 143 259 L 149 259" fill="none" stroke="#C29E08" stroke-width="1.8"/><path d="M 279 105 L 285 105 L 285 259 L 279 259" fill="none" stroke="#C29E08" stroke-width="1.8"/><text x="214.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="154.3" y="254.0" width="119" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="W_{xh}\ (\text{before)}"></div></foreignObject><text x="138" y="132" text-anchor="end" font-size="13" fill="#5E5850">&lt;BOS&gt;</text><text x="138" y="168" text-anchor="end" font-size="13" fill="#5E5850">you</text><text x="138" y="204" text-anchor="end" font-size="13" fill="#5E5850">will</text><text x="138" y="240" text-anchor="end" font-size="13" fill="#5E5850">pass</text><text x="334" y="187" text-anchor="middle" font-size="18" fill="#111">− 0.5 ×</text><rect x="390" y="110" width="64" height="36" fill="rgb(255,197,197)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="110" width="64" height="36" fill="rgb(255,182,182)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="146" width="64" height="36" fill="rgb(255,189,189)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="146" width="64" height="36" fill="rgb(255,242,242)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="182" width="64" height="36" fill="rgb(255,230,230)" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="182" width="64" height="36" fill="rgb(255,227,227)" stroke="#C9C2B8" stroke-width="1"/><rect x="390" y="218" width="64" height="36" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><rect x="454" y="218" width="64" height="36" fill="#F4F3EF" stroke="#C9C2B8" stroke-width="1"/><path d="M 389 105 L 383 105 L 383 259 L 389 259" fill="none" stroke="#C30B0A" stroke-width="1.8"/><path d="M 519 105 L 525 105 L 525 259 L 519 259" fill="none" stroke="#C30B0A" stroke-width="1.8"/><text x="454.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="420.3" y="254.0" width="67" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="dW_{xh}"></div></foreignObject><text x="579" y="187" text-anchor="middle" font-size="20" fill="#111">=</text><rect x="640" y="110" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="110" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="146" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="146" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="182" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="182" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="640" y="218" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><rect x="704" y="218" width="64" height="36" fill="#EAF6DC" stroke="#C9C2B8" stroke-width="1"/><path d="M 639 105 L 633 105 L 633 259 L 639 259" fill="none" stroke="#73B222" stroke-width="1.8"/><path d="M 769 105 L 775 105 L 775 259 L 769 259" fill="none" stroke="#73B222" stroke-width="1.8"/><text x="704.0" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#5E5850">4 × 2</text><foreignObject x="639.9" y="254.0" width="128" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111;font-weight:700" data-tex="W_{xh}\ (\text{after)}"></div></foreignObject><text x="782" y="132" font-size="13" fill="#5E5850">&lt;BOS&gt;</text><text x="782" y="168" font-size="13" fill="#5E5850">you</text><text x="782" y="204" font-size="13" fill="#5E5850">will</text><text x="782" y="240" font-size="13" fill="#5E5850">pass</text><rect x="60" y="310" width="360" height="90" rx="12" class="formula-bg"/><text x="240" y="342" text-anchor="middle" class="v-small">Loss before the step</text><foreignObject x="166.0" y="341.8" width="148" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#C30B0A;font-weight:400" data-tex="\mathcal L"></div></foreignObject><path d="M430 355 L470 355" class="edge-green" marker-end="url(#gd-arrow2)"/><rect x="500" y="310" width="360" height="90" rx="12" class="formula-bg"/><text x="680" y="342" text-anchor="middle" class="v-small">Loss after the step (same sentence)</text><foreignObject x="606.0" y="341.8" width="148" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#73B222;font-weight:400" data-tex="\mathcal L"></div></foreignObject></g>
<g data-key="gd-hl" data-only="1"><rect x="150" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="390" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/><rect x="640" y="218" width="128" height="36" fill="#D83BB9" fill-opacity="0.3" stroke="#D83BB9" stroke-width="2.2"/></g>
</svg>
  </div>
  <div class="stage-bar"><button type="button" data-nav="prev">← Back</button><button type="button" data-nav="next">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
  <div class="stage-notes">
    <div class="step-panel" data-on="gd-base" data-focus="gd-base"><div class="step-kicker">Step 1 · the whole matrix</div><h4><span class="math-inline" data-tex="W_{xh}\leftarrow W_{xh}-\eta\,dW_{xh}"></span></h4><div class="math-display" data-tex="\begin{gathered}W_{xh}-0.5\cdot dW_{xh}=\begin{bmatrix}0.50&amp;-0.40\\0.20&amp;0.90\\-0.60&amp;0.30\\0.70&amp;0.10\end{bmatrix}-0.5\cdot\begin{bmatrix}0.143&amp;-0.189\\-0.168&amp;-0.008\\-0.045&amp;-0.053\\0&amp;0\end{bmatrix}\\=\begin{bmatrix}0.429&amp;-0.305\\0.284&amp;0.904\\-0.577&amp;0.326\\0.700&amp;0.100\end{bmatrix}\\\mathcal L:\ 1.5192\ \to\ 1.3478\end{gathered}"></div><p>Each of the eight cells is updated independently: <span class="math-inline" data-tex="\eta=0.5"></span> of the gradient is subtracted from the old weight. The loss on the same sentence drops from 1.5192 to 1.3478.</p></div>
    <div class="step-panel" data-on="gd-base gd-hl" data-focus="gd-hl"><div class="step-kicker">Step 2 · one row</div><h4>The row for pass did not move</h4><p>The cells of <span class="math-inline" data-tex="W_{xh}"></span> for pass: <span class="math-inline" data-tex="0.7-0.5\cdot0=0.7"></span> and <span class="math-inline" data-tex="0.1-0.5\cdot0=0.1"></span>. Only the weights that carried the signal in forward change: in the first three rows the shift is exactly <span class="math-inline" data-tex="-\eta\,\delta_t"></span>.</p></div>
  </div>
</div>
<p class="stage-hint">W_hh, W_hy, b_h, and b_y are updated in exactly the same way: by subtracting η times their gradient.</p>

<div class="callout">
  <strong>The gradient is correct, and the step works.</strong> We passed the sentence forward to the loss, brought the derivative back through time to every weight, compared it with the numerical one, and took a training step. The training of any recurrent network consists of such cycles, only the hidden state there is hundreds of times wider and there are millions of sentences.
</div>

---

## Part 5. Vanishing gradient and clipping

<p>
  In Part four the contribution of a distant step passed through a chain of factors <code>∂h<sup>t</sup>/∂h<sup>t−1</sup></code>, that is, through a product of Jacobians. It behaves like a geometric progression. Here is a rough upper bound: the derivative of <code>tanh</code> is at most one, so everything depends on the spectral norm of <code>W<sub>hh</sub></code>.
</p>

<div class="math-display" data-tex="\left\| \frac{\partial h_T}{\partial h_k} \right\| \;\le\; \left(\left\| W_{hh}\right\|\right)^{T-k}"></div>

<p>
  If the norm is less than one, the gradient vanishes exponentially, and the network learns only short dependencies. If it is greater, the gradient explodes, and one batch can destroy all the accumulated weights. Vanishing cannot be seen in the loss value, while an explosion shows up at once as <code>NaN</code> in the loss.
</p>

<p>
  Let <span class="math-inline" data-tex="\gamma"></span> be the gain of one time step, the norm of one Jacobian. Then <code>k</code> steps back the gradient is multiplied by roughly <span class="math-inline" data-tex="\gamma^{k}"></span>. Move <span class="math-inline" data-tex="\gamma"></span> and see what happens to this factor: the vertical scale is logarithmic, and each grid cell is three orders of magnitude.
</p>

<div class="slider-stage" id="stageDecay" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnDecay" viewBox="0 0 680 420" role="img" aria-label="Accumulated gradient factor as a function of the number of steps back">
<rect x="80" y="234" width="568" height="116" fill="#FFF4F4"></rect>
<line x1="80" y1="350" x2="648" y2="350" class="rn-axis"></line>
<line x1="80" y1="50" x2="80" y2="350" class="rn-axis"></line>
<line x1="80" y1="118" x2="648" y2="118" stroke="#5E5850" stroke-width="1.5" stroke-dasharray="7 5"></line>
<line x1="80" y1="176" x2="648" y2="176" class="rn-grid"></line>
<line x1="80" y1="234" x2="648" y2="234" class="rn-grid"></line>
<line x1="80" y1="292" x2="648" y2="292" class="rn-grid"></line>
<foreignObject x="21.8" y="44.3" width="48" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{3}"></div></foreignObject>
<text x="70" y="123" text-anchor="end" class="rn-tick">1</text>
<foreignObject x="13.8" y="160.3" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-3}"></div></foreignObject>
<foreignObject x="13.8" y="218.3" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-6}"></div></foreignObject>
<foreignObject x="13.8" y="276.3" width="56" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-9}"></div></foreignObject>
<foreignObject x="5.7" y="334.3" width="64" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="10^{-12}"></div></foreignObject>
<text x="80" y="376" text-anchor="middle" class="rn-tick">1</text>
<text x="364" y="376" text-anchor="middle" class="rn-tick">10</text>
<text x="648" y="376" text-anchor="middle" class="rn-tick">20</text>
<text x="648" y="400" text-anchor="end" class="rn-cap">steps back in time</text>
<text x="96" y="252" font-size="13" fill="#A30908">below this band the gradient is practically indistinguishable from zero</text>
<path id="rnDecayCurve" fill="none" stroke="#C30B0A" stroke-width="4" stroke-linecap="round"></path>
<circle id="rnDecayDot" cx="648" cy="234" r="8" fill="#C30B0A" stroke="#fff" stroke-width="3"></circle>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnDecayRange">Gain of a time step γ</label>
<input id="rnDecayRange" type="range" min="0.3" max="1.4" step="0.01" value="0.49">
<div id="rnDecayG" class="live-number">0.49</div>
<div class="live-caption">the norm of one Jacobian; in our example ≈ 0.49</div>
<div id="rnDecayM" class="live-number small" style="color:#A30908">8·10⁻⁷</div>
<div class="live-caption">factor after 20 time steps</div>
<div id="rnDecayK" class="live-number small">20</div>
<div class="live-caption">after this many time steps the signal drops below 10⁻⁶</div>
</div>
</div>
</div>
<p class="stage-hint">The border between “learns” and “does not learn” is very narrow: γ = 0.9 keeps the signal for about fifteen time steps, while γ = 1.1 amplifies it almost sevenfold over the same time.</p>

<div class="callout-red">
  <strong>Why we cannot just set γ = 1.</strong> The gain depends on both the weights and the state: the factor <code>1 − h²</code> changes at every time step and in every coordinate. It is impossible to hold it at exactly one, and any steady deviation accumulates exponentially. Gated cells solve this differently: they add a path along which the state is carried by addition, without multiplication by a matrix.
</div>

### Vanishing in real training

<p>
  On a sentence of three words the vanishing is not visible: there are too few time steps. Take a task where the answer depends only on a distant token. A sequence of length <code>T</code> starts with A or B, then come <code>T − 1</code> random tokens x and y, and at the last time step the network has to name the first one. An RNN with <code>H = 8</code> was trained with Adam for 3000 steps, with clipping, five runs for each length. At <code>T</code> = 10, 20, and 30 all five runs solve the task, at <code>T = 50</code> none does: the accuracy stays around 50 %, the same as guessing.
</p>

<p>
  Below you can see how much gradient reaches each time step at length 50. Before training, 5.3·10<sup>−14</sup> of the last time step’s gradient reaches the first token; after training, 9.4·10<sup>−9</sup>. The network cannot learn the link between the answer and the first token: almost no gradient from this link reaches the weights.
</p>

<div class="stage-figure"><svg viewBox="0 0 680 420" role="img" aria-label="Gradient norm by time step for an RNN on the memory task of length 50" style="display:block;width:100%;max-width:680px;margin:0 auto"><line x1="70" y1="360.0" x2="650" y2="360.0" class="rn-grid"/><text x="62" y="364.0" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−14</tspan></text><line x1="70" y1="314.3" x2="650" y2="314.3" class="rn-grid"/><text x="62" y="318.3" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−12</tspan></text><line x1="70" y1="268.6" x2="650" y2="268.6" class="rn-grid"/><text x="62" y="272.6" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−10</tspan></text><line x1="70" y1="222.9" x2="650" y2="222.9" class="rn-grid"/><text x="62" y="226.9" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−8</tspan></text><line x1="70" y1="177.1" x2="650" y2="177.1" class="rn-grid"/><text x="62" y="181.1" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−6</tspan></text><line x1="70" y1="131.4" x2="650" y2="131.4" class="rn-grid"/><text x="62" y="135.4" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−4</tspan></text><line x1="70" y1="85.7" x2="650" y2="85.7" class="rn-grid"/><text x="62" y="89.7" text-anchor="end" class="rn-tick">10<tspan dy="-6" font-size="10">−2</tspan></text><line x1="70" y1="40.0" x2="650" y2="40.0" class="rn-grid"/><text x="62" y="44.0" text-anchor="end" class="rn-tick">1</text><text x="70.0" y="380" text-anchor="middle" class="rn-tick">1</text><text x="176.5" y="380" text-anchor="middle" class="rn-tick">10</text><text x="294.9" y="380" text-anchor="middle" class="rn-tick">20</text><text x="413.3" y="380" text-anchor="middle" class="rn-tick">30</text><text x="531.6" y="380" text-anchor="middle" class="rn-tick">40</text><text x="650.0" y="380" text-anchor="middle" class="rn-tick">50</text><line x1="70" y1="360" x2="650" y2="360" class="rn-axis"/><line x1="70" y1="40" x2="70" y2="360" class="rn-axis"/><text x="650" y="404" text-anchor="end" class="rn-cap">time step number (1 = first token, 50 = answer)</text><text x="70" y="26" class="rn-cap">gradient norm w.r.t. h at a time step, share of the last one</text><path d="M70.0 343.5 L81.8 336.4 L93.7 329.6 L105.5 324.3 L117.3 319.9 L129.2 316.4 L141.0 312.0 L152.9 304.5 L164.7 295.7 L176.5 287.2 L188.4 279.9 L200.2 273.7 L212.0 268.7 L223.9 264.8 L235.7 261.5 L247.6 256.2 L259.4 247.7 L271.2 238.6 L283.1 230.5 L294.9 223.6 L306.7 217.7 L318.6 213.0 L330.4 209.5 L342.2 206.2 L354.1 200.1 L365.9 190.9 L377.8 181.8 L389.6 174.1 L401.4 167.3 L413.3 161.7 L425.1 157.4 L436.9 154.1 L448.8 150.7 L460.6 143.5 L472.4 134.0 L484.3 125.2 L496.1 117.7 L508.0 111.2 L519.8 106.0 L531.6 102.0 L543.5 99.2 L555.3 95.3 L567.1 86.6 L579.0 76.9 L590.8 68.3 L602.7 61.4 L614.5 55.1 L626.3 51.4 L638.2 44.2 L650.0 40.0" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-dasharray="8 6" stroke-linejoin="round"/><line x1="110" y1="250" x2="140" y2="250" stroke="#C30B0A" stroke-width="3.2" stroke-dasharray="8 6"/><text x="150" y="255" font-size="14" fill="#111" font-family="Helvetica, Arial, sans-serif">before training</text><path d="M70.0 223.5 L81.8 218.4 L93.7 214.4 L105.5 210.6 L117.3 206.8 L129.2 203.0 L141.0 199.2 L152.9 195.4 L164.7 191.6 L176.5 187.7 L188.4 183.9 L200.2 180.1 L212.0 176.3 L223.9 172.5 L235.7 168.7 L247.6 164.9 L259.4 161.1 L271.2 157.3 L283.1 153.5 L294.9 149.7 L306.7 145.9 L318.6 142.1 L330.4 138.2 L342.2 134.4 L354.1 130.6 L365.9 126.8 L377.8 123.0 L389.6 119.2 L401.4 115.4 L413.3 111.6 L425.1 107.8 L436.9 104.0 L448.8 100.2 L460.6 96.4 L472.4 92.7 L484.3 88.9 L496.1 85.1 L508.0 81.3 L519.8 77.6 L531.6 73.9 L543.5 70.2 L555.3 66.4 L567.1 62.7 L579.0 59.2 L590.8 55.8 L602.7 52.2 L614.5 48.6 L626.3 45.4 L638.2 43.2 L650.0 40.0" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-linejoin="round"/><line x1="110" y1="274" x2="140" y2="274" stroke="#C30B0A" stroke-width="3.2"/><text x="150" y="279" font-size="14" fill="#111" font-family="Helvetica, Arial, sans-serif">after 3000 steps</text></svg></div>

<p class="stage-hint">The scale is logarithmic. Each curve is averaged over 256 sequences.</p>

<table class="shape-table">
  <tr><th>Problem</th><th>Symptom</th><th>Standard remedy</th></tr>
  <tr><td>Exploding gradient</td><td>the loss jumps or becomes <code>NaN</code></td><td>gradient clipping by norm</td></tr>
  <tr><td>Vanishing gradient</td><td>the loss drops and gets stuck; long context is ignored</td><td>LSTM / GRU, residual connections</td></tr>
  <tr><td>Long sequence</td><td>the backward pass does not fit in memory</td><td>truncated BPTT</td></tr>
</table>

<div class="callout-yellow">
  <strong>Gradient clipping in one line.</strong> Before the optimizer step the gradient is rescaled if its norm exceeds a threshold: <code>torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)</code>. The direction is kept, the length is limited. This is cheap and almost always turned on when training an RNN.
</div>

### Truncated BPTT

<p>
  For a sequence of tens of thousands of steps we can neither store all the <code>h<sub>t</sub></code> nor unroll the whole graph. So truncated backpropagation is used: forward runs continuously, while backward is limited to a window of <code>k</code> steps. The state is passed between windows but detached from the graph (<code>h = h.detach()</code>).
</p>

<div class="callout-blue">
  <strong>What exactly is lost.</strong> Truncation does not stop the network from <em>using</em> distant context in the forward pass: <code>h</code> still carries the information. It stops the network from <em>learning</em> dependencies longer than the window: the gradient does not cross the window border. Because of vanishing, though, almost none of it got through anyway.
</div>


---

## Part 6. Tensor shapes and the concatenation trick

<p>
  Before moving on to the code, we collect the shapes of all tensors in one place: they are the easiest way to check any implementation. At one time step the cell receives two inputs: the current vector <span class="math-inline" data-tex="\mathbf x_t"></span> of shape <span class="math-inline" data-tex="[B,E]"></span> and the previous hidden state <span class="math-inline" data-tex="\mathbf h_{t-1}"></span> of shape <span class="math-inline" data-tex="[B,H]"></span>. Here <span class="math-inline" data-tex="B"></span> is the batch size, <span class="math-inline" data-tex="E"></span> is the width of the input vector, <span class="math-inline" data-tex="H"></span> is the memory size, and <span class="math-inline" data-tex="O"></span> is the output size.
</p>

<div class="callout-blue">
  <strong>About the numbers on the diagram.</strong> We use the running example of the article: <span class="math-inline" data-tex="B=1,\;E=4,\;H=2,\;O=4"></span>. The shape in letters gives the general rule, and the numerical shape under each tensor shows what this rule looks like in our example.
</div>

<p>
  The two products must end up with the same shape <span class="math-inline" data-tex="[B,H]"></span>, because they are then added elementwise. The bias has shape <span class="math-inline" data-tex="[1,H]"></span> and is automatically broadcast over the rows of the batch. After <span class="math-inline" data-tex="\tanh"></span> the shape does not change.
</p>

<div class="math-display" data-tex="\mathbf h_t=\tanh\!\left(\mathbf x_t\mathbf W_{xh}+\mathbf h_{t-1}\mathbf W_{hh}+\mathbf b_h\right)"></div>

<style>
  .rnn-shape-strip { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; margin:22px 0; }
  .rnn-shape-card { min-width:0; background:#fff; border:1px solid #E4E1D7; border-radius:11px; padding:13px 14px; }
  .rnn-shape-card > span { display:block; font-size:11px; color:#5E5850; font-weight:800; text-transform:uppercase; letter-spacing:.06em; }
  .rnn-shape-card .math-display { margin:8px 0 2px; font-size:14px; }
  .rnn-shape-note { color:#5E5850; font-size:14px; line-height:1.5; }
  @media (max-width:760px) { .rnn-shape-strip { grid-template-columns:1fr; } }
</style>

<div class="stage" id="stageRnnDims" tabindex="0" aria-label="RNN tensor dimensions and concatenation">
  <div class="stage-figure">
    <svg id="rnDims" viewBox="0 0 960 1112" role="img" aria-label="RNN tensor dimensions: two separate multiplications, addition, concatenation, output layer, and time axis">
<style>
  #rnDims text { font-family: Helvetica, Arial, sans-serif; }
  #rnDims .ttl { font-size: 19px; font-weight: 800; fill: #111111; letter-spacing: -0.01em; }
  #rnDims .sub { font-size: 13px; fill: #5E5850; }
  #rnDims .cap { font-size: 13px; font-weight: 700; fill: #5E5850; letter-spacing: .06em; text-transform: uppercase; }
  #rnDims .dim { font-size: 13px; fill: #5E5850; }
  #rnDims .nm  { font-size: 15px; font-weight: 700; }
  #rnDims .op  { font-size: 20px; fill: #5E5850; }
  #rnDims .arw { font-size: 13px; fill: #5E5850; }
  #rnDims .note { font-size: 12.5px; fill: #5E5850; }
  #rnDims .leg { font-size: 13px; }
  #rnDims .split { stroke: #FFFFFF; stroke-width: 2.2; }
  #rnDims .dash { stroke: #8B8175; stroke-width: 1.4; stroke-dasharray: 5 4; }
</style>
<defs>
  <marker id="rnd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
    <path d="M0,0 L10,5 L0,10 Z" fill="#5E5850"></path>
  </marker>
</defs>
<text x="36" y="34" class="ttl">RNN: dimensions of one step and the concatenation trick</text>
<text x="36" y="56" class="sub">Above a matrix: the number of columns, on the left: the number of rows. Under the name: the shape for B=1, E=4, H=2, O=4.</text>
<g transform="translate(0,-92)"><text x="36" y="181" class="cap">One RNN step · two independent contributions of the same shape</text><g data-key="rd-xpath"><rect x="60" y="238" width="88" height="22" rx="0" fill="#73B222"></rect><line x1="82" y1="238" x2="82" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="104" y1="238" x2="104" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="126" y1="238" x2="126" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="104.0" y="228" text-anchor="middle" class="dim">E</text><text x="44" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="82.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#4C7A16;font-weight:700" data-tex="x_{t}"></div></foreignObject><foreignObject x="60.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><text x="169" y="239" text-anchor="middle" class="op">·</text><rect x="194" y="205" width="44" height="88" rx="0" fill="#7B4AB5"></rect><line x1="216" y1="205" x2="216" y2="293" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="227" x2="238" y2="227" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="249" x2="238" y2="249" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="194" y1="271" x2="238" y2="271" stroke="#FFFFFF" stroke-width="1.6"></line><text x="216.0" y="195" text-anchor="middle" class="dim">H</text><text x="178" y="254.0" text-anchor="middle" class="dim">E</text><foreignObject x="190.1" y="278.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{xh}"></div></foreignObject><foreignObject x="172.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[4,2]"></div></foreignObject><text x="270" y="239" text-anchor="middle" class="op">=</text><rect x="302" y="238" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="324" y1="238" x2="324" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="324.0" y="228" text-anchor="middle" class="dim">H</text><text x="286" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="302.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="u_{t}"></div></foreignObject><foreignObject x="280.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="324" y="277" text-anchor="middle" class="note">token contribution</text></g><g data-key="rd-hpath"><rect x="450" y="238" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="472" y1="238" x2="472" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="472.0" y="228" text-anchor="middle" class="dim">H</text><text x="434" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="441.4" y="278.6" width="61" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t-1}"></div></foreignObject><foreignObject x="428.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="510" y="239" text-anchor="middle" class="op">·</text><rect x="542" y="227" width="44" height="44" rx="0" fill="#7B4AB5"></rect><line x1="564" y1="227" x2="564" y2="271" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="542" y1="249" x2="586" y2="249" stroke="#FFFFFF" stroke-width="1.6"></line><text x="564.0" y="217" text-anchor="middle" class="dim">H</text><text x="526" y="254.0" text-anchor="middle" class="dim">H</text><foreignObject x="538.0" y="278.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{hh}"></div></foreignObject><foreignObject x="520.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[2,2]"></div></foreignObject><text x="616" y="239" text-anchor="middle" class="op">=</text><rect x="648" y="238" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="670" y1="238" x2="670" y2="260" stroke="#FFFFFF" stroke-width="1.6"></line><text x="670.0" y="228" text-anchor="middle" class="dim">H</text><text x="632" y="254.0" text-anchor="middle" class="dim">B</text><foreignObject x="648.7" y="278.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="r_{t}"></div></foreignObject><foreignObject x="626.0" y="310" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="670" y="277" text-anchor="middle" class="note">memory contribution</text></g><text x="36" y="367" class="cap">Addition · bias is broadcast over the batch · tanh keeps the shape</text><g data-key="rd-sum"><rect x="60" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="82" y1="405" x2="82" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="82.0" y="395" text-anchor="middle" class="dim">H</text><text x="44" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="60.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="u_{t}"></div></foreignObject><foreignObject x="38.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="126" y="424" text-anchor="middle" class="op">+</text><rect x="158" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="180" y1="405" x2="180" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="180.0" y="395" text-anchor="middle" class="dim">H</text><text x="142" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="158.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="r_{t}"></div></foreignObject><foreignObject x="136.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="224" y="424" text-anchor="middle" class="op">+</text><rect x="256" y="405" width="44" height="22" rx="0" fill="#7B4AB5"></rect><line x1="278" y1="405" x2="278" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="278.0" y="395" text-anchor="middle" class="dim">H</text><text x="240" y="421.0" text-anchor="middle" class="dim">1</text><foreignObject x="256.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{h}"></div></foreignObject><foreignObject x="234.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="322" y="424" text-anchor="middle" class="op">=</text><rect x="354" y="405" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="376" y1="405" x2="376" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="376.0" y="395" text-anchor="middle" class="dim">H</text><text x="338" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="354.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="a_{t}"></div></foreignObject><foreignObject x="332.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><path d="M408 416 L492 416" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="450" y="404" text-anchor="middle" class="arw">tanh</text><rect x="516" y="405" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="538" y1="405" x2="538" y2="427" stroke="#FFFFFF" stroke-width="1.6"></line><text x="538.0" y="395" text-anchor="middle" class="dim">H</text><text x="500" y="421.0" text-anchor="middle" class="dim">B</text><foreignObject x="516.7" y="443.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="494.0" y="475" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="590" y="420" class="note">the shape stays [B,H]</text></g><text x="36" y="518" class="cap">Concatenation · we join the features, we do not add them</text><g data-key="rd-concat"><rect x="60" y="600" width="88" height="22" fill="#73B222"></rect><rect x="148" y="600" width="44" height="22" fill="#1B9BC2"></rect><line x1="82" y1="600" x2="82" y2="622" class="split"></line><line x1="104" y1="600" x2="104" y2="622" class="split"></line><line x1="126" y1="600" x2="126" y2="622" class="split"></line><line x1="148" y1="600" x2="148" y2="622" class="split"></line><line x1="170" y1="600" x2="170" y2="622" class="split"></line><text x="126" y="590" text-anchor="middle" class="dim">E + H</text><text x="44" y="617" text-anchor="middle" class="dim">B</text><foreignObject x="39.6" y="651.6" width="173" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:700" data-tex="c_t"></div></foreignObject><foreignObject x="82" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,6]"></div></foreignObject><text x="104" y="642" text-anchor="middle" class="note" fill="#4C7A16">E</text><text x="170" y="642" text-anchor="middle" class="note" fill="#147B9A">H</text><text x="222" y="619" text-anchor="middle" class="op">·</text><rect x="260" y="545" width="44" height="88" rx="0" fill="#7B4AB5"></rect><line x1="282" y1="545" x2="282" y2="633" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="567" x2="304" y2="567" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="589" x2="304" y2="589" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="611" x2="304" y2="611" stroke="#FFFFFF" stroke-width="1.6"></line><rect x="260" y="633" width="44" height="44" rx="0" fill="#9B6BC7"></rect><line x1="282" y1="633" x2="282" y2="677" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="655" x2="304" y2="655" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="260" y1="633" x2="304" y2="633" stroke="#FFFFFF" stroke-width="3"></line><text x="282" y="535" text-anchor="middle" class="dim">H</text><text x="243" y="616" text-anchor="middle" class="dim">E + H</text><foreignObject x="314.0" y="572.0" width="47" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400" data-tex="W_{xh}"></div></foreignObject><foreignObject x="314.0" y="639.0" width="47" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400" data-tex="W_{hh}"></div></foreignObject><foreignObject x="260.7" y="669.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{c}"></div></foreignObject><foreignObject x="238" y="701" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[6,2]"></div></foreignObject></g><g data-key="rd-fused"><text x="368" y="619" text-anchor="middle" class="op">+</text><rect x="400" y="600" width="44" height="22" rx="0" fill="#7B4AB5"></rect><line x1="422" y1="600" x2="422" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="422.0" y="590" text-anchor="middle" class="dim">H</text><text x="384" y="616.0" text-anchor="middle" class="dim">1</text><foreignObject x="400.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{h}"></div></foreignObject><foreignObject x="378.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="466" y="619" text-anchor="middle" class="op">=</text><rect x="498" y="600" width="44" height="22" rx="0" fill="#C29E08"></rect><line x1="520" y1="600" x2="520" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="520.0" y="590" text-anchor="middle" class="dim">H</text><text x="482" y="616.0" text-anchor="middle" class="dim">B</text><foreignObject x="498.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="a_{t}"></div></foreignObject><foreignObject x="476.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><path d="M552 611 L636 611" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="594" y="599" text-anchor="middle" class="arw">tanh</text><rect x="660" y="600" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="682" y1="600" x2="682" y2="622" stroke="#FFFFFF" stroke-width="1.6"></line><text x="682.0" y="590" text-anchor="middle" class="dim">H</text><text x="644" y="616.0" text-anchor="middle" class="dim">B</text><foreignObject x="660.7" y="651.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="638.0" y="683" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="760" y="605" class="note">one matrix</text><text x="760" y="624" class="note">product instead of</text><text x="760" y="643" class="note">a sum of two products</text></g><text x="36" y="758" class="cap">Output layer · an ordinary linear transformation of the hidden state</text><g data-key="rd-output"><rect x="60" y="810" width="44" height="22" rx="0" fill="#1B9BC2"></rect><line x1="82" y1="810" x2="82" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="82.0" y="800" text-anchor="middle" class="dim">H</text><text x="44" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="60.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#147B9A;font-weight:700" data-tex="h_{t}"></div></foreignObject><foreignObject x="38.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,2]"></div></foreignObject><text x="126" y="829" text-anchor="middle" class="op">·</text><rect x="160" y="799" width="88" height="44" rx="0" fill="#7B4AB5"></rect><line x1="182" y1="799" x2="182" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="204" y1="799" x2="204" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="226" y1="799" x2="226" y2="843" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="160" y1="821" x2="248" y2="821" stroke="#FFFFFF" stroke-width="1.6"></line><text x="204.0" y="789" text-anchor="middle" class="dim">O</text><text x="144" y="826.0" text-anchor="middle" class="dim">H</text><foreignObject x="178.1" y="860.6" width="52" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="W_{hy}"></div></foreignObject><foreignObject x="160.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[2,4]"></div></foreignObject><text x="270" y="829" text-anchor="middle" class="op">+</text><rect x="302" y="810" width="88" height="22" rx="0" fill="#7B4AB5"></rect><line x1="324" y1="810" x2="324" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="346" y1="810" x2="346" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="368" y1="810" x2="368" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="346.0" y="800" text-anchor="middle" class="dim">O</text><text x="286" y="826.0" text-anchor="middle" class="dim">1</text><foreignObject x="324.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#7B4AB5;font-weight:700" data-tex="b_{y}"></div></foreignObject><foreignObject x="302.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><text x="412" y="829" text-anchor="middle" class="op">=</text><rect x="444" y="810" width="88" height="22" rx="0" fill="#C29E08"></rect><line x1="466" y1="810" x2="466" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="488" y1="810" x2="488" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="510" y1="810" x2="510" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="488.0" y="800" text-anchor="middle" class="dim">O</text><text x="428" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="466.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:700" data-tex="z_{t}"></div></foreignObject><foreignObject x="444.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject><path d="M542 821 L626 821" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="584" y="809" text-anchor="middle" class="arw">softmax</text><rect x="650" y="810" width="88" height="22" rx="0" fill="#3576C0"></rect><line x1="672" y1="810" x2="672" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="694" y1="810" x2="694" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="716" y1="810" x2="716" y2="832" stroke="#FFFFFF" stroke-width="1.6"></line><text x="694.0" y="800" text-anchor="middle" class="dim">O</text><text x="634" y="826.0" text-anchor="middle" class="dim">B</text><foreignObject x="672.7" y="860.6" width="43" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:700" data-tex="p_{t}"></div></foreignObject><foreignObject x="650.0" y="892" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[1,4]"></div></foreignObject></g><text x="36" y="968" class="cap">Full sequence · the time axis is kept outside the cell</text><g data-key="rd-seq"><rect x="76" y="1018" width="88" height="66" rx="0" fill="#73B222"></rect><line x1="98" y1="1018" x2="98" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="120" y1="1018" x2="120" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="142" y1="1018" x2="142" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="76" y1="1040" x2="164" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="76" y1="1062" x2="164" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="120" y="1008" text-anchor="middle" class="dim">E</text><text x="58" y="1055" text-anchor="middle" class="dim">T·B</text><text x="120" y="1108" text-anchor="middle" class="nm" fill="#4C7A16">X</text><foreignObject x="76" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,4]"></div></foreignObject><text x="182" y="1037" class="note">t = 1</text><text x="182" y="1059" class="note">t = 2</text><text x="182" y="1081" class="note">t = 3</text><path d="M240 1051 L330 1051" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><text x="285" y="1038" text-anchor="middle" class="arw">RNN over t</text><rect x="366" y="1018" width="44" height="66" rx="0" fill="#1B9BC2"></rect><line x1="388" y1="1018" x2="388" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="366" y1="1040" x2="410" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="366" y1="1062" x2="410" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="388" y="1008" text-anchor="middle" class="dim">H</text><text x="348" y="1055" text-anchor="middle" class="dim">T·B</text><text x="388" y="1108" text-anchor="middle" class="nm" fill="#147B9A">H</text><foreignObject x="344" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,2]"></div></foreignObject><path d="M448 1051 L538 1051" fill="none" stroke="#5E5850" stroke-width="2" marker-end="url(#rnd-arw)"></path><foreignObject x="468.9" y="1017.3" width="48" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_{hy}"></div></foreignObject><rect x="574" y="1018" width="88" height="66" rx="0" fill="#3576C0"></rect><line x1="596" y1="1018" x2="596" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="618" y1="1018" x2="618" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="640" y1="1018" x2="640" y2="1084" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="574" y1="1040" x2="662" y2="1040" stroke="#FFFFFF" stroke-width="1.6"></line><line x1="574" y1="1062" x2="662" y2="1062" stroke="#FFFFFF" stroke-width="1.6"></line><text x="618" y="1008" text-anchor="middle" class="dim">O</text><text x="556" y="1055" text-anchor="middle" class="dim">T·B</text><text x="618" y="1108" text-anchor="middle" class="nm" fill="#3576C0">P</text><foreignObject x="574" y="1116" width="88" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-center svg-math-sm" data-tex="[3,1,4]"></div></foreignObject><text x="708" y="1035" class="note">At each step the cell sees</text><foreignObject x="708.0" y="1035.0" width="194" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12.5px;color:#5E5850;font-weight:400"><span>only the slice <span data-tex="x_t"></span>: <span data-tex="[B,E]"></span>.</span></div></foreignObject><text x="708" y="1075" class="note">The T axis appears when</text><text x="708" y="1095" class="note">we stack all steps back.</text></g><text x="36" y="1186" class="leg"><tspan fill="#73B222">input data</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#1B9BC2">hidden state</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#7B4AB5">parameters</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#C29E08">linear sums</tspan><tspan fill="#5E5850">  ·  </tspan><tspan fill="#3576C0">probabilities</tspan></text></g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="rd-xpath" data-focus="rd-xpath">
      <div class="step-kicker">Step 1 · fixing the axes</div>
      <h4>The input sets E, the memory sets H</h4>
      <div class="math-display" data-tex="\mathbf x_t:[B,E],\qquad \mathbf h_{t-1}:[B,H],\qquad \mathbf W_{xh}:[E,H]"></div>
      <p>One row is one object of the batch. <span class="math-inline" data-tex="\mathbf x_t"></span> has <span class="math-inline" data-tex="E"></span> input numbers per row, and the hidden state has <span class="math-inline" data-tex="H"></span> memory numbers. The matrix <span class="math-inline" data-tex="\mathbf W_{xh}"></span> has to take in the axis <span class="math-inline" data-tex="E"></span> and open the axis <span class="math-inline" data-tex="H"></span>.</p>
    </div>
    <div class="step-panel" data-on="rd-xpath" data-focus="rd-xpath">
      <div class="step-kicker">Step 2 · contribution of the current input</div>
      <h4>Multiplication removes the E axis and leaves H numbers</h4>
      <div class="math-display" data-tex="\underbrace{[B,E]}_{\mathbf x_t}\underbrace{[E,H]}_{\mathbf W_{xh}}\longrightarrow\underbrace{[B,H]}_{\mathbf u_t},\qquad [1,4][4,2]\to[1,2]"></div>
      <p>The inner dimensions <span class="math-inline" data-tex="E"></span> match and disappear. What comes out is <span class="math-inline" data-tex="B"></span> rows of <span class="math-inline" data-tex="H"></span> numbers: the contribution of the current token to the new state.</p>
    </div>
    <div class="step-panel" data-on="rd-hpath" data-focus="rd-hpath">
      <div class="step-kicker">Step 3 · memory contribution</div>
      <h4>Wₕₕ has to be square</h4>
      <div class="math-display" data-tex="\underbrace{[B,H]}_{\mathbf h_{t-1}}\underbrace{[H,H]}_{\mathbf W_{hh}}\longrightarrow\underbrace{[B,H]}_{\mathbf r_t},\qquad [1,2][2,2]\to[1,2]"></div>
      <p>After the transformation the state must again have width <span class="math-inline" data-tex="H"></span>, otherwise it could not be returned to the same cell at the next step. So the recurrent matrix has shape <span class="math-inline" data-tex="[H,H]"></span>.</p>
    </div>
    <div class="step-panel" data-on="rd-xpath rd-hpath rd-sum" data-focus="rd-sum">
      <div class="step-kicker">Step 4 · addition and tanh</div>
      <h4>Only tensors of the same shape can be added</h4>
      <div class="math-display" data-tex="\mathbf a_t=\mathbf u_t+\mathbf r_t+\mathbf b_h:[B,H],\qquad \mathbf h_t=\tanh(\mathbf a_t):[B,H]"></div>
      <p>Both products gave <span class="math-inline" data-tex="[B,H]"></span>. The bias is stored as one row <span class="math-inline" data-tex="[1,H]"></span> and is logically copied for each row of the batch. <span class="math-inline" data-tex="\tanh"></span> is applied elementwise, so it changes the values but not the shape.</p>
    </div>
    <div class="step-panel" data-on="rd-concat" data-focus="rd-concat">
      <div class="step-kicker">Step 5 · concatenation</div>
      <h4>Inputs are joined along the last axis, weights along the rows</h4>
      <div class="math-display" data-tex="\mathbf c_t=[\mathbf x_t\mid\mathbf h_{t-1}]:[B,E+H],\qquad \mathbf W_c=\begin{bmatrix}\mathbf W_{xh}\\\mathbf W_{hh}\end{bmatrix}:[E+H,H]"></div>
      <p>Concatenation does not add numbers. It appends the <span class="math-inline" data-tex="H"></span> memory coordinates to the right of the <span class="math-inline" data-tex="E"></span> input coordinates. So <span class="math-inline" data-tex="[1,4]"></span> and <span class="math-inline" data-tex="[1,2]"></span> become <span class="math-inline" data-tex="[1,6]"></span>. The weight matrices are stacked vertically: <span class="math-inline" data-tex="[4,2]"></span> above <span class="math-inline" data-tex="[2,2]"></span> gives <span class="math-inline" data-tex="[6,2]"></span>.</p>
    </div>
    <div class="step-panel" data-on="rd-concat rd-fused" data-focus="rd-fused">
      <div class="step-kicker">Step 6 · one combined multiplication</div>
      <h4>Block multiplication expands back into a sum of two contributions</h4>
      <div class="math-display" data-tex="[\mathbf x_t\mid\mathbf h_{t-1}]\begin{bmatrix}\mathbf W_{xh}\\\mathbf W_{hh}\end{bmatrix}=\mathbf x_t\mathbf W_{xh}+\mathbf h_{t-1}\mathbf W_{hh}"></div>
      <p>In shapes this is <span class="math-inline" data-tex="[B,E+H][E+H,H]\to[B,H]"></span>, in numbers <span class="math-inline" data-tex="[1,6][6,2]\to[1,2]"></span>. It is the same math, only the two inputs and two matrices are represented as one big input and one big matrix.</p>
      <div class="callout-blue"><strong>A note about libraries.</strong> Concatenation helps you see that the shapes are equivalent. Real implementations may store <span class="math-inline" data-tex="W_{ih}"></span> and <span class="math-inline" data-tex="W_{hh}"></span> separately and combine the computation inside an optimized kernel.</div>
    </div>
    <div class="step-panel" data-on="rd-output" data-focus="rd-output">
      <div class="step-kicker">Step 7 · output layer</div>
      <h4>The recurrence is over: the rest is an ordinary linear layer</h4>
      <div class="math-display" data-tex="\underbrace{[B,H]}_{\mathbf h_t}\underbrace{[H,O]}_{\mathbf W_{hy}}+\underbrace{[1,O]}_{\mathbf b_y}\longrightarrow\underbrace{[B,O]}_{\mathbf z_t}\xrightarrow{softmax}\underbrace{[B,O]}_{\mathbf p_t}"></div>
      <p>The matrix <span class="math-inline" data-tex="\mathbf W_{hy}"></span> turns the memory of width <span class="math-inline" data-tex="H"></span> into <span class="math-inline" data-tex="O"></span> logits. Softmax normalizes each row separately and does not change the shape.</p>
    </div>
    <div class="step-panel" data-on="rd-seq" data-focus="rd-seq">
      <div class="step-kicker">Step 8 · from a step to a sequence</div>
      <h4>The T axis does not take part in a single multiplication, a loop runs over it</h4>
      <div class="math-display" data-tex="\mathbf X:[T,B,E],\qquad \mathbf H:[T,B,H],\qquad \mathbf P:[T,B,O]"></div>
      <p>In the NumPy code of the article the input is stored as <span class="math-inline" data-tex="[T,B,E]"></span>. At step <span class="math-inline" data-tex="t"></span> we take the slice <span class="math-inline" data-tex="\mathbf X[t]:[B,E]"></span> and pass it through the cell, and then the results of all steps are stacked back along the time axis. For <span class="math-inline" data-tex="T=3"></span> we get <span class="math-inline" data-tex="[3,1,4]\to[3,1,2]\to[3,1,4]"></span>.</p>
      <p><strong>The main check:</strong> neighboring dimensions match in a multiplication, all terms of a sum have the same shape, and elementwise functions do not change the shape.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Switch steps with the buttons or the arrow keys. Under each tensor you see its numerical shape for B=1, E=4, H=2, O=4.</p>

### Cheat sheet of shapes for one step

<div class="rnn-shape-strip">
  <div class="rnn-shape-card">
    <span>Two contributions</span>
    <div class="math-display" data-tex="[B,E][E,H]+[B,H][H,H]\to[B,H]"></div>
  </div>
  <div class="rnn-shape-card">
    <span>After concatenation</span>
    <div class="math-display" data-tex="[B,E+H][E+H,H]\to[B,H]"></div>
  </div>
  <div class="rnn-shape-card">
    <span>Output layer</span>
    <div class="math-display" data-tex="[B,H][H,O]+[1,O]\to[B,O]"></div>
  </div>
</div>
<p class="rnn-shape-note">In the first two cards the result is the same: only the way the computation is written changes. Concatenation joins the feature axes but does not change the meaning of the separate weight blocks.</p>

### What a large memory costs

<p>
  Of the three matrices only <code>W<sub>hh</sub></code> is square, and this changes the arithmetic. The other two grow linearly in <code>H</code>, while the memory matrix grows as <code>H²</code>. Move the size of the hidden state and see at what point the recurrent matrix starts to take up almost all the parameters of the cell.
</p>

<div class="math-display" data-tex="\#\text{params} = \underbrace{E H}_{W_{xh}} + \underbrace{H^2}_{W_{hh}} + \underbrace{H O}_{W_{hy}} + \underbrace{H + O}_{b_h,\; b_y}"></div>

<div class="slider-stage" id="stageParams" tabindex="0">
<div class="slider-grid">
<div class="stage-figure">
<svg id="rnParams" viewBox="0 0 680 372" role="img" aria-label="Number of parameters of an RNN cell as a function of the hidden state size">
<text x="36" y="32" class="rn-title">What the parameters are made of</text>
<text x="36" y="54" class="rn-cap">E = 4, O = 4 are fixed</text>
<text x="196" y="106" text-anchor="end" class="rn-tick">Wxh · [E, H]</text>
<rect id="rnBarXh" x="210" y="86" width="10" height="28" rx="5" fill="#E7D48A"></rect>
<text id="rnValXh" x="230" y="106" class="rn-mono">8</text>
<text x="196" y="170" text-anchor="end" class="rn-tick">Whh · [H, H]</text>
<rect id="rnBarHh" x="210" y="150" width="10" height="28" rx="5" fill="#C29E08"></rect>
<text id="rnValHh" x="230" y="170" class="rn-mono">4</text>
<text x="196" y="234" text-anchor="end" class="rn-tick">Why · [H, O]</text>
<rect id="rnBarHy" x="210" y="214" width="10" height="28" rx="5" fill="#E7D48A"></rect>
<text id="rnValHy" x="230" y="234" class="rn-mono">8</text>
<text x="196" y="298" text-anchor="end" class="rn-tick">bh, by</text>
<rect id="rnBarB" x="210" y="278" width="10" height="28" rx="5" fill="#D9D4C8"></rect>
<text id="rnValB" x="230" y="298" class="rn-mono">6</text>
<line x1="210" y1="70" x2="210" y2="318" class="rn-grid"></line>
<text x="36" y="352" font-size="13" fill="#5E5850">bar length: share of the largest value at the current H</text>
</svg>
</div>
<div class="slider-panel">
<label class="range-label" for="rnParamsRange">Memory size H</label>
<input id="rnParamsRange" type="range" min="1" max="32" step="1" value="2">
<div id="rnParamsH" class="live-number">2</div>
<div class="live-caption">length of the hidden state</div>
<div id="rnParamsTotal" class="live-number" style="color:#8C7106">26</div>
<div class="live-caption">total trainable numbers in the cell</div>
<div id="rnParamsShare" class="live-number small" style="color:#8C7106">15%</div>
<div class="live-caption">share of <code>W_hh</code> in this number</div>
</div>
</div>
</div>
<p class="stage-hint">At <code>H = 2</code> from our example the recurrent matrix is hardly noticeable; at <code>H = 32</code> it is already larger than everything else combined.</p>

<div class="callout-blue">
  <strong>Why this matters for long dependencies.</strong> We want to increase <code>H</code> so that more context fits in the memory, but the price grows quadratically, and the product of Jacobians from Part five grows with it. Gated cells later address this trade-off.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> <code>W<sub>hh</sub></code> is square, <code>[H × H]</code>, because at every step the state has to return to a state of the same size; so the whole history is compressed into a fixed <code>H</code> numbers.
</div>

---

## Part 7. Code: from a text sequence to PyTorch, three versions of one RNN

<p>
  Now we put forward and BPTT into code with the same structure we used for logistic regression. Instead of tabular features we have the sequence <code>“cat sits on mat”</code>. The first three tokens are the input, and at every time step the network learns to predict the next one: <code>cat → sits</code>, <code>sits → on</code>, <code>on → mat</code>.
</p>

### Data: string → tokens → vocabulary → one-hot

<p>
  Words are converted into integer identifiers and then into input one-hot vectors. So one object now has the shape <code>(T, V)</code> instead of <code>(P,)</code>: sequence length × vocabulary size.
</p>

### Version 1. NumPy functions: forward and BPTT by hand

<p>
  This version shows all the computations of the article. Forward carries the hidden state from left to right, and <code>backward</code> goes through the stored states in reverse order. The matrix <code>W<sub>hh</sub></code> is the same at all time steps, so its gradient accumulates inside the backward loop.
</p>
<pre><code class="language-python">import numpy as np

# Text sequence: at every time step we predict the next word.
tokens = &quot;cat sits on mat&quot;.split()
vocab = sorted(set(tokens))
to_id = {word: i for i, word in enumerate(vocab)}

x_ids = np.array([to_id[word] for word in tokens[:-1]])   # cat, sits, on
y_ids = np.array([to_id[word] for word in tokens[1:]])    # sits, on, mat

T = len(x_ids)                  # 3 time steps
V = len(vocab)                  # vocabulary size
H = 8                           # hidden state size
X = np.eye(V)[x_ids]            # one-hot, shape (T, V)

rng = np.random.default_rng(7)
Wxh = rng.normal(0, 0.2, (V, H)) # input xᵗ -&gt; hᵗ
Whh = rng.normal(0, 0.2, (H, H)) # memory hᵗ⁻¹ -&gt; hᵗ
Why = rng.normal(0, 0.2, (H, V)) # state hᵗ -&gt; logits
bh = np.zeros(H)
by = np.zeros(V)

def softmax(z):
    z = z - z.max(axis=-1, keepdims=True)
    e = np.exp(z)
    return e / e.sum(axis=-1, keepdims=True)

def forward(X):
    hs = [np.zeros(H)]
    probs = []
    for xt in X:
        ht = np.tanh(xt @ Wxh + hs[-1] @ Whh + bh)
        pt = softmax(ht @ Why + by)
        hs.append(ht)
        probs.append(pt)
    return np.array(hs), np.array(probs)

def cross_entropy(probs, targets):
    return -np.log(probs[np.arange(len(targets)), targets] + 1e-9).mean()

def backward(X, targets, hs, probs):
    # Derivative of softmax + cross-entropy with respect to the logits.
    dlogits = probs.copy()
    dlogits[np.arange(T), targets] -= 1
    dlogits /= T

    dWxh = np.zeros_like(Wxh)
    dWhh = np.zeros_like(Whh)
    dWhy = hs[1:].T @ dlogits
    dbh = np.zeros_like(bh)
    dby = dlogits.sum(axis=0)
    dh_next = np.zeros(H)

    # BPTT: go from the last time step to the first.
    for t in range(T - 1, -1, -1):
        dh = dlogits[t] @ Why.T + dh_next
        dz = dh * (1 - hs[t + 1] ** 2)       # derivative of tanh
        dWxh += np.outer(X[t], dz)
        dWhh += np.outer(hs[t], dz)
        dbh += dz
        dh_next = dz @ Whh.T

    return dWxh, dWhh, dWhy, dbh, dby

lr = 0.2
for epoch in range(1200):
    hs, probs = forward(X)                    # FORWARD
    grads = backward(X, y_ids, hs, probs)    # BACKWARD THROUGH TIME
    for grad in grads:
        np.clip(grad, -1.0, 1.0, out=grad)   # gradient clipping
    Wxh -= lr * grads[0]                     # UPDATE
    Whh -= lr * grads[1]
    Why -= lr * grads[2]
    bh  -= lr * grads[3]
    by  -= lr * grads[4]

hs, probs = forward(X)
predicted = [vocab[i] for i in probs.argmax(axis=1)]
print(predicted)                              # [&#x27;sits&#x27;, &#x27;on&#x27;, &#x27;mat&#x27;]</code></pre>

<div class="callout-blue">
  <strong>Why all the h are stored.</strong> BPTT needs the intermediate states of every time step: the derivative of <code>tanh</code> at step <code>t</code> is computed from <code>h<sup>t</sup></code>, and the recurrent gradient is passed on to <code>h<sup>t−1</sup></code>.
</div>

### Version 2. The same computations inside a NumPy class

<p>
  The math does not change: the parameters become fields of the object, <code>forward</code> returns the states and probabilities, and <code>train_step</code> performs one full cycle forward → loss → BPTT → clipping → update.
</p>
<pre><code class="language-python">class SimpleRNNNumPy:
    def __init__(self, vocab_size, hidden_size, seed=7):
        rng = np.random.default_rng(seed)
        self.V = vocab_size
        self.H = hidden_size
        self.Wxh = rng.normal(0, 0.2, (self.V, self.H))
        self.Whh = rng.normal(0, 0.2, (self.H, self.H))
        self.Why = rng.normal(0, 0.2, (self.H, self.V))
        self.bh = np.zeros(self.H)
        self.by = np.zeros(self.V)

    def forward(self, X):
        hs = [np.zeros(self.H)]
        probs = []
        for xt in X:
            ht = np.tanh(xt @ self.Wxh + hs[-1] @ self.Whh + self.bh)
            pt = softmax(ht @ self.Why + self.by)
            hs.append(ht)
            probs.append(pt)
        return np.array(hs), np.array(probs)

    def train_step(self, X, targets, lr=0.2):
        T = len(targets)
        hs, probs = self.forward(X)

        dlogits = probs.copy()
        dlogits[np.arange(T), targets] -= 1
        dlogits /= T

        dWxh = np.zeros_like(self.Wxh)
        dWhh = np.zeros_like(self.Whh)
        dWhy = hs[1:].T @ dlogits
        dbh = np.zeros_like(self.bh)
        dby = dlogits.sum(axis=0)
        dh_next = np.zeros(self.H)

        for t in range(T - 1, -1, -1):
            dh = dlogits[t] @ self.Why.T + dh_next
            dz = dh * (1 - hs[t + 1] ** 2)
            dWxh += np.outer(X[t], dz)
            dWhh += np.outer(hs[t], dz)
            dbh += dz
            dh_next = dz @ self.Whh.T

        grads = [dWxh, dWhh, dWhy, dbh, dby]
        for grad in grads:
            np.clip(grad, -1.0, 1.0, out=grad)

        self.Wxh -= lr * dWxh
        self.Whh -= lr * dWhh
        self.Why -= lr * dWhy
        self.bh  -= lr * dbh
        self.by  -= lr * dby
        return cross_entropy(probs, targets)

model = SimpleRNNNumPy(vocab_size=V, hidden_size=H)
for epoch in range(1200):
    loss = model.train_step(X, y_ids)

_, probs = model.forward(X)
print([vocab[i] for i in probs.argmax(axis=1)])</code></pre>

### Version 3. PyTorch by subclassing nn.Module

<p>
  In PyTorch the recurrent layer and the output head stay separate objects of the class, <code>Sequential</code> is not used here. <code>nn.RNN</code> builds the same states <code>h¹, …, hᵀ</code>, and <code>loss.backward()</code> automatically runs BPTT over the unrolled computation graph.
</p>
<pre><code class="language-python">import torch
import torch.nn as nn

torch.manual_seed(7)

# The same one-hot input: (batch=1, time=T, vocab=V).
Xt = torch.tensor(X[None, :, :], dtype=torch.float32)
yt = torch.tensor(y_ids[None, :], dtype=torch.long)

class TinyRNN(nn.Module):
    def __init__(self, vocab_size, hidden_size):
        super().__init__()
        self.rnn = nn.RNN(
            input_size=vocab_size,
            hidden_size=hidden_size,
            batch_first=True,
        )
        self.head = nn.Linear(hidden_size, vocab_size)

    def forward(self, x, h0=None):
        states, hT = self.rnn(x, h0)   # states: (B, T, H)
        logits = self.head(states)     # logits: (B, T, V)
        return logits, hT

model = TinyRNN(vocab_size=V, hidden_size=H)
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.05)

for epoch in range(500):
    optimizer.zero_grad()
    logits, hT = model(Xt)             # FORWARD
    loss = loss_fn(
        logits.reshape(-1, V),
        yt.reshape(-1),
    )                                  # LOSS over all time steps
    loss.backward()                    # autograd builds BPTT
    nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    optimizer.step()                   # UPDATE

pred_ids = logits.argmax(dim=-1)[0].tolist()
print([vocab[i] for i in pred_ids])    # [&#x27;sits&#x27;, &#x27;on&#x27;, &#x27;mat&#x27;]</code></pre>

<p>
  All three versions give the same result: after the token <code>“cat”</code> the network outputs <code>“sits”</code>, then <code>“on”</code> and <code>“mat”</code>. The only difference is who implements the derivatives: in NumPy we write the backward loop over time explicitly, while PyTorch stores the graph of operations and computes the gradients through autograd.
</p>

<div class="callout-yellow">
  <strong>This is a teaching example, not a language model.</strong> One short text lets us check the shapes and BPTT, but the model simply memorizes the sequence. Real training needs many sentences, batches, padding/mask, and usually an embedding instead of one-hot.
</div>


### Where this leads next

<p>
  Vanilla RNN is hardly used in production precisely because of the product of Jacobians. LSTM and GRU solve the problem by adding a path along which the state is carried <em>almost without multiplication by a matrix</em>: in LSTM this is the memory cell <code>c<sub>t</sub></code>, updated by addition, and the forget gate decides what to keep. Transformers removed the recursion completely and replaced it with attention. This also brought back the possibility of parallel computation over time.
</p>

<div class="callout-blue">
  <strong>Why study the RNN then.</strong> The hidden state, shared weights, unrolling, the gradient through time, and vanishing carry over to LSTM, GRU, and state-space models unchanged. They are easiest to understand on the simplest cell, which has no gates yet.
</div>

---



## A modification of the RNN: LSTM and controlled memory

<p>
  LSTM adds to the cell a second state vector, the memory <span class="math-inline" data-tex="c_t"></span> of the same length <code>H</code>, and three sigmoid gate layers <span class="math-inline" data-tex="f_t, i_t, o_t"></span>, which receive the same input as the cell: <span class="math-inline" data-tex="x_t"></span> and <span class="math-inline" data-tex="h_{t-1}"></span>. The RNN cell itself stays inside as the candidate for writing <span class="math-inline" data-tex="g_t=\tanh\left(x_tW_{xg}+h_{t-1}W_{hg}+b_g\right)"></span>. The memory changes only elementwise: the forget gate decides what share of each coordinate to keep, the input gate decides how much of the candidate to write, and the output gate chooses what part of the memory to let out.
</p>

<div class="math-display" data-tex="c_t=f_t\odot c_{t-1}+i_t\odot g_t,\qquad h_t=o_t\odot\tanh(c_t)"></div>

<p>
  In the backward pass the first formula gives <span class="math-inline" data-tex="dc_{t-1}=dc_t\odot f_t+\ldots"></span>: along the memory line the gradient is multiplied only by the forget gate values, without <span class="math-inline" data-tex="W_{hh}^{\top}"></span> and without the derivative of <code>tanh</code>. If the network keeps <span class="math-inline" data-tex="f\approx1"></span> in the needed coordinate, the gradient reaches distant time steps. The price is four layers instead of one: four times as many parameters and multiplications per time step.
</p>

<div class="callout-blue">
  <strong>A detailed walkthrough</strong> is in the article <a href="article.html?slug=lstm-from-zero">“LSTM from scratch”</a>. There the cell is built from this RNN one part at a time, the candidate uses exactly these <span class="math-inline" data-tex="W_{xh}, W_{hh}, b_h"></span>, and the forward and backward passes are computed by hand on the same sentence ⟨BOS⟩ you will pass. It also has an experiment in which an RNN and an LSTM learn to remember a token over 50 time steps, and three versions of the code.
</div>

## Part 8. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>RNN as a linear layer with two inputs:</strong> the current token and its own state from the previous step.</li>
  <li><strong>The hidden state</strong> <code>h<sub>t</sub> = tanh(x<sub>t</sub>W<sub>xh</sub> + h<sub>t−1</sub>W<sub>hh</sub> + b<sub>h</sub>)</code> serves as both the output and the memory.</li>
  <li><strong>W<sub>hh</sub> has to be square</strong>, <code>[H, H]</code>: the state returns to a state of the same size, so the whole history is compressed into <code>H</code> numbers.</li>
  <li><strong>The sequence loss</strong> is the sum (or the mean) of ordinary per-step losses; padding has to be masked.</li>
  <li><strong>The gradients with respect to <code>W<sub>hy</sub></code> and <code>b<sub>y</sub></code></strong> are local: there is no recursion through time.</li>
  <li><strong>The gradients with respect to <code>W<sub>xh</sub></code> and <code>W<sub>hh</sub></code> unfold recursively:</strong> a shared parameter receives a contribution from every time step, and the path from a distant time step passes through <code>∂h<sup>t</sup>/∂h<sup>t−1</sup></code>.</li>
  <li><strong>BPTT in practice</strong> comes down to one backward recursion: <code>δ<sub>t</sub> = (1 − h<sub>t</sub><sup>2</sup>) ⊙ (dz<sub>t</sub>W<sub>hy</sub><sup>⊤</sup> + δ<sub>t+1</sub>W<sub>hh</sub><sup>⊤</sup>)</code>.</li>
  <li><strong>Vanishing and explosion</strong> follow from the product of <code>T − k</code> identical Jacobians; the remedies are clipping, truncation, and gated cells.</li>
  <li><strong>Forward remembers all time steps:</strong> the inputs, the states <code>h<sub>0</sub>…h<sub>T</sub></code>, and the predictions. Memory grows linearly in <code>T</code>, and the row of <code>W<sub>xh</sub></code> for a token that was never an input gets a zero gradient.</li>
  <li><strong>A gradient check</strong> by central differences catches a mistake in the derivation: the discrepancy should be of order <code>10<sup>−10</sup></code>.</li>
  <li>The shapes always agree: the gradient with respect to a parameter has the same shape as the parameter. This is the fastest way to check any derivation.</li>
</ol>

<p>
  <strong>Values flow forward through time, gradients flow back through the same states</strong>, and every extra time step adds one more multiplication of the gradient by the same matrix. Clipping, truncation, and gates are needed to keep this multiplication from making the gradient vanish or explode.
</p>

<p class="tiny">
  The numerical values in the article come from explicitly given matrices <code>W<sub>xh</sub>, W<sub>hh</sub>, W<sub>hy</sub></code> and were checked by comparing the analytic gradients with numerical ones (central differences, ε = 10⁻⁶, discrepancy ≈ 10⁻¹⁰); one step with η = 0.5 lowers the loss on the sentence from 1.5192 to 1.3478. Values are rounded to four decimals, in the scenes usually to three.
</p>

<script>
(function () {
  'use strict';
  // Строки формул для сцен. Заполняются до renderProseMath шелла.
  var FWDF = {"fx": "\\begin{gathered}x_t\\in\\mathbb{R}^{1\\times4},\\quad h_t\\in\\mathbb{R}^{1\\times2}\\\\W_{xh}\\in\\mathbb{R}^{4\\times2},\\ W_{hh}\\in\\mathbb{R}^{2\\times2},\\ b_h\\in\\mathbb{R}^{2}\\\\W_{hy}\\in\\mathbb{R}^{2\\times4},\\ b_y\\in\\mathbb{R}^{4}\\end{gathered}", "fa": "a_t=x_tW_{xh}+h_{t-1}W_{hh}+b_h,\\qquad h_0=0\\quad\\Rightarrow\\quad a_t\\in\\mathbb{R}^{1\\times2}", "fh": "h_t=\\tanh(a_t)\\ (\\text{elementwise}),\\qquad \\tanh^{\\prime}(a_t)=1-h_t^{2}", "fz": "z_t=h_tW_{hy}+b_y\\in\\mathbb{R}^{1\\times4}", "fs": "\\hat y_{t,k}=\\dfrac{e^{z_{t,k}}}{\\sum_j e^{z_{t,j}}}", "fl": "\\mathcal L_t=-\\log \\hat y_{t,c_t},\\qquad (c_1,c_2,c_3)=(\\text{you},\\,\\text{will},\\,\\text{pass})", "fL": "\\mathcal L=\\frac{1}{T}\\sum_{t=1}^{T}\\mathcal L_t,\\qquad T=3"};
  var FWDN = {"fx": "X=\\begin{bmatrix}1&0&0&0\\\\0&1&0&0\\\\0&0&1&0\\end{bmatrix}\\begin{matrix}\\leftarrow \\langle\\text{BOS}\\rangle\\\\ \\leftarrow \\text{you}\\\\ \\leftarrow \\text{will}\\end{matrix}", "fw": "W_{xh}=\\begin{bmatrix}0.5&-0.4\\\\0.2&0.9\\\\-0.6&0.3\\\\0.7&0.1\\end{bmatrix},\\quad W_{hh}=\\begin{bmatrix}0.4&-0.2\\\\0.1&0.5\\end{bmatrix},\\quad b_h=\\left(0.1;\\ -0.1\\right)", "fa": "\\begin{gathered}A=\\begin{bmatrix}0.6000&-0.5000\\\\0.4686&0.4615\\\\-0.2820&0.3283\\end{bmatrix}\\\\a_2=\\underbrace{\\left(0.2;\\ 0.9\\right)}_{x_2W_{xh}}+\\underbrace{\\left(0.1686;\\ -0.3385\\right)}_{h_1W_{hh}}+\\left(0.1;\\ -0.1\\right)\\end{gathered}", "fh": "H=\\tanh(A)=\\begin{bmatrix}0.5370&-0.4621\\\\0.4371&0.4313\\\\-0.2748&0.3169\\end{bmatrix}", "fz": "\\begin{gathered}W_{hy}=\\begin{bmatrix}0.3&-0.5&0.8&0.2\\\\-0.7&0.6&0.1&0.4\\end{bmatrix},\\ \\ b_y=\\left(0;\\ 0.1;\\ -0.2;\\ 0\\right)\\\\Z=\\begin{bmatrix}0.4846&-0.4458&0.1834&-0.0774\\\\-0.1708&0.1403&0.1928&0.2599\\\\-0.3043&0.4276&-0.3881&0.0718\\end{bmatrix}\\end{gathered}", "fs": "\\begin{gathered}\\hat Y=\\begin{bmatrix}0.3698&0.1458&0.2736&0.2108\\\\0.1872&0.2555&0.2693&0.2880\\\\0.1833&0.3811&0.1686&0.2670\\end{bmatrix}\\\\\\text{sum of each row}=1\\end{gathered}", "fl": "\\begin{gathered}\\mathcal L_t=\\bigl(-\\log 0.1458;\\ -\\log 0.2693;\\ -\\log 0.2670\\bigr)\\\\=\\left(1.9253;\\ 1.3120;\\ 1.3204\\right)\\end{gathered}", "fL": "\\mathcal L=\\tfrac13\\left(1.9253+1.3120+1.3204\\right)=1.5192"};
  var BWDF = {"bs": "dz_t=\\dfrac{\\partial \\mathcal L}{\\partial z_t}=\\dfrac{\\hat y_t-y_t}{T}", "bf": "dW_{hy}=\\sum_t h_t^{\\top}dz_t,\\quad db_y=\\sum_t dz_t,\\quad dh_t^{\\text{out}}=dz_t\\,W_{hy}^{\\top}", "bh": "dh_t=dh_t^{\\text{out}}+\\delta_{t+1}W_{hh}^{\\top},\\qquad \\delta_{T+1}=0", "bc": "\\delta_t=dh_t\\odot\\left(1-h_t^{2}\\right)", "bw": "dW_{hh}=\\sum_{t}h_{t-1}^{\\top}\\delta_t,\\quad dW_{xh}=\\sum_{t}x_t^{\\top}\\delta_t,\\quad db_h=\\sum_t\\delta_t", "bx": "dx_t=\\delta_t\\,W_{xh}^{\\top},\\qquad dh_0=\\delta_1W_{hh}^{\\top}"};
  var BWDN = {"bz": "dZ=\\frac{\\hat Y-Y}{3}=\\begin{bmatrix}0.1233&-0.2847&0.0912&0.0703\\\\0.0624&0.0852&-0.2436&0.0960\\\\0.0611&0.1270&0.0562&-0.2443\\end{bmatrix}", "bo": "dH^{\\text{out}}=dZ\\,W_{hy}^{\\top}=\\begin{bmatrix}0.2664&-0.2199\\\\-0.1995&0.0215\\\\-0.0491&-0.0587\\end{bmatrix}", "bh": "dH=dH^{\\text{out}}+\\underbrace{\\begin{bmatrix}-0.0655&-0.0206\\\\-0.0076&-0.0309\\\\0&0\\end{bmatrix}}_{\\delta_{t+1}W_{hh}^{\\top}}=\\begin{bmatrix}0.2009&-0.2405\\\\-0.2071&-0.0095\\\\-0.0491&-0.0587\\end{bmatrix}", "bd": "\\begin{gathered}1-H^2=\\begin{bmatrix}0.7116&0.7864\\\\0.8090&0.8140\\\\0.9245&0.8995\\end{bmatrix}\\\\\\Delta=dH\\odot(1-H^2)=\\begin{bmatrix}0.1429&-0.1891\\\\-0.1676&-0.0077\\\\-0.0454&-0.0528\\end{bmatrix}\\end{gathered}", "bw": "\\begin{gathered}dW_{xh}=X^{\\top}\\Delta=\\begin{bmatrix}0.1429&-0.1891\\\\-0.1676&-0.0077\\\\-0.0454&-0.0528\\\\0&0\\end{bmatrix}\\\\dW_{hh}=\\begin{bmatrix}-0.1098&-0.0272\\\\0.0579&-0.0192\\end{bmatrix},\\quad db_h=\\left(-0.0700;\\ -0.2496\\right)\\end{gathered}", "bw2": "\\begin{gathered}dW_{hy}=\\begin{bmatrix}0.0767&-0.1506&-0.0729&0.1468\\\\-0.0107&0.2086&-0.1294&-0.0685\\end{bmatrix}\\\\db_y=\\left(0.2468;\\ -0.0725;\\ -0.0962;\\ -0.0781\\right)\\end{gathered}"};
  function fill(attr, table) {
    document.querySelectorAll('[' + attr + ']').forEach(function (node) {
      var key = node.getAttribute(attr);
      if (table[key]) node.setAttribute('data-tex', table[key]);
    });
  }
  fill('data-fwdf-tex', FWDF);
  fill('data-fwdn-tex', FWDN);
  fill('data-bwdf-tex', BWDF);
  fill('data-bwdn-tex', BWDN);
})();
</script>

<script>
(function () {
  'use strict';

  function initStages() {
    document.querySelectorAll('.stage').forEach(function (stage) {
      if (stage.dataset.ready === '1') return;
      var svg = stage.querySelector('.stage-figure svg');
      var figure = stage.querySelector('.stage-figure');
      var panels = Array.prototype.slice.call(stage.querySelectorAll('.step-panel'));
      var groups = svg ? Array.prototype.slice.call(svg.querySelectorAll('[data-key]')) : [];
      var prev = stage.querySelector('[data-nav="prev"]');
      var next = stage.querySelector('[data-nav="next"]');
      var counter = stage.querySelector('.stage-counter');
      var progress = stage.querySelector('.stage-progress');
      if (!svg || !panels.length || !prev || !next || !counter || !progress) return;

      var cur = 0;
      panels.forEach(function () { progress.appendChild(document.createElement('i')); });
      var ticks = Array.prototype.slice.call(progress.querySelectorAll('i'));

      function render() {
        var panel = panels[cur];
        var on = (panel.getAttribute('data-on') || '').split(/\s+/).filter(Boolean);
        var focus = (panel.getAttribute('data-focus') || '').split(/\s+/).filter(Boolean);

        groups.forEach(function (group) {
          var key = group.getAttribute('data-key');
          var active = on.indexOf(key) !== -1;
          var only = group.hasAttribute('data-only');
          group.classList.toggle('is-hidden', only && !active);
          group.classList.toggle('is-dim', !active && !only);
          group.classList.toggle('is-focus', focus.indexOf(key) !== -1);
        });

        panels.forEach(function (panelNode, index) {
          panelNode.classList.toggle('active', index === cur);
        });
        ticks.forEach(function (tick, index) {
          tick.classList.toggle('done', index <= cur);
        });

        counter.textContent = (cur + 1) + ' of ' + panels.length;
        prev.disabled = cur === 0;
        next.textContent = cur === panels.length - 1 ? 'Restart ↺' : 'Next →';

        requestAnimationFrame(function () {
          if (!figure || figure.scrollWidth <= figure.clientWidth) return;
          var focused = groups.filter(function (group) {
            return focus.indexOf(group.getAttribute('data-key')) !== -1 &&
              !group.classList.contains('is-hidden');
          });
          if (!focused.length) { figure.scrollLeft = 0; return; }
          var wrapRect = figure.getBoundingClientRect();
          var left = Infinity;
          var right = -Infinity;
          focused.forEach(function (group) {
            var rect = group.getBoundingClientRect();
            left = Math.min(left, rect.left - wrapRect.left + figure.scrollLeft);
            right = Math.max(right, rect.right - wrapRect.left + figure.scrollLeft);
          });
          var target = (left + right) / 2 - figure.clientWidth / 2;
          figure.scrollLeft = Math.max(0, Math.min(target, figure.scrollWidth - figure.clientWidth));
        });
      }

      function move(delta) {
        var target = cur + delta;
        if (target < 0) return;
        if (target >= panels.length) target = 0;
        cur = target;
        render();
      }

      prev.addEventListener('click', function () { move(-1); });
      next.addEventListener('click', function () { move(1); });
      stage.addEventListener('keydown', function (event) {
        if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
        if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
      });
      stage.dataset.ready = '1';
      render();
    });
  }

  /* ---------------- сквозной числовой пример ---------------- */

  var Wxh = [[0.5, -0.4], [0.2, 0.9], [-0.6, 0.3], [0.7, 0.1]];
  var Whh = [[0.4, -0.2], [0.1, 0.5]];
  var Why = [[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]];
  var bh = [0.1, -0.1];
  var by = [0, 0.1, -0.2, 0];
  var Xseq = [[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0]];
  var targets = [1, 2, 3];
  var vocab = ['<BOS>', 'you', 'will', 'pass'];
  var TSTEPS = 3;

  function vm(v, M) {
    var cols = M[0].length, out = [], j, i, s;
    for (j = 0; j < cols; j += 1) { s = 0; for (i = 0; i < v.length; i += 1) s += v[i] * M[i][j]; out.push(s); }
    return out;
  }
  function vmT(v, M) {
    return M.map(function (row) { return row.reduce(function (s, x, j) { return s + x * v[j]; }, 0); });
  }
  function addV(a, b) { return a.map(function (x, i) { return x + b[i]; }); }
  function mulV(a, b) { return a.map(function (x, i) { return x * b[i]; }); }
  function outer(a, b) { return a.map(function (x) { return b.map(function (y) { return x * y; }); }); }
  function addM(A, B) { return A.map(function (row, i) { return row.map(function (x, j) { return x + B[i][j]; }); }); }
  function zerosM(n, m) {
    var out = [], i, j, row;
    for (i = 0; i < n; i += 1) { row = []; for (j = 0; j < m; j += 1) row.push(0); out.push(row); }
    return out;
  }
  function softmax(v) {
    var mx = Math.max.apply(null, v);
    var e = v.map(function (x) { return Math.exp(x - mx); });
    var s = e.reduce(function (a, b) { return a + b; }, 0);
    return e.map(function (x) { return x / s; });
  }
  function mm2(A, B) {
    return [
      [A[0][0] * B[0][0] + A[0][1] * B[1][0], A[0][0] * B[0][1] + A[0][1] * B[1][1]],
      [A[1][0] * B[0][0] + A[1][1] * B[1][0], A[1][0] * B[0][1] + A[1][1] * B[1][1]]
    ];
  }
  function spectral2(M) {
    var a = M[0][0], b = M[0][1], c = M[1][0], d = M[1][1];
    var p = a * a + c * c, q = a * b + c * d, r = b * b + d * d;
    var tr = p + r, det = p * r - q * q;
    var disc = Math.max(tr * tr - 4 * det, 0);
    return Math.sqrt((tr + Math.sqrt(disc)) / 2);
  }

  var EX = (function () {
    var hs = [[0, 0]], as = [], zs = [], ps = [], Ls = [], hW = [], xW = [], t;
    for (t = 0; t < TSTEPS; t += 1) {
      var xw = vm(Xseq[t], Wxh);
      var hw = vm(hs[t], Whh);
      var a = addV(addV(xw, hw), bh);
      var h = a.map(Math.tanh);
      var z = addV(vm(h, Why), by);
      var p = softmax(z);
      xW.push(xw); hW.push(hw); as.push(a); hs.push(h); zs.push(z); ps.push(p);
      Ls.push(-Math.log(p[targets[t]]));
    }
    var L = (Ls[0] + Ls[1] + Ls[2]) / TSTEPS;

    var dWhy = zerosM(2, 4), dWhh = zerosM(2, 2), dWxh = zerosM(4, 2);
    var dbh = [0, 0], dby = [0, 0, 0, 0];
    var dz = [], dhOut = [], dhFut = [], dh = [], delta = [], tanhD = [];
    var nextDelta = [0, 0];
    for (t = TSTEPS - 1; t >= 0; t -= 1) {
      var g = ps[t].map(function (v, i) { return (v - (i === targets[t] ? 1 : 0)) / TSTEPS; });
      dz[t] = g;
      dWhy = addM(dWhy, outer(hs[t + 1], g));
      dby = addV(dby, g);
      var own = vmT(g, Why);
      var future = vmT(nextDelta, Whh);
      var dhT = addV(own, future);
      var td = hs[t + 1].map(function (v) { return 1 - v * v; });
      var de = mulV(dhT, td);
      dhOut[t] = own; dhFut[t] = future; dh[t] = dhT; tanhD[t] = td; delta[t] = de;
      dWhh = addM(dWhh, outer(hs[t], de));
      dWxh = addM(dWxh, outer(Xseq[t], de));
      dbh = addV(dbh, de);
      nextDelta = de;
    }

    function jacobian(h) {
      return [
        [(1 - h[0] * h[0]) * Whh[0][0], (1 - h[0] * h[0]) * Whh[1][0]],
        [(1 - h[1] * h[1]) * Whh[0][1], (1 - h[1] * h[1]) * Whh[1][1]]
      ];
    }
    var J3 = jacobian(hs[3]), J2 = jacobian(hs[2]);

    return {
      hs: hs, as: as, zs: zs, ps: ps, Ls: Ls, L: L, xW: xW, hW: hW,
      dz: dz, dhOut: dhOut, dhFut: dhFut, dh: dh, delta: delta, tanhD: tanhD,
      dWhy: dWhy, dWhh: dWhh, dWxh: dWxh, dbh: dbh, dby: dby,
      n3: spectral2(J3), n2: spectral2(J2), nProd: spectral2(mm2(J3, J2))
    };
  }());

  /* ---------------- форматирование ---------------- */

  function fx(value, digits) {
    var s = Number(value).toFixed(digits);
    if (Number(s) === 0) s = Math.abs(Number(s)).toFixed(digits);
    return s;
  }
  function rowTex(v, digits) {
    return '\\left(' + v.map(function (x) { return fx(x, digits); }).join(',\\;') + '\\right)';
  }
  function matTex(M, digits) {
    return '\\begin{pmatrix}' + M.map(function (row) {
      return row.map(function (x) { return fx(x, digits); }).join('&');
    }).join('\\\\') + '\\end{pmatrix}';
  }
  function applyTex(attribute, table) {
    document.querySelectorAll('[' + attribute + ']').forEach(function (node) {
      var key = node.getAttribute(attribute);
      if (Object.prototype.hasOwnProperty.call(table, key)) node.setAttribute('data-tex', table[key]);
    });
  }
  var SUP = { '0': '\u2070', '1': '\u00b9', '2': '\u00b2', '3': '\u00b3', '4': '\u2074', '5': '\u2075', '6': '\u2076', '7': '\u2077', '8': '\u2078', '9': '\u2079', '-': '\u207b' };
  function powerFmt(value) {
    if (value >= 0.01 && value < 10000) {
      return value >= 100 ? String(Math.round(value)) : String(Number(value.toPrecision(3)));
    }
    var parts = value.toExponential(1).split('e');
    var exponent = String(Number(parts[1])).split('').map(function (ch) { return SUP[ch] || ch; }).join('');
    return parts[0] + '\u00b710' + exponent;
  }
  function minus(text) { return String(text).replace(/-/g, '\u2212'); }

  /* ---------------- числовые сцены ---------------- */

  function initForwardNumeric() {
    var table = {
      params: '\\begin{aligned}W_{xh}&=' + matTex(Wxh, 1) + ',\\qquad W_{hh}=' + matTex(Whh, 1) +
        ',\\qquad W_{hy}=' + matTex(Why, 1) + ',\\\\[6pt]b_h&=' + rowTex(bh, 1) +
        ',\\qquad b_y=' + rowTex(by, 1) + ',\\qquad h_0=\\left(0,\\;0\\right),\\qquad T=3.\\end{aligned}',
      a1: '\\begin{aligned}a_1&=x_1W_{xh}+h_0W_{hh}+b_h\\\\&=' + rowTex(EX.xW[0], 1) + '+\\left(0,\\;0\\right)+' +
        rowTex(bh, 1) + '=' + rowTex(EX.as[0], 4) + '.\\end{aligned}',
      h1: 'h_1=\\tanh' + rowTex(EX.as[0], 4) + '=' + rowTex(EX.hs[1], 4) + '.',
      z1: '\\begin{aligned}z_1&=h_1W_{hy}+b_y\\\\&=' + rowTex(EX.hs[1], 4) + matTex(Why, 1) + '+' + rowTex(by, 1) +
        '=' + rowTex(EX.zs[0], 4) + '.\\end{aligned}',
      l1: '\\begin{aligned}\\hat y_1&=\\mathrm{softmax}' + rowTex(EX.zs[0], 4) + '=' + rowTex(EX.ps[0], 4) +
        ',\\\\[4pt]\\mathcal{L}_1&=-\\log ' + fx(EX.ps[0][1], 4) + '=' + fx(EX.Ls[0], 4) + '.\\end{aligned}',
      t2: '\\begin{aligned}a_2&=' + rowTex(EX.xW[1], 1) + '+' + rowTex(EX.hW[1], 4) + '+' + rowTex(bh, 1) +
        '=' + rowTex(EX.as[1], 4) + ',\\\\h_2&=\\tanh a_2=' + rowTex(EX.hs[2], 4) +
        ',\\\\\\hat y_2&=' + rowTex(EX.ps[1], 4) + ',\\qquad \\mathcal{L}_2=' + fx(EX.Ls[1], 4) + '.\\end{aligned}',
      t3: '\\begin{aligned}a_3&=' + rowTex(EX.xW[2], 1) + '+' + rowTex(EX.hW[2], 4) + '+' + rowTex(bh, 1) +
        '=' + rowTex(EX.as[2], 4) + ',\\\\h_3&=\\tanh a_3=' + rowTex(EX.hs[3], 4) +
        ',\\\\\\hat y_3&=' + rowTex(EX.ps[2], 4) + ',\\qquad \\mathcal{L}_3=' + fx(EX.Ls[2], 4) + '.\\end{aligned}',
      total: '\\mathcal{L}=\\frac{\\mathcal{L}_1+\\mathcal{L}_2+\\mathcal{L}_3}{3}=\\frac{' +
        fx(EX.Ls[0], 4) + '+' + fx(EX.Ls[1], 4) + '+' + fx(EX.Ls[2], 4) + '}{3}=' + fx(EX.L, 4) + '.',
      save: '\\begin{aligned}h_1&=' + rowTex(EX.hs[1], 4) + ',\\quad h_2=' + rowTex(EX.hs[2], 4) +
        ',\\quad h_3=' + rowTex(EX.hs[3], 4) + ',\\\\[4pt]\\hat Y&=' + matTex(EX.ps, 4) +
        ',\\qquad X=' + matTex(Xseq, 0) + '.\\end{aligned}'
    };
    applyTex('data-fw-tex', table);
  }

  function initBpttNumeric() {
    var table = {
      start: '\\begin{aligned}\\delta_4&=\\left(0,\\;0\\right),\\\\[4pt]\\frac{\\partial\\mathcal{L}}{\\partial W_{xh}}&=0,\\qquad' +
        '\\frac{\\partial\\mathcal{L}}{\\partial W_{hh}}=0,\\qquad\\frac{\\partial\\mathcal{L}}{\\partial W_{hy}}=0.\\end{aligned}',
      dz3: '\\begin{aligned}dz_3&=\\frac{\\hat y_3-y_3}{T}=\\frac{' + rowTex(EX.ps[2], 4) +
        '-\\left(0,\\;0,\\;0,\\;1\\right)}{3}\\\\[4pt]&=' + rowTex(EX.dz[2], 4) + '.\\end{aligned}',
      dh3: '\\begin{aligned}dh_3&=dz_3W_{hy}^{\\top}+\\delta_4W_{hh}^{\\top}\\\\&=' + rowTex(EX.dhOut[2], 4) +
        '+' + rowTex(EX.dhFut[2], 4) + '=' + rowTex(EX.dh[2], 4) + '.\\end{aligned}',
      d3: '\\begin{aligned}1-h_3^2&=' + rowTex(EX.tanhD[2], 4) + ',\\\\[4pt]\\delta_3&=dh_3\\odot\\left(1-h_3^2\\right)=' +
        rowTex(EX.delta[2], 4) + '.\\end{aligned}',
      t2: '\\begin{aligned}dz_2&=' + rowTex(EX.dz[1], 4) + ',\\\\dh_2&=' + rowTex(EX.dhOut[1], 4) + '+' +
        rowTex(EX.dhFut[1], 4) + '=' + rowTex(EX.dh[1], 4) + ',\\\\\\delta_2&=dh_2\\odot' + rowTex(EX.tanhD[1], 4) +
        '=' + rowTex(EX.delta[1], 4) + '.\\end{aligned}',
      t1: '\\begin{aligned}dz_1&=' + rowTex(EX.dz[0], 4) + ',\\\\dh_1&=' + rowTex(EX.dhOut[0], 4) + '+' +
        rowTex(EX.dhFut[0], 4) + '=' + rowTex(EX.dh[0], 4) + ',\\\\\\delta_1&=dh_1\\odot' + rowTex(EX.tanhD[0], 4) +
        '=' + rowTex(EX.delta[0], 4) + '.\\end{aligned}',
      why: '\\frac{\\partial\\mathcal{L}}{\\partial W_{hy}}=\\sum_{t=1}^{3}h_t^{\\top}dz_t=' + matTex(EX.dWhy, 4) + '.',
      whh: '\\begin{aligned}\\frac{\\partial\\mathcal{L}}{\\partial W_{hh}}&=' + matTex(EX.dWhh, 4) +
        ',\\qquad\\frac{\\partial\\mathcal{L}}{\\partial W_{xh}}=' + matTex(EX.dWxh, 4) +
        ',\\\\[4pt]\\frac{\\partial\\mathcal{L}}{\\partial b_h}&=' + rowTex(EX.dbh, 4) +
        ',\\qquad\\frac{\\partial\\mathcal{L}}{\\partial b_y}=' + rowTex(EX.dby, 4) + '.\\end{aligned}',
      check: '\\begin{aligned}\\left\\|\\frac{\\partial h_3}{\\partial h_2}\\right\\|&=' + fx(EX.n3, 3) +
        ',\\qquad\\left\\|\\frac{\\partial h_2}{\\partial h_1}\\right\\|=' + fx(EX.n2, 3) +
        ',\\\\[4pt]\\left\\|\\frac{\\partial h_3}{\\partial h_1}\\right\\|&=' + fx(EX.nProd, 3) +
        '\\;\\le\\;' + fx(EX.n3, 3) + '\\cdot' + fx(EX.n2, 3) + '.\\end{aligned}'
    };
    applyTex('data-bn-tex', table);
  }

  /* ---------------- интерактив: такт времени ---------------- */

  function initTimeStep() {
    var svg = document.getElementById('rnSeq');
    if (!svg) return;
    var rows = [1, 2, 3].map(function (index) { return svg.querySelector('[data-row="' + index + '"]'); });
    var buttons = Array.prototype.slice.call(document.querySelectorAll('[data-seq-step]'));
    var vecLabel = document.getElementById('rnSeqVec');
    var targetLabel = document.getElementById('rnSeqTarget');
    var current = 1;
    function update() {
      rows.forEach(function (row, index) { if (row) row.style.opacity = index + 1 === current ? '1' : '.16'; });
      buttons.forEach(function (button) {
        var on = Number(button.getAttribute('data-seq-step')) === current;
        button.classList.toggle('active', on);
        button.setAttribute('aria-pressed', on ? 'true' : 'false');
      });
      vecLabel.textContent = '(' + Xseq[current - 1].join(', ') + ')';
      targetLabel.textContent = vocab[targets[current - 1]];
    }
    buttons.forEach(function (button) {
      button.addEventListener('click', function () {
        current = Number(button.getAttribute('data-seq-step'));
        update();
      });
    });
    update();
  }

  /* ---------------- интерактив: tanh ---------------- */

  function initTanh() {
    var range = document.getElementById('rnTanhRange');
    if (!range) return;
    var curve = document.getElementById('rnTanhCurve');
    var deriv = document.getElementById('rnTanhDeriv');
    var guide = document.getElementById('rnTanhGuide');
    var dot = document.getElementById('rnTanhDot');
    var dotD = document.getElementById('rnTanhDotD');
    var aLabel = document.getElementById('rnTanhA');
    var hLabel = document.getElementById('rnTanhH');
    var dLabel = document.getElementById('rnTanhD');
    function sx(a) { return 70 + (a + 3) / 6 * 570; }
    function sy(v) { return 210 - v * 140; }
    var pathTanh = '', pathDeriv = '', i, a;
    for (i = 0; i <= 180; i += 1) {
      a = -3 + 6 * i / 180;
      pathTanh += (i ? ' L' : 'M') + sx(a).toFixed(2) + ' ' + sy(Math.tanh(a)).toFixed(2);
      pathDeriv += (i ? ' L' : 'M') + sx(a).toFixed(2) + ' ' + sy(1 - Math.tanh(a) * Math.tanh(a)).toFixed(2);
    }
    curve.setAttribute('d', pathTanh);
    deriv.setAttribute('d', pathDeriv);
    function update() {
      var value = Number(range.value);
      var h = Math.tanh(value);
      var d = 1 - h * h;
      var x = sx(value);
      dot.setAttribute('cx', x); dot.setAttribute('cy', sy(h));
      dotD.setAttribute('cx', x); dotD.setAttribute('cy', sy(d));
      guide.setAttribute('x1', x); guide.setAttribute('x2', x);
      guide.setAttribute('y1', sy(Math.min(0, h))); guide.setAttribute('y2', sy(d));
      aLabel.textContent = minus(value.toFixed(2));
      hLabel.textContent = minus(h.toFixed(4));
      dLabel.textContent = d.toFixed(4);
    }
    range.addEventListener('input', update);
    update();
  }

  /* ---------------- интерактив: число параметров ---------------- */

  function initParams() {
    var range = document.getElementById('rnParamsRange');
    if (!range) return;
    var E = 4, O = 4;
    var bars = {
      xh: [document.getElementById('rnBarXh'), document.getElementById('rnValXh')],
      hh: [document.getElementById('rnBarHh'), document.getElementById('rnValHh')],
      hy: [document.getElementById('rnBarHy'), document.getElementById('rnValHy')],
      b: [document.getElementById('rnBarB'), document.getElementById('rnValB')]
    };
    function setBar(pair, value, max) {
      var width = Math.max(8, value / max * 400);
      pair[0].setAttribute('width', width.toFixed(1));
      pair[1].setAttribute('x', (210 + width + 12).toFixed(1));
      pair[1].textContent = value;
    }
    function update() {
      var H = Number(range.value);
      var pXh = E * H, pHh = H * H, pHy = H * O, pB = H + O;
      var total = pXh + pHh + pHy + pB;
      var max = Math.max(pXh, pHh, pHy, pB);
      setBar(bars.xh, pXh, max);
      setBar(bars.hh, pHh, max);
      setBar(bars.hy, pHy, max);
      setBar(bars.b, pB, max);
      document.getElementById('rnParamsH').textContent = H;
      document.getElementById('rnParamsTotal').textContent = total;
      document.getElementById('rnParamsShare').textContent = Math.round(pHh / total * 100) + '%';
    }
    range.addEventListener('input', update);
    update();
  }

  /* ---------------- интерактив: кросс-энтропия шага ---------------- */

  function initCrossEntropy() {
    var range = document.getElementById('rnCERange');
    if (!range) return;
    var curve = document.getElementById('rnCECurve');
    var guide = document.getElementById('rnCEGuide');
    var dot = document.getElementById('rnCEDot');
    var pLabel = document.getElementById('rnCEP');
    var stepLabel = document.getElementById('rnCEStep');
    var totalLabel = document.getElementById('rnCETotal');
    function sx(p) { return 75 + p * 560; }
    function sy(loss) { return 360 - Math.min(loss, 4) / 4 * 300; }
    var path = '', i, p;
    for (i = 0; i <= 200; i += 1) {
      p = 0.018 + (1 - 0.018) * i / 200;
      path += (i ? ' L' : 'M') + sx(p).toFixed(2) + ' ' + sy(-Math.log(p)).toFixed(2);
    }
    curve.setAttribute('d', path);
    function update() {
      var value = Number(range.value);
      var loss = -Math.log(value);
      var x = sx(value), y = sy(loss);
      dot.setAttribute('cx', x); dot.setAttribute('cy', y);
      guide.setAttribute('x1', x); guide.setAttribute('x2', x); guide.setAttribute('y2', y);
      pLabel.textContent = value.toFixed(3);
      stepLabel.textContent = loss.toFixed(3);
      totalLabel.textContent = ((loss + EX.Ls[1] + EX.Ls[2]) / 3).toFixed(3);
    }
    range.addEventListener('input', update);
    update();
  }

  /* ---------------- интерактив: затухание и взрыв ---------------- */

  function initDecay() {
    var range = document.getElementById('rnDecayRange');
    if (!range) return;
    var curve = document.getElementById('rnDecayCurve');
    var dot = document.getElementById('rnDecayDot');
    var gLabel = document.getElementById('rnDecayG');
    var mLabel = document.getElementById('rnDecayM');
    var kLabel = document.getElementById('rnDecayK');
    function sx(k) { return 80 + (k - 1) / 19 * 568; }
    function sy(m) {
      var lg = Math.log(m) / Math.LN10;
      if (lg > 3) lg = 3;
      if (lg < -12) lg = -12;
      return 350 - (lg + 12) / 15 * 290;
    }
    function update() {
      var gamma = Number(range.value);
      var path = '', k, m;
      for (k = 1; k <= 20; k += 1) {
        m = Math.pow(gamma, k);
        path += (k === 1 ? 'M' : ' L') + sx(k).toFixed(2) + ' ' + sy(m).toFixed(2);
      }
      curve.setAttribute('d', path);
      var last = Math.pow(gamma, 20);
      dot.setAttribute('cx', sx(20)); dot.setAttribute('cy', sy(last));
      gLabel.textContent = gamma.toFixed(2);
      mLabel.textContent = powerFmt(last);
      if (gamma < 1) {
        kLabel.textContent = Math.ceil(-6 / (Math.log(gamma) / Math.LN10));
      } else if (gamma > 1) {
        kLabel.textContent = 'never';
      } else {
        kLabel.textContent = 'never';
      }
    }
    range.addEventListener('input', update);
    update();
  }

  function boot() {
    initForwardNumeric();
    initBpttNumeric();
    initStages();
    initTimeStep();
    initTanh();
    initParams();
    initCrossEntropy();
    initDecay();
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', boot);
  else boot();
})();
</script>


<script>
(function () {
  'use strict';

  function initLegacyPdfStage(id) {
    var stage = document.getElementById(id);
    if (!stage || stage.dataset.legacyReady === '1') return;
    var steps = Array.prototype.slice.call(stage.querySelectorAll('.step-panel'));
    var prev = stage.querySelector('[data-prev]');
    var next = stage.querySelector('[data-next]');
    var counter = stage.querySelector('.stage-counter');
    var progress = stage.querySelector('.stage-progress');
    var groups = Array.prototype.slice.call(stage.querySelectorAll('svg [data-key]'));
    if (!steps.length || !prev || !next || !counter || !progress) return;

    var ticks = steps.map(function () {
      var tick = document.createElement('i');
      progress.appendChild(tick);
      return tick;
    });
    var cur = 0;

    function render() {
      steps.forEach(function (panel, index) {
        panel.classList.toggle('active', index === cur);
      });
      var visible = (steps[cur].getAttribute('data-show') || '').split(/\s+/).filter(Boolean);
      groups.forEach(function (group) {
        group.setAttribute('opacity', visible.indexOf(group.getAttribute('data-key')) !== -1 ? '1' : '0');
      });
      ticks.forEach(function (tick, index) {
        tick.classList.toggle('done', index <= cur);
      });
      counter.textContent = (cur + 1) + ' of ' + steps.length;
      prev.disabled = cur === 0;
      next.textContent = cur === steps.length - 1 ? 'Restart ↺' : 'Next →';
    }

    prev.addEventListener('click', function () {
      if (cur > 0) { cur -= 1; render(); }
    });
    next.addEventListener('click', function () {
      cur = cur === steps.length - 1 ? 0 : cur + 1;
      render();
    });
    stage.addEventListener('keydown', function (event) {
      if (event.key === 'ArrowRight') {
        event.preventDefault();
        cur = cur === steps.length - 1 ? 0 : cur + 1;
        render();
      }
      if (event.key === 'ArrowLeft') {
        event.preventDefault();
        if (cur > 0) { cur -= 1; render(); }
      }
    });

    stage.dataset.legacyReady = '1';
    render();
  }

  initLegacyPdfStage('stage-pdf');
  initLegacyPdfStage('stage-bptt');
})();
</script>
