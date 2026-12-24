<style>
.prose .notation-ledger{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin:20px 0 24px;max-width:930px}
.prose .worked-grid, .prose .notation-ledger{grid-template-columns:1fr}
.prose .notation-card{background:#fff;border:1px solid #E4E1D7;border-radius:12px;padding:15px 16px}
.prose .notation-card strong{display:block;margin-bottom:7px}
.prose .notation-card p{font-size:14.5px;color:var(--muted);margin:7px 0 0;line-height:1.5}
.prose .notation-card .eq{font-size:14px}
.prose .matrix-wrap{overflow-x:auto;margin:22px 0;max-width:930px}
.prose .matrix-wrap .shape-table{margin:0;min-width:640px}
.prose .matrix-table th, .prose .matrix-table td{padding:5px 7px;font-size:13px;text-align:right;font-family:"Courier New",Courier,monospace}
.prose .matrix-table thead th{background:#F4F8FD;color:#244f81;text-align:right}
.prose .matrix-table tbody th{text-align:left;background:#FAFAF7;color:#111;font-weight:700}
.prose .eq{font-family:"Courier New",Courier,monospace;font-size:15px;line-height:1.75;overflow-x:auto;white-space:normal}
.prose .eq strong{font-family:Helvetica,Arial,sans-serif}
.prose .notation-card p{color:#5E5850}
@media (max-width:760px){.prose .notation-ledger{grid-template-columns:1fr}}
.prose .stage-context{font-size:14px;color:#5E5850}
.prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
.prose .tbl-scroll, .prose .matrix-wrap, .prose .eq { overflow-x: auto; width: 0; min-width: 100%; margin: 18px 0; } .prose .tbl-scroll > table { margin: 0; }
.prose .step-panel { min-width: 0; } .prose .step-panel .math-display, .prose .step-panel .slide-points, .prose .step-panel .worked-example { max-width: 100%; overflow-x: auto; }
.stage-figure table.cm { border-collapse: separate; border-spacing: 0; font-family: Helvetica, Arial, sans-serif; box-shadow: 0 1px 0 rgba(0,0,0,.03); }
  .stage-figure table.cm th, .stage-figure table.cm td { border-left: none !important; border-top: none !important; border-bottom: none !important; border-right: none !important; padding: 3px 9px !important; }
  .stage-figure table.cm tr:first-child th { background: #EAF2FB; color: #244F81; font-weight: 700; border-bottom: 1.5px solid #3576C0 !important; }
  .stage-figure table.cm tr th:first-child { background: #F6F4EE; font-weight: 700; }
  .stage-figure table.cm tr:nth-child(even) td { background: #FBFAF6; }
  .stage-figure table.cm td { border-bottom: 1px solid #EFECE4 !important; }
  .stage-figure table.cm tr.hr th, .stage-figure table.cm tr.hr td { background: #FBE9E8 !important; }
  .stage-figure .sl.blk { background: #F7F5FF; box-shadow: 0 2px 10px rgba(43,47,158,.12); }
  .stage-figure .sl .blk-t { background: #E6E6F7; }
  .stage-figure .sl mark.g { background: #D9F0C2; border-radius: 4px; }
  .stage-figure .sl mark.r { background: #FBD9D7; border-radius: 4px; }
  .stage-figure .sl { font-family: Helvetica, Arial, sans-serif; color: #111; font-size: 16.5px; line-height: 1.32; }
  .stage-figure .sl p { margin: 0 0 8px; }
  .stage-figure .sl ul { margin: 0 0 6px; padding-left: 24px; list-style: none; }
  .stage-figure .sl li { position: relative; margin: 0 0 8px; font-size: 16.5px; }
  .stage-figure .sl li::before { content: ""; position: absolute; left: -19px; top: .42em; width: 9px; height: 9px; border-radius: 50%;
      background: radial-gradient(circle at 35% 35%, #A7ACEF, #2A2F9A 70%); }
  .stage-figure .sl .math-display { margin: 4px 0 10px; font-size: 15.5px; overflow: visible; }
  .stage-figure .sl .math-display .katex { font-size: 1.05em; }
  .stage-figure .sl .math-display .katex-display { margin: 0; }
  .stage-figure .sl .left .katex-display { text-align: left; padding-left: 18px; }
  .stage-figure .sl .left .katex-display > .katex { text-align: left; }
  .stage-figure .sl .math-inline .katex { font-size: 1em; }
  .stage-figure .sl .h { font-weight: 700; font-size: 18px; margin: 0 0 6px; }
  .stage-figure .sl .ttl { font-weight: 700; font-size: 18px; text-align: center; margin: 0 0 8px; }
  .stage-figure .sl .small, .stage-figure .sl .small li { font-size: 14px; }
  .stage-figure .sl .cap { text-align: center; font-size: 15px; margin-top: 10px; }
  .stage-figure .sl.blk { background: #EBEBF7; border-radius: 8px; box-shadow: 3px 4px 6px rgba(0,0,0,.28); padding: 12px 18px 8px; margin: 6px 10px 12px 4px; }
  .stage-figure .sl .blk-t { background: #D6D6F0; color: #2B2F9E; margin: -12px -18px 10px; padding: 7px 18px; border-radius: 8px 8px 0 0; }
  .stage-figure .sl .red, .stage-figure .sl .red .katex { color: #F01010; }
  .stage-figure .sl mark.g { background: #22EE22; padding: 1px 4px; }
  .stage-figure .sl mark.r { background: #FF7A7A; padding: 1px 4px; }
  .stage-figure .sl .story { font-style: italic; font-size: 15px; line-height: 1.45; text-align: justify; }
  .stage-figure table.cm { border-collapse: collapse; margin: 0 auto; font-family: Helvetica, Arial, sans-serif; }
  .stage-figure table.cm th, .stage-figure table.cm td { padding: 1px 7px; text-align: center; border-left: 1px solid #111; line-height: 1.15; }
  .stage-figure table.cm tr:first-child th { border-top: 1px solid #111; border-bottom: 1px solid #111; }
  .stage-figure table.cm tr:last-child th, .stage-figure table.cm tr:last-child td { border-bottom: 1px solid #111; }
  .stage-figure table.cm td:last-child, .stage-figure table.cm th:last-child { border-right: 1px solid #111; }
  .stage-figure table.cm tr.hr th, .stage-figure table.cm tr.hr td { background: #FF8080; }
  .stage-figure table.cases td { padding: 2px 8px; vertical-align: middle; }
  .stage-figure .svg-math { color: #111; }
  .step-panel h4 .katex { font-size: 1em; }
  .stage-figure .katex svg { width: 100%; height: inherit; min-width: 0; display: block; overflow: visible; }

</style>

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
  .prose .math-display { position: relative; }
  .prose .sv-btns button.is-on { border-color: #3576C0; background: rgba(53, 118, 192, .12); font-weight: 700; }
  .prose .tv-words { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 12px; }
  .prose .tv-words button { font: 13px/1.2 Menlo, Consolas, monospace; padding: 4px 8px; border-radius: 6px; border: 1px solid #D8D4C8; background: #FFFFFF; color: #111111; cursor: pointer; }
  .prose .tv-words button.is-on { border-color: #8F7406; background: #F3E8B8; font-weight: 700; }
  .prose .tv-rows { display: grid; gap: 3px; margin-top: 12px; }
  .prose .tv-row { display: grid; grid-template-columns: 128px minmax(0, 1fr) 52px; gap: 8px; align-items: center; font-size: 13px; }
  .prose .tv-row span:first-child { color: #5E5850; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .prose .tv-row b { font-weight: 400; text-align: right; font-variant-numeric: tabular-nums; }
  .prose .tv-row.ok span:first-child { color: #5F9420; font-weight: 700; }
  .prose .tv-bar { height: 16px; border-radius: 4px; background: #F1EEE7; position: relative; overflow: hidden; }
  .prose .tv-bar i { position: absolute; left: 0; top: 0; bottom: 0; background: #3576C0; border-radius: 4px; }
  .prose .tv-row.ok .tv-bar i { background: #73B222; }
  .prose .tv-two { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 18px; margin-top: 10px; }
  @media (max-width: 640px) { .prose .tv-two { grid-template-columns: 1fr; } .prose .tv-row { grid-template-columns: 104px minmax(0, 1fr) 48px; } }
  .prose .tv-two h5 { margin: 0 0 4px; font-size: 13.5px; }
  .prose .tv-sel { width: 100%; max-width: 100%; font-size: 14px; padding: 6px 8px; border-radius: 6px; border: 1px solid #D8D4C8; margin-top: 12px; background: #FFFFFF; color: #111111; }
</style>

<p class="lead">
  Count-based methods get a word vector by counting neighbors and compressing a table. word2vec counts nothing: it declares the vector a trainable parameter of a small network, makes the network guess neighbors in the text, and keeps the parameters. The familiar properties of embeddings (synonyms lie close together, the analogy “king − man + woman”) turn out to be a side effect of this fitting.
</p>

<p>
  This article continues <a href="article.html?slug=word-vectors-count-based">the article about count-based word vectors</a>, where a vector was built from the word × context matrix, PPMI and truncated SVD. Here is the second half of the story, the predictive models: skip-gram and CBOW from start to finish with real numbers, the loss function, the gradient, negative sampling, the geometry of analogies, GloVe, and how training comes back to the same PMI matrix. The last parts move on to vectors of whole texts: contextual models and the embedders that vector search starts with. The code is in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">the Colab notebook</a>.
</p>

<div aria-label="Color key of the article" class="semantic-key">
<span><i style="background:#3576C0"></i>data and structure</span> <span><i style="background:#C29E08"></i>operation and parameter</span> <span><i style="background:#73B222"></i>result</span> <span><i style="background:#C30B0A"></i>error and gradient</span>
</div>

<div class="callout-blue">
<strong>How to use the interactive scenes:</strong> press Next and look only at the bright part of the diagram. The objects stay in place; what changes is what is computed at each step. The arrow keys work when the scene is in focus.
</div>

## Part 1. Labels that nobody labeled

<p>
  The count-based and the predictive approach solve the same problem and rest on the same distributional hypothesis: a word is characterized by the words it occurs among. They differ in what they do next. A count-based method builds a co-occurrence table, weights it and compresses it with a decomposition. word2vec never builds this table. It turns the text into a stream of tiny tasks of the form “here is the center word, guess a neighbor” and trains on them a model whose weights are the word vectors.
</p>

<p>
  The first thing to see: <strong>the training examples come from the text itself</strong>. A window of width <code>m</code> slides over the corpus; the word in the middle of the window is called the <strong>center</strong> word, and the other words in the window are called the <strong>context</strong>. Each window position gives ready-made “input → target” pairs. No manual labeling is needed, so the corpus can be as large as you like: this is the main practical advantage of the method.
</p>

<p>
  Let’s take one sentence and use it throughout the article: <em>the man who passes the sentence should swing the sword</em>. Ten tokens, eight different words, window <code>m = 1</code>.
</p>

<p>Here is how it turns into a dataset, step by step.</p>

<div class="stage" id="stageWn" tabindex="0">
<div class="stage-figure">
<svg aria-label="A sliding window turns text into center-context pairs" id="wn" role="img" viewbox="0 0 960 620">
<style>
    #wn { font-family: Helvetica, Arial, sans-serif; }
    #wn .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #wn .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #wn .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #wn .tok { font-size: 15px; fill: #111111; text-anchor: middle; }
    #wn .lbl { font-size: 16px; fill: #111111; }
    #wn .cap { font-size: 13px; fill: #5E5850; }
    #wn .cape{ font-size: 13px; fill: #5E5850; text-anchor: end; }
    #wn .capm{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #wn .pair{ font-size: 15px; fill: #111111; text-anchor: middle; }
    #wn .row { font-size: 14px; fill: #111111; }
    #wn .win { fill: none; stroke: #3576C0; stroke-width: 2; stroke-dasharray: 6 4; }
    #wn .win2{ fill: none; stroke: #5E5850; stroke-width: 1.6; stroke-dasharray: 3 4; }
    #wn .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="sent">
<text class="cap" x="30" y="26">corpus: 10 tokens, read left to right</text>
<rect class="bx" height="42" rx="7" width="82" x="30" y="48"></rect><text class="tok" x="71" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="120" y="48"></rect><text class="tok" x="161" y="75">man</text>
<rect class="bx" height="42" rx="7" width="82" x="210" y="48"></rect><text class="tok" x="251" y="75">who</text>
<rect class="bx" height="42" rx="7" width="82" x="300" y="48"></rect><text class="tok" x="341" y="75">passes</text>
<rect class="bx" height="42" rx="7" width="82" x="390" y="48"></rect><text class="tok" x="431" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="480" y="48"></rect><text class="tok" x="521" y="75">sentence</text>
<rect class="bx" height="42" rx="7" width="82" x="570" y="48"></rect><text class="tok" x="611" y="75">should</text>
<rect class="bx" height="42" rx="7" width="82" x="660" y="48"></rect><text class="tok" x="701" y="75">swing</text>
<rect class="bx" height="42" rx="7" width="82" x="750" y="48"></rect><text class="tok" x="791" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="840" y="48"></rect><text class="tok" x="881" y="75">sword</text>
</g>
<g data-key="win">
<rect class="win" height="58" rx="9" width="274" x="204" y="40"></rect>
<text class="cape" text-anchor="end" x="922" y="26">window m = 1</text>
</g>
<g data-key="roles">
<rect fill="none" height="48" rx="9" stroke="#73B222" stroke-width="2.6" width="88" x="297" y="45"></rect>
<text class="capm" x="251" y="116">context</text>
<text class="capm" x="341" y="116">center</text>
<text class="capm" x="431" y="116">context</text>
</g>
<g data-key="slide">
<rect class="win2" height="58" rx="9" width="274" x="384" y="40"></rect>
<text class="capm" x="521" y="140">the next window position: center “sentence”</text>
</g>
<g data-key="pairs">
<text class="cap" x="30" y="176">one window position turns into training examples</text>
<rect class="by" height="34" rx="7" width="250" x="30" y="188"></rect>
<text class="pair" x="155" y="210">passes  →  who</text>
<rect class="by" height="34" rx="7" width="250" x="30" y="230"></rect>
<text class="pair" x="155" y="252">passes  →  the</text>
<text class="cap" x="320" y="206">two context words, so two pairs:</text>
<text class="cap" x="320" y="228">the center repeats, the target changes</text>
</g>
<g data-key="vocab">
<text class="lbl" x="30" y="300">vocabulary V = 8:  man · passes · sentence · should · swing · sword · the · who</text>
<text class="cap" x="30" y="324">the word “the” occurs 3 times, the others once each</text>
</g>
<g data-key="table">
<text class="cap" x="30" y="360">the window passes all ten positions and leaves 18 pairs behind</text>
<text class="row" x="40" y="392">1.  the → man</text>
<text class="row" x="40" y="420">2.  man → the</text>
<text class="row" x="40" y="448">3.  man → who</text>
<text class="row" x="40" y="476">4.  who → man</text>
<text class="row" x="40" y="504">5.  who → passes</text>
<text class="row" x="40" y="532">6.  passes → who</text>
<text class="row" x="350" y="392">7.  passes → the</text>
<text class="row" x="350" y="420">8.  the → passes</text>
<text class="row" x="350" y="448">9.  the → sentence</text>
<text class="row" x="350" y="476">10. sentence → the</text>
<text class="row" x="350" y="504">11. sentence → should</text>
<text class="row" x="350" y="532">12. should → sentence</text>
<text class="row" x="660" y="392">13. should → swing</text>
<text class="row" x="660" y="420">14. swing → should</text>
<text class="row" x="660" y="448">15. swing → the</text>
<text class="row" x="660" y="476">16. the → swing</text>
<text class="row" x="660" y="504">17. the → sword</text>
<text class="row" x="660" y="532">18. sword → the</text>
</g>
<g data-key="count">
<rect class="bg" height="52" rx="9" width="890" x="30" y="552"></rect>
<text class="lbl" x="46" y="574">18 training pairs · 8 words in the vocabulary · 0 examples labeled by a human</text>
<text class="cap" x="46" y="594">the word order itself gave the labels, so the corpus can be of any size</text>
</g>
<text class="legend" x="30" y="616">blue: data · yellow: training pair · green: window center and result</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="sent" data-on="sent">
<div class="step-kicker">Step 1 · data</div>
<h4>The whole corpus is one sentence</h4>
<p>Ten tokens in a row. The model has nothing else: no dictionary definitions, no parts of speech, no labels.</p>
</div>
<div class="step-panel" data-focus="win" data-on="sent win">
<div class="step-kicker">Step 2 · window</div>
<h4>A window of width m = 1 lands on the fourth word</h4>
<p>The window covers three tokens: <code>who passes the</code>. Its width is a hyperparameter. A small window captures syntactic similarity, a large one topical similarity.</p>
</div>
<div class="step-panel" data-focus="roles" data-on="sent win roles">
<div class="step-kicker">Step 3 · roles</div>
<h4>One word is the center, the others are context</h4>
<p>The roles are set by the position in the window. At the next window step “the” becomes the center and “passes” moves into the context: every word gets to be both.</p>
</div>
<div class="step-panel" data-focus="pairs" data-on="sent win roles pairs">
<div class="step-kicker">Step 4 · pairs</div>
<h4>A window position turns into training examples</h4>
<p>There are two context words, so there are two pairs. Skip-gram will read this as “input passes, target who” and “input passes, target the”.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · the pair we will compute with until the end of the article</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Center</span>
<div class="math-display worked-math" data-tex="w_t = \text{passes}"></div>
</div>
<div class="worked-cell worked-result">
<span>Context</span>
<div class="math-display worked-math" data-tex="\{\text{who},\ \text{the}\}"></div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> this is the pair that will go through the forward pass, the loss function, the gradient and the update step in parts 2–4.</p>
</div>
</div>
<div class="step-panel" data-focus="slide" data-on="sent win roles pairs slide">
<div class="step-kicker">Step 5 · movement</div>
<h4>The window moves by one token</h4>
<p>The new center is “sentence”, the new context is “the” and “should”. At the edges of the corpus the window is cut off, so the first and the last word give one pair each instead of two.</p>
</div>
<div class="step-panel" data-focus="table" data-on="sent slide vocab table">
<div class="step-kicker">Step 6 · the whole set</div>
<h4>Ten window positions give 18 pairs</h4>
<p>This is the full training set. It is not balanced: the word “the” is on the left in five pairs because it occurs three times. Frequent words automatically get more updates; we will return to this in part 8.</p>
</div>
<div class="step-panel" data-focus="count" data-on="sent vocab table count">
<div class="step-kicker">Step 7 · conclusion</div>
<h4>The labels are free because they are already in the text</h4>
<p>A method that needs no labeled corpus is called self-supervised learning: there is a supervisor, but the neighboring word plays the role of the correct answer. So you can train on everything you managed to download.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  We have looked at one window position. Now let’s look at the movement itself: the window does not pick “interesting” places, it just moves along the line and assigns the roles anew at every step. The word that was the center a moment ago becomes context at the next step, and vice versa.
</p>

<div class="stage" id="stageSw" tabindex="0">
<div class="stage-figure">
<svg aria-label="The window moves over the text: at each position the center and the context swap places" id="sw" role="img" viewbox="0 0 960 400">
<style>
    #sw { font-family: Helvetica, Arial, sans-serif; }
    #sw .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #sw .bz  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #sw .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #sw .tok { font-size: 15px; fill: #111111; text-anchor: middle; }
    #sw .cap { font-size: 13px; fill: #5E5850; }
    #sw .capm{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #sw .cape{ font-size: 13px; fill: #5E5850; text-anchor: end; }
    #sw .grnm{ font-size: 13px; fill: #5E8F1A; text-anchor: middle; }
    #sw .lbl { font-size: 15px; fill: #111111; }
    #sw .win { fill: none; stroke: #3576C0; stroke-width: 2; stroke-dasharray: 6 4; }
    #sw .ctr { fill: none; stroke: #73B222; stroke-width: 2.6; }
    #sw .arc { fill: none; stroke: #5E5850; stroke-width: 1.3; }
    #sw .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="sw-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="sent">
<text class="cap" x="30" y="128">a window of width m = 1 moves over the text from left to right; the center changes at each position</text>
<rect class="bx" height="42" rx="7" width="82" x="30" y="48"></rect>
<text class="tok" x="71" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="120" y="48"></rect>
<text class="tok" x="161" y="75">man</text>
<rect class="bx" height="42" rx="7" width="82" x="210" y="48"></rect>
<text class="tok" x="251" y="75">who</text>
<rect class="bx" height="42" rx="7" width="82" x="300" y="48"></rect>
<text class="tok" x="341" y="75">passes</text>
<rect class="bx" height="42" rx="7" width="82" x="390" y="48"></rect>
<text class="tok" x="431" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="480" y="48"></rect>
<text class="tok" x="521" y="75">sentence</text>
<rect class="bx" height="42" rx="7" width="82" x="570" y="48"></rect>
<text class="tok" x="611" y="75">should</text>
<rect class="bx" height="42" rx="7" width="82" x="660" y="48"></rect>
<text class="tok" x="701" y="75">swing</text>
<rect class="bx" height="42" rx="7" width="82" x="750" y="48"></rect>
<text class="tok" x="791" y="75">the</text>
<rect class="bx" height="42" rx="7" width="82" x="840" y="48"></rect>
<text class="tok" x="881" y="75">sword</text>
</g>
<g data-key="p0" data-only="1">
<rect class="win" height="58" rx="9" width="184" x="24" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="27" y="45"></rect>
<text class="grnm" x="71" y="112">center</text>
<text class="capm" x="161" y="112">context</text>
<path class="arc" d="M 71 44 Q 116 12 161 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">position 1 of 10 · center “the”</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">the  →  man</text>
<text class="cap" x="320" y="216">pairs so far: 1</text>
</g>
<g data-key="p1" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="24" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="117" y="45"></rect>
<text class="grnm" x="161" y="112">center</text>
<text class="capm" x="71" y="112">context</text>
<path class="arc" d="M 161 44 Q 116 12 71 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="251" y="112">context</text>
<path class="arc" d="M 161 44 Q 206 12 251 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">position 2 of 10 · center “man”</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">man  →  the</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">man  →  who</text>
<text class="cap" x="320" y="216">pairs so far: 3</text>
</g>
<g data-key="p2" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="114" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="207" y="45"></rect>
<text class="grnm" x="251" y="112">center</text>
<text class="capm" x="161" y="112">context</text>
<path class="arc" d="M 251 44 Q 206 12 161 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="341" y="112">context</text>
<path class="arc" d="M 251 44 Q 296 12 341 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">position 3 of 10 · center “who”</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">who  →  man</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">who  →  passes</text>
<text class="cap" x="320" y="216">pairs so far: 5</text>
</g>
<g data-key="p3" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="204" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="297" y="45"></rect>
<text class="grnm" x="341" y="112">center</text>
<text class="capm" x="251" y="112">context</text>
<path class="arc" d="M 341 44 Q 296 12 251 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="431" y="112">context</text>
<path class="arc" d="M 341 44 Q 386 12 431 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">position 4 of 10 · center “passes”</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">passes  →  who</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">passes  →  the</text>
<text class="cap" x="320" y="216">pairs so far: 7</text>
</g>
<g data-key="p4" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="294" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="387" y="45"></rect>
<text class="grnm" x="431" y="112">center</text>
<text class="capm" x="341" y="112">context</text>
<path class="arc" d="M 431 44 Q 386 12 341 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="521" y="112">context</text>
<path class="arc" d="M 431 44 Q 476 12 521 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">position 5 of 10 · center “the”</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">the  →  passes</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">the  →  sentence</text>
<text class="cap" x="320" y="216">pairs so far: 9</text>
</g>
<g data-key="p5" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="384" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="477" y="45"></rect>
<text class="grnm" x="521" y="112">center</text>
<text class="capm" x="431" y="112">context</text>
<path class="arc" d="M 521 44 Q 476 12 431 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="611" y="112">context</text>
<path class="arc" d="M 521 44 Q 566 12 611 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">position 6 of 10 · center “sentence”</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">sentence  →  the</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">sentence  →  should</text>
<text class="cap" x="320" y="216">pairs so far: 11</text>
</g>
<g data-key="p6" data-only="1">
<rect class="win" height="58" rx="9" width="274" x="474" y="40"></rect>
<rect class="ctr" height="48" rx="9" width="88" x="567" y="45"></rect>
<text class="grnm" x="611" y="112">center</text>
<text class="capm" x="521" y="112">context</text>
<path class="arc" d="M 611 44 Q 566 12 521 44" marker-end="url(#sw-arw)"></path>
<text class="capm" x="701" y="112">context</text>
<path class="arc" d="M 611 44 Q 656 12 701 44" marker-end="url(#sw-arw)"></path>
<text class="cap" x="30" y="180">position 7 of 10 · center “should”</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="194"></rect>
<text class="lbl" x="46" y="216">should  →  sentence</text>
<rect class="bz" height="34" rx="7" width="250" x="30" y="238"></rect>
<text class="lbl" x="46" y="260">should  →  swing</text>
<text class="cap" x="320" y="216">pairs so far: 13</text>
</g>
<g data-key="edge" data-only="1">
<text class="cap" x="320" y="240">at the very edge the window is cut off, so there is only one pair</text>
</g>
<g data-key="total">
<text class="cap" x="30" y="180">the other three positions (“swing”, “the”, “sword”) give 5 more pairs</text>
<rect class="bg" height="76" rx="9" width="890" x="30" y="196"></rect>
<text class="lbl" x="46" y="224">18 training pairs in total from ten tokens</text>
<text class="cap" x="46" y="250">every word has been both center and context; “the” is the center in five pairs because it occurs three times</text>
</g>
<text class="legend" x="30" y="384">blue: window and tokens · green: center of the current position · yellow: pairs left by this position</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="p0" data-on="sent p0 edge">
<div class="step-kicker">Step 1 · position 1</div>
<h4>the window touches the start of the line</h4>
<p>The first word becomes the center. There is nothing to its left, so the window is cut off and the context is a single word, “man”. The first pair is ready.</p>
</div>
<div class="step-panel" data-focus="p1" data-on="sent p1">
<div class="step-kicker">Step 2 · position 2</div>
<h4>the window moved by one token</h4>
<p>Now the center is “man”, and “the”, which was the center a moment ago, has moved into the context. The window position assigns the roles, and they change at every step.</p>
</div>
<div class="step-panel" data-focus="p2" data-on="sent p2">
<div class="step-kicker">Step 3 · position 3</div>
<h4>a full window gives two pairs</h4>
<p>“who” has a neighbor on the left and a neighbor on the right. From here on it is the same for every word except the two at the ends.</p>
</div>
<div class="step-panel" data-focus="p3" data-on="sent p3">
<div class="step-kicker">Step 4 · position 4</div>
<h4>the position we compute in this article</h4>
<p>The center is “passes”, the context is “who” and “the”. This is the pair that will go through the forward pass, the loss and the gradient in parts 2–4.</p>
</div>
<div class="step-panel" data-focus="p4" data-on="sent p4">
<div class="step-kicker">Step 5 · position 5</div>
<h4>a frequent word becomes the center again</h4>
<p>“the” occurs three times in the corpus, so it becomes the center three times. Because of this its vector gets three times as many updates as the vector of “sword”.</p>
</div>
<div class="step-panel" data-focus="p5" data-on="sent p5">
<div class="step-kicker">Step 6 · position 6</div>
<h4>the context of “sentence”</h4>
<p>“the” on the left, “should” on the right. The pair “sentence → the” appears along with “the → sentence”, which we have already seen: the window produces both sides of every link.</p>
</div>
<div class="step-panel" data-focus="p6" data-on="sent p6">
<div class="step-kicker">Step 7 · position 7</div>
<h4>and so on to the end of the line</h4>
<p>After the seventh position there are 13 pairs. The procedure is completely mechanical.</p>
</div>
<div class="step-panel" data-focus="total" data-on="sent total">
<div class="step-kicker">Step 8 · result</div>
<h4>Ten window positions give eighteen pairs</h4>
<p>This is the whole training set. It came from one line of text, without dictionaries, without labels and without a single human decision. A training set comes out of a corpus of a billion tokens in exactly the same way.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
<strong>Key point of this part:</strong> word2vec does not build a co-occurrence table; it turns the text into a stream of “center → context” pairs, where the word order itself gives the correct answer.
</div>

---

## Part 2. The skip-gram forward pass and the two vectors of a word

<p>
<strong>Skip-gram</strong> solves the task “guess the neighbors from the center word”. Formally it is a classifier over <code>V</code> classes: the input is one word, the output is a probability distribution over the whole vocabulary, and we want the probability of the real neighbor to be high.
</p>

<p>
  The network consists of two matrices and has no nonlinearity until the softmax itself. The first matrix <code>W_in</code> has the shape <code>V × N</code>: row <em>i</em> holds the vector of the <em>i</em>-th word. The second matrix <code>U</code> has exactly the same shape but is used differently.
</p>

<div class="math-display" data-tex="h = x\,W_{in} = v_c, \qquad z_w = u_w^{\top} h, \qquad \hat{y} = \mathrm{softmax}(z)"></div>

<p>
  From here on <span class="math-inline" data-tex="v_c"></span> is the vector of a word in the role of the center (a row of <code>W_in</code>), and <span class="math-inline" data-tex="u_w"></span> is the vector of a word in the role of the context (a row of <code>U</code>). Every word in the vocabulary has both.
</p>

<div class="callout-blue">
<strong>Why a word needs two vectors.</strong> If we keep a single set, the softmax denominator gets the term <span class="math-inline" data-tex="\exp(v_c^{\top} v_c) = \exp(\lVert v_c \rVert^2)"></span>, which grows with the length of the vector and has nothing to balance it: a word almost never stands next to itself, so the model is forced to make <span class="math-inline" data-tex="v_c^{\top} v_c"></span> small, that is, to push all vectors toward zero. With two sets this quantity becomes <span class="math-inline" data-tex="u_c^{\top} v_c"></span>, an ordinary free parameter. After training on our corpus <span class="math-inline" data-tex="\cos(v_{the}, u_{the}) = -0.9751"></span>: the two vectors of the same word point in almost opposite directions, and this is correct, because “the” never occurs next to “the”.
</div>

<p>Let’s go step by step through what happens to the pair <code>passes → who, the</code>.</p>

<div class="stage" id="stageFw" tabindex="0">
<div class="stage-figure">
<svg aria-label="Skip-gram forward pass: one-hot, lookup, logits and softmax" id="fw" role="img" viewbox="0 0 960 660">
<style>
    #fw { font-family: Helvetica, Arial, sans-serif; }
    #fw .cell { fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #fw .cellb{ fill: #F0F6FC; stroke: #3576C0; stroke-width: 1; }
    #fw .celly{ fill: #FFFBEB; stroke: #C29E08; stroke-width: 1; }
    #fw .cellg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1; }
    #fw .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #fw .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #fw .hdr  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #fw .cap  { font-size: 13px; fill: #5E5850; }
    #fw .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #fw .big  { font-size: 15px; fill: #111111; }
    #fw .grn  { font-size: 13px; fill: #5E8F1A; }
    #fw .pick { fill: none; stroke: #73B222; stroke-width: 2.4; }
    #fw .bar  { fill: #3576C0; }
    #fw .edge { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #fw .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="fw-arw" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="wl">
<text class="cap" x="30" y="30">1 · row lookup: multiplying by one-hot adds nothing up, it selects</text>
<text class="hdr" x="88" y="52">word</text>
<text class="wlbl" x="88" y="78">man</text>
<text class="wlbl" x="88" y="104">passes</text>
<text class="wlbl" x="88" y="130">sentence</text>
<text class="wlbl" x="88" y="156">should</text>
<text class="wlbl" x="88" y="182">swing</text>
<text class="wlbl" x="88" y="208">sword</text>
<text class="wlbl" x="88" y="234">the</text>
<text class="wlbl" x="88" y="260">who</text>
</g>
<g data-key="xo">
<text class="hdr" x="114" y="52">x</text>
<rect class="cell" height="26" width="36" x="96" y="60"></rect>
<text class="num" x="114" y="78">0</text>
<rect class="cellb" height="26" width="36" x="96" y="86"></rect>
<text class="num" x="114" y="104">1</text>
<rect class="cell" height="26" width="36" x="96" y="112"></rect>
<text class="num" x="114" y="130">0</text>
<rect class="cell" height="26" width="36" x="96" y="138"></rect>
<text class="num" x="114" y="156">0</text>
<rect class="cell" height="26" width="36" x="96" y="164"></rect>
<text class="num" x="114" y="182">0</text>
<rect class="cell" height="26" width="36" x="96" y="190"></rect>
<text class="num" x="114" y="208">0</text>
<rect class="cell" height="26" width="36" x="96" y="216"></rect>
<text class="num" x="114" y="234">0</text>
<rect class="cell" height="26" width="36" x="96" y="242"></rect>
<text class="num" x="114" y="260">0</text>
</g>
<g data-key="wi">
<text class="hdr" x="229" y="52">W_in  (8 × 3)</text>
<rect class="cell" height="26" width="58" x="142" y="60"></rect>
<text class="num" x="171" y="78">−0.078</text>
<rect class="cell" height="26" width="58" x="200" y="60"></rect>
<text class="num" x="229" y="78">0.018</text>
<rect class="cell" height="26" width="58" x="258" y="60"></rect>
<text class="num" x="287" y="78">0.033</text>
<rect class="cell" height="26" width="58" x="142" y="86"></rect>
<text class="num" x="171" y="104">0.068</text>
<rect class="cell" height="26" width="58" x="200" y="86"></rect>
<text class="num" x="229" y="104">0.170</text>
<rect class="cell" height="26" width="58" x="258" y="86"></rect>
<text class="num" x="287" y="104">−0.109</text>
<rect class="cell" height="26" width="58" x="142" y="112"></rect>
<text class="num" x="171" y="130">−0.158</text>
<rect class="cell" height="26" width="58" x="200" y="112"></rect>
<text class="num" x="229" y="130">−0.081</text>
<rect class="cell" height="26" width="58" x="258" y="112"></rect>
<text class="num" x="287" y="130">−0.151</text>
<rect class="cell" height="26" width="58" x="142" y="138"></rect>
<text class="num" x="171" y="156">0.150</text>
<rect class="cell" height="26" width="58" x="200" y="138"></rect>
<text class="num" x="229" y="156">0.064</text>
<rect class="cell" height="26" width="58" x="258" y="138"></rect>
<text class="num" x="287" y="156">0.145</text>
<rect class="cell" height="26" width="58" x="142" y="164"></rect>
<text class="num" x="171" y="182">−0.097</text>
<rect class="cell" height="26" width="58" x="200" y="164"></rect>
<text class="num" x="229" y="182">−0.055</text>
<rect class="cell" height="26" width="58" x="258" y="164"></rect>
<text class="num" x="287" y="182">0.188</text>
<rect class="cell" height="26" width="58" x="142" y="190"></rect>
<text class="num" x="171" y="208">0.036</text>
<rect class="cell" height="26" width="58" x="200" y="190"></rect>
<text class="num" x="229" y="208">0.071</text>
<rect class="cell" height="26" width="58" x="258" y="190"></rect>
<text class="num" x="287" y="208">0.059</text>
<rect class="cell" height="26" width="58" x="142" y="216"></rect>
<text class="num" x="171" y="234">0.168</text>
<rect class="cell" height="26" width="58" x="200" y="216"></rect>
<text class="num" x="229" y="234">−0.060</text>
<rect class="cell" height="26" width="58" x="258" y="216"></rect>
<text class="num" x="287" y="234">−0.058</text>
<rect class="cell" height="26" width="58" x="142" y="242"></rect>
<text class="num" x="171" y="260">0.098</text>
<rect class="cell" height="26" width="58" x="200" y="242"></rect>
<text class="num" x="229" y="260">0.015</text>
<rect class="cell" height="26" width="58" x="258" y="242"></rect>
<text class="num" x="287" y="260">0.096</text>
<text class="capm" x="229" y="292">row = vector of the center word</text>
</g>
<g data-key="pick" data-only="1">
<rect class="pick" height="30" rx="4" width="224" x="94" y="84"></rect>
<line class="edge" marker-end="url(#fw-arw)" x1="326" x2="418" y1="99" y2="99"></line>
<text class="grn" x="620" y="78">the one is in the second position,</text>
<text class="grn" x="620" y="98">so we take the second row</text>
</g>
<g data-key="hh">
<text class="hdr" x="517" y="78">h  (1 × 3)</text>
<rect class="celly" height="26" width="58" x="430" y="86"></rect>
<text class="num" x="459" y="104">0.068</text>
<rect class="celly" height="26" width="58" x="488" y="86"></rect>
<text class="num" x="517" y="104">0.170</text>
<rect class="celly" height="26" width="58" x="546" y="86"></rect>
<text class="num" x="575" y="104">−0.109</text>
<text class="cap" x="430" y="140">this is the vector of “passes”</text>
</g>
<g data-key="flook">
<foreignobject height="46" width="310" x="620" y="170">
<div class="svg-math svg-math-md" data-tex="h = x\,W_{in} = v_{c}" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="cap" x="620" y="234">nothing is actually added up:</text>
<text class="cap" x="620" y="254">seven terms are multiplied by zero</text>
</g>
<g data-key="ub">
<text class="cap" x="30" y="332">2 · scores: h meets every word in the vocabulary, but now through the other set of vectors</text>
<text class="hdr" x="88" y="352">word</text>
<text class="hdr" x="183" y="352">U  (8 × 3)</text>
<text class="wlbl" x="88" y="378">man</text>
<rect class="cell" height="26" width="58" x="96" y="360"></rect>
<text class="num" x="125" y="378">0.192</text>
<rect class="cell" height="26" width="58" x="154" y="360"></rect>
<text class="num" x="183" y="378">0.176</text>
<rect class="cell" height="26" width="58" x="212" y="360"></rect>
<text class="num" x="241" y="378">0.012</text>
<text class="wlbl" x="88" y="404">passes</text>
<rect class="cell" height="26" width="58" x="96" y="386"></rect>
<text class="num" x="125" y="404">0.070</text>
<rect class="cell" height="26" width="58" x="154" y="386"></rect>
<text class="num" x="183" y="404">0.061</text>
<rect class="cell" height="26" width="58" x="212" y="386"></rect>
<text class="num" x="241" y="404">−0.046</text>
<text class="wlbl" x="88" y="430">sentence</text>
<rect class="cell" height="26" width="58" x="96" y="412"></rect>
<text class="num" x="125" y="430">−0.066</text>
<rect class="cell" height="26" width="58" x="154" y="412"></rect>
<text class="num" x="183" y="430">0.117</text>
<rect class="cell" height="26" width="58" x="212" y="412"></rect>
<text class="num" x="241" y="430">0.083</text>
<text class="wlbl" x="88" y="456">should</text>
<rect class="cell" height="26" width="58" x="96" y="438"></rect>
<text class="num" x="125" y="456">0.014</text>
<rect class="cell" height="26" width="58" x="154" y="438"></rect>
<text class="num" x="183" y="456">0.006</text>
<rect class="cell" height="26" width="58" x="212" y="438"></rect>
<text class="num" x="241" y="456">−0.044</text>
<text class="wlbl" x="88" y="482">swing</text>
<rect class="cell" height="26" width="58" x="96" y="464"></rect>
<text class="num" x="125" y="482">−0.012</text>
<rect class="cell" height="26" width="58" x="154" y="464"></rect>
<text class="num" x="183" y="482">0.067</text>
<rect class="cell" height="26" width="58" x="212" y="464"></rect>
<text class="num" x="241" y="482">0.147</text>
<text class="wlbl" x="88" y="508">sword</text>
<rect class="cell" height="26" width="58" x="96" y="490"></rect>
<text class="num" x="125" y="508">0.013</text>
<rect class="cell" height="26" width="58" x="154" y="490"></rect>
<text class="num" x="183" y="508">0.111</text>
<rect class="cell" height="26" width="58" x="212" y="490"></rect>
<text class="num" x="241" y="508">−0.097</text>
<text class="wlbl" x="88" y="534">the</text>
<rect class="cell" height="26" width="58" x="96" y="516"></rect>
<text class="num" x="125" y="534">0.016</text>
<rect class="cell" height="26" width="58" x="154" y="516"></rect>
<text class="num" x="183" y="534">0.175</text>
<rect class="cell" height="26" width="58" x="212" y="516"></rect>
<text class="num" x="241" y="534">−0.198</text>
<text class="wlbl" x="88" y="560">who</text>
<rect class="cell" height="26" width="58" x="96" y="542"></rect>
<text class="num" x="125" y="560">−0.028</text>
<rect class="cell" height="26" width="58" x="154" y="542"></rect>
<text class="num" x="183" y="560">−0.016</text>
<rect class="cell" height="26" width="58" x="212" y="542"></rect>
<text class="num" x="241" y="560">0.148</text>
<text class="capm" x="183" y="592">row = vector of a word as context</text>
</g>
<g data-key="lg">
<text class="hdr" x="338" y="352">u · h</text>
<rect class="celly" height="26" width="76" x="300" y="360"></rect>
<text class="num" x="338" y="378">0.0417</text>
<rect class="celly" height="26" width="76" x="300" y="386"></rect>
<text class="num" x="338" y="404">0.0201</text>
<rect class="celly" height="26" width="76" x="300" y="412"></rect>
<text class="num" x="338" y="430">0.0064</text>
<rect class="celly" height="26" width="76" x="300" y="438"></rect>
<text class="num" x="338" y="456">0.0068</text>
<rect class="celly" height="26" width="76" x="300" y="464"></rect>
<text class="num" x="338" y="482">−0.0054</text>
<rect class="celly" height="26" width="76" x="300" y="490"></rect>
<text class="num" x="338" y="508">0.0303</text>
<rect class="celly" height="26" width="76" x="300" y="516"></rect>
<text class="num" x="338" y="534">0.0524</text>
<rect class="celly" height="26" width="76" x="300" y="542"></rect>
<text class="num" x="338" y="560">−0.0208</text>
</g>
<g data-key="ex">
<text class="hdr" x="428" y="352">exp</text>
<rect class="cell" height="26" width="76" x="390" y="360"></rect>
<text class="num" x="428" y="378">1.0425</text>
<rect class="cell" height="26" width="76" x="390" y="386"></rect>
<text class="num" x="428" y="404">1.0203</text>
<rect class="cell" height="26" width="76" x="390" y="412"></rect>
<text class="num" x="428" y="430">1.0064</text>
<rect class="cell" height="26" width="76" x="390" y="438"></rect>
<text class="num" x="428" y="456">1.0068</text>
<rect class="cell" height="26" width="76" x="390" y="464"></rect>
<text class="num" x="428" y="482">0.9946</text>
<rect class="cell" height="26" width="76" x="390" y="490"></rect>
<text class="num" x="428" y="508">1.0308</text>
<rect class="cell" height="26" width="76" x="390" y="516"></rect>
<text class="num" x="428" y="534">1.0538</text>
<rect class="cell" height="26" width="76" x="390" y="542"></rect>
<text class="num" x="428" y="560">0.9795</text>
<text class="cap" x="390" y="592">Σ = 8.1347</text>
</g>
<g data-key="fsm">
<foreignobject height="46" width="500" x="420" y="276">
<div class="svg-math svg-math-md" data-tex="P(o \mid c) = \frac{\exp(u_o^{\top} v_c)}{\sum_{w=1}^{V} \exp(u_w^{\top} v_c)}" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="pp">
<text class="hdr" x="518" y="352">p</text>
<text class="cap" x="580" y="352">distribution over the vocabulary</text>
<rect class="cellg" height="26" width="76" x="480" y="360"></rect>
<text class="num" x="518" y="378">0.1282</text>
<rect class="bar" height="12" width="231" x="580" y="367"></rect>
<rect class="cellg" height="26" width="76" x="480" y="386"></rect>
<text class="num" x="518" y="404">0.1254</text>
<rect class="bar" height="12" width="226" x="580" y="393"></rect>
<rect class="cellg" height="26" width="76" x="480" y="412"></rect>
<text class="num" x="518" y="430">0.1237</text>
<rect class="bar" height="12" width="223" x="580" y="419"></rect>
<rect class="cellg" height="26" width="76" x="480" y="438"></rect>
<text class="num" x="518" y="456">0.1238</text>
<rect class="bar" height="12" width="223" x="580" y="445"></rect>
<rect class="cellg" height="26" width="76" x="480" y="464"></rect>
<text class="num" x="518" y="482">0.1223</text>
<rect class="bar" height="12" width="220" x="580" y="471"></rect>
<rect class="cellg" height="26" width="76" x="480" y="490"></rect>
<text class="num" x="518" y="508">0.1267</text>
<rect class="bar" height="12" width="228" x="580" y="497"></rect>
<rect class="cellg" height="26" width="76" x="480" y="516"></rect>
<text class="num" x="518" y="534">0.1295</text>
<rect class="bar" height="12" width="233" x="580" y="523"></rect>
<rect class="cellg" height="26" width="76" x="480" y="542"></rect>
<text class="num" x="518" y="560">0.1204</text>
<rect class="bar" height="12" width="217" x="580" y="549"></rect>
<text class="cap" x="580" y="592">all eight sum to 1.0000</text>
</g>
<g data-key="tgt" data-only="1">
<rect class="pick" height="56" rx="4" width="80" x="478" y="514"></rect>
<text class="grn" x="30" y="622">framed: the real contexts; “the” got 0.1295 (highest of the eight), “who” 0.1204 (lowest)</text>
</g>
<text class="legend" x="30" y="648">white: data · yellow: intermediate result · green: probabilities · frame: what is selected</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="xo" data-on="wl xo wi">
<div class="step-kicker">Step 1 · input</div>
<h4>The input word is a column of seven zeros and a single one</h4>
<p><code>x</code> carries no information about meaning: it is the word’s number written in an inconvenient way. All the information about the word is stored in the matrix <code>W_in</code>.</p>
</div>
<div class="step-panel" data-focus="pick" data-on="wl xo wi pick">
<div class="step-kicker">Step 2 · operation</div>
<h4>Multiplying by one-hot is indexing</h4>
<p>In the product <code>x·W_in</code> seven rows are multiplied by zero and drop out. One row remains, the one where <code>x</code> has a one. In code the operation is written exactly this way: <code>W_in[idx]</code>.</p>
</div>
<div class="step-panel" data-focus="hh" data-on="wl xo wi pick hh flook">
<div class="step-kicker">Step 3 · hidden layer</div>
<h4>The hidden layer equals the word vector</h4>
<p>There is no nonlinearity between the input and <code>h</code>: it is literally a row of the matrix. So “word embedding” and “hidden state of the network” are the same thing here, and training the weights is training the vectors.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · V = 8, N = 3</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Substitute</span>
<div class="math-display worked-math" data-tex="x = (0,1,0,0,0,0,0,0)"></div>
</div>
<div class="worked-cell worked-result">
<span>Get</span>
<div class="math-display worked-math" data-tex="h = v_{passes} = (0.068,\ 0.170,\ -0.109)"></div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> the shapes are <code>(1×8)·(8×3) = (1×3)</code>, but there is no actual arithmetic: it was a table lookup.</p>
</div>
</div>
<div class="step-panel" data-focus="ub" data-on="wl xo wi pick hh flook ub">
<div class="step-kicker">Step 4 · second set</div>
<h4>Every word has a second vector</h4>
<p>The matrix <code>U</code> has the same shape as <code>W_in</code> but is stored separately. The row <code>u_w</code> is used when the word <em>w</em> is tested in the role of context. Why one set is not enough is explained above, before the scene.</p>
</div>
<div class="step-panel" data-focus="lg" data-on="wl xo wi pick hh flook ub lg">
<div class="step-kicker">Step 5 · scores</div>
<h4>Eight dot products</h4>
<p>Each <code>u_w · h</code> is a single number, a score of how well the word <em>w</em> fits the role of a neighbor. Words are linked to each other only through the dot products of their vectors.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · the logit for “the”</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">u_the · h</div>
<div class="math-display worked-trace-math" data-tex="0.016\cdot0.068 + 0.175\cdot0.170 + (-0.198)\cdot(-0.109) = 0.0524"></div>
<div class="worked-trace-note">the largest logit of the eight</div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> all eight logits lie between −0.0208 and 0.0524: the weights were initialized with small numbers, so the scores are almost indistinguishable.</p>
</div>
</div>
<div class="step-panel" data-focus="ex" data-on="wl xo wi pick hh flook ub lg ex fsm">
<div class="step-kicker">Step 6 · normalization</div>
<h4>Exponentiate and divide by the sum</h4>
<p>The exponential makes all the numbers positive, and after division by the sum they add up to one. The denominator runs over the whole vocabulary: because of it we will later have to give up softmax.</p>
</div>
<div class="step-panel" data-focus="pp" data-on="wl xo wi pick hh flook ub lg ex fsm pp">
<div class="step-kicker">Step 7 · distribution</div>
<h4>The model knows nothing yet</h4>
<p>All the probabilities lie in the narrow band 0.1204…0.1295, that is, around 1/8 = 0.125. The bars are almost equal in length; this is what an untrained model looks like.</p>
</div>
<div class="step-panel" data-focus="tgt" data-on="wl xo wi ub lg ex pp tgt">
<div class="step-kicker">Step 8 · what is wrong</div>
<h4>The real context does not stand out</h4>
<p>The correct answers are “who” and “the”. The first got the lowest probability of the eight, the second the highest, and both are accidental. The goal of training is to make these two bars long and the other six short.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  Let’s count the parameters. The matrix <code>W_in</code> has <code>8 × 3 = 24</code> of them, the matrix <code>U</code> has another 24. That is 48 parameters in total, and all of them are word vectors; the model has no “network weights” apart from the embeddings.
</p>

<div class="tbl-scroll"><table class="shape-table">
<tr><th>Object</th><th>Shape</th><th>In our example</th><th>Meaning</th></tr>
<tr><td><code>x</code></td><td>(1, V)</td><td>(1, 8)</td><td>number of the center word</td></tr>
<tr><td><code>W_in</code></td><td>(V, N)</td><td>(8, 3)</td><td>vectors of words as centers</td></tr>
<tr><td><code>h = v_c</code></td><td>(1, N)</td><td>(1, 3)</td><td>vector of the center word</td></tr>
<tr><td><code>U</code></td><td>(V, N)</td><td>(8, 3)</td><td>vectors of words as contexts</td></tr>
<tr><td><code>z</code></td><td>(1, V)</td><td>(1, 8)</td><td>logits, one per vocabulary word</td></tr>
<tr><td><code>ŷ</code></td><td>(1, V)</td><td>(1, 8)</td><td>probabilities, they sum to 1</td></tr>
</table></div>

<div class="callout">
<strong>Key point of this part:</strong> skip-gram is a linear classifier in which both the input and the weights of the last layer are word vectors, and the hidden layer equals the vector of the center word without any transformation.
</div>

---

## Part 3. What exactly is minimized

<p>
  The model outputs a probability. So there is a natural measure of quality: the <strong>likelihood</strong>, the probability the model assigns to everything that actually happened in the corpus. For one pair it is <span class="math-inline" data-tex="P(o \mid c)"></span>, for the whole corpus it is the product over all window positions.
</p>

<div class="math-display" data-tex="L(\theta) = \prod_{t=1}^{T} \ \prod_{-m \le j \le m,\ j \ne 0} P(w_{t+j} \mid w_t;\ \theta)"></div>

<p>
  A product of eighteen numbers below one is inconvenient: on a large corpus it underflows to machine zero, and it cannot be differentiated piece by piece. The logarithm turns the product into a sum, the minus sign turns maximization into minimization, and dividing by the number of pairs makes the value comparable between corpora. The result is the <strong>average negative log-likelihood</strong>.
</p>

<div class="math-display" data-tex="J(\theta) = -\frac{1}{T}\sum_{t=1}^{T} \ \sum_{-m \le j \le m,\ j \ne 0} \log P(w_{t+j} \mid w_t;\ \theta)"></div>

<p>
  Here <span class="math-inline" data-tex="\theta"></span> stands for all the vectors at once, both matrices, <code>2VN</code> numbers. The model has no other parameters.
</p>

<p>Let’s see step by step where this formula comes from and what reference points it has.</p>

<div class="stage" id="stageLs" tabindex="0">
<div class="stage-figure">
<svg aria-label="From likelihood to the average negative logarithm, and the scale of J values" id="ls" role="img" viewbox="0 0 960 520">
<style>
    #ls { font-family: Helvetica, Arial, sans-serif; }
    #ls .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ls .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ls .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ls .cap { font-size: 13px; fill: #5E5850; }
    #ls .lbl { font-size: 14px; fill: #111111; }
    #ls .red { font-size: 13px; fill: #C30B0A; }
    #ls .grn { font-size: 13px; fill: #5E8F1A; }
    #ls .ax  { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #ls .tick{ font-size: 13px; fill: #5E5850; text-anchor: end; }
    #ls .mrk { stroke: #C30B0A; stroke-width: 2; }
    #ls .mrkg{ stroke: #73B222; stroke-width: 2; }
    #ls .lead{ stroke: #5E5850; stroke-width: 1; fill: none; }
    #ls .bad { fill: #FFF2F2; }
    #ls .hdr { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #ls .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="goal">
<text class="cap" x="40" y="42">what we want</text>
<rect class="bx" height="62" rx="8" width="530" x="40" y="56"></rect>
<foreignobject height="42" width="506" x="52" y="66">
<div class="svg-math svg-math-md" data-tex="\max\ P(\text{who} \mid \text{passes}) \cdot P(\text{the} \mid \text{passes})" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="lik">
<rect class="bx" height="62" rx="8" width="530" x="40" y="132"></rect>
<foreignobject height="42" width="506" x="52" y="142">
<div class="svg-math svg-math-sm" data-tex="L(\theta) = \prod_{t=1}^{T}\ \prod_{-m \le j \le m,\ j \ne 0} P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="lg2">
<rect class="by" height="62" rx="8" width="530" x="40" y="208"></rect>
<foreignobject height="42" width="506" x="52" y="218">
<div class="svg-math svg-math-sm" data-tex="\log L(\theta) = \sum_{t}\ \sum_{j \ne 0} \log P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="jform">
<rect class="by" height="62" rx="8" width="530" x="40" y="284"></rect>
<foreignobject height="42" width="506" x="52" y="294">
<div class="svg-math svg-math-sm" data-tex="J(\theta) = -\frac{1}{T}\sum_{t}\ \sum_{j \ne 0} \log P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="nums">
<rect class="bg" height="86" rx="8" width="530" x="40" y="360"></rect>
<foreignobject height="42" width="506" x="52" y="368">
<div class="svg-math svg-math-sm" data-tex="-\log 0.1204 - \log 0.1295 = 2.1169 + 2.0437 = 4.1606" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="lbl" x="52" y="432">that is 2.0803 per pair, almost exactly ln 8</text>
</g>
<g data-key="scale">
<text class="hdr" x="650" y="44">J</text>
<line class="ax" x1="650" x2="650" y1="56" y2="444"></line>
<line class="ax" x1="644" x2="656" y1="440" y2="440"></line>
<line class="ax" x1="644" x2="656" y1="345" y2="345"></line>
<line class="ax" x1="644" x2="656" y1="250" y2="250"></line>
<line class="ax" x1="644" x2="656" y1="155" y2="155"></line>
<line class="ax" x1="644" x2="656" y1="60" y2="60"></line>
<text class="tick" x="638" y="444">0.6</text>
<text class="tick" x="638" y="349">1.0</text>
<text class="tick" x="638" y="254">1.4</text>
<text class="tick" x="638" y="159">1.8</text>
<text class="tick" x="638" y="64">2.2</text>
</g>
<g data-key="marks">
<rect class="bad" height="73" width="60" x="644" y="367"></rect>
<line class="mrk" x1="644" x2="712" y1="89" y2="89"></line>
<text class="red" x="720" y="84">random weights: ln 8 = 2.0794</text>
<text class="cap" x="720" y="104">our pair gave 2.0803</text>
<line class="mrkg" x1="644" x2="712" y1="364" y2="364"></line>
<text class="grn" x="720" y="352">after training: 0.9187</text>
<line class="lead" x1="644" x2="704" y1="367" y2="367"></line>
<line class="lead" x1="704" x2="716" y1="367" y2="392"></line>
<text class="lbl" x="720" y="396">limit: 0.9092</text>
<text class="cap" x="720" y="416">no model can go lower:</text>
<text class="cap" x="720" y="436">the pink zone is closed</text>
</g>
<text class="legend" x="40" y="506">blue: setup · yellow: transformation · green: numbers and the result reached · red: reference point</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="goal" data-on="goal">
<div class="step-kicker">Step 1 · setup</div>
<h4>We want the real neighbors to get a high probability</h4>
<p>Both context words must become likely at the same time, so their probabilities are multiplied. For now this is a wish, not a formula to optimize.</p>
</div>
<div class="step-panel" data-focus="lik" data-on="goal lik">
<div class="step-kicker">Step 2 · the whole corpus</div>
<h4>The likelihood is a product over all windows</h4>
<p>The outer product runs over center positions, the inner one over the words in the window. We have 18 factors, a real corpus has billions.</p>
</div>
<div class="step-panel" data-focus="lg2" data-on="goal lik lg2">
<div class="step-kicker">Step 3 · logarithm</div>
<h4>The product becomes a sum</h4>
<p>The logarithm is monotonic, so the maximum does not move. And the sum does not underflow to zero and splits into independent terms, so it can be optimized one pair at a time.</p>
</div>
<div class="step-panel" data-focus="jform" data-on="goal lik lg2 jform">
<div class="step-kicker">Step 4 · loss function</div>
<h4>Minus and average</h4>
<p>The minus sign turns the task into minimization, and dividing by the number of pairs makes the value independent of the corpus size. The result equals the cross-entropy between the prediction and the one-hot vector of the correct answer.</p>
</div>
<div class="step-panel" data-focus="nums" data-on="goal lik lg2 jform nums">
<div class="step-kicker">Step 5 · numbers</div>
<h4>Computing the loss of our pair</h4>
<p>From part 2: the probability of “who” is 0.1204, the probability of “the” is 0.1295. The logarithms are negative; the minus sign makes them positive.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · the pair passes → who, the</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">who</div>
<div class="math-display worked-trace-math" data-tex="-\log 0.1204 = 2.1169"></div>
<div class="worked-trace-note">slightly worse than random guessing</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name">the</div>
<div class="math-display worked-trace-math" data-tex="-\log 0.1295 = 2.0437"></div>
<div class="worked-trace-note">slightly better than random</div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> a total of 4.1606 for two pairs is 2.0803 per pair, while <code>ln 8 = 2.0794</code>. The model guesses no better than a roll of a fair eight-sided die.</p>
</div>
</div>
<div class="step-panel" data-focus="marks" data-on="nums scale marks">
<div class="step-kicker">Step 6 · reference points</div>
<h4>The J scale has a top and a bottom</h4>
<p>At the top is <code>ln V</code>: this is the loss of a model that knows nothing. At the bottom is the conditional entropy of the true context distribution, 0.9092 for our corpus: even a perfectly trained model cannot predict which of the five neighbors of “the” will turn up. The gap between these two numbers is all there is to learn.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout">
<strong>Key point of this part:</strong> training word2vec minimizes the cross-entropy between the predicted distribution of neighbors and what actually occurs in the text; <code>ln V</code> marks complete ignorance, and the conditional entropy of the corpus is the limit the loss cannot go below.
</div>

---

## Part 4. A gradient that equals “prediction minus truth”

<p>
  The loss of one pair equals <span class="math-inline" data-tex="-\log \hat{y}_o"></span>, where <em>o</em> is the index of the real context word. If we differentiate it with respect to the logits, the exponentials cancel and a short expression remains:
</p>

<div class="math-display" data-tex="\frac{\partial J}{\partial z} = \hat{y} - y"></div>

<p>
  The rest follows mechanically. The logit is <span class="math-inline" data-tex="z_w = u_w^{\top} h"></span>, so
</p>

<div class="math-display" data-tex="\frac{\partial J}{\partial u_w} = e_w\, h, \qquad \frac{\partial J}{\partial h} = \sum_{w=1}^{V} e_w\, u_w = U^{\top} e"></div>

<p>
  When there are several context words, the losses add up, and so do the errors: <span class="math-inline" data-tex="e = \sum_{c} (\hat{y} - y_c)"></span>. This is the sum we will substitute.
</p>

<p>Let’s see step by step how the signal reaches the weights.</p>

<div class="stage" id="stageBp" tabindex="0">
<div class="stage-figure">
<svg aria-label="Skip-gram backward pass: error, outer product and update step" id="bp" role="img" viewbox="0 0 960 600">
<style>
    #bp { font-family: Helvetica, Arial, sans-serif; }
    #bp .cell { fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #bp .cellg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1; }
    #bp .cellr{ fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1; }
    #bp .celly{ fill: #FFFBEB; stroke: #C29E08; stroke-width: 1; }
    #bp .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #bp .neg  { font-size: 13px; fill: #C30B0A; text-anchor: middle; }
    #bp .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #bp .hdr  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #bp .cap  { font-size: 13px; fill: #5E5850; }
    #bp .lbl  { font-size: 14px; fill: #111111; }
    #bp .red  { font-size: 13px; fill: #C30B0A; }
    #bp .bg   { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #bp .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="wl">
<text class="cap" x="30" y="34">backward pass: the same map read right to left, from the prediction to the weights</text>
<text class="wlbl" x="76" y="122">man</text>
<text class="wlbl" x="76" y="148">passes</text>
<text class="wlbl" x="76" y="174">sentence</text>
<text class="wlbl" x="76" y="200">should</text>
<text class="wlbl" x="76" y="226">swing</text>
<text class="wlbl" x="76" y="252">sword</text>
<text class="wlbl" x="76" y="278">the</text>
<text class="wlbl" x="76" y="304">who</text>
</g>
<g data-key="pv">
<text class="hdr" x="115" y="96">ŷ</text>
<rect class="cell" height="26" width="62" x="84" y="104"></rect>
<text class="num" x="115" y="122">0.1282</text>
<rect class="cell" height="26" width="62" x="84" y="130"></rect>
<text class="num" x="115" y="148">0.1254</text>
<rect class="cell" height="26" width="62" x="84" y="156"></rect>
<text class="num" x="115" y="174">0.1237</text>
<rect class="cell" height="26" width="62" x="84" y="182"></rect>
<text class="num" x="115" y="200">0.1238</text>
<rect class="cell" height="26" width="62" x="84" y="208"></rect>
<text class="num" x="115" y="226">0.1223</text>
<rect class="cell" height="26" width="62" x="84" y="234"></rect>
<text class="num" x="115" y="252">0.1267</text>
<rect class="cell" height="26" width="62" x="84" y="260"></rect>
<text class="num" x="115" y="278">0.1295</text>
<rect class="cell" height="26" width="62" x="84" y="286"></rect>
<text class="num" x="115" y="304">0.1204</text>
</g>
<g data-key="ywho">
<text class="hdr" x="176" y="96">y(who)</text>
<rect class="cell" height="26" width="48" x="152" y="104"></rect>
<text class="num" x="176" y="122">0</text>
<rect class="cell" height="26" width="48" x="152" y="130"></rect>
<text class="num" x="176" y="148">0</text>
<rect class="cell" height="26" width="48" x="152" y="156"></rect>
<text class="num" x="176" y="174">0</text>
<rect class="cell" height="26" width="48" x="152" y="182"></rect>
<text class="num" x="176" y="200">0</text>
<rect class="cell" height="26" width="48" x="152" y="208"></rect>
<text class="num" x="176" y="226">0</text>
<rect class="cell" height="26" width="48" x="152" y="234"></rect>
<text class="num" x="176" y="252">0</text>
<rect class="cell" height="26" width="48" x="152" y="260"></rect>
<text class="num" x="176" y="278">0</text>
<rect class="cellg" height="26" width="48" x="152" y="286"></rect>
<text class="num" x="176" y="304">1</text>
</g>
<g data-key="ewho">
<text class="hdr" x="244" y="96">ŷ − y</text>
<rect class="cell" height="26" width="72" x="208" y="104"></rect>
<text class="num" x="244" y="122">0.1282</text>
<rect class="cell" height="26" width="72" x="208" y="130"></rect>
<text class="num" x="244" y="148">0.1254</text>
<rect class="cell" height="26" width="72" x="208" y="156"></rect>
<text class="num" x="244" y="174">0.1237</text>
<rect class="cell" height="26" width="72" x="208" y="182"></rect>
<text class="num" x="244" y="200">0.1238</text>
<rect class="cell" height="26" width="72" x="208" y="208"></rect>
<text class="num" x="244" y="226">0.1223</text>
<rect class="cell" height="26" width="72" x="208" y="234"></rect>
<text class="num" x="244" y="252">0.1267</text>
<rect class="cell" height="26" width="72" x="208" y="260"></rect>
<text class="num" x="244" y="278">0.1295</text>
<rect class="cellr" height="26" width="72" x="208" y="286"></rect>
<text class="neg" x="244" y="304">−0.8796</text>
</g>
<g data-key="ythe">
<text class="hdr" x="312" y="96">y(the)</text>
<rect class="cell" height="26" width="48" x="288" y="104"></rect>
<text class="num" x="312" y="122">0</text>
<rect class="cell" height="26" width="48" x="288" y="130"></rect>
<text class="num" x="312" y="148">0</text>
<rect class="cell" height="26" width="48" x="288" y="156"></rect>
<text class="num" x="312" y="174">0</text>
<rect class="cell" height="26" width="48" x="288" y="182"></rect>
<text class="num" x="312" y="200">0</text>
<rect class="cell" height="26" width="48" x="288" y="208"></rect>
<text class="num" x="312" y="226">0</text>
<rect class="cell" height="26" width="48" x="288" y="234"></rect>
<text class="num" x="312" y="252">0</text>
<rect class="cellg" height="26" width="48" x="288" y="260"></rect>
<text class="num" x="312" y="278">1</text>
<rect class="cell" height="26" width="48" x="288" y="286"></rect>
<text class="num" x="312" y="304">0</text>
</g>
<g data-key="ethe">
<text class="hdr" x="380" y="96">ŷ − y</text>
<rect class="cell" height="26" width="72" x="344" y="104"></rect>
<text class="num" x="380" y="122">0.1282</text>
<rect class="cell" height="26" width="72" x="344" y="130"></rect>
<text class="num" x="380" y="148">0.1254</text>
<rect class="cell" height="26" width="72" x="344" y="156"></rect>
<text class="num" x="380" y="174">0.1237</text>
<rect class="cell" height="26" width="72" x="344" y="182"></rect>
<text class="num" x="380" y="200">0.1238</text>
<rect class="cell" height="26" width="72" x="344" y="208"></rect>
<text class="num" x="380" y="226">0.1223</text>
<rect class="cell" height="26" width="72" x="344" y="234"></rect>
<text class="num" x="380" y="252">0.1267</text>
<rect class="cellr" height="26" width="72" x="344" y="260"></rect>
<text class="neg" x="380" y="278">−0.8705</text>
<rect class="cell" height="26" width="72" x="344" y="286"></rect>
<text class="num" x="380" y="304">0.1204</text>
</g>
<g data-key="esum">
<text class="hdr" x="466" y="96">Σ e</text>
<rect class="cell" height="26" width="76" x="428" y="104"></rect>
<text class="num" x="466" y="122">0.2563</text>
<rect class="cell" height="26" width="76" x="428" y="130"></rect>
<text class="num" x="466" y="148">0.2509</text>
<rect class="cell" height="26" width="76" x="428" y="156"></rect>
<text class="num" x="466" y="174">0.2474</text>
<rect class="cell" height="26" width="76" x="428" y="182"></rect>
<text class="num" x="466" y="200">0.2475</text>
<rect class="cell" height="26" width="76" x="428" y="208"></rect>
<text class="num" x="466" y="226">0.2445</text>
<rect class="cell" height="26" width="76" x="428" y="234"></rect>
<text class="num" x="466" y="252">0.2534</text>
<rect class="cellr" height="26" width="76" x="428" y="260"></rect>
<text class="neg" x="466" y="278">−0.7409</text>
<rect class="cellr" height="26" width="76" x="428" y="286"></rect>
<text class="neg" x="466" y="304">−0.7592</text>
</g>
<g data-key="hrow">
<text class="hdr" x="653" y="52">h  (1 × 3)</text>
<rect class="celly" height="26" width="62" x="560" y="60"></rect>
<text class="num" x="591" y="78">0.068</text>
<rect class="celly" height="26" width="62" x="622" y="60"></rect>
<text class="num" x="653" y="78">0.170</text>
<rect class="celly" height="26" width="62" x="684" y="60"></rect>
<text class="num" x="715" y="78">−0.109</text>
</g>
<g data-key="gu">
<text class="hdr" x="653" y="96">grad U = Σe ⊗ h   (8 × 3)</text>
<rect class="cell" height="26" width="62" x="560" y="104"></rect>
<text class="num" x="591" y="122">0.0174</text>
<rect class="cell" height="26" width="62" x="622" y="104"></rect>
<text class="num" x="653" y="122">0.0436</text>
<rect class="cellr" height="26" width="62" x="684" y="104"></rect>
<text class="neg" x="715" y="122">−0.0279</text>
<rect class="cell" height="26" width="62" x="560" y="130"></rect>
<text class="num" x="591" y="148">0.0171</text>
<rect class="cell" height="26" width="62" x="622" y="130"></rect>
<text class="num" x="653" y="148">0.0426</text>
<rect class="cellr" height="26" width="62" x="684" y="130"></rect>
<text class="neg" x="715" y="148">−0.0273</text>
<rect class="cell" height="26" width="62" x="560" y="156"></rect>
<text class="num" x="591" y="174">0.0168</text>
<rect class="cell" height="26" width="62" x="622" y="156"></rect>
<text class="num" x="653" y="174">0.0421</text>
<rect class="cellr" height="26" width="62" x="684" y="156"></rect>
<text class="neg" x="715" y="174">−0.0270</text>
<rect class="cell" height="26" width="62" x="560" y="182"></rect>
<text class="num" x="591" y="200">0.0168</text>
<rect class="cell" height="26" width="62" x="622" y="182"></rect>
<text class="num" x="653" y="200">0.0421</text>
<rect class="cellr" height="26" width="62" x="684" y="182"></rect>
<text class="neg" x="715" y="200">−0.0270</text>
<rect class="cell" height="26" width="62" x="560" y="208"></rect>
<text class="num" x="591" y="226">0.0166</text>
<rect class="cell" height="26" width="62" x="622" y="208"></rect>
<text class="num" x="653" y="226">0.0416</text>
<rect class="cellr" height="26" width="62" x="684" y="208"></rect>
<text class="neg" x="715" y="226">−0.0267</text>
<rect class="cell" height="26" width="62" x="560" y="234"></rect>
<text class="num" x="591" y="252">0.0172</text>
<rect class="cell" height="26" width="62" x="622" y="234"></rect>
<text class="num" x="653" y="252">0.0431</text>
<rect class="cellr" height="26" width="62" x="684" y="234"></rect>
<text class="neg" x="715" y="252">−0.0276</text>
<rect class="cellr" height="26" width="62" x="560" y="260"></rect>
<text class="neg" x="591" y="278">−0.0504</text>
<rect class="cellr" height="26" width="62" x="622" y="260"></rect>
<text class="neg" x="653" y="278">−0.1260</text>
<rect class="cell" height="26" width="62" x="684" y="260"></rect>
<text class="num" x="715" y="278">0.0808</text>
<rect class="cellr" height="26" width="62" x="560" y="286"></rect>
<text class="neg" x="591" y="304">−0.0516</text>
<rect class="cellr" height="26" width="62" x="622" y="286"></rect>
<text class="neg" x="653" y="304">−0.1291</text>
<rect class="cell" height="26" width="62" x="684" y="286"></rect>
<text class="num" x="715" y="304">0.0828</text>
</g>
<g data-key="eh">
<text class="cap" x="560" y="334">Uᵀ Σe : the signal that will reach the center vector</text>
<rect class="cellr" height="26" width="62" x="560" y="340"></rect>
<text class="num" x="591" y="358">0.0637</text>
<rect class="cellr" height="26" width="62" x="622" y="340"></rect>
<text class="num" x="653" y="358">0.0179</text>
<rect class="cellr" height="26" width="62" x="684" y="340"></rect>
<text class="num" x="715" y="358">0.0469</text>
</g>
<g data-key="upd">
<rect class="bg" height="118" rx="8" width="480" x="40" y="378"></rect>
<foreignobject height="40" width="456" x="52" y="388">
<div class="svg-math svg-math-sm" data-tex="v_{passes} \leftarrow v_{passes} - 0.05 \cdot (0.0637,\ 0.0179,\ 0.0469)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<foreignobject height="40" width="456" x="52" y="430">
<div class="svg-math svg-math-sm" data-tex="= (0.0648,\ 0.1691,\ -0.1113)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="cap" x="52" y="486">one row of W_in out of eight changes, the one that was at the input</text>
</g>
<g data-key="note" data-only="1">
<text class="red" x="40" y="524">in U all eight rows change at once: six wrong words are pushed away from h,</text>
<text class="red" x="40" y="544">two correct ones are pulled toward it. This is the price of full softmax.</text>
</g>
<text class="legend" x="30" y="584">white: numbers · green: correct answer and step result · red: negative gradient component · yellow: input</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="pv" data-on="wl pv">
<div class="step-kicker">Step 1 · what was predicted</div>
<h4>We start where the forward pass ended</h4>
<p>Eight probabilities, almost equal. Next we compare them with the truth and get a signal that goes into both matrices.</p>
</div>
<div class="step-panel" data-focus="ewho" data-on="wl pv ywho ewho">
<div class="step-kicker">Step 2 · error for the first context word</div>
<h4>The truth is one-hot, the error is the difference</h4>
<p>For softmax with cross-entropy the derivative with respect to the logits is <code>ŷ − y</code>. No exponentials, no fractions: all the nonlinearity has canceled out. The correct word has a negative component (−0.8796), the others a small positive one.</p>
</div>
<div class="step-panel" data-focus="ethe" data-on="wl pv ywho ewho ythe ethe">
<div class="step-kicker">Step 3 · error for the second context word</div>
<h4>Every context word gives its own error vector</h4>
<p>The prediction <code>ŷ</code> is the same: the model does not know which neighbor it is being asked about. Only the correct answers differ, so the negative component moves to another row.</p>
</div>
<div class="step-panel" data-focus="esum" data-on="wl pv ewho ethe esum">
<div class="step-kicker">Step 4 · sum</div>
<h4>The errors add up</h4>
<p>The loss of the window is the sum of the losses over the context words, so the gradients add up too. The sum has two negative numbers (for “the” and “who”) and six positive ones, and in total it gives zero.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · the row “the” in the sum of errors</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">the</div>
<div class="math-display worked-trace-math" data-tex="0.1295 + (0.1295 - 1) = -0.7409"></div>
<div class="worked-trace-note">in one pair it is the answer, in the other it is noise</div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> a word that is both correct and incorrect gets the difference instead of a full unit of pull. This happens to frequent words all the time: they are constantly pulled in both directions.</p>
</div>
</div>
<div class="step-panel" data-focus="gu" data-on="wl esum hrow gu">
<div class="step-kicker">Step 5 · gradient with respect to U</div>
<h4>The outer product of the error and h</h4>
<p>The logit of the word <em>w</em> is <code>u_w · h</code>, so the derivative with respect to <code>u_w</code> is <code>e_w · h</code>. Put together, eight such rows form an <code>8 × 3</code> matrix: each row is the vector <code>h</code> multiplied by its own error scalar.</p>
</div>
<div class="step-panel" data-focus="eh" data-on="wl esum hrow gu eh">
<div class="step-kicker">Step 6 · gradient with respect to the center vector</div>
<h4>A weighted sum of all u comes back to h</h4>
<p><code>Uᵀ Σe</code> is the sum of all eight vectors <code>u_w</code> weighted by the errors. In one step the whole vocabulary acts on the center vector: it is pulled toward its neighbors and pushed away from all the others.</p>
</div>
<div class="step-panel" data-focus="upd" data-on="wl gu eh upd note">
<div class="step-kicker">Step 7 · training step</div>
<h4>Ordinary gradient descent with step 0.05</h4>
<p>The row “passes” in <code>W_in</code> moved in the fourth decimal place: the updates are tiny, but there will be billions of them. The other seven rows of <code>W_in</code> did not change: their gradient is zero because the input there was zero.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · one step</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Before</span>
<div class="math-display worked-math" data-tex="v_{passes} = (0.0680,\ 0.1700,\ -0.1090)"></div>
</div>
<div class="worked-cell worked-result">
<span>After</span>
<div class="math-display worked-math" data-tex="v_{passes} = (0.0648,\ 0.1691,\ -0.1113)"></div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> the analytic gradient was checked against central differences, the discrepancy is 1.4·10⁻¹⁰: the derivation above is correct.</p>
</div>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-red">
<strong>What is expensive here.</strong> The matrix <code>grad U</code> is dense: every pair changes all <code>V</code> rows, because the softmax denominator depends on all the vectors at once. For a vocabulary of a hundred thousand words and <code>N = 300</code> that is thirty million updated numbers for one pair out of billions. This is why full softmax is not used in practice.
</div>

<div class="callout">
<strong>Key point of this part:</strong> the word2vec gradient is the difference “prediction minus truth” multiplied by the opposite vector: the error coming from a word pushes its context vector toward the center vector, and vice versa.
</div>

---

## Part 5. CBOW: the same scheme in reverse

<p>
  The original 2013 paper proposed two architectures. Skip-gram predicts the context from the center. <strong>CBOW</strong> does the opposite and predicts the center from the context. The matrices are the same, the softmax is the same, and exactly one step differs: there are now several input words, and their vectors are averaged.
</p>

<div class="math-display" data-tex="h = \frac{1}{C}\sum_{c \in \text{ctx}} v_c, \qquad \hat{y} = \mathrm{softmax}(U h), \qquad e = \hat{y} - y_{\text{center}}"></div>

<p>
  Because of the averaging the model sees the context as a <em>bag</em>: “who the” and “the who” give the same input. The word order inside the window is lost completely, and this is a deliberate trade: in return the model stays linear and trains orders of magnitude faster than a full language model.
</p>

<p>Let’s go step by step through the same example, read in the opposite direction.</p>

<div class="stage" id="stageCb" tabindex="0">
<div class="stage-figure">
<svg aria-label="CBOW: averaging the context vectors and predicting the center word" id="cb" role="img" viewbox="0 0 960 560">
<style>
    #cb { font-family: Helvetica, Arial, sans-serif; }
    #cb .cell { fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #cb .cellb{ fill: #F0F6FC; stroke: #3576C0; stroke-width: 1; }
    #cb .celly{ fill: #FFFBEB; stroke: #C29E08; stroke-width: 1; }
    #cb .cellg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1; }
    #cb .cellr{ fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1; }
    #cb .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #cb .neg  { font-size: 13px; fill: #C30B0A; text-anchor: middle; }
    #cb .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #cb .hdr  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #cb .cap  { font-size: 13px; fill: #5E5850; }
    #cb .lbl  { font-size: 14px; fill: #111111; }
    #cb .bg   { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #cb .bx   { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #cb .pick { fill: none; stroke: #73B222; stroke-width: 2.4; }
    #cb .edge { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #cb .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="cb-arw" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="ctx">
<text class="cap" x="30" y="34">CBOW: the whole context at once at the input, one center word at the output</text>
<text class="wlbl" x="112" y="88">v_who</text>
<rect class="cellb" height="26" width="62" x="124" y="70"></rect>
<text class="num" x="155" y="88">0.098</text>
<rect class="cellb" height="26" width="62" x="186" y="70"></rect>
<text class="num" x="217" y="88">0.015</text>
<rect class="cellb" height="26" width="62" x="248" y="70"></rect>
<text class="num" x="279" y="88">0.096</text>
<text class="wlbl" x="112" y="124">v_the</text>
<rect class="cellb" height="26" width="62" x="124" y="106"></rect>
<text class="num" x="155" y="124">0.168</text>
<rect class="cellb" height="26" width="62" x="186" y="106"></rect>
<text class="num" x="217" y="124">−0.060</text>
<rect class="cellb" height="26" width="62" x="248" y="106"></rect>
<text class="num" x="279" y="124">−0.058</text>
</g>
<g data-key="mean">
<text class="cap" x="124" y="152">add up and divide by C = 2</text>
<line class="edge" marker-end="url(#cb-arw)" x1="217" x2="217" y1="158" y2="164"></line>
</g>
<g data-key="hh">
<text class="wlbl" x="112" y="188">h</text>
<rect class="celly" height="26" width="62" x="124" y="170"></rect>
<text class="num" x="155" y="188">0.1330</text>
<rect class="celly" height="26" width="62" x="186" y="170"></rect>
<text class="num" x="217" y="188">−0.0225</text>
<rect class="celly" height="26" width="62" x="248" y="170"></rect>
<text class="num" x="279" y="188">0.0190</text>
<text class="cap" x="124" y="216">the context collapsed into one point</text>
<line class="edge" marker-end="url(#cb-arw)" x1="320" x2="410" y1="183" y2="183"></line>
</g>
<g data-key="ub">
<text class="hdr" x="560" y="62">U  (8 × 3)</text>
<text class="wlbl" x="468" y="88">man</text>
<rect class="cell" height="26" width="56" x="476" y="70"></rect>
<text class="num" x="504" y="88">0.192</text>
<rect class="cell" height="26" width="56" x="532" y="70"></rect>
<text class="num" x="560" y="88">0.176</text>
<rect class="cell" height="26" width="56" x="588" y="70"></rect>
<text class="num" x="616" y="88">0.012</text>
<text class="wlbl" x="468" y="114">passes</text>
<rect class="cell" height="26" width="56" x="476" y="96"></rect>
<text class="num" x="504" y="114">0.070</text>
<rect class="cell" height="26" width="56" x="532" y="96"></rect>
<text class="num" x="560" y="114">0.061</text>
<rect class="cell" height="26" width="56" x="588" y="96"></rect>
<text class="num" x="616" y="114">−0.046</text>
<text class="wlbl" x="468" y="140">sentence</text>
<rect class="cell" height="26" width="56" x="476" y="122"></rect>
<text class="num" x="504" y="140">−0.066</text>
<rect class="cell" height="26" width="56" x="532" y="122"></rect>
<text class="num" x="560" y="140">0.117</text>
<rect class="cell" height="26" width="56" x="588" y="122"></rect>
<text class="num" x="616" y="140">0.083</text>
<text class="wlbl" x="468" y="166">should</text>
<rect class="cell" height="26" width="56" x="476" y="148"></rect>
<text class="num" x="504" y="166">0.014</text>
<rect class="cell" height="26" width="56" x="532" y="148"></rect>
<text class="num" x="560" y="166">0.006</text>
<rect class="cell" height="26" width="56" x="588" y="148"></rect>
<text class="num" x="616" y="166">−0.044</text>
<text class="wlbl" x="468" y="192">swing</text>
<rect class="cell" height="26" width="56" x="476" y="174"></rect>
<text class="num" x="504" y="192">−0.012</text>
<rect class="cell" height="26" width="56" x="532" y="174"></rect>
<text class="num" x="560" y="192">0.067</text>
<rect class="cell" height="26" width="56" x="588" y="174"></rect>
<text class="num" x="616" y="192">0.147</text>
<text class="wlbl" x="468" y="218">sword</text>
<rect class="cell" height="26" width="56" x="476" y="200"></rect>
<text class="num" x="504" y="218">0.013</text>
<rect class="cell" height="26" width="56" x="532" y="200"></rect>
<text class="num" x="560" y="218">0.111</text>
<rect class="cell" height="26" width="56" x="588" y="200"></rect>
<text class="num" x="616" y="218">−0.097</text>
<text class="wlbl" x="468" y="244">the</text>
<rect class="cell" height="26" width="56" x="476" y="226"></rect>
<text class="num" x="504" y="244">0.016</text>
<rect class="cell" height="26" width="56" x="532" y="226"></rect>
<text class="num" x="560" y="244">0.175</text>
<rect class="cell" height="26" width="56" x="588" y="226"></rect>
<text class="num" x="616" y="244">−0.198</text>
<text class="wlbl" x="468" y="270">who</text>
<rect class="cell" height="26" width="56" x="476" y="252"></rect>
<text class="num" x="504" y="270">−0.028</text>
<rect class="cell" height="26" width="56" x="532" y="252"></rect>
<text class="num" x="560" y="270">−0.016</text>
<rect class="cell" height="26" width="56" x="588" y="252"></rect>
<text class="num" x="616" y="270">0.148</text>
</g>
<g data-key="pp">
<text class="hdr" x="697" y="62">ŷ</text>
<rect class="cellg" height="26" width="70" x="662" y="70"></rect>
<text class="num" x="697" y="88">0.1276</text>
<rect class="cellg" height="26" width="70" x="662" y="96"></rect>
<text class="num" x="697" y="114">0.1257</text>
<rect class="cellg" height="26" width="70" x="662" y="122"></rect>
<text class="num" x="697" y="140">0.1236</text>
<rect class="cellg" height="26" width="70" x="662" y="148"></rect>
<text class="num" x="697" y="166">0.1249</text>
<rect class="cellg" height="26" width="70" x="662" y="174"></rect>
<text class="num" x="697" y="192">0.1248</text>
<rect class="cellg" height="26" width="70" x="662" y="200"></rect>
<text class="num" x="697" y="218">0.1245</text>
<rect class="cellg" height="26" width="70" x="662" y="226"></rect>
<text class="num" x="697" y="244">0.1241</text>
<rect class="cellg" height="26" width="70" x="662" y="252"></rect>
<text class="num" x="697" y="270">0.1248</text>
</g>
<g data-key="yy">
<text class="hdr" x="766" y="62">y</text>
<rect class="cell" height="26" width="48" x="742" y="70"></rect>
<text class="num" x="766" y="88">0</text>
<rect class="cellg" height="26" width="48" x="742" y="96"></rect>
<text class="num" x="766" y="114">1</text>
<rect class="cell" height="26" width="48" x="742" y="122"></rect>
<text class="num" x="766" y="140">0</text>
<rect class="cell" height="26" width="48" x="742" y="148"></rect>
<text class="num" x="766" y="166">0</text>
<rect class="cell" height="26" width="48" x="742" y="174"></rect>
<text class="num" x="766" y="192">0</text>
<rect class="cell" height="26" width="48" x="742" y="200"></rect>
<text class="num" x="766" y="218">0</text>
<rect class="cell" height="26" width="48" x="742" y="226"></rect>
<text class="num" x="766" y="244">0</text>
<rect class="cell" height="26" width="48" x="742" y="252"></rect>
<text class="num" x="766" y="270">0</text>
</g>
<g data-key="err">
<text class="hdr" x="836" y="62">e = ŷ − y</text>
<rect class="cell" height="26" width="76" x="798" y="70"></rect>
<text class="num" x="836" y="88">0.1276</text>
<rect class="cellr" height="26" width="76" x="798" y="96"></rect>
<text class="neg" x="836" y="114">−0.8743</text>
<rect class="cell" height="26" width="76" x="798" y="122"></rect>
<text class="num" x="836" y="140">0.1236</text>
<rect class="cell" height="26" width="76" x="798" y="148"></rect>
<text class="num" x="836" y="166">0.1249</text>
<rect class="cell" height="26" width="76" x="798" y="174"></rect>
<text class="num" x="836" y="192">0.1248</text>
<rect class="cell" height="26" width="76" x="798" y="200"></rect>
<text class="num" x="836" y="218">0.1245</text>
<rect class="cell" height="26" width="76" x="798" y="226"></rect>
<text class="num" x="836" y="244">0.1241</text>
<rect class="cell" height="26" width="76" x="798" y="252"></rect>
<text class="num" x="836" y="270">0.1248</text>
<text class="cap" x="662" y="296">one error: there is exactly one target</text>
</g>
<g data-key="fh">
<rect class="bx" height="70" rx="8" width="470" x="40" y="310"></rect>
<foreignobject height="46" width="446" x="52" y="320">
<div class="svg-math svg-math-md" data-tex="h = \frac{1}{C}\sum_{c \in \text{ctx}} v_c" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<g data-key="fg">
<rect class="bg" height="118" rx="8" width="470" x="40" y="392"></rect>
<foreignobject height="46" width="446" x="52" y="400">
<div class="svg-math svg-math-md" data-tex="\frac{\partial J}{\partial v_c} = \frac{1}{C}\,U^{\top} e = (-0.0223,\ 0.0131,\ 0.0233)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<text class="cap" x="52" y="470">the same correction goes to every context row:</text>
<text class="lbl" x="52" y="492">v_who: 0.0980 → 0.0991      v_the: 0.1680 → 0.1691</text>
</g>
<g data-key="cmp">
<rect class="bx" height="200" rx="8" width="390" x="540" y="310"></rect>
<text class="lbl" x="556" y="336">skip-gram versus CBOW</text>
<text class="cap" x="556" y="364">skip-gram: 1 input → C targets, C errors,</text>
<text class="cap" x="556" y="384">the center row changes</text>
<text class="cap" x="556" y="412">CBOW: C inputs → 1 target, 1 error,</text>
<text class="cap" x="556" y="432">C context rows change</text>
<text class="cap" x="556" y="464">one window gives skip-gram more updates,</text>
<text class="cap" x="556" y="484">so it is better on rare words</text>
</g>
<text class="legend" x="30" y="545">blue: input · yellow: hidden layer · green: prediction and correct answer · red: negative error component</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="ctx" data-on="ctx">
<div class="step-kicker">Step 1 · input</div>
<h4>The input is the rows of all context words</h4>
<p>The same window as before: center “passes”, context “who” and “the”. Only now the context is at the input, and the center becomes the target.</p>
</div>
<div class="step-panel" data-focus="hh" data-on="ctx mean hh">
<div class="step-kicker">Step 2 · averaging</div>
<h4>Bag-of-words: the word order is lost</h4>
<p>Add up the context vectors and divide by their number. The words “continuous bag-of-words” in the name mean exactly this: a bag in which order is not kept. Swap “who” and “the”, and <code>h</code> will not change.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · the first coordinate</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">h₁</div>
<div class="math-display worked-trace-math" data-tex="\tfrac{1}{2}\,(0.098 + 0.168) = 0.1330"></div>
<div class="worked-trace-note">average of two rows of W_in</div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> the hidden layer still has the shape (1×3), whether the window holds two words or twenty: the input size does not affect the architecture.</p>
</div>
</div>
<div class="step-panel" data-focus="ub" data-on="ctx mean hh ub">
<div class="step-kicker">Step 3 · second layer</div>
<h4>From here everything is exactly as in skip-gram</h4>
<p>The same matrix <code>U</code>, the same dot products, the same softmax over the whole vocabulary. The architectures differ only in the previous step.</p>
</div>
<div class="step-panel" data-focus="pp" data-on="ctx hh ub pp">
<div class="step-kicker">Step 4 · prediction</div>
<h4>A distribution over the vocabulary</h4>
<p>Almost uniform again: the weights are the same, untrained. The loss of this example is −log 0.1257 = 2.0738.</p>
</div>
<div class="step-panel" data-focus="err" data-on="ctx hh ub pp yy err">
<div class="step-kicker">Step 5 · error</div>
<h4>One target, one error vector</h4>
<p>Skip-gram had two errors, and they were added up. Here there is one target and nothing to add up. The negative component is in the row “passes”.</p>
</div>
<div class="step-panel" data-focus="fg" data-on="hh err fh fg">
<div class="step-kicker">Step 6 · gradient</div>
<h4>The correction is shared among the context words</h4>
<p>Since <code>h</code> is an average, the derivative with respect to each <code>v_c</code> gets the factor <code>1/C</code>. The same correction vector goes to every context row; the center row is not touched at all.</p>
</div>
<div class="step-panel" data-focus="cmp" data-on="fh fg cmp">
<div class="step-kicker">Step 7 · comparison</div>
<h4>What to choose in practice</h4>
<p>CBOW averages the context and so smooths out noise: it is faster and works better on frequent words. Skip-gram makes several independent examples out of one window and so does better on rare words; on large corpora it is the more common choice.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-yellow">
<strong>An implementation detail.</strong> The choice between dividing by <code>C</code> and simply adding affects more than the scale. With a sum, the length of <code>h</code> grows with the window size, so for wide windows the logits get larger and the distribution gets sharper. The original implementation averages; if you see a sum in someone else’s code, check whether the learning rate compensates for this effect somewhere.
</div>

<div class="callout">
<strong>Key point of this part:</strong> CBOW and skip-gram are the same two-matrix model and differ only in which side of the window is the input; because of this CBOW updates the context vectors, and skip-gram updates the center vector.
</div>

---

## Part 6. The two architectures side by side: task and shapes

<p>
  We have gone through both models separately. Now let’s put them side by side and see how they differ: the difference is smaller than the pictures in papers suggest.
</p>

<p>
  Both architectures are the same chain: a layer as long as the vocabulary, a bottleneck of width <code>N</code>, and again a layer as long as the vocabulary. There is no nonlinearity anywhere except the final softmax. Only one thing differs: which side has the single word and which side has all the others.
</p>

<p>Let’s see step by step what task each of them solves.</p>

<div class="stage" id="stageAr" tabindex="0">
<div class="stage-figure">
<svg aria-label="CBOW and skip-gram side by side: the task each architecture solves" id="ar" role="img" viewbox="0 0 960 520">
<style>
    #ar { font-family: Helvetica, Arial, sans-serif; }
    #ar .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ar .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ar .bg  { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ar .hdr { font-size: 13px; fill: #5E5850; text-anchor: middle; letter-spacing: .08em; }
    #ar .lbl { font-size: 14px; fill: #111111; }
    #ar .lble{ font-size: 14px; fill: #111111; text-anchor: end; }
    #ar .lblm{ font-size: 14px; fill: #111111; text-anchor: middle; }
    #ar .ttl { font-size: 18px; fill: #111111; font-weight: bold; text-anchor: middle; }
    #ar .cap { font-size: 13px; fill: #5E5850; }
    #ar .capm{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #ar .edge{ stroke: #5E5850; stroke-width: 1.3; fill: none; }
    #ar .sep { stroke: #E0DDD3; stroke-width: 1.4; }
    #ar .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="ar-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="hdr">
<line class="sep" x1="480" x2="480" y1="30" y2="430"></line>
<text class="hdr" x="122" y="42">INPUT</text>
<text class="hdr" x="262" y="42">PROJECTION</text>
<text class="hdr" x="392" y="42">OUTPUT</text>
<text class="hdr" x="562" y="42">INPUT</text>
<text class="hdr" x="692" y="42">PROJECTION</text>
<text class="hdr" x="822" y="42">OUTPUT</text>
<text class="ttl" x="245" y="424">CBOW</text>
<text class="ttl" x="715" y="424">Skip-gram</text>
</g>
<g data-key="cbin">
<rect class="bx" height="56" rx="5" width="44" x="100" y="70"></rect>
<text class="lble" x="92" y="104">w(t−2)</text>
<rect class="bx" height="56" rx="5" width="44" x="100" y="150"></rect>
<text class="lble" x="92" y="184">w(t−1)</text>
<rect class="bx" height="56" rx="5" width="44" x="100" y="250"></rect>
<text class="lble" x="92" y="284">w(t+1)</text>
<rect class="bx" height="56" rx="5" width="44" x="100" y="330"></rect>
<text class="lble" x="92" y="364">w(t+2)</text>
<text class="capm" x="122" y="404">C context words</text>
</g>
<g data-key="cbsum">
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="98" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="178" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="278" y2="228"></line>
<line class="edge" marker-end="url(#ar-arw)" x1="146" x2="236" y1="358" y2="228"></line>
<rect class="by" height="56" rx="5" width="44" x="240" y="200"></rect>
<text class="capm" x="262" y="192">SUM</text>
<text class="capm" x="262" y="278">one point</text>
</g>
<g data-key="cbout">
<line class="edge" marker-end="url(#ar-arw)" x1="286" x2="364" y1="228" y2="228"></line>
<rect class="bg" height="56" rx="5" width="44" x="370" y="200"></rect>
<text class="lbl" x="422" y="232">w(t)</text>
<text class="capm" x="392" y="278">one center</text>
</g>
<g data-key="sgin">
<rect class="bx" height="56" rx="5" width="44" x="540" y="200"></rect>
<text class="lble" x="532" y="232">w(t)</text>
<text class="capm" x="562" y="278">one center</text>
</g>
<g data-key="sgproj">
<line class="edge" marker-end="url(#ar-arw)" x1="586" x2="664" y1="228" y2="228"></line>
<rect class="by" height="56" rx="5" width="44" x="670" y="200"></rect>
<text class="capm" x="692" y="278">its own vector</text>
</g>
<g data-key="sgout">
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="98"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="70"></rect>
<text class="lbl" x="852" y="104">w(t−2)</text>
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="178"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="150"></rect>
<text class="lbl" x="852" y="184">w(t−1)</text>
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="278"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="250"></rect>
<text class="lbl" x="852" y="284">w(t+1)</text>
<line class="edge" marker-end="url(#ar-arw)" x1="716" x2="796" y1="228" y2="358"></line>
<rect class="bg" height="56" rx="5" width="44" x="800" y="330"></rect>
<text class="lbl" x="852" y="364">w(t+2)</text>
<text class="capm" x="822" y="404">C context positions</text>
</g>
<g data-key="ftask">
<foreignobject height="44" width="430" x="30" y="440">
<div class="svg-math svg-math-sm" data-tex="P(w_t \mid w_{t-2}, w_{t-1}, w_{t+1}, w_{t+2})" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
<foreignobject height="44" width="430" x="500" y="440">
<div class="svg-math svg-math-sm" data-tex="\prod_{j \ne 0} P(w_{t+j} \mid w_t)" xmlns="http://www.w3.org/1999/xhtml"></div>
</foreignobject>
</g>
<text class="legend" x="30" y="508">blue: what goes in · yellow: projection (hidden layer) · green: what is predicted</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="cbin" data-on="hdr cbin">
<div class="step-kicker">Step 1 · CBOW, input</div>
<h4>On the left the whole window is at the input at once</h4>
<p>Four neighboring words go in at the same time. The center word is not among them; it is what has to be guessed.</p>
</div>
<div class="step-panel" data-focus="cbsum" data-on="hdr cbin cbsum">
<div class="step-kicker">Step 2 · CBOW, projection</div>
<h4>All inputs collapse into one point</h4>
<p>The context vectors are added up (in the original implementation, averaged) into one vector of length N. The word order is lost, which is where “bag of words” in the name comes from.</p>
</div>
<div class="step-panel" data-focus="cbout" data-on="hdr cbin cbsum cbout">
<div class="step-kicker">Step 3 · CBOW, output</div>
<h4>One output: a distribution over the vocabulary for the center</h4>
<p>One window gives CBOW exactly one training example, no matter how wide it is. There is also one error, and its gradient is shared among all the context words.</p>
</div>
<div class="step-panel" data-focus="sgin" data-on="hdr cbin cbsum cbout sgin">
<div class="step-kicker">Step 4 · skip-gram, input</div>
<h4>On the right everything is mirrored: one word at the input</h4>
<p>Skip-gram gets the center word and has to reconstruct its surroundings. There is nothing to add up at the input.</p>
</div>
<div class="step-panel" data-focus="sgproj" data-on="hdr cbin cbsum cbout sgin sgproj">
<div class="step-kicker">Step 5 · skip-gram, projection</div>
<h4>The projection is a row of the matrix</h4>
<p>The same hidden layer of length N, but here it equals the vector of one specific word instead of the average of several. This vector is later used as the embedding.</p>
</div>
<div class="step-panel" data-focus="sgout" data-on="hdr cbin cbsum cbout sgin sgproj sgout">
<div class="step-kicker">Step 6 · skip-gram, output</div>
<h4>As many outputs as there are positions in the window</h4>
<p>All C outputs use the same matrix and give the same distribution. The model does not distinguish positions: it compares one and the same prediction with C different correct answers. So one window gives C training examples instead of one.</p>
</div>
<div class="step-panel" data-focus="ftask" data-on="hdr cbin cbout sgin sgout ftask">
<div class="step-kicker">Step 7 · two tasks</div>
<h4>Two different questions about one window</h4>
<p>CBOW asks “which word is missing in the middle”, skip-gram asks “what stands around this word”. Both tasks are solved by the same two-matrix network; the whole difference is which side of the window is the input.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-blue">
<strong>What the classic picture does not show.</strong> A skip-gram diagram usually has <code>C</code> separate output layers, and this is misleading: it looks as if the model predicted different distributions for different positions. In fact there is one output layer, one matrix and one distribution, and it is compared with the <code>C</code> correct answers in turn. Skip-gram does not know whether a neighbor stood on the left or on the right, and with a window of width 5 it outputs for position <em>t−2</em> exactly the same as for <em>t+1</em>.
</div>

### Now the same thing in terms of shapes

<p>
  The second way to look at these diagrams is through tensor shapes. It is more useful for implementation: when you write code, you need to know which matrix is multiplied by which and what comes out.
</p>

<div class="tbl-scroll"><table class="shape-table">
<tr><th>Object</th><th>Shape</th><th>In our example</th><th>What changes between the architectures</th></tr>
<tr><td><code>W_in</code></td><td>(V, N)</td><td>(8, 3)</td><td>nothing</td></tr>
<tr><td><code>U</code></td><td>(V, N)</td><td>(8, 3)</td><td>nothing</td></tr>
<tr><td><code>h</code></td><td>(1, N)</td><td>(1, 3)</td><td>a row, or the average of C rows</td></tr>
<tr><td><code>ŷ</code></td><td>(1, V)</td><td>(1, 8)</td><td>nothing</td></tr>
<tr><td>inputs</td><td>—</td><td>1 or 2</td><td>skip-gram 1, CBOW C</td></tr>
<tr><td>targets</td><td>—</td><td>2 or 1</td><td>skip-gram C, CBOW 1</td></tr>
</table></div>

<p>Let’s see step by step where each shape lives.</p>

<div class="stage" id="stageDm" tabindex="0">
<div class="stage-figure">
<svg aria-label="Shapes of the layers and matrices in skip-gram and CBOW" id="dm" role="img" viewbox="0 0 960 600">
<style>
    #dm { font-family: Helvetica, Arial, sans-serif; }
    #dm .lay  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.5; }
    #dm .layg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.5; }
    #dm .layy { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #dm .node { fill: #FFFFFF; stroke: #5E5850; stroke-width: 1; }
    #dm .mat  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.5; }
    #dm .lblm { font-size: 15px; fill: #111111; text-anchor: middle; }
    #dm .shp  { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #dm .cap  { font-size: 13px; fill: #5E5850; }
    #dm .lbl  { font-size: 14px; fill: #111111; }
    #dm .ttl  { font-size: 16px; fill: #111111; font-weight: bold; }
    #dm .edge { stroke: #5E5850; stroke-width: 1.3; fill: none; }
    #dm .sep  { stroke: #E0DDD3; stroke-width: 1.4; }
    #dm .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="dm-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="sgin">
<text class="ttl" x="30" y="52">skip-gram: one input, C targets</text>
<rect class="lay" height="120" rx="4" width="28" x="180" y="80"></rect>
<circle class="node" cx="194" cy="88" r="4"></circle>
<circle class="node" cx="194" cy="102" r="4"></circle>
<circle class="node" cx="194" cy="118" r="4"></circle>
<circle class="node" cx="194" cy="132" r="4"></circle>
<circle class="node" cx="194" cy="148" r="4"></circle>
<circle class="node" cx="194" cy="162" r="4"></circle>
<circle class="node" cx="194" cy="178" r="4"></circle>
<circle class="node" cx="194" cy="192" r="4"></circle>
<text class="lblm" x="194" y="72">x</text>
<text class="shp" x="194" y="216">(1 × 8)</text>
<text class="cap" text-anchor="middle" x="194" y="236">one-hot</text>
</g>
<g data-key="sgw">
<polygon class="mat" points="208,80 320,110 320,170 208,200"></polygon>
<text class="lblm" x="264" y="134">W_in</text>
<text class="shp" x="264" y="154">(8 × 3)</text>
</g>
<g data-key="sgh">
<rect class="layy" height="60" rx="4" width="28" x="320" y="110"></rect>
<circle class="node" cx="334" cy="120" r="4"></circle>
<circle class="node" cx="334" cy="140" r="4"></circle>
<circle class="node" cx="334" cy="160" r="4"></circle>
<text class="lblm" x="334" y="102">h</text>
<text class="shp" x="334" y="192">(1 × 3)</text>
</g>
<g data-key="sgu">
<polygon class="mat" points="348,110 460,80 460,200 348,170"></polygon>
<text class="lblm" x="404" y="134">Uᵀ</text>
<text class="shp" x="404" y="154">(3 × 8)</text>
</g>
<g data-key="sgy">
<rect class="layg" height="120" rx="4" width="28" x="460" y="80"></rect>
<circle class="node" cx="474" cy="88" r="4"></circle>
<circle class="node" cx="474" cy="102" r="4"></circle>
<circle class="node" cx="474" cy="118" r="4"></circle>
<circle class="node" cx="474" cy="132" r="4"></circle>
<circle class="node" cx="474" cy="148" r="4"></circle>
<circle class="node" cx="474" cy="162" r="4"></circle>
<circle class="node" cx="474" cy="178" r="4"></circle>
<circle class="node" cx="474" cy="192" r="4"></circle>
<text class="lblm" x="474" y="72">ŷ</text>
<text class="shp" x="474" y="216">(1 × 8)</text>
</g>
<g data-key="sgt">
<line class="edge" marker-end="url(#dm-arw)" x1="490" x2="552" y1="120" y2="104"></line>
<line class="edge" marker-end="url(#dm-arw)" x1="490" x2="552" y1="160" y2="176"></line>
<rect class="lay" height="52" rx="4" width="28" x="556" y="78"></rect>
<circle class="node" cx="570" cy="81" r="4"></circle>
<circle class="node" cx="570" cy="88" r="4"></circle>
<circle class="node" cx="570" cy="94" r="4"></circle>
<circle class="node" cx="570" cy="101" r="4"></circle>
<circle class="node" cx="570" cy="107" r="4"></circle>
<circle class="node" cx="570" cy="114" r="4"></circle>
<circle class="node" cx="570" cy="120" r="4"></circle>
<circle class="node" cx="570" cy="127" r="4"></circle>
<rect class="lay" height="52" rx="4" width="28" x="556" y="150"></rect>
<circle class="node" cx="570" cy="153" r="4"></circle>
<circle class="node" cx="570" cy="160" r="4"></circle>
<circle class="node" cx="570" cy="166" r="4"></circle>
<circle class="node" cx="570" cy="173" r="4"></circle>
<circle class="node" cx="570" cy="179" r="4"></circle>
<circle class="node" cx="570" cy="186" r="4"></circle>
<circle class="node" cx="570" cy="192" r="4"></circle>
<circle class="node" cx="570" cy="199" r="4"></circle>
<text class="lbl" x="592" y="108">y for “who”</text>
<text class="lbl" x="592" y="180">y for “the”</text>
<text class="cap" x="592" y="212">C = 2 targets, the errors add up</text>
</g>
<g data-key="sgtbl">
<text class="cap" x="30" y="90">x       (1 × V)</text>
<text class="cap" x="30" y="112">W_in    (V × N)</text>
<text class="cap" x="30" y="134">h       (1 × N)</text>
<text class="cap" x="30" y="156">Uᵀ      (N × V)</text>
<text class="cap" x="30" y="178">ŷ       (1 × V)</text>
<text class="cap" x="30" y="200">targets   C</text>
</g>
<line class="sep" x1="30" x2="930" y1="270" y2="270"></line>
<g data-key="cbin">
<text class="ttl" x="30" y="302">CBOW: C inputs, one target</text>
<rect class="lay" height="90" rx="4" width="28" x="60" y="330"></rect>
<circle class="node" cx="74" cy="336" r="4"></circle>
<circle class="node" cx="74" cy="347" r="4"></circle>
<circle class="node" cx="74" cy="358" r="4"></circle>
<circle class="node" cx="74" cy="369" r="4"></circle>
<circle class="node" cx="74" cy="381" r="4"></circle>
<circle class="node" cx="74" cy="392" r="4"></circle>
<circle class="node" cx="74" cy="403" r="4"></circle>
<circle class="node" cx="74" cy="414" r="4"></circle>
<rect class="lay" height="90" rx="4" width="28" x="60" y="450"></rect>
<circle class="node" cx="74" cy="456" r="4"></circle>
<circle class="node" cx="74" cy="467" r="4"></circle>
<circle class="node" cx="74" cy="478" r="4"></circle>
<circle class="node" cx="74" cy="489" r="4"></circle>
<circle class="node" cx="74" cy="501" r="4"></circle>
<circle class="node" cx="74" cy="512" r="4"></circle>
<circle class="node" cx="74" cy="523" r="4"></circle>
<circle class="node" cx="74" cy="534" r="4"></circle>
<text class="lblm" x="74" y="322">x for “who”</text>
<text class="lblm" x="74" y="442">x for “the”</text>
</g>
<g data-key="cbavg">
<line class="edge" marker-end="url(#dm-arw)" x1="88" x2="128" y1="375" y2="424"></line>
<line class="edge" marker-end="url(#dm-arw)" x1="88" x2="128" y1="495" y2="446"></line>
<circle class="layy" cx="150" cy="435" r="20"></circle>
<text class="lblm" x="150" y="440">Σ/C</text>
<line class="edge" marker-end="url(#dm-arw)" x1="170" x2="196" y1="435" y2="435"></line>
<rect class="lay" height="120" rx="4" width="28" x="200" y="375"></rect>
<circle class="node" cx="214" cy="382" r="4"></circle>
<circle class="node" cx="214" cy="398" r="4"></circle>
<circle class="node" cx="214" cy="412" r="4"></circle>
<circle class="node" cx="214" cy="428" r="4"></circle>
<circle class="node" cx="214" cy="442" r="4"></circle>
<circle class="node" cx="214" cy="458" r="4"></circle>
<circle class="node" cx="214" cy="472" r="4"></circle>
<circle class="node" cx="214" cy="488" r="4"></circle>
<text class="lblm" x="214" y="367">averaged input</text>
<text class="shp" x="214" y="511">(1 × 8)</text>
</g>
<g data-key="cbw">
<polygon class="mat" points="228,375 340,405 340,465 228,495"></polygon>
<text class="lblm" x="284" y="429">W_in</text>
<text class="shp" x="284" y="449">(8 × 3)</text>
<rect class="layy" height="60" rx="4" width="28" x="340" y="405"></rect>
<circle class="node" cx="354" cy="415" r="4"></circle>
<circle class="node" cx="354" cy="435" r="4"></circle>
<circle class="node" cx="354" cy="455" r="4"></circle>
<text class="lblm" x="354" y="397">h</text>
<text class="shp" x="354" y="487">(1 × 3)</text>
</g>
<g data-key="cby">
<polygon class="mat" points="368,405 480,375 480,495 368,465"></polygon>
<text class="lblm" x="424" y="429">Uᵀ</text>
<text class="shp" x="424" y="449">(3 × 8)</text>
<rect class="layg" height="120" rx="4" width="28" x="480" y="375"></rect>
<circle class="node" cx="494" cy="382" r="4"></circle>
<circle class="node" cx="494" cy="398" r="4"></circle>
<circle class="node" cx="494" cy="412" r="4"></circle>
<circle class="node" cx="494" cy="428" r="4"></circle>
<circle class="node" cx="494" cy="442" r="4"></circle>
<circle class="node" cx="494" cy="458" r="4"></circle>
<circle class="node" cx="494" cy="472" r="4"></circle>
<circle class="node" cx="494" cy="488" r="4"></circle>
<text class="lblm" x="494" y="367">ŷ</text>
<text class="shp" x="494" y="511">(1 × 8)</text>
<line class="edge" marker-end="url(#dm-arw)" x1="510" x2="552" y1="435" y2="435"></line>
<rect class="lay" height="60" rx="4" width="28" x="556" y="405"></rect>
<circle class="node" cx="570" cy="409" r="4"></circle>
<circle class="node" cx="570" cy="416" r="4"></circle>
<circle class="node" cx="570" cy="424" r="4"></circle>
<circle class="node" cx="570" cy="431" r="4"></circle>
<circle class="node" cx="570" cy="439" r="4"></circle>
<circle class="node" cx="570" cy="446" r="4"></circle>
<circle class="node" cx="570" cy="454" r="4"></circle>
<circle class="node" cx="570" cy="461" r="4"></circle>
<text class="lbl" x="592" y="440">y for “passes”</text>
<text class="cap" x="592" y="466">one target</text>
</g>
<g data-key="cbtbl">
<text class="cap" x="720" y="330">the shapes are the same:</text>
<text class="cap" x="720" y="356">W_in (V × N), Uᵀ (N × V)</text>
<text class="cap" x="720" y="376">h (1 × N), ŷ (1 × V)</text>
<text class="cap" x="720" y="404">only the counts differ:</text>
<text class="cap" x="720" y="428">skip-gram: 1 input, C targets</text>
<text class="cap" x="720" y="450">CBOW: C inputs, 1 target</text>
<text class="cap" x="720" y="478">window size does not affect shapes:</text>
<text class="cap" x="720" y="498">C collapses before the matrices</text>
</g>
<text class="legend" x="30" y="580">blue: data (input and correct answers) · yellow: parameters and hidden layer · green: prediction</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="sgin" data-on="sgin sgtbl">
<div class="step-kicker">Step 1 · input</div>
<h4>The input layer is as long as the vocabulary</h4>
<p>The eight circles are the eight vocabulary words, and one of them is lit. In a real model this column would be a hundred thousand long, so it is never created in memory: a lookup by index replaces the multiplication.</p>
</div>
<div class="step-panel" data-focus="sgw" data-on="sgin sgw sgtbl">
<div class="step-kicker">Step 2 · first matrix</div>
<h4>W_in narrows V down to N</h4>
<p>The trapezoid is drawn narrowing because a matrix of shape <code>(V × N)</code> turns a long sparse vector into a short dense one. All the word vectors are stored here, one row per word.</p>
</div>
<div class="step-panel" data-focus="sgh" data-on="sgin sgw sgh sgtbl">
<div class="step-kicker">Step 3 · hidden layer</div>
<h4>A bottleneck of width N</h4>
<p>Three numbers are all the model knows about a word. The width N is set by hand and determines how many independent features will fit: in part 9 we will see that with N = 3 even two different directions are already cramped.</p>
</div>
<div class="step-panel" data-focus="sgu" data-on="sgin sgw sgh sgu sgtbl">
<div class="step-kicker">Step 4 · second matrix</div>
<h4>Uᵀ expands N back to V</h4>
<p>The shape mirrors the first matrix, but this is an independent set of parameters, the second vector of every word, and not a transposed copy. Almost all the computational cost of the method comes from here.</p>
</div>
<div class="step-panel" data-focus="sgy" data-on="sgin sgw sgh sgu sgy sgtbl">
<div class="step-kicker">Step 5 · output</div>
<h4>The length of the vocabulary again, but now probabilities</h4>
<p>The shape is the same as at the input, the content is different: the input had a single one and seven zeros, the output has eight numbers that sum to one.</p>
</div>
<div class="step-panel" data-focus="sgt" data-on="sgin sgw sgh sgu sgy sgt sgtbl">
<div class="step-kicker">Step 6 · how many targets</div>
<h4>One prediction is compared with C correct answers</h4>
<p>There is no second prediction: the same <code>ŷ</code> is compared separately with “who” and with “the”, and the errors add up. This is why skip-gram gets C examples out of one window.</p>
</div>
<div class="step-panel" data-focus="cbavg" data-on="cbin cbavg cbw cby cbtbl">
<div class="step-kicker">Step 7 · CBOW at the bottom</div>
<h4>Not a single shape has changed</h4>
<p>The C inputs are averaged <em>before</em> the first matrix, so the rest of the chain is still <code>(1 × V) → (V × N) → (1 × N) → (N × V) → (1 × V)</code>. The window width is not part of any shape; it only affects how many rows get the correction.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-yellow">
<strong>A practical consequence.</strong> Since the window width is not part of any shape, you can change it without a single edit in the model code: it is a parameter of the data generator. The same goes for the corpus size. The only number that really changes the architecture is <code>N</code>, and it is chosen between 100 and 300 for reasons we will return to in part 9.
</div>

<div class="callout">
<strong>Key point of this part:</strong> CBOW and skip-gram ask the same network different questions; the shapes of all their tensors coincide, and only the counts differ: how many words at the input and how many correct answers at the output.
</div>

---

## Part 7. What happens over thousands of steps

<p>
  We computed one step by hand. Now let’s run many of them: take the same 18 pairs, go through them in random order with a learning rate of 0.05, and see where the loss ends up.
</p>

<p>
  The answer of this experiment is known in advance, so let’s compute it before the run. The model predicts the distribution of neighbors; the best it can do is reproduce the true distribution of neighbors in the corpus. The average loss of such a perfect predictor equals the conditional entropy
</p>

<div class="math-display" data-tex="H(\text{context} \mid \text{center}) = -\sum_{c} P(c) \sum_{o} P(o \mid c)\log P(o \mid c) = 0.9092"></div>

<p>
  This is the floor. No learning rate and no number of epochs will take <code>J</code> lower, unless, of course, the model has enough capacity to memorize the corpus, which will not happen with <code>N = 3</code>.
</p>

<p>Let’s see step by step what training looks like and what is left inside the vectors.</p>

<div class="stage" id="stageTr" tabindex="0">
<div class="stage-figure">
<svg aria-label="Training curve on a corpus of ten words and a comparison of the learned distribution with the empirical one" id="tr" role="img" viewbox="0 0 960 500">
<style>
    #tr { font-family: Helvetica, Arial, sans-serif; }
    #tr .ax   { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #tr .tick { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #tr .tickc{ font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #tr .cap  { font-size: 13px; fill: #5E5850; }
    #tr .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #tr .lbl  { font-size: 14px; fill: #111111; }
    #tr .red  { font-size: 13px; fill: #C30B0A; }
    #tr .grn  { font-size: 13px; fill: #5E8F1A; }
    #tr .curve{ fill: none; stroke: #C30B0A; stroke-width: 2.4; }
    #tr .dot  { fill: #C30B0A; }
    #tr .dash { stroke: #5E5850; stroke-width: 1.4; stroke-dasharray: 6 5; fill: none; }
    #tr .dashg{ stroke: #73B222; stroke-width: 1.8; stroke-dasharray: 6 5; fill: none; }
    #tr .band { fill: none; stroke: #C29E08; stroke-width: 1.8; stroke-dasharray: 4 4; }
    #tr .barm { fill: #3576C0; }
    #tr .bare { fill: #73B222; }
    #tr .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #tr .legend { font-size: 13px; fill: #5E5850; }
  </style>
<g data-key="axes">
<text class="cap" x="30" y="34">training skip-gram on a corpus of 18 pairs, step 0.05, full softmax</text>
<line class="ax" x1="90" x2="90" y1="60" y2="410"></line>
<line class="ax" x1="90" x2="550" y1="400" y2="400"></line>
<line class="ax" x1="84" x2="90" y1="400" y2="400"></line>
<text class="tick" x="78" y="404">0.8</text>
<line class="ax" x1="84" x2="90" y1="354" y2="354"></line>
<text class="tick" x="78" y="358">1.0</text>
<line class="ax" x1="84" x2="90" y1="263" y2="263"></line>
<text class="tick" x="78" y="267">1.4</text>
<line class="ax" x1="84" x2="90" y1="171" y2="171"></line>
<text class="tick" x="78" y="175">1.8</text>
<line class="ax" x1="84" x2="90" y1="80" y2="80"></line>
<text class="tick" x="78" y="84">2.2</text>
<line class="ax" x1="90" x2="90" y1="400" y2="406"></line>
<text class="tickc" x="90" y="422">0</text>
<line class="ax" x1="219" x2="219" y1="400" y2="406"></line>
<text class="tickc" x="219" y="422">10</text>
<line class="ax" x1="338" x2="338" y1="400" y2="406"></line>
<text class="tickc" x="338" y="422">100</text>
<line class="ax" x1="461" x2="461" y1="400" y2="406"></line>
<text class="tickc" x="461" y="422">1000</text>
<line class="ax" x1="520" x2="520" y1="400" y2="406"></line>
<text class="tickc" x="520" y="422">3000</text>
<text class="capm" x="315" y="446">epoch, log scale</text>
<text class="capm" x="90" y="50">J</text>
</g>
<g data-key="start">
<line class="dash" x1="90" x2="550" y1="108" y2="108"></line>
<text class="cap" x="300" y="100">ln 8 = 2.0794: a model that knows nothing</text>
<circle class="dot" cx="90" cy="108" r="5"></circle>
<text class="red" x="100" y="130">start: 2.0782</text>
</g>
<g data-key="curve">
<polyline class="curve" points="90,108 127,108 186,111 219,119 265,237 301,339 338,368 387,372 424,372 461,373 520,373"></polyline>
<circle class="dot" cx="90" cy="108" r="3.5"></circle>
<circle class="dot" cx="127" cy="108" r="3.5"></circle>
<circle class="dot" cx="186" cy="111" r="3.5"></circle>
<circle class="dot" cx="219" cy="119" r="3.5"></circle>
<circle class="dot" cx="265" cy="237" r="3.5"></circle>
<circle class="dot" cx="301" cy="339" r="3.5"></circle>
<circle class="dot" cx="338" cy="368" r="3.5"></circle>
<circle class="dot" cx="387" cy="372" r="3.5"></circle>
<circle class="dot" cx="424" cy="372" r="3.5"></circle>
<circle class="dot" cx="461" cy="373" r="3.5"></circle>
<circle class="dot" cx="520" cy="373" r="3.5"></circle>
<text class="red" x="228" y="200">epochs 10–50: almost all the work</text>
</g>
<g data-key="plateau">
<rect class="band" height="26" rx="6" width="228" x="326" y="356"></rect>
<text class="cap" x="326" y="348">plateau: J = 0.9187 after 3000 epochs</text>
</g>
<g data-key="limit">
<line class="dashg" x1="90" x2="550" y1="375" y2="375"></line>
<text class="grn" x="100" y="394">conditional entropy of the corpus 0.9092: the absolute limit</text>
</g>
<g data-key="bars">
<text class="lbl" x="610" y="56">what the model learned about the word “the”</text>
<text class="cap" x="610" y="78">blue: model, green: share in the corpus</text>
<text class="wlbl" x="676" y="114">man</text>
<rect class="barm" height="13" width="172" x="684" y="100"></rect>
<rect class="bare" height="13" width="180" x="684" y="114"></rect>
<text class="wlbl" x="676" y="150">passes</text>
<rect class="barm" height="13" width="170" x="684" y="136"></rect>
<rect class="bare" height="13" width="180" x="684" y="150"></rect>
<text class="wlbl" x="676" y="186">sentence</text>
<rect class="barm" height="13" width="189" x="684" y="172"></rect>
<rect class="bare" height="13" width="180" x="684" y="186"></rect>
<text class="wlbl" x="676" y="222">should</text>
<rect class="barm" height="13" width="2" x="684" y="208"></rect>
<rect class="bare" height="13" width="1" x="684" y="222"></rect>
<text class="wlbl" x="676" y="258">swing</text>
<rect class="barm" height="13" width="191" x="684" y="244"></rect>
<rect class="bare" height="13" width="180" x="684" y="258"></rect>
<text class="wlbl" x="676" y="294">sword</text>
<rect class="barm" height="13" width="175" x="684" y="280"></rect>
<rect class="bare" height="13" width="180" x="684" y="294"></rect>
<text class="wlbl" x="676" y="330">the</text>
<rect class="barm" height="13" width="1" x="684" y="316"></rect>
<rect class="bare" height="13" width="1" x="684" y="330"></rect>
<text class="wlbl" x="676" y="366">who</text>
<rect class="barm" height="13" width="1" x="684" y="352"></rect>
<rect class="bare" height="13" width="1" x="684" y="366"></rect>
<text class="cap" x="610" y="418">the five real neighbors got 0.19–0.21 each,</text>
<text class="cap" x="610" y="438">the other three words from 0.0003 to 0.0099</text>
</g>
<g data-key="note" data-only="1">
<text class="red" x="30" y="470">side effect: “man” and “passes” have the same set of neighbors, {the, who}, and the cosine of their vectors became 1.000000</text>
</g>
<text class="legend" x="30" y="490">red: loss curve · green: theoretical limit and empirical shares · blue: prediction of the trained model</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="axes" data-on="axes">
<div class="step-kicker">Step 1 · what we measure</div>
<h4>The vertical axis is the average loss per pair</h4>
<p>One epoch is one pass over all 18 pairs in random order. The horizontal axis is logarithmic; otherwise the interesting part of the plot is squeezed into the left edge.</p>
</div>
<div class="step-panel" data-focus="start" data-on="axes start">
<div class="step-kicker">Step 2 · start</div>
<h4>The untrained model sits exactly at ln V</h4>
<p>2.0782 versus 2.0794: they agree to within about a thousandth. This is how it should be: small random weights give almost zero logits, and softmax of zeros gives a uniform distribution.</p>
</div>
<div class="step-panel" data-focus="curve" data-on="axes start curve">
<div class="step-kicker">Step 3 · the drop</div>
<h4>Most of the training happens between epochs 10 and 50</h4>
<p>Until the tenth epoch the curve is almost horizontal: the gradients are proportional to the vectors themselves, and those are still tiny. As soon as the lengths grow, training speeds up sharply.</p>
</div>
<div class="step-panel" data-focus="plateau" data-on="axes curve plateau">
<div class="step-kicker">Step 4 · plateau</div>
<h4>After epoch 100 almost nothing changes</h4>
<p>From epoch 250 to epoch 3000 the loss falls from 0.9222 to 0.9182, four thousandths in 2750 passes. The reason it stopped has nothing to do with the learning rate or the number of epochs.</p>
</div>
<div class="step-panel" data-focus="limit" data-on="axes curve plateau limit">
<div class="step-kicker">Step 5 · limit</div>
<h4>The model has hit the uncertainty of the language itself</h4>
<p>In our corpus the word “the” has five different neighbors, each occurring once. The best the model can do is give each of them 1/5. The average loss of such a perfect predictor equals the conditional entropy 0.9092, and our 0.9187 is almost indistinguishable from it.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · how much is left</div>
<div class="worked-grid">
<div class="worked-cell">
<span>At the start</span>
<div class="math-display worked-math" data-tex="J = 2.0782"></div>
</div>
<div class="worked-cell worked-result">
<span>After</span>
<div class="math-display worked-math" data-tex="J = 0.9187 \ \ (\text{limit } 0.9092)"></div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> out of the available 1.1690 the model took 1.1595, that is, 99.2 %. On such a tiny corpus three numbers per word easily describe everything there is.</p>
</div>
</div>
<div class="step-panel" data-focus="bars" data-on="axes curve limit bars">
<div class="step-kicker">Step 6 · what exactly was learned</div>
<h4>The model reproduced the empirical frequencies</h4>
<p>The five words that really stood next to “the” got about 0.2 each, which is their share in the corpus. The words “should”, “the” and “who” never occurred next to “the”, and they got about zero. The model has fitted a conditional distribution; there is no “understanding” here.</p>
</div>
<div class="step-panel" data-focus="note" data-on="bars note">
<div class="step-kicker">Step 7 · conclusion</div>
<h4>Identical neighbors give identical vectors</h4>
<p>This is the distributional hypothesis in its limiting case. The model tells words apart only by their distribution of neighbors, so two words with literally the same contexts become indistinguishable. On a real corpus contexts never match completely, and the cosine comes out high but not equal to one.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  A general rule follows from this. The model sees a word only through the set of its neighbors, so the distance between vectors reflects the similarity of contexts, not the similarity of meanings. Usually these are the same thing, but not always: “good” and “terrible” have almost the same contexts, and on real corpora the cosine between them turns out high. Antonyms remain a known weakness of distributional vectors, and neither the corpus size nor the dimension fixes it.
</p>

<div class="callout">
<strong>Key point of this part:</strong> training converges to the conditional distribution of neighbors, and its quality is limited by the entropy of the language itself; the only information that gets into the vectors is who stands next to whom.
</div>

---

## Part 8. Why softmax had to go

<p>
  Everything we have computed so far works but does not scale. The problem is the denominator: to get one probability you have to go through the whole vocabulary, and to make one training step you have to update all <code>V</code> rows of the matrix <code>U</code>. For a toy vocabulary of eight words that is eight dot products, for a real one it is a hundred thousand, and this happens on each of billions of pairs.
</p>

<p>
  The solution proposed in the second 2013 paper is to replace the task. Instead of “which of the <code>V</code> words is nearby”, the model is trained to answer the question “is this word pair real or fake”. This is already binary classification, and it needs no normalization over the vocabulary.
</p>

<div class="math-display" data-tex="J_{ns} = -\log \sigma(u_o^{\top} v_c) \; - \sum_{n=1}^{k} \log \sigma(-u_n^{\top} v_c)"></div>

<p>
  The first term pulls up the dot product with the real neighbor, the other <code>k</code> terms push down the products with randomly chosen words. Only <code>k + 1</code> rows of <code>U</code> are updated instead of <code>V</code>. The usual choice is <code>k = 5…20</code> on small corpora and <code>k = 2…5</code> on large ones.
</p>

<p>Let’s see step by step what this costs and how the “fakes” are chosen.</p>

<div class="stage" id="stageNg" tabindex="0">
<div class="stage-figure">
<svg aria-label="Full softmax versus negative sampling: the cost of an update and the distribution of negative examples" id="ng" role="img" viewbox="0 0 960 560">
<style>
    #ng { font-family: Helvetica, Arial, sans-serif; }
    #ng .bx  { fill: #F0F6FC; stroke: #3576C0; stroke-width: 1.6; }
    #ng .by  { fill: #FFFBEB; stroke: #C29E08; stroke-width: 1.6; }
    #ng .rowr{ fill: #FFF2F2; stroke: #C30B0A; stroke-width: 1.4; }
    #ng .rowg{ fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ng .rowu{ fill: #FFFFFF; stroke: #C7C2B8; stroke-width: 1; }
    #ng .cap  { font-size: 13px; fill: #5E5850; }
    #ng .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #ng .lbl  { font-size: 15px; fill: #111111; }
    #ng .num  { font-size: 13px; fill: #111111; text-anchor: middle; }
    #ng .numb { font-size: 13px; fill: #3576C0; text-anchor: middle; }
    #ng .red  { font-size: 13px; fill: #C30B0A; }
    #ng .grn  { font-size: 13px; fill: #5E8F1A; }
    #ng .ttl  { font-size: 16px; fill: #111111; font-weight: bold; }
    #ng .wlbl { font-size: 13px; fill: #5E5850; text-anchor: end; }
    #ng .edge { stroke: #C30B0A; stroke-width: 1.4; fill: none; }
    #ng .sep  { stroke: #E0DDD3; stroke-width: 1.2; }
    #ng .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="ng-arw" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"></path>
</marker>
</defs>
<g data-key="soft">
<rect class="bx" height="248" rx="9" width="410" x="40" y="60"></rect>
<text class="ttl" x="56" y="88">full softmax</text>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="106"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="115" y2="115"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="128"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="137" y2="137"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="150"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="159" y2="159"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="172"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="181" y2="181"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="194"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="203" y2="203"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="216"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="225" y2="225"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="238"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="247" y2="247"></line>
<rect class="rowu" height="18" rx="3" width="140" x="60" y="260"></rect>
<line class="edge" marker-end="url(#ng-arw)" x1="208" x2="246" y1="269" y2="269"></line>
<text class="cap" x="66" y="119">u for man</text>
<text class="cap" x="66" y="273">u for who</text>
<text class="red" x="256" y="150">all V rows</text>
<text class="red" x="256" y="170">are recomputed</text>
<text class="red" x="256" y="190">on every pair</text>
<text class="cap" x="60" y="298">the denominator needs V dot products</text>
</g>
<g data-key="ns">
<rect class="bx" height="248" rx="9" width="430" x="490" y="60"></rect>
<text class="ttl" x="506" y="88">negative sampling, k = 2</text>
<text class="cap" x="506" y="108">the task is replaced: tell a real pair from a fake</text>
</g>
<g data-key="pos">
<rect class="rowg" height="34" rx="6" width="170" x="510" y="122"></rect>
<text class="lbl" x="522" y="144">who: real</text>
<text class="grn" x="694" y="138">σ(u·v) = 0.4948</text>
<text class="cap" x="694" y="156">want it closer to 1</text>
</g>
<g data-key="neg">
<rect class="rowr" height="34" rx="6" width="170" x="510" y="172"></rect>
<text class="lbl" x="522" y="194">sword: noise</text>
<text class="red" x="694" y="188">σ(−u·v) = 0.4924</text>
<rect class="rowr" height="34" rx="6" width="170" x="510" y="216"></rect>
<text class="lbl" x="522" y="238">man: noise</text>
<text class="red" x="694" y="232">σ(−u·v) = 0.4896</text>
<text class="cap" x="694" y="250">want it closer to 1</text>
</g>
<g data-key="jns">
<text class="lbl" x="506" y="278">J = 0.7036 + 0.7084 + 0.7142 = 2.1262</text>
<text class="cap" x="506" y="298">12 numbers change instead of 27</text>
</g>
<g data-key="uni">
<text class="cap" x="30" y="342">where the fakes come from: words are drawn not by frequency but by frequency to the power 3/4 (normalized by the sum)</text>
<line class="sep" x1="40" x2="920" y1="352" y2="352"></line>
<text class="wlbl" x="140" y="374">word</text>
<text class="wlbl" x="140" y="404">share in corpus</text>
<text class="wlbl" x="140" y="434">share⁰′⁷⁵</text>
<text class="num" x="197" y="374">man</text>
<text class="num" x="197" y="404">0.1000</text>
<text class="num" x="197" y="434">0.1078</text>
<text class="num" x="292" y="374">passes</text>
<text class="num" x="292" y="404">0.1000</text>
<text class="num" x="292" y="434">0.1078</text>
<text class="num" x="387" y="374">sentence</text>
<text class="num" x="387" y="404">0.1000</text>
<text class="num" x="387" y="434">0.1078</text>
<text class="num" x="482" y="374">should</text>
<text class="num" x="482" y="404">0.1000</text>
<text class="num" x="482" y="434">0.1078</text>
<text class="num" x="577" y="374">swing</text>
<text class="num" x="577" y="404">0.1000</text>
<text class="num" x="577" y="434">0.1078</text>
<text class="num" x="672" y="374">sword</text>
<text class="num" x="672" y="404">0.1000</text>
<text class="num" x="672" y="434">0.1078</text>
<text class="num" x="767" y="374">the</text>
<text class="num" x="767" y="404">0.3000</text>
<text class="numb" x="767" y="434">0.2456</text>
<text class="num" x="862" y="374">who</text>
<text class="num" x="862" y="404">0.1000</text>
<text class="num" x="862" y="434">0.1078</text>
</g>
<g data-key="cost">
<rect class="by" height="80" rx="9" width="880" x="40" y="450"></rect>
<text class="lbl" x="56" y="474">measured on one core, V = 100 000, N = 300, one step on one pair</text>
<text class="cap" x="56" y="496">full softmax: 33 571 µs   ·   negative sampling with k = 5: 13.2 µs   ·   a factor of 2541</text>
<text class="cap" x="56" y="518">a billion pairs: 388 days versus 3.7 hours</text>
</g>
<text class="legend" x="30" y="550">green: real pair · red: negative example and cost · blue: smoothed share of the frequent word</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="soft" data-on="soft">
<div class="step-kicker">Step 1 · problem</div>
<h4>The softmax denominator depends on the whole vocabulary</h4>
<p>To compute the probability of one word, you have to add up the exponentials over all <code>V</code>. Because of this all the rows of <code>U</code> take part in both the forward and the backward pass, even those that have nothing to do with the pair.</p>
</div>
<div class="step-panel" data-focus="cost" data-on="soft cost">
<div class="step-kicker">Step 2 · what it costs</div>
<h4>Thirty-three milliseconds per pair</h4>
<p>With a vocabulary of a hundred thousand words and <code>N = 300</code>, one step of full softmax takes 33.6 ms. A corpus of a billion pairs, an ordinary size for word2vec, would take more than a year of nonstop computing. In this form the method is unusable.</p>
</div>
<div class="step-panel" data-focus="ns" data-on="soft ns">
<div class="step-kicker">Step 3 · swapping the task</div>
<h4>Instead of “which of V” we ask “is the pair real or not”</h4>
<p>The multiclass task is replaced by a set of binary ones. The model no longer outputs a distribution; it answers the question “did these two words occur next to each other”, and a sigmoid is used instead of softmax.</p>
</div>
<div class="step-panel" data-focus="pos" data-on="soft ns pos">
<div class="step-kicker">Step 4 · positive example</div>
<h4>We pull the real pair toward one</h4>
<p>For the pair <code>(passes, who)</code> we compute <code>σ(u_who · v_passes)</code>. Right now it is 0.4948: the model does not tell it apart from a random pair. The loss is <code>−log 0.4948 = 0.7036</code>.</p>
</div>
<div class="step-panel" data-focus="neg" data-on="soft ns pos neg">
<div class="step-kicker">Step 5 · negative examples</div>
<h4>We declare k random words to be wrong neighbors</h4>
<p>We took “sword” and “man” and asked for <code>σ(−u·v)</code> to be close to one, that is, for the dot product to be negative. Neither of these words really stood next to “passes”, but nobody is going to check: with a large vocabulary a random word is almost certainly not a neighbor.</p>
</div>
<div class="step-panel" data-focus="jns" data-on="soft ns pos neg jns">
<div class="step-kicker">Step 6 · loss and gradient</div>
<h4>Three terms instead of a sum over the vocabulary</h4>
<p>The gradient with respect to the center vector is <code>(σ(u_o·v) − 1)·u_o + Σ σ(u_n·v)·u_n</code>: the same pull and push as in softmax, but from only three words instead of eight thousand.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · the same pair passes → who</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Full softmax</span>
<div class="math-display worked-math" data-tex="-\log \hat{y}_{who} = 2.1169"></div>
</div>
<div class="worked-cell worked-result">
<span>Negative sampling</span>
<div class="math-display worked-math" data-tex="J_{ns} = 2.1262"></div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> the numbers almost match, but this is a coincidence: with random initialization all the sigmoids are about 0.5, and <code>3·(−log 0.5) = 2.079</code>. These quantities are computed differently, and their optima differ too.</p>
</div>
</div>
<div class="step-panel" data-focus="uni" data-on="soft uni cost">
<div class="step-kicker">Step 7 · where the fakes come from</div>
<h4>Frequency to the power 3/4</h4>
<p>If words are drawn uniformly, rare words get too much attention; if they are drawn by frequency, almost all the negative examples will be prepositions. The authors found the power 3/4 empirically: in our corpus the share of the word “the” falls from 0.3000 to 0.2456, and the share of each rare word grows from 0.1000 to 0.1078.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-yellow">
<strong>The second frequency trick: subsampling.</strong> The word “the” spoils the choice of negative examples, and it also gets into positive pairs more often than any other word while telling us almost nothing. So frequent words are dropped from the corpus with probability <span class="math-inline" data-tex="1 - \sqrt{t/f(w)}"></span>. With the standard <span class="math-inline" data-tex="t = 10^{-3}"></span> and the share of “the” in our corpus equal to 0.3, this gives 0.9423: nine out of ten occurrences will not take part in training. Rare words with <span class="math-inline" data-tex="f(w) &lt; t"></span> are never dropped.
</div>

<div class="callout-red">
<strong>What we paid for this.</strong> Negative sampling does not optimize the same function as softmax. As Levy and Goldberg showed, its optimum corresponds to the PMI matrix shifted by <code>log k</code>, not to the original conditional distribution, so the model is no longer probabilistic. In practice this does no harm, because the vectors are needed for comparing words, not for predicting them. But after switching to negative sampling it is no longer correct to say “word2vec estimates <span class="math-inline" data-tex="P(o \mid c)"></span>”.
</div>

### Two more ways around softmax

<p>
  Negative sampling is not the only way out. Even earlier, Collobert and Weston (2008) proposed not to compute probabilities at all: the network gives a text window a score, and the real window must score higher than a corrupted one in which the center word is replaced by a random word.
</p>

<div class="stage" id="stage-s50" tabindex="0"><div class="stage-figure"><svg aria-label="Contrastive estimation" class="sd" id="s50" role="img" style="max-width:1030px;margin:0 auto" viewbox="8 -4 954 292">
<style>#s50 { font-family: Helvetica, Arial, sans-serif; } #s50 text { fill: #111111; }</style>
<defs><marker id="s50-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="ttl" data-only="1"><foreignobject height="40" width="440" x="20" y="8"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Positive:</b> <i>He sat <span style="color:#2020E0">on</span> a chair</i></p></div></foreignobject><foreignobject height="40" width="460" x="490" y="8"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Negative:</b> <i>He sat <span style="color:#F01010">abracadabra</span> a chair</i></p></div></foreignobject></g>
<g data-key="nets" data-only="1" style=""><line marker-end="url(#s50-a)" stroke="#5E5850" stroke-width="2" x1="240" x2="240" y1="128" y2="82"></line><foreignobject height="26" width="36" x="222" y="52"><div class="svg-math svg-math-md svg-math-center" data-tex="s" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="110" x="244" y="94"><div class="svg-math svg-math-sm" data-tex="W_{out}\in\mathbb{R}^{h\times|1|}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EAF2FB" height="26" rx="5" stroke="#3576C0" stroke-width="1" width="260" x="110" y="128"></rect><line stroke="#fff" stroke-width="1" x1="138.9" x2="138.9" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="167.8" x2="167.8" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="196.7" x2="196.7" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="225.6" x2="225.6" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="254.4" x2="254.4" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="283.3" x2="283.3" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="312.2" x2="312.2" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="341.1" x2="341.1" y1="128" y2="154"></line><text font-size="15" text-anchor="middle" x="124.4" y="146.0">.</text><text font-size="15" text-anchor="middle" x="153.3" y="146.0">.</text><text font-size="15" text-anchor="middle" x="182.2" y="146.0">.</text><text font-size="15" text-anchor="middle" x="211.1" y="146.0">.</text><text font-size="15" text-anchor="middle" x="240.0" y="146.0">.</text><text font-size="15" text-anchor="middle" x="268.9" y="146.0">.</text><text font-size="15" text-anchor="middle" x="297.8" y="146.0">.</text><text font-size="15" text-anchor="middle" x="326.7" y="146.0">.</text><text font-size="15" text-anchor="middle" x="355.6" y="146.0">.</text><line stroke="#3576C0" stroke-width="1.2" x1="110" x2="140" y1="154" y2="226"></line><line stroke="#3576C0" stroke-width="1.2" x1="370" x2="340" y1="154" y2="226"></line><foreignobject height="22" width="100" x="190" y="158"><div class="svg-math svg-math-sm svg-math-center" data-tex="W_h\;\in" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="100" x="190" y="178"><div class="svg-math svg-math-sm svg-math-center" data-tex="\mathbb{R}^{2d\times h}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="165" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="265" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_w" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="22" rx="5" stroke="#5E5850" stroke-width="1" width="200" x="140" y="226"></rect><line stroke="#5E5850" stroke-width="1" x1="240.0" x2="240.0" y1="226" y2="248"></line><text font-size="15" text-anchor="middle" x="190.0" y="242.0"></text><text font-size="15" text-anchor="middle" x="290.0" y="242.0"></text><text font-size="17" font-style="italic" text-anchor="middle" x="190" y="272">sat</text><text font-size="17" font-style="italic" text-anchor="middle" x="290" y="272">on</text><line marker-end="url(#s50-a)" stroke="#5E5850" stroke-width="2" x1="720" x2="720" y1="128" y2="82"></line><foreignobject height="26" width="36" x="702" y="52"><div class="svg-math svg-math-md svg-math-center" data-tex="s_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="110" x="724" y="94"><div class="svg-math svg-math-sm" data-tex="W_{out}\in\mathbb{R}^{h\times|1|}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EAF2FB" height="26" rx="5" stroke="#3576C0" stroke-width="1" width="260" x="590" y="128"></rect><line stroke="#fff" stroke-width="1" x1="618.9" x2="618.9" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="647.8" x2="647.8" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="676.7" x2="676.7" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="705.6" x2="705.6" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="734.4" x2="734.4" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="763.3" x2="763.3" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="792.2" x2="792.2" y1="128" y2="154"></line><line stroke="#fff" stroke-width="1" x1="821.1" x2="821.1" y1="128" y2="154"></line><text font-size="15" text-anchor="middle" x="604.4" y="146.0">.</text><text font-size="15" text-anchor="middle" x="633.3" y="146.0">.</text><text font-size="15" text-anchor="middle" x="662.2" y="146.0">.</text><text font-size="15" text-anchor="middle" x="691.1" y="146.0">.</text><text font-size="15" text-anchor="middle" x="720.0" y="146.0">.</text><text font-size="15" text-anchor="middle" x="748.9" y="146.0">.</text><text font-size="15" text-anchor="middle" x="777.8" y="146.0">.</text><text font-size="15" text-anchor="middle" x="806.7" y="146.0">.</text><text font-size="15" text-anchor="middle" x="835.6" y="146.0">.</text><line stroke="#3576C0" stroke-width="1.2" x1="590" x2="620" y1="154" y2="226"></line><line stroke="#3576C0" stroke-width="1.2" x1="850" x2="820" y1="154" y2="226"></line><foreignobject height="22" width="100" x="670" y="158"><div class="svg-math svg-math-sm svg-math-center" data-tex="W_h\;\in" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="100" x="670" y="178"><div class="svg-math svg-math-sm svg-math-center" data-tex="\mathbb{R}^{2d\times h}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="645" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="24" width="50" x="745" y="200"><div class="svg-math svg-math-sm svg-math-center" data-tex="v_w" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="22" rx="5" stroke="#5E5850" stroke-width="1" width="200" x="620" y="226"></rect><line stroke="#5E5850" stroke-width="1" x1="720.0" x2="720.0" y1="226" y2="248"></line><text font-size="15" text-anchor="middle" x="670.0" y="242.0"></text><text font-size="15" text-anchor="middle" x="770.0" y="242.0"></text><text font-size="17" font-style="italic" text-anchor="middle" x="670" y="272">sat</text><text font-size="17" font-style="italic" text-anchor="middle" x="770" y="272">abracadabra</text></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="ttl" data-on="ttl"><div class="step-kicker">Step 1 of 2</div><h4>The positive and the corrupted window</h4><p>The idea of Collobert and Weston (2008): take a real text window and the same window with the center word replaced by a random one.</p></div>
<div class="step-panel" data-focus="nets" data-on="ttl nets b1 b2 b3 b4 b5 b6"><div class="step-kicker">Step 2 of 2</div><h4>The network outputs one number, a score</h4><p>The same network sits above each window: a concatenation of the vectors <span class="math-inline" data-tex="v_c"></span> and <span class="math-inline" data-tex="v_w"></span> (hence <span class="math-inline" data-tex="2d"></span> at the input), a hidden layer, and a linear output into one number. On the left is the score of the real window <span class="math-inline" data-tex="s"></span>, on the right the score of the corrupted one <span class="math-inline" data-tex="s_c"></span>. There is no softmax here.</p><div class="slide-points"><ul><li>We want <span class="math-inline" data-tex="s"></span> to be greater than <span class="math-inline" data-tex="s_c"></span></li></ul></div><p>The real window must score higher than the corrupted one.</p><div class="slide-points"><ul><li>Fine, let’s try to maximize <span class="math-inline" data-tex="s - s_c"></span></li></ul></div><p>We could maximize the difference, but it can be inflated without limit simply by scaling up the weights.</p><div class="slide-points"><ul><li>But we would like the difference to be at least <span class="math-inline" data-tex="m"></span></li></ul></div><p>It is enough for the real window to beat the corrupted one by <span class="math-inline" data-tex="m"></span>.</p><div class="slide-points"><ul><li>Then we can maximize <span class="math-inline" data-tex="s - (s_c + m)"></span></li></ul></div><p>The term <span class="math-inline" data-tex="m"></span> shifts the target.</p><p>Then the example teaches nothing.</p><div class="slide-points"><ul><li>And if <span class="math-inline" data-tex="s &gt; s_c + m"></span>? <i>(do nothing)</i></li></ul></div><p>Pairs that are already separated with a margin should give no gradient.</p><div class="slide-points"><div class="math-display" data-tex="\min \;\; \max(0,\, m-(s-s_c))"></div></div><p>So we minimize <span class="math-inline" data-tex="\max(0,\, m-(s-s_c))"></span>: there is a penalty while the gap is smaller than <span class="math-inline" data-tex="m"></span>, and it disappears once the gap is reached.</p></div>
</div>
</div>

<p>
  The third way keeps an honest distribution over the vocabulary but computes it faster. The words are placed in the leaves of a binary tree, and the probability of a word equals the product of the probabilities of the turns on the path from the root. A path of length <span class="math-inline" data-tex="\log_2 |V|"></span> replaces the sum over all <span class="math-inline" data-tex="|V|"></span> words: for a vocabulary of 100 000 words that is about 17 sigmoids.
</p>

<div class="stage" id="stage-s53" tabindex="0"><div class="stage-figure"><svg aria-label="Hierarchical softmax: tree and path" class="sd" id="s53" role="img" style="max-width:570px;margin:0 auto" viewbox="-2 18 528 493">
<style>#s53 { font-family: Helvetica, Arial, sans-serif; } #s53 text { fill: #111111; }</style>
<defs><marker id="s53-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="redout" data-only="1"><rect fill="#FCEBEA" height="28" rx="5" stroke="#C30B0A" stroke-width="1" width="400" x="79" y="226"></rect><line stroke="#fff" stroke-width="1" x1="112.3" x2="112.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="145.7" x2="145.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="179.0" x2="179.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="212.3" x2="212.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="245.7" x2="245.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="279.0" x2="279.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="312.3" x2="312.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="345.7" x2="345.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="379.0" x2="379.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="412.3" x2="412.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="445.7" x2="445.7" y1="226" y2="254"></line><text font-size="16" text-anchor="middle" x="95.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="129.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="162.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="195.7" y="245.0">1</text><text font-size="16" text-anchor="middle" x="229.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="262.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="295.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="329.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="362.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="395.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="429.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="462.3" y="245.0">.</text><text font-size="15" font-style="italic" style="fill:#FF8080" text-anchor="middle" x="196" y="272">on</text><line stroke="#C30B0A" stroke-width="1.2" x1="79" x2="120" y1="254" y2="330"></line><line stroke="#C30B0A" stroke-width="1.2" x1="479" x2="440" y1="254" y2="330"></line><rect fill="#EAF2FB" height="28" rx="5" stroke="#3576C0" stroke-width="1" width="320" x="120" y="330"></rect><line stroke="#fff" stroke-width="1" x1="152.0" x2="152.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="184.0" x2="184.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="216.0" x2="216.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="248.0" x2="248.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="280.0" x2="280.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="312.0" x2="312.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="344.0" x2="344.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="376.0" x2="376.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="408.0" x2="408.0" y1="330" y2="358"></line><text font-size="15" text-anchor="middle" x="136.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="168.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="200.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="232.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="264.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="296.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="328.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="360.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="392.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="424.0" y="349.0">.</text><foreignobject height="24" width="70" x="444" y="332"><div class="svg-math svg-math-sm" data-tex="h = v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><line stroke="#3576C0" stroke-width="1.2" x1="120" x2="150" y1="358" y2="440"></line><line stroke="#3576C0" stroke-width="1.2" x1="440" x2="410" y1="358" y2="440"></line><rect fill="#fff" height="26" rx="5" stroke="#5E5850" stroke-width="1" width="259.98" x="150" y="440"></rect><line stroke="#5E5850" stroke-width="1" x1="187.14" x2="187.14" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="224.28" x2="224.28" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="261.42" x2="261.42" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="298.56" x2="298.56" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="335.7" x2="335.7" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="372.84000000000003" x2="372.84000000000003" y1="440" y2="466"></line><text font-size="15" text-anchor="middle" x="168.57" y="458.0">0</text><text font-size="15" text-anchor="middle" x="205.71" y="458.0">1</text><text font-size="15" text-anchor="middle" x="242.85" y="458.0">0</text><text font-size="15" text-anchor="middle" x="279.99" y="458.0">...</text><text font-size="15" text-anchor="middle" x="317.13" y="458.0">0</text><text font-size="15" text-anchor="middle" x="354.27" y="458.0">0</text><text font-size="15" text-anchor="middle" x="391.40999999999997" y="458.0">0</text><text font-size="18" font-style="italic" text-anchor="middle" x="280" y="494">sat</text><foreignobject height="50" width="260" x="200" y="170"><div class="svg-math svg-math-md svg-math-center" data-tex="max\,\dfrac{e^{v_c^Tu_w}}{\sum_{|V|}e^{v_c^Tu_w}}" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="tree" data-only="1" style=""><rect fill="#F1EEE6" height="28" rx="5" stroke="#DDD8CC" stroke-width="1" width="400" x="79" y="226"></rect><line stroke="#fff" stroke-width="1" x1="112.3" x2="112.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="145.7" x2="145.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="179.0" x2="179.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="212.3" x2="212.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="245.7" x2="245.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="279.0" x2="279.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="312.3" x2="312.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="345.7" x2="345.7" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="379.0" x2="379.0" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="412.3" x2="412.3" y1="226" y2="254"></line><line stroke="#fff" stroke-width="1" x1="445.7" x2="445.7" y1="226" y2="254"></line><text font-size="16" text-anchor="middle" x="95.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="129.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="162.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="195.7" y="245.0">1</text><text font-size="16" text-anchor="middle" x="229.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="262.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="295.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="329.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="362.3" y="245.0">.</text><text font-size="16" text-anchor="middle" x="395.7" y="245.0">.</text><text font-size="16" text-anchor="middle" x="429.0" y="245.0">.</text><text font-size="16" text-anchor="middle" x="462.3" y="245.0">.</text><text font-size="15" font-style="italic" style="fill:#FF8080" text-anchor="middle" x="196" y="272">on</text><line stroke="#C30B0A" stroke-width="1.2" x1="79" x2="120" y1="254" y2="330"></line><line stroke="#C30B0A" stroke-width="1.2" x1="479" x2="440" y1="254" y2="330"></line><rect fill="#EAF2FB" height="28" rx="5" stroke="#3576C0" stroke-width="1" width="320" x="120" y="330"></rect><line stroke="#fff" stroke-width="1" x1="152.0" x2="152.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="184.0" x2="184.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="216.0" x2="216.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="248.0" x2="248.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="280.0" x2="280.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="312.0" x2="312.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="344.0" x2="344.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="376.0" x2="376.0" y1="330" y2="358"></line><line stroke="#fff" stroke-width="1" x1="408.0" x2="408.0" y1="330" y2="358"></line><text font-size="15" text-anchor="middle" x="136.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="168.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="200.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="232.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="264.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="296.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="328.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="360.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="392.0" y="349.0">.</text><text font-size="15" text-anchor="middle" x="424.0" y="349.0">.</text><foreignobject height="24" width="70" x="444" y="332"><div class="svg-math svg-math-sm" data-tex="h = v_c" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><line stroke="#3576C0" stroke-width="1.2" x1="120" x2="150" y1="358" y2="440"></line><line stroke="#3576C0" stroke-width="1.2" x1="440" x2="410" y1="358" y2="440"></line><rect fill="#fff" height="26" rx="5" stroke="#5E5850" stroke-width="1" width="259.98" x="150" y="440"></rect><line stroke="#5E5850" stroke-width="1" x1="187.14" x2="187.14" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="224.28" x2="224.28" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="261.42" x2="261.42" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="298.56" x2="298.56" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="335.7" x2="335.7" y1="440" y2="466"></line><line stroke="#5E5850" stroke-width="1" x1="372.84000000000003" x2="372.84000000000003" y1="440" y2="466"></line><text font-size="15" text-anchor="middle" x="168.57" y="458.0">0</text><text font-size="15" text-anchor="middle" x="205.71" y="458.0">1</text><text font-size="15" text-anchor="middle" x="242.85" y="458.0">0</text><text font-size="15" text-anchor="middle" x="279.99" y="458.0">...</text><text font-size="15" text-anchor="middle" x="317.13" y="458.0">0</text><text font-size="15" text-anchor="middle" x="354.27" y="458.0">0</text><text font-size="15" text-anchor="middle" x="391.40999999999997" y="458.0">0</text><text font-size="18" font-style="italic" text-anchor="middle" x="280" y="494">sat</text><line stroke="#5E5850" stroke-width="1.5" x1="278" x2="139" y1="42" y2="103"></line><line stroke="#5E5850" stroke-width="1.5" x1="278" x2="414" y1="42" y2="103"></line><line stroke="#5E5850" stroke-width="1.5" x1="139" x2="106" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="139" x2="176" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="414" x2="380" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="414" x2="451" y1="103" y2="159"></line><line stroke="#5E5850" stroke-width="1.5" x1="106" x2="87" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="106" x2="123" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="176" x2="159" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="176" x2="193" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="380" x2="360" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="380" x2="397" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="451" x2="433" y1="159" y2="196"></line><line stroke="#5E5850" stroke-width="1.5" x1="451" x2="470" y1="159" y2="196"></line><circle cx="278" cy="42" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="139" cy="103" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="414" cy="103" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="106" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="176" cy="159" fill="#EAF2FB" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="380" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="451" cy="159" fill="#fff" r="10" stroke="#3576C0" stroke-width="1.6"></circle><circle cx="87" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="123" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="159" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="193" cy="206" fill="#FCEBEA" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="360" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="397" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="433" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><circle cx="470" cy="206" fill="#fff" r="10" stroke="#C30B0A" stroke-width="1.6"></circle><text font-size="18" text-anchor="middle" x="275" y="210">.     .     .     .</text></g>
<g data-key="pi" data-only="1" style=""><foreignobject height="22" width="120" x="150" y="32"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_1 = 1" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="120" x="10" y="93"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_2 = 0" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><foreignobject height="22" width="120" x="190" y="149"><div class="svg-math svg-math-sm" data-tex="\color{#8080FF}\pi(on)_3 = 0" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="u" data-only="1" style=""><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="40" x="300" y="36"></rect><foreignobject height="22" width="30" x="342" y="30"><div class="svg-math svg-math-sm" data-tex="u_1" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="40" x="160" y="97"></rect><foreignobject height="22" width="30" x="202" y="91"><div class="svg-math svg-math-sm" data-tex="u_2" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject><rect fill="#EFECE4" height="11" rx="2.8" stroke="#5E5850" stroke-width="1.4" width="34" x="466" y="164"></rect><foreignobject height="22" width="30" x="466" y="174"><div class="svg-math svg-math-sm" data-tex="u_V" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="redout b1" data-on="redout b1"><div class="step-kicker">Step 1 of 4</div><h4>Starting point: ordinary softmax</h4><div class="slide-points"><ul><li>Build a binary tree with <span class="math-inline" data-tex="|V|"></span> leaves, one for each word in the vocabulary</li></ul></div><p>At the bottom is the familiar network: sat → hidden layer <span class="math-inline" data-tex="h = v_c"></span> → red output over the whole vocabulary, where the correct word on is marked with a one. The formula above the output is that expensive softmax. We will replace this output with a tree.</p></div>
<div class="step-panel" data-focus="tree" data-on="b1 tree b2 b3"><div class="step-kicker">Step 2 of 4</div><h4>A tree instead of the output layer</h4><p>The output layer has turned gray: it is no longer computed. Above it is a binary tree whose leaves are the vocabulary words (red circles); the filled leaf is on.</p><div class="slide-points"><ul><li>A single path leads from the root to each leaf</li></ul></div><p>In a tree there is only one path from the root to a leaf, so choosing a word is the same as choosing a path.</p><div class="slide-points"><ul><li>Let <span class="math-inline" data-tex="l(w_1), l(w_2), \dots, l(w_p)"></span> be the nodes on the path from the root to <span class="math-inline" data-tex="w"></span></li></ul></div><p>For on these are the three filled blue nodes: the root, its left child and the right child of that one.</p></div>
<div class="step-panel" data-focus="pi" data-on="b1 tree b2 b3 pi"><div class="step-kicker">Step 3 of 4</div><h4>The path code: a vector of turns</h4><div class="slide-points"><ul><li>Let <span class="math-inline" data-tex="\pi(w)"></span> be a binary vector such that:</li></ul><div><table class="cases"><tbody><tr><td><span class="math-inline" data-tex="\pi(w)_k = 1"></span></td><td>the path turns left at node <span class="math-inline" data-tex="l(w_k)"></span></td></tr><tr><td><span class="math-inline" data-tex="\phantom{\pi(w)_k} = 0"></span></td><td><i>otherwise</i></td></tr></tbody></table></div></div><p>The code of the path to on is written to the left of the nodes: first left (1), then right (0), then right again (0). The length of the vector equals the depth of the leaf.</p></div>
<div class="step-panel" data-focus="u" data-on="b1 tree b2 b3 pi u b6"><div class="step-kicker">Step 4 of 4</div><h4>Vectors of the internal nodes</h4><div class="slide-points"><ul><li>Finally, each internal node is assigned a vector <span class="math-inline" data-tex="u_i"></span></li></ul></div><p>The gray strips <span class="math-inline" data-tex="u_1"></span>, <span class="math-inline" data-tex="u_2"></span>, …, <span class="math-inline" data-tex="u_V"></span> are the trainable vectors of the nodes. They replace the vectors of the output words.</p><div class="slide-points"><ul><li>So the model parameters are <span class="math-inline" data-tex="\mathbf{W}_{context}"></span> and <span class="math-inline" data-tex="u_1, u_2, \dots, u_v"></span> (essentially as many parameters as before)</li></ul></div><p>A binary tree with <span class="math-inline" data-tex="|V|"></span> leaves has exactly <span class="math-inline" data-tex="|V|-1"></span> internal nodes, so there are almost as many node vectors as there were word vectors in <span class="math-inline" data-tex="W_{word}"></span>. Only the cost of the computation changes.</p></div>
</div>
</div>

<div class="callout">
<strong>Key point of this part:</strong> negative sampling changes the task from “predict one word out of a hundred thousand” to “tell a real pair from a few random ones”, and this replacement made word2vec trainable on internet-scale corpora.
</div>

---

## Part 9. Where “king − man + woman” comes from

<p>
  The best-known fact about word2vec is that its vectors support analogy arithmetic. Nobody put this property into the loss function, which only deals with predicting neighbors. It appears on its own, and the reason can be traced.
</p>

<p>
  Suppose we have two features, each of which changes the distribution of neighbors in a predictable way: “royalty” adds words about a throne and a country to the context, and “feminine” adds the pronoun “she” (and, in languages such as Russian, feminine verb endings). If these two changes are independent, the shifts of the vectors come out roughly independent too, and the four words line up into a parallelogram. An analogy states that the fourth vertex can be completed from the three known ones.
</p>

<div class="math-display" data-tex="v_{\text{king}} - v_{\text{man}} \approx v_{\text{queen}} - v_{\text{woman}} \quad \Longrightarrow \quad q = v_{\text{king}} - v_{\text{man}} + v_{\text{woman}} \approx v_{\text{queen}}"></div>

<p>
  Let’s check this on a second, specially built corpus. Twelve short chains of words such as <em>he king rules country</em> and <em>she woman goes on work</em> (the grammar is simplified: one token per word, no articles): 48 tokens, 19 words, window <code>m = 2</code>, embedding <code>N = 5</code>. The corpus is built so that “king” and “man” differ only in their “royal” neighbors, and “man” and “woman” only in the pronoun. We train the same model for 200 epochs and look at the result.
</p>

<div class="callout-blue">
<strong>About the picture below.</strong> This is not PCA. We took exactly two axes, the direction <code>king − man</code> and the part of the direction <code>woman − man</code> orthogonal to it, and projected the five-dimensional vectors onto this plane. This is fairer: the first two PCA components hold only 33 % and 22 % of the variance, and a picture in them would be almost random. Our four words lie almost entirely in the chosen plane: “queen” has 0.136 of its length of 2.465 outside the plane.
</div>

<div class="stage" id="stageAn" tabindex="0">
<div class="stage-figure">
<svg aria-label="The king-man-woman-queen analogy parallelogram in the plane of two directions" id="an" role="img" viewbox="0 0 960 560">
<style>
    #an { font-family: Helvetica, Arial, sans-serif; }
    #an .ax   { stroke: #5E5850; stroke-width: 1.4; fill: none; }
    #an .cap  { font-size: 13px; fill: #5E5850; }
    #an .capm { font-size: 13px; fill: #5E5850; text-anchor: middle; }
    #an .lbl  { font-size: 15px; fill: #111111; }
    #an .lblm { font-size: 15px; fill: #111111; text-anchor: middle; }
    #an .lble { font-size: 15px; fill: #111111; text-anchor: end; }
    #an .ttl  { font-size: 16px; fill: #111111; font-weight: bold; }
    #an .grn  { font-size: 13px; fill: #5E8F1A; }
    #an .red  { font-size: 13px; fill: #C30B0A; }
    #an .pt   { fill: #3576C0; }
    #an .ptg  { fill: #73B222; }
    #an .arb  { stroke: #3576C0; stroke-width: 2.2; fill: none; }
    #an .ary  { stroke: #C29E08; stroke-width: 2.2; fill: none; }
    #an .lead { stroke: #5E5850; stroke-width: 1; fill: none; }
    #an .circ { fill: none; stroke: #73B222; stroke-width: 1.8; stroke-dasharray: 5 4; }
    #an .legend { font-size: 13px; fill: #5E5850; }
  </style>
<defs>
<marker id="an-arb" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"></path>
</marker>
<marker id="an-ary" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"></path>
</marker>
<marker id="an-axm" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10">
<path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path>
</marker>
</defs>
<g data-key="plane">
<text class="cap" x="30" y="34">corpus B: 12 sentences, 48 tokens, 19 words, N = 5, trained for 200 epochs</text>
<line class="ax" marker-end="url(#an-axm)" x1="200" x2="566" y1="420" y2="420"></line>
<line class="ax" marker-end="url(#an-axm)" x1="200" x2="200" y1="420" y2="112"></line>
<text class="cap" x="300" y="480">axis 1: the “royalty” direction (king − man)</text>
<text class="cap" x="216" y="112">axis 2: the “feminine” direction</text>
</g>
<g data-key="four">
<circle class="pt" cx="200" cy="420" r="6"></circle>
<text class="lblm" x="200" y="448">man</text>
<circle class="pt" cx="470" cy="420" r="6"></circle>
<text class="lblm" x="470" y="448">king</text>
<circle class="pt" cx="193" cy="138" r="6"></circle>
<text class="lble" x="180" y="143">woman</text>
<circle class="pt" cx="488" cy="144" r="6"></circle>
<text class="lbl" x="508" y="170">queen</text>
</g>
<g data-key="shift1">
<line class="arb" marker-end="url(#an-arb)" x1="208" x2="462" y1="420" y2="420"></line>
<text class="capm" x="335" y="410">+ royalty, length 2.4578</text>
</g>
<g data-key="shift2">
<line class="arb" marker-end="url(#an-arb)" x1="201" x2="480" y1="138" y2="143"></line>
<text class="capm" x="340" y="130">the same shift, length 2.6910</text>
</g>
<g data-key="qq">
<line class="ary" marker-end="url(#an-ary)" x1="200" x2="194" y1="412" y2="146"></line>
<text class="lble" x="150" y="290">+ feminine</text>
<line class="ary" marker-end="url(#an-ary)" x1="470" x2="464" y1="412" y2="146"></line>
<text class="lbl" x="490" y="290">+ feminine</text>
<circle class="ptg" cx="463" cy="138" r="6"></circle>
<text class="lbl" x="200" y="96">q = king − man + woman</text>
<line class="lead" x1="447" x2="462" y1="100" y2="128"></line>
</g>
<g data-key="near">
<circle class="circ" cx="463" cy="138" r="32"></circle>
<text class="ttl" x="620" y="90">numbers after training</text>
<text class="grn" x="620" y="124">cos(q, queen) = 0.9944</text>
<text class="cap" x="620" y="146">and it is the nearest word of nineteen,</text>
<text class="cap" x="620" y="166">even without excluding the input words</text>
<text class="lbl" x="620" y="206">cos(king − man,</text>
<text class="lbl" x="640" y="228">queen − woman) = 0.9985</text>
<text class="lbl" x="620" y="266">cos(she − he,</text>
<text class="lbl" x="640" y="288">woman − man) = 0.9927</text>
<text class="cap" x="620" y="328">distance from q to “queen”: 0.272</text>
<text class="cap" x="620" y="348">while the vector itself is 2.4649 long</text>
</g>
<g data-key="caveat" data-only="1">
<text class="red" x="30" y="504">with N = 3 the analogy works in only 5 runs out of 10, with N = 5 and N = 8 in 10 out of 10</text>
<text class="red" x="30" y="524">the corpus is built on purpose: it is tiny, synthetic and symmetric in gender</text>
</g>
<text class="legend" x="30" y="548">blue: word vectors and the “royalty” shift · yellow: the “feminine” shift · green: result of the addition</text>
</svg>
</div>
<div class="stage-bar">
<button data-nav="prev" type="button">← Back</button>
<button data-nav="next" type="button">Next →</button>
<div class="stage-progress"></div>
<div class="stage-counter"></div>
</div>
<div class="stage-notes">
<div class="step-panel" data-focus="plane" data-on="plane">
<div class="step-kicker">Step 1 · coordinate system</div>
<h4>The two axes are chosen by hand, not found by a method</h4>
<p>Horizontal: the direction from “man” to “king”. Vertical: what is left of the direction to “woman” after subtracting the horizontal component. The origin coincides with the vector of the word “man”.</p>
</div>
<div class="step-panel" data-focus="four" data-on="plane four">
<div class="step-kicker">Step 2 · four words</div>
<h4>They already stand at the corners of a rectangle</h4>
<p>We did not ask for this: training saw only pairs of neighbors. The coordinates are (0; 0), (2.458; 0), (−0.066; 2.564) and (2.621; 2.508). The deviation of “queen” from the ideal corner is less than a tenth of the side length.</p>
</div>
<div class="step-panel" data-focus="shift1" data-on="plane four shift1">
<div class="step-kicker">Step 3 · first shift</div>
<h4>The difference of two vectors gives the “royalty” feature</h4>
<p>“king” differs from “man” in that “rules”, “country” and “throne” stand next to it instead of “plows”, “field” and “work”. The model has to separate their logits, and it does so by shifting the vector in one particular direction.</p>
</div>
<div class="step-panel" data-focus="shift2" data-on="plane four shift1 shift2">
<div class="step-kicker">Step 4 · the same shift in another pair</div>
<h4>The shift does not depend on what it is added to</h4>
<p>The pair “woman → queen” gives almost the same vector as “man → king”: the cosine between them is 0.9985. The lengths differ by 9 %, the directions hardly at all. This is why the figure comes out as a parallelogram.</p>
<div class="worked-example">
<div class="worked-label">Numeric example · three parallel directions</div>
<div class="worked-trace">
<div class="worked-trace-row">
<div class="worked-trace-name">royalty</div>
<div class="math-display worked-trace-math" data-tex="\cos(\text{king}-\text{man},\ \text{queen}-\text{woman}) = 0.9985"></div>
<div class="worked-trace-note">two pairs, one shift</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name">gender</div>
<div class="math-display worked-trace-math" data-tex="\cos(\text{she}-\text{he},\ \text{woman}-\text{man}) = 0.9927"></div>
<div class="worked-trace-note">the same feature in pronouns</div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> the “feminine” feature turned out to be the same direction for the pair of nouns and for the pair of pronouns, although the only thing that connects them is that they occur in the same positions of a sentence.</p>
</div>
</div>
<div class="step-panel" data-focus="qq" data-on="plane four shift1 shift2 qq">
<div class="step-kicker">Step 5 · addition</div>
<h4>Subtract the masculine, add the feminine</h4>
<p>If we subtract “man” from “king”, only royalty is left. If we add “woman”, that royalty moves to the feminine position. Geometrically: we go from “king” along the same yellow vector that leads from “man” to “woman”.</p>
</div>
<div class="step-panel" data-focus="near" data-on="four qq near">
<div class="step-kicker">Step 6 · a hit</div>
<h4>“queen” stands at the resulting point</h4>
<p>The word closest to <code>q</code> by cosine is “queen”, 0.9944, and this holds even without the usual trick of excluding the three input words from the candidates. The next candidate, “throne”, is far behind: 0.6201.</p>
</div>
<div class="step-panel" data-focus="caveat" data-on="four qq near caveat">
<div class="step-kicker">Step 7 · a caveat</div>
<h4>This corpus was built so that the analogy would work</h4>
<p>Twelve sentences with a perfectly symmetric structure are laboratory conditions. With <code>N = 3</code> there is no longer enough room for two independent directions, and the analogy breaks in half of the runs. Real corpora behave similarly: analogies work on frequent words and strong features and fall apart on the rest.</p>
</div>
</div>
</div>

<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-red">
<strong>About the famous example.</strong> The standard procedure for testing analogies excludes the three input words from the candidates. This matters: without the exclusion, the word closest to <code>q</code> in real models is very often “king” itself, because the subtraction and addition move the vector by less than the distance to its neighbors. Our toy corpus is a rare case where the correct answer wins even without the exclusion. Remember this when you see a demonstration of “king − man + woman = queen”: half of the effect there comes from the scoring rules.
</div>

<div class="callout">
<strong>Key point of this part:</strong> nobody built analogies into the model; they follow from the fact that a feature that changes the context of many words in the same way turns into the same shift of the vector. The arithmetic works exactly as well as this shift is constant.
</div>

## Part 10. GloVe: counts and training together

<p>
  Count-based methods look at the whole matrix at once but factorize it rigidly, with SVD. word2vec learns flexibly but sees the corpus window by window and does not know how many times a pair occurred in total. GloVe (Pennington, Socher, Manning, 2014) combines both approaches: the target comes from the global count matrix, and the vectors are trained by descent.
</p>
<p>
  Take the co-occurrence matrix from <a href="article.html?slug=word-vectors-count-based">the article about counts</a>: 11 words, a ±2 window, 192 pairs.
</p>

<div class="stage" id="stageGlove" tabindex="0">
  <div class="stage-figure">
<svg id="glv" viewBox="0 0 960 470" role="img" aria-label="GloVe: a cell of the co-occurrence matrix, the logarithm, the cell weight, the fit, and a caveat about the small corpus"><style>#glv { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="glv-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="glv-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="glv-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="glv-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="glv-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="mat"><rect x="16" y="14" width="380" height="420" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="40" font-size="12.22" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">MATRIX X FROM THE COUNTS ARTICLE, WINDOW ±2</text><text x="109" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">a</text><text x="135" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">ate</text><text x="161" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">bone</text><text x="187" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">cat</text><text x="213" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">dog</text><text x="239" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">fish</text><text x="265" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">mat</text><text x="291" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">on</text><text x="317" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">sat</text><text x="343" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">sofa</text><text x="369" y="76" font-size="10.5" fill="#5E5850" text-anchor="middle" font-weight="400">the</text><text x="90" y="99.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">a</text><rect x="96" y="82" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="122" y="82" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="148" y="82" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="174" y="82" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="200" y="82" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="226" y="82" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="252" y="82" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="278" y="82" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="82" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="99.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="82" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="99.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="356" y="82" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><text x="90" y="125.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">ate</text><rect x="96" y="108" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="125.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="122" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="174" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="108" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="125.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="252" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="108" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="108" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="125.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><text x="90" y="151.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">bone</text><rect x="96" y="134" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="122" y="134" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="134" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="134" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="151.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="90" y="177.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">cat</text><rect x="96" y="160" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="177.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="122" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="160" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="177.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330" y="160" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="160" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="177.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><text x="90" y="203.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">dog</text><rect x="96" y="186" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="203.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="122" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="186" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="203.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="330" y="186" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="186" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="203.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><text x="90" y="229.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">fish</text><rect x="96" y="212" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="122" y="212" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="148" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="212" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="212" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="229.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="90" y="255.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">mat</text><rect x="96" y="238" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="122" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="238" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="238" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="238" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="255.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><text x="90" y="281.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">on</text><rect x="96" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="122" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="278" y="264" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="304" y="264" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="281.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="356" y="264" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="281.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><text x="90" y="307.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">sat</text><rect x="96" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="122" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="290" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="307.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="200" y="290" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="307.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="226" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="304" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="290" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="290" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="307.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><text x="90" y="333.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">sofa</text><rect x="96" y="316" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="109" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="122" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="148" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="174" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="200" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="226" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="252" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="278" y="316" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="330" y="316" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="356" y="316" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="369" y="333.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><text x="90" y="359.68" font-size="11.5" fill="#111111" text-anchor="end" font-weight="400">the</text><rect x="96" y="342" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="122" y="342" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="135" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="148" y="342" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="161" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="174" y="342" width="25" height="25" rx="2" fill="#578DCA" stroke="#FFFFFF" stroke-width="0.6"/><text x="187" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">5</text><rect x="200" y="342" width="25" height="25" rx="2" fill="#78A4D5" stroke="#FFFFFF" stroke-width="0.6"/><text x="213" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">4</text><rect x="226" y="342" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="239" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="252" y="342" width="25" height="25" rx="2" fill="#BCD1EA" stroke="#FFFFFF" stroke-width="0.6"/><text x="265" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">2</text><rect x="278" y="342" width="25" height="25" rx="2" fill="#9ABAE0" stroke="#FFFFFF" stroke-width="0.6"/><text x="291" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">3</text><rect x="304" y="342" width="25" height="25" rx="2" fill="#3576C0" stroke="#FFFFFF" stroke-width="0.6"/><text x="317" y="359.68" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="400">6</text><rect x="330" y="342" width="25" height="25" rx="2" fill="#DDE8F4" stroke="#FFFFFF" stroke-width="0.6"/><text x="343" y="359.68" font-size="11" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="356" y="342" width="25" height="25" rx="2" fill="#FAFAF7" stroke="#FFFFFF" stroke-width="0.6"/><rect x="277" y="159" width="27" height="27" rx="3" fill="none" stroke="#8F7406" stroke-width="2.4"/><rect x="277" y="237" width="27" height="27" rx="3" fill="none" stroke="#73B222" stroke-width="2.4"/><text x="32" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">nonzero cells: 58 of 121</text></g><g data-key="rp"><rect x="412" y="14" width="532" height="420" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="r1" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE TARGET FOR ONE CELL</text><text x="428" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">X(cat, on) = 3: cat was near on 3 times</text><text x="428" y="105" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="130" font-size="15" fill="#111111" text-anchor="start" font-weight="400">GloVe wants the dot product</text><text x="428" y="155" font-size="15" fill="#111111" text-anchor="start" font-weight="400">of the vectors to match the log count:</text><foreignObject x="428" y="189" width="500" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\mathbf w_{\text{cat}}\cdot\tilde{\mathbf w}_{\text{on}} + b_{\text{cat}} + \tilde b_{\text{on}} \approx \ln X_{\text{cat},\,\text{on}}"></div></foreignObject><foreignObject x="528" y="251" width="300" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:19px;color:#111111;font-weight:400" data-tex="\ln 3 = 1.099"></div></foreignObject><text x="428" y="330" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">a word has two vectors, as in word2vec: w (word)</text><text x="428" y="352" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">and w̃ (context), plus one bias each, b and b̃</text></g><g data-key="r2" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">CELL WEIGHT f(X): RARE PAIRS WEIGH LESS</text><line x1="470" y1="300" x2="890" y2="300" stroke="#5E5850" stroke-width="1.2"/><line x1="470" y1="90" x2="470" y2="300" stroke="#5E5850" stroke-width="1.2"/><path d="M473.0,292.9 L476.0,288.0 L479.0,283.7 L482.0,279.8 L485.0,276.1 L488.0,272.6 L491.0,269.3 L494.0,266.1 L497.0,262.9 L500.0,259.9 L503.0,256.9 L506.0,254.0 L509.0,251.1 L512.0,248.3 L515.0,245.6 L518.0,242.9 L521.0,240.2 L524.0,237.6 L527.0,235.1 L530.0,232.5 L533.0,230.0 L536.0,227.5 L539.0,225.0 L542.0,222.6 L545.0,220.2 L548.0,217.8 L551.0,215.5 L554.0,213.1 L557.0,210.8 L560.0,208.5 L563.0,206.2 L566.0,204.0 L569.0,201.7 L572.0,199.5 L575.0,197.3 L578.0,195.1 L581.0,192.9 L584.0,190.8 L587.0,188.6 L590.0,186.5 L593.0,184.4 L596.0,182.3 L599.0,180.2 L602.0,178.1 L605.0,176.0 L608.0,173.9 L611.0,171.9 L614.0,169.9 L617.0,167.8 L620.0,165.8 L623.0,163.8 L626.0,161.8 L629.0,159.8 L632.0,157.8 L635.0,155.9 L638.0,153.9 L641.0,151.9 L644.0,150.0 L647.0,148.1 L650.0,146.1 L653.0,144.2 L656.0,142.3 L659.0,140.4 L662.0,138.5 L665.0,136.6 L668.0,134.7 L671.0,132.9 L674.0,131.0 L677.0,129.1 L680.0,127.3 L683.0,125.4 L686.0,123.6 L689.0,121.8 L692.0,119.9 L695.0,118.1 L698.0,116.3 L701.0,114.5 L704.0,112.7 L707.0,110.9 L710.0,109.1 L713.0,109.1 L716.0,109.1 L719.0,109.1 L722.0,109.1 L725.0,109.1 L728.0,109.1 L731.0,109.1 L734.0,109.1 L737.0,109.1 L740.0,109.1 L743.0,109.1 L746.0,109.1 L749.0,109.1 L752.0,109.1 L755.0,109.1 L758.0,109.1 L761.0,109.1 L764.0,109.1 L767.0,109.1 L770.0,109.1 L773.0,109.1 L776.0,109.1 L779.0,109.1 L782.0,109.1 L785.0,109.1 L788.0,109.1 L791.0,109.1 L794.0,109.1 L797.0,109.1 L800.0,109.1 L803.0,109.1 L806.0,109.1 L809.0,109.1 L812.0,109.1 L815.0,109.1 L818.0,109.1 L821.0,109.1 L824.0,109.1 L827.0,109.1 L830.0,109.1 L833.0,109.1 L836.0,109.1 L839.0,109.1 L842.0,109.1 L845.0,109.1 L848.0,109.1 L851.0,109.1 L854.0,109.1 L857.0,109.1 L860.0,109.1 L863.0,109.1 L866.0,109.1 L869.0,109.1 L872.0,109.1 L875.0,109.1 L878.0,109.1 L881.0,109.1 L884.0,109.1 L887.0,109.1 L890.0,109.1" fill="none" stroke="#3576C0" stroke-width="2.6"/><line x1="710" y1="90" x2="710" y2="300" stroke="#C30B0A" stroke-width="1.2" stroke-dasharray="4 3"/><text x="716" y="290" font-size="12" fill="#9C0908" text-anchor="start" font-weight="400">x_max = 4</text><circle cx="530.0" cy="232.5" r="5" fill="#3576C0"/><text x="530" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><text x="530" y="222.5" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0.35</text><circle cx="590.0" cy="186.5" r="5" fill="#3576C0"/><text x="590" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">2</text><text x="590" y="176.48" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0.59</text><circle cx="650.0" cy="146.1" r="5" fill="#73B222"/><text x="650" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">3</text><text x="650" y="136.14" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">0.81</text><circle cx="710.0" cy="109.1" r="5" fill="#3576C0"/><text x="710" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><text x="710" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1.00</text><circle cx="770.0" cy="109.1" r="5" fill="#3576C0"/><text x="770" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">5</text><text x="770" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1.00</text><circle cx="830.0" cy="109.1" r="5" fill="#3576C0"/><text x="830" y="318" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">6</text><text x="830" y="99.09" font-size="11.5" fill="#111111" text-anchor="middle" font-weight="400">1.00</text><text x="890" y="336" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">X (how many times the pair occurred)</text><text x="462" y="113.09" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="428" y="380" font-size="14" fill="#111111" text-anchor="start" font-weight="400">f(X) = min(1, (X / 4)^0.75): for X = 3 the weight is 0.806</text><text x="428" y="402" font-size="14" fill="#111111" text-anchor="start" font-weight="400">frequent pairs do not dominate: above x_max the weight is 1</text></g><g data-key="r3" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">AFTER TRAINING: THE CELL CAT–ON</text><text x="428" y="82" font-size="16" fill="#111111" text-anchor="start" font-weight="400">w_cat · w̃_on = 0.270</text><text x="428" y="109" font-size="16" fill="#111111" text-anchor="start" font-weight="400">b_cat = 0.518</text><text x="428" y="136" font-size="16" fill="#111111" text-anchor="start" font-weight="400">b̃_on = 0.319</text><text x="428" y="163" font-size="16" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="190" font-size="16" fill="#111111" text-anchor="start" font-weight="400">sum = 1.107</text><text x="428" y="217" font-size="16" fill="#111111" text-anchor="start" font-weight="400">target ln 3 = 1.099</text><text x="428" y="244" font-size="16" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="271" font-size="16" fill="#111111" text-anchor="start" font-weight="400">cell mat–on: X = 3, target ln 3 = 1.099,</text><text x="428" y="298" font-size="16" fill="#111111" text-anchor="start" font-weight="400">the model gives 1.099</text></g><g data-key="r4" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">LOSS J OVER DESCENT STEPS (LOG AXES)</text><line x1="480" y1="330" x2="880" y2="330" stroke="#5E5850" stroke-width="1.2"/><line x1="480" y1="80" x2="480" y2="330" stroke="#5E5850" stroke-width="1.2"/><path d="M480.0,80.0 L599.8,155.6 L651.6,180.3 L710.6,216.0 L765.1,250.2 L825.1,296.1 L880.0,330.0" fill="none" stroke="#C30B0A" stroke-width="2.6"/><circle cx="480.0" cy="80.0" r="4" fill="#C30B0A"/><text x="486" y="72" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">76.1</text><text x="480" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><circle cx="599.8" cy="155.6" r="4" fill="#C30B0A"/><text x="605.79" y="147.61" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">3.0</text><text x="599.79" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">10</text><circle cx="651.6" cy="180.3" r="4" fill="#C30B0A"/><text x="657.56" y="172.27" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">1.1</text><text x="651.56" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">30</text><circle cx="710.6" cy="216.0" r="4" fill="#C30B0A"/><text x="716.56" y="207.96" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0.229</text><text x="710.56" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">100</text><circle cx="765.1" cy="250.2" r="4" fill="#C30B0A"/><text x="771.12" y="242.16" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0.053</text><text x="765.12" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">300</text><circle cx="825.1" cy="296.1" r="4" fill="#C30B0A"/><text x="831.15" y="288.13" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0.007</text><text x="825.15" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">1000</text><circle cx="880.0" cy="330.0" r="4" fill="#C30B0A"/><text x="886" y="322" font-size="11.5" fill="#111111" text-anchor="start" font-weight="400">0.002</text><text x="880" y="348" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">3000</text><text x="880" y="366" font-size="12.5" fill="#5E5850" text-anchor="end" font-weight="400">step (AdaGrad, learning rate 0.1)</text><text x="428" y="390" font-size="14" fill="#111111" text-anchor="start" font-weight="400">J = Σ f(X) · (w·w̃ + b + b̃ − ln X)² over 58 nonzero cells</text></g><g data-key="r5" data-only="1"><text x="428" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">A CAVEAT: THE CORPUS IS SMALL</text><text x="428" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">58 equations (nonzero cells),</text><text x="428" y="104" font-size="15" fill="#111111" text-anchor="start" font-weight="400">parameters: 11·3 + 11·3 + 11 + 11 = 88</text><text x="428" y="128" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="152" font-size="15" fill="#111111" text-anchor="start" font-weight="400">many different sets of vectors fit the table</text><text x="428" y="176" font-size="15" fill="#111111" text-anchor="start" font-weight="400">almost exactly; cosines depend on the start:</text><text x="428" y="200" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="224" font-size="15" fill="#111111" text-anchor="start" font-weight="400">cos(cat, dog) for 4 different starts: 0.79 … 0.995</text><text x="428" y="248" font-size="15" fill="#111111" text-anchor="start" font-weight="400">cos(fish, bone): −0.97 … 0.89</text><text x="428" y="272" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="428" y="296" font-size="15" fill="#111111" text-anchor="start" font-weight="400">a real corpus has billions of cells,</text><text x="428" y="320" font-size="15" fill="#111111" text-anchor="start" font-weight="400">and the data determine the vectors</text></g><g data-key="legend"><text x="480" y="456" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">yellow frame: cell cat–on · green: mat–on · blue: larger count · right: what is computed at this step</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mat rp legend r1" data-focus="mat r1">
      <div class="step-kicker">Step 1 · target</div>
      <h4>The dot product must match the logarithm of the count</h4>
      <p>GloVe (2014) takes the same co-occurrence matrix as SVD in the article about counts, but instead of factorizing it, it trains the vectors by descent. Every nonzero cell has the same target: <span class="math-inline" data-tex="\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j \approx \ln X_{ij}"></span>.</p><p>The cell cat–on: the pair occurred 3 times, <span class="math-inline" data-tex="\ln 3 \approx 1.099"></span>. The logarithm is needed because a ratio of counts turns into a difference of logarithms, and a difference of dot products is linear in the vectors.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r2" data-focus="r2">
      <div class="step-kicker">Step 2 · weight</div>
      <h4>The cell weight f(X)</h4>
      <p>Not all cells are equally reliable: a pair seen once may be accidental. So the error of each cell is multiplied by the weight <span class="math-inline" data-tex="f(X) = \min\bigl(1, (X/x_{\max})^{0.75}\bigr)"></span>. We take <span class="math-inline" data-tex="x_{\max} = 4"></span> for our small corpus; the real GloVe uses <span class="math-inline" data-tex="x_{\max} = 100"></span>.</p><p>For <span class="math-inline" data-tex="X = 3"></span>: <span class="math-inline" data-tex="(3/4)^{0.75} \approx 0.806"></span>. Cells with zero do not enter the loss at all: <span class="math-inline" data-tex="\ln 0"></span> is undefined.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r3" data-focus="r3">
      <div class="step-kicker">Step 3 · fitting</div>
      <h4>The cell cat–on after training: 1.107 with a target of 1.099</h4>
      <p>We train vectors of length 3 with AdaGrad descent for 3000 steps. For the cell cat–on the dot product 0.270 and the two biases 0.518 and 0.319 add up to 1.107, while the target is <span class="math-inline" data-tex="\ln 3 = 1.099"></span>.</p><p>The biases <span class="math-inline" data-tex="b_i"></span> and <span class="math-inline" data-tex="\tilde b_j"></span> absorb the frequency of the word: a frequent word gets a large bias, and the vectors only have to describe the link within the pair.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r4" data-focus="r4">
      <div class="step-kicker">Step 4 · loss</div>
      <h4>The loss falls from 76.1 to 0.002</h4>
      <p>The GloVe loss adds up the weighted squared errors over all nonzero cells: <span class="math-inline" data-tex="J = \sum_{i,j} f(X_{ij})\,(\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j - \ln X_{ij})^2"></span>. This is a weighted regression over the cells of the matrix, without softmax and without negative examples.</p><p>Over 3000 steps the loss fell from 76.1 to 0.002. In GloVe the final word vector is usually taken as the sum <span class="math-inline" data-tex="\mathbf w + \tilde{\mathbf w}"></span>.</p>
    </div>
    <div class="step-panel" data-on="mat rp legend r5" data-focus="r5">
      <div class="step-kicker">Step 5 · caveat</div>
      <h4>On a small corpus the vectors are not determined</h4>
      <p>The loss is almost zero, but this is not a success. There are 58 equations and 88 parameters, so many different sets of vectors fit the table exactly. We ran the training from four different starts: cos(cat, dog) came out between 0.79 and 0.995, and cos(fish, bone) between −0.97 and 0.89.</p><p>So we do not discuss the GloVe vector values here: in a corpus of billions of words there are far more cells than parameters, and the vectors are set by the data, not by the random start. Our table is enough to show how the method works.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> GloVe trains <span class="math-inline" data-tex="\mathbf w_i\cdot\tilde{\mathbf w}_j + b_i + \tilde b_j \approx \ln X_{ij}"></span> over the nonzero cells with the weight <span class="math-inline" data-tex="f(X)"></span>: it is a weighted regression on the logarithms of the counts. On our corpus the loss falls to 0.0018, but 58 cells are too few for 88 parameters, and the vectors depend on the start.
</div>

---

## Part 11. word2vec factorizes the same PMI matrix

<p>
  In part 8 we noted that negative sampling does not optimize probabilities and that its optimum is related to PMI. Let’s check this with numbers. We take the corpus from the article about counts, where PMI has already been computed, and train skip-gram on it with <span class="math-inline" data-tex="k = 2"></span> negative examples.
</p>

<div class="stage" id="stagePmi" tabindex="0">
  <div class="stage-figure">
<svg id="pmi" viewBox="0 0 960 480" role="img" aria-label="Dot products of skip-gram vectors with negative examples versus PMI minus the logarithm of k"><style>#pmi { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pmi-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pmi-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pmi-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pmi-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pmi-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="fr"><rect x="16" y="14" width="500" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><line x1="80" y1="410" x2="480" y2="410" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="414" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−1.5</text><text x="80" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−1.5</text><line x1="80" y1="338" x2="480" y2="338" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="342" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−1.0</text><text x="160" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−1.0</text><line x1="80" y1="266" x2="480" y2="266" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="270" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">−0.5</text><text x="240" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">−0.5</text><line x1="80" y1="194" x2="480" y2="194" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="198" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">0.0</text><text x="320" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.0</text><line x1="80" y1="122" x2="480" y2="122" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="126" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">0.5</text><text x="400" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.5</text><line x1="80" y1="50" x2="480" y2="50" stroke="#EEEAE0" stroke-width="1"/><text x="72" y="54" font-size="11.5" fill="#5E5850" text-anchor="end" font-weight="400">1.0</text><text x="480" y="428" font-size="11.5" fill="#5E5850" text-anchor="middle" font-weight="400">1.0</text><line x1="80" y1="410" x2="480" y2="410" stroke="#5E5850" stroke-width="1.2"/><line x1="80" y1="50" x2="80" y2="410" stroke="#5E5850" stroke-width="1.2"/><text x="280" y="448" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">PMI(w, c) − ln k  (target from counts)</text><text x="28" y="34" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">v_w · u_c  (trained vectors)</text></g><g data-key="diag"><line x1="80" y1="410" x2="480" y2="50" stroke="#111111" stroke-width="1.3" stroke-dasharray="5 4"/><text x="474" y="66" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">v·u = PMI − ln k</text></g><g data-key="p11" data-only="1"><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="320.0" cy="194.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="255.1" cy="252.4" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="320.0" cy="194.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="430.9" cy="94.2" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="301.2" cy="211.0" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="265.5" cy="243.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="330.3" cy="184.7" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="173.4" cy="325.9" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="284.3" cy="226.1" r="4.5" fill="#73B222" fill-opacity=".8"/><circle cx="219.4" cy="284.5" r="4.5" fill="#73B222" fill-opacity=".8"/></g><g data-key="p3" data-only="1"><circle cx="284.3" cy="289.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="338.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="230.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="168.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="92.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="246.6" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="246.6" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="92.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="168.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="99.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="249.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="284.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="249.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="284.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.3" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="99.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="227.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="336.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="258.4" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.9" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="320.0" cy="263.2" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.9" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="336.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="211.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="283.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="255.1" cy="283.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="320.0" cy="263.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="211.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="430.9" cy="258.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="205.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="289.0" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="301.2" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="265.5" cy="225.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="228.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="330.3" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="173.4" cy="338.5" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="284.3" cy="230.7" r="4.5" fill="#C30B0A" fill-opacity=".8"/><circle cx="219.4" cy="214.8" r="4.5" fill="#C30B0A" fill-opacity=".8"/></g><g data-key="m11" data-only="1"><circle cx="430.9" cy="94.2" r="9" fill="none" stroke="#8F7406" stroke-width="2.4"/><text x="442.9" y="98.2" font-size="13" fill="#111111" text-anchor="start" font-weight="700">mat–on</text><circle cx="301.2" cy="211.0" r="9" fill="none" stroke="#8F7406" stroke-width="2.4"/><text x="313.15" y="214.96" font-size="13" fill="#111111" text-anchor="start" font-weight="700">cat–the</text></g><g data-key="rp"><rect x="532" y="14" width="412" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="t1" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TARGET FROM COUNTS, k = 2</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">mat–on: side by side 3 times, N(mat) = 6,</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">N(on) = 24, pairs in total N = 192</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">PMI = ln(3·192 / (6·24)) = ln 4 = 1.386</text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">minus ln 2 = 0.693:  target 0.693</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">cat–the: 5 times, N(cat) = 18, N(the) = 30</text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">PMI = ln(5·192 / (18·30)) = 0.575</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">target −0.118</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="292" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">pairs with X > 0 in total: 58</text></g><g data-key="t2" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">VECTORS OF LENGTH 11: ALL POINTS ON THE LINE</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">training skip-gram with k = 2 negative</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">examples, vectors of length 11 (as the vocabulary)</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">mat–on: v·u = 0.693</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">cat–the: v·u = −0.118</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">largest deviation from the target: 0.00013</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">the points fell on the diagonal: the dot</text><text x="548" y="292" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">product equals PMI − ln k</text></g><g data-key="t3" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">VECTORS OF LENGTH 3: A CLOUD</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">the same counts, but 3 numbers per vector:</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">58 cells cannot be matched exactly</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">correlation with the target 0.557</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">largest deviation 1.144</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">this is compression, like truncated SVD</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">in the counts article: 11 directions</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">cut down to 3</text></g><g data-key="t4" data-only="1"><text x="548" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TWO PATHS TO ONE MATRIX</text><text x="548" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">counts: compute PPMI and factorize with SVD</text><text x="548" y="100" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">word2vec: train v·u by descent over pairs</text><text x="548" y="124" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="148" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">at the optimum, training reproduces</text><text x="548" y="172" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">the PMI matrix shifted by ln k</text><text x="548" y="196" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="548" y="220" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">differences: SVD zeroes out negative PMI,</text><text x="548" y="244" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">word2vec weights cells by frequency</text><text x="548" y="268" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">and does not store the whole matrix</text></g><g data-key="legend"><text x="480" y="468" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">point: a word pair that occurred at least once · green: vectors of length 11 · red: length 3 · dashed: exact equality</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fr diag rp legend t1" data-focus="t1">
      <div class="step-kicker">Step 1 · target</div>
      <h4>What the optimum should look like</h4>
      <p>Levy and Goldberg (2014) worked out what skip-gram with negative examples converges to. For a pair of words <span class="math-inline" data-tex="w"></span> and <span class="math-inline" data-tex="c"></span> the loss pulls <span class="math-inline" data-tex="\mathbf v_w\cdot\mathbf u_c"></span> up as many times as the pair occurred, and down as many times as it is expected to be drawn as a negative: <span class="math-inline" data-tex="k\,N(w)\,N(c)/N"></span>. At equilibrium</p><p><div class="math-display" data-tex="\mathbf v_w\cdot\mathbf u_c = \ln\frac{X_{wc}\,N}{N(w)\,N(c)} - \ln k = \mathrm{PMI}(w,c) - \ln k."></div></p><p>Let’s compute the target on the corpus from the article about counts. For mat–on <span class="math-inline" data-tex="\mathrm{PMI} = \ln 4"></span>; in the article about counts it was <span class="math-inline" data-tex="\log_2 4 = 2"></span>, and here the logarithm is natural. Subtracting <span class="math-inline" data-tex="\ln 2"></span> gives the target 0.693.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p11 m11 t2" data-focus="p11 t2">
      <div class="step-kicker">Step 2 · training</div>
      <h4>Vectors of length 11 reproduce PMI − ln k</h4>
      <p>We train skip-gram on the same 192 pairs with <span class="math-inline" data-tex="k = 2"></span> and take vectors of length 11, one per word: this gives the model enough numbers to reproduce any matrix. Each of the 58 pairs fell on the diagonal, and the largest deviation is 0.00013.</p><p>mat–on: <span class="math-inline" data-tex="\mathbf v\cdot\mathbf u = 0.693"></span> with a target of 0.693. The model never built a matrix: it only saw pairs.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p3 t3" data-focus="p3 t3">
      <div class="step-kicker">Step 3 · compression</div>
      <h4>Vectors of length 3: correlation 0.557</h4>
      <p>Real vectors are shorter than the vocabulary: 300 numbers for a hundred thousand words. Let’s take length 3, as in the article about counts. The points spread into a cloud, and the correlation with the target is 0.557.</p><p>The model looks for the best approximation of the PMI − ln k matrix with vectors of length 3. This is what truncated SVD did, only with different cell weights.</p>
    </div>
    <div class="step-panel" data-on="fr diag rp legend p11 p3 t4" data-focus="t4">
      <div class="step-kicker">Step 4 · conclusion</div>
      <h4>Counts and training look for the same thing</h4>
      <p>The two articles meet in one formula. The count-based path builds PPMI and factorizes it with SVD. word2vec builds no matrix, but at the optimum its dot products reproduce the same PMI shifted by <span class="math-inline" data-tex="\ln k"></span>.</p><p>The differences are in the details: SVD zeroes out negative PMI and treats all cells as equally important, while word2vec weights pairs by frequency and learns from a stream without storing the <span class="math-inline" data-tex="|V|\times|V|"></span> matrix.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> at the optimum, skip-gram with <span class="math-inline" data-tex="k"></span> negative examples has <span class="math-inline" data-tex="\mathbf v_w\cdot\mathbf u_c = \mathrm{PMI}(w,c) - \ln k"></span>: with vectors of length 11 all 58 pairs fell on this line with a deviation below 0.0002. The count-based path (PPMI and SVD) and training compress the same matrix and only weight its cells differently.
</div>

---

## Part 12. How word vectors are tested

<p>
  We now have many kinds of vectors: count-based, word2vec, GloVe. To compare them we need tests where the correct answer is known in advance. Three kinds of tasks are usually used.
</p>

<div class="stage" id="stage-s64" tabindex="0"><div class="stage-figure"><svg aria-label="Semantic similarity" class="sd" id="s64" role="img" style="max-width:501px;margin:0 auto" viewbox="8 178 464 134">
<style>#s64 { font-family: Helvetica, Arial, sans-serif; } #s64 text { fill: #111111; }</style>
<defs><marker id="s64-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="hum" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="190"><div class="svg-math svg-math-md" data-tex="S_{human}(cat, dog) = 0.8" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
<g data-key="mod" data-only="1" style=""><foreignobject height="60" width="440" x="20" y="240"><div class="svg-math svg-math-md" data-tex="S_{model}(cat, dog) = \dfrac{v_{cat}^Tv_{dog}}{\parallel v_{cat}\parallel\parallel v_{dog}\parallel} = 0.7" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="hum" data-on="b1 hum"><div class="step-kicker">Step 1 of 2</div><h4>The first test</h4><div class="slide-points"><p class="ttl">Semantic similarity</p></div><p>The name of the test.</p><div class="slide-points"><ul><li>Ask people to rate the similarity of a word pair</li></ul></div><p>The diagram shows an example: people rated the pair cat–dog 0.8. Datasets like this (WordSim-353, SimLex-999, MEN) contain hundreds or thousands of pairs.</p></div>
<div class="step-panel" data-focus="mod" data-on="b1 hum mod b3 b4"><div class="step-kicker">Step 2 of 2</div><h4>The model’s score</h4><div class="slide-points"><ul><li>Compute the cosine similarity of the corresponding word vectors learned by the model</li></ul></div><p>For the same pair the model gives the cosine of the vectors, here 0.7.</p><div class="slide-points"><ul><li>Over a large number of such word pairs, compute the correlation between <span class="math-inline" data-tex="S_{model}"></span> and <span class="math-inline" data-tex="S_{human}"></span> and compare different models</li></ul></div><p>The absolute values are not comparable (people and cosines use different scales), so we compute a correlation, usually the Spearman rank correlation.</p><div class="slide-points"><ul><li>Model 1 is better than model 2 if</li></ul><div class="math-display" data-tex="\begin{aligned}&amp;correlation(S_{model1}, S_{human})\\ &amp;&gt; correlation(S_{model2}, S_{human})\end{aligned}"></div></div><p>The better model is the one whose correlation with people is higher.</p></div>
</div>
</div>

<p>
  The first test compares the model with people. The absolute numbers are not compared: people’s ratings have one scale, the cosine has another. So we compute the Spearman rank correlation, which shows whether the order of the pairs matches.
</p>

<div class="stage" id="stage-s65" tabindex="0"><div class="stage-figure"><svg aria-label="Synonym search" class="sd" id="s65" role="img" style="max-width:501px;margin:0 auto" viewbox="8 118 464 218">
<style>#s65 { font-family: Helvetica, Arial, sans-serif; } #s65 text { fill: #111111; }</style>
<defs><marker id="s65-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="c" data-only="1" style=""><foreignobject height="110" width="440" x="20" y="130"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p><b>Term</b>: levied</p><p><b>Candidates</b>: {imposed, believed, requested, correlated}</p></div></foreignobject></g>
<g data-key="s" data-only="1" style=""><foreignobject height="44" width="440" x="20" y="280"><div class="svg-math svg-math-md" data-tex="\textbf{Synonym} := \underset{c\in C}{argmax}\; cosine(v_{term}, v_c)" xmlns="http://www.w3.org/1999/xhtml"></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="c" data-on="b1 c"><div class="step-kicker">Step 1 of 2</div><h4>The second test</h4><div class="slide-points"><p class="ttl">Synonym search</p></div><p>The name of the test.</p><div class="slide-points"><ul><li>Given: a term and four candidate synonyms</li></ul></div><p>The format of the TOEFL test: the word levied and four options. The correct answer is imposed.</p></div>
<div class="step-panel" data-focus="s" data-on="b1 c s b4"><div class="step-kicker">Step 2 of 2</div><h4>The model’s answer</h4><div class="slide-points"><ul><li>Choose the candidate with the highest cosine similarity to the term</li></ul></div><p>The model chooses the candidate whose vector is closest to the vector of the term. </p><div class="slide-points"><ul><li>Compute the accuracy of different models and compare</li></ul></div><p>On the set of 80 TOEFL questions random choice gives 25%.</p></div>
</div>
</div>

<div class="stage" id="stage-s66" tabindex="0"><div class="stage-figure"><svg aria-label="Analogies" class="sd" id="s66" role="img" style="max-width:501px;margin:0 auto" viewbox="8 148 464 94">
<style>#s66 { font-family: Helvetica, Arial, sans-serif; } #s66 text { fill: #111111; }</style>
<defs><marker id="s66-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="a1" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="160"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p>brother : sister :: grandson : ?</p></div></foreignobject></g>
<g data-key="a2" data-only="1" style=""><foreignobject height="34" width="440" x="20" y="196"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><p>work : works :: speak : ?</p></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="a1" data-on="b1 a1"><div class="step-kicker">Step 1 of 2</div><h4>The third test</h4><div class="slide-points"><p class="ttl">Analogies</p></div><p>The name of the test.</p><div class="slide-points"><ul><li>Semantic analogy: find the nearest neighbor of <span class="math-inline" data-tex="v_{sister} - v_{brother} + v_{grandson}"></span></li></ul></div><p>“brother is to sister as grandson is to ?”. The difference <span class="math-inline" data-tex="v_{sister} - v_{brother}"></span> carries the “masculine → feminine” direction; we add it to grandson and look for the nearest vector (the words of the question themselves are excluded from the search). The expected answer is granddaughter.</p></div>
<div class="step-panel" data-focus="a2" data-on="b1 a1 a2"><div class="step-kicker">Step 2 of 2</div><h4>Syntactic analogy</h4><div class="slide-points"><ul><li>Syntactic analogy: find the nearest neighbor of <span class="math-inline" data-tex="v_{works} - v_{work} + v_{speak}"></span></li></ul></div><p>The same method for grammar: the “verb → third person singular” direction from work/works, added to speak, should give speaks. Such questions are collected in Mikolov’s test set (about 19.5 thousand analogies).</p></div>
</div>
</div>

<p>
  We already ran the third test in part 9, on the corpus with kings. On large corpora count-based and trained vectors are comparable if the window, the weights and the shifts are tuned the same way: Levy, Goldberg and Dagan (2015) showed that most of the gap comes from the tuning, not from the method itself.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> word vectors are tested with three tests that have a known answer: the correlation of the cosine with human ratings (WordSim-353, SimLex-999), choosing a synonym out of four (TOEFL, random choice gives 25 %), and analogies of the form <span class="math-inline" data-tex="\mathbf x_b - \mathbf x_a + \mathbf x_c"></span>.
</div>

---

## Part 13. From a word to a text: contextual vectors

<p>
  A word vector is a row in a matrix, and it meets all the other vectors through a dot product; the probability the real neighbors get decides where the vector moves at the next step. Likelihood, negative sampling and parallelograms are built on top of this one operation. This is why word2vec has a hard ceiling: one word has one vector, so “swing” in our sentence about the sword and “swing” from a jazz record share one row between them. Only contextual models removed this limitation: they compute a word’s vector anew for every sentence.
</p>

<p>
  Let’s see what this looks like in a modern model. We take Qwen3-Embedding-0.6B, a transformer with 28 layers that outputs vectors of length 1024. Later in the article we will use it for search by meaning; for now let’s follow one word with two meanings. The word is the Russian “салон” (salon): it means both an aircraft cabin and a beauty salon. The sentences are left in Russian because the cosines were computed on exactly these texts.
</p>

<div class="stage" id="stageCtx" tabindex="0">
  <div class="stage-figure">
<svg id="ctx" viewBox="0 0 960 480" role="img" aria-label="The vector of the word “салон” in three sentences across the layers of the model: identical at the start, dependent on context by the end"><style>#ctx { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="ctx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ctx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ctx-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="ctx-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="ctx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="left"><rect x="16" y="14" width="420" height="400" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THREE SENTENCES WITH THE WORD “САЛОН”</text><text x="32" y="64" font-size="14" fill="#73B222" text-anchor="start" font-weight="700">A</text><text x="56" y="64" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Сумку до 7 кг берут с собой в салон</text><text x="56" y="81" font-size="12.5" fill="#8A8A95" text-anchor="start">a bag of up to 7 kg is carried into the cabin</text><text x="32" y="110" font-size="14" fill="#73B222" text-anchor="start" font-weight="700">B</text><text x="56" y="110" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Пассажиры прошли по трапу в салон</text><text x="56" y="127" font-size="12.5" fill="#8A8A95" text-anchor="start">the passengers walked up the stairs into the cabin</text><text x="32" y="156" font-size="14" fill="#C30B0A" text-anchor="start" font-weight="700">C</text><text x="56" y="156" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Маникюр сделали в новом салоне</text><text x="56" y="173" font-size="12.5" fill="#8A8A95" text-anchor="start">the manicure was done at the new salon</text></g><g data-key="tok" data-only="1"><text x="32" y="222" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE WORD FOR THE MODEL: THREE TOKENS</text><rect x="32" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="49.15" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·с</text><rect x="74.3" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="91.45" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">ал</text><rect x="116.6" y="236" width="34.3" height="30" rx="6" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="133.75" y="256.4" font-size="15" fill="#111111" text-anchor="middle" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">он</text><text x="32" y="296" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">take the vector of the last token “он”:</text><text x="32" y="318" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">it knows the whole word and all to its left</text><text x="32" y="340" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="32" y="362" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">layer 0: the token vector table,</text><text x="32" y="384" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">the same row in any sentence</text></g><g data-key="caus" data-only="1"><text x="32" y="222" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">THE SENTENCES START THE SAME WAY</text><text x="32" y="254" font-size="14" fill="#111111" text-anchor="start" font-weight="400">В салон самолёта нельзя брать ножи</text><text x="32" y="280" font-size="14" fill="#111111" text-anchor="start" font-weight="400">В салоне красоты сделали стрижку</text><rect x="30" y="238" width="106" height="50" rx="6" fill="none" stroke="#8F7406" stroke-width="2.2"/><text x="32" y="318" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">cos of the “салон” vectors = 1.000</text><text x="32" y="340" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">Qwen reads from left to right:</text><text x="32" y="362" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">at “салон” it has not yet seen</text><text x="32" y="384" font-size="13.5" fill="#111111" text-anchor="start" font-weight="400">“самолёта” and “красоты”</text></g><g data-key="plot"><rect x="452" y="14" width="492" height="400" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="468" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">COS OF THE “САЛОН” VECTORS AFTER EACH LAYER</text><line x1="500" y1="360" x2="920" y2="360" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="364" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0.4</text><line x1="500" y1="260" x2="920" y2="260" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="264" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0.6</text><line x1="500" y1="160" x2="920" y2="160" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="164" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">0.8</text><line x1="500" y1="60" x2="920" y2="60" stroke="#EEEAE0" stroke-width="1"/><text x="492" y="64" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="500" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><text x="605" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">7</text><text x="710" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">14</text><text x="815" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">21</text><text x="920" y="378" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">28</text><line x1="500" y1="60" x2="500" y2="360" stroke="#5E5850" stroke-width="1.2"/><line x1="500" y1="360" x2="920" y2="360" stroke="#5E5850" stroke-width="1.2"/><text x="710" y="398" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">layer number (0: input, 28: model output)</text></g><g data-key="p0"><circle cx="500.0" cy="60.0" r="6" fill="#111111"/><text x="512" y="54" font-size="12.5" fill="#111111" text-anchor="start" font-weight="700">layer 0: cos = 1 for all pairs</text></g><g data-key="ps"><path d="M500.0,60.0 L515.0,60.8 L530.0,61.1 L545.0,62.1 L560.0,63.7 L575.0,65.4 L590.0,66.7 L605.0,70.9 L620.0,74.6 L635.0,77.3 L650.0,77.0 L665.0,82.5 L680.0,79.6 L695.0,81.2 L710.0,86.2 L725.0,86.8 L740.0,89.6 L755.0,91.3 L770.0,87.9 L785.0,84.9 L800.0,84.8 L815.0,84.1 L830.0,81.6 L845.0,83.9 L860.0,84.0 L875.0,82.5 L890.0,82.9 L905.0,79.7 L920.0,107.3" fill="none" stroke="#73B222" stroke-width="2.6"/><text x="916" y="95.28" font-size="13" fill="#5F9420" text-anchor="end" font-weight="700">A and B: 0.905</text></g><g data-key="pd"><path d="M500.0,60.0 L515.0,61.6 L530.0,62.7 L545.0,65.3 L560.0,69.8 L575.0,73.9 L590.0,76.9 L605.0,101.8 L620.0,137.6 L635.0,164.1 L650.0,193.1 L665.0,205.0 L680.0,187.2 L695.0,189.8 L710.0,194.6 L725.0,198.8 L740.0,198.9 L755.0,191.5 L770.0,200.9 L785.0,217.5 L800.0,198.3 L815.0,213.3 L830.0,208.0 L845.0,217.5 L860.0,235.7 L875.0,209.4 L890.0,215.4 L905.0,174.1 L920.0,346.7" fill="none" stroke="#C30B0A" stroke-width="2.6"/><text x="916" y="350.73" font-size="13" fill="#9C0908" text-anchor="end" font-weight="700">A and C: 0.427</text><text x="626" y="159.55" font-size="12.5" fill="#9C0908" text-anchor="start" font-weight="400">they diverge from layer 7–8</text></g><g data-key="legend"><text x="480" y="462" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">green: aircraft cabin · red: beauty salon · lines: cosine of the vectors of one word in two sentences</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="left plot legend tok p0" data-focus="tok p0">
      <div class="step-kicker">Step 1 · layer 0</div>
      <h4>One word: one vector from the table</h4>
      <p>In word2vec a word has one vector for all occasions. But “салон” means different things in “берут с собой в салон” (carried into the cabin) and “маникюр сделали в салоне” (a manicure was done at the salon). Let’s see what Qwen3-Embedding does with this. The model cuts words into tokens, and “салон” into three: “с”, “ал”, “он”.</p><p>At the input, in layer 0, each token takes its row from the table of token vectors. The row is the same in any sentence, so the cosine of the “салон” vectors in all three sentences equals 1.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok p0 ps" data-focus="ps">
      <div class="step-kicker">Step 2 · layers</div>
      <h4>The layers mix in the context</h4>
      <p>Then the vector passes through 28 transformer layers. In each layer attention adds information from the tokens on the left to the token’s vector, as in <a href="article.html?slug=self-attention">the article about self-attention</a>. By the output the vector no longer describes a token but this token in this sentence.</p><p>Sentences A (“a bag of up to 7 kg is carried into the cabin”) and B (“the passengers walked up the stairs into the cabin”) are about an aircraft cabin. The cosine of their “салон” vectors hardly falls: 0.948 at layer 14 and 0.905 at the output.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok p0 ps pd" data-focus="pd">
      <div class="step-kicker">Step 3 · meaning</div>
      <h4>Different meaning: the vectors diverge</h4>
      <p>Sentence C (“the manicure was done at the new salon”) is about a beauty salon. Up to layer 7 its “салон” vector is almost the same as in sentence A (0.966), then they diverge: 0.734 at layer 10 and 0.427 at the output. The pair B and C at the output: 0.474.</p><p>One word, different vectors. Such vectors are called contextual: they depend on the sentence.</p>
    </div>
    <div class="step-panel" data-on="left plot legend caus p0 ps pd" data-focus="caus">
      <div class="step-kicker">Step 4 · left to right</div>
      <h4>Qwen sees only what is on the left</h4>
      <p>Two more sentences: “В салон самолёта нельзя брать ножи” (knives are not allowed in the aircraft cabin) and “В салоне красоты сделали стрижку” (a haircut was done at the beauty salon). The cosine of their “салон” vectors is 1.000: the vectors are identical.</p><p>Qwen3 is built like GPT: each token sees only the tokens on its left, while “самолёта” (aircraft) and “красоты” (beauty) stand to the right of “салон”. Models like BERT see the sentence in both directions, so they would not produce this match. For Qwen it follows that only the last token sees the whole sentence. We will need this in part 14.</p>
    </div>
    <div class="step-panel" data-on="left plot legend tok ps pd" data-focus="ps pd">
      <div class="step-kicker">Step 5 · result</div>
      <h4>The model output: one vector per token</h4>
      <p>The model outputs not one vector but a vector of 1 024 numbers for each token. The model cuts paragraph #7, “Животное до 8 кг летит в салоне в переноске.” (an animal of up to 8 kg flies in the cabin in a carrier), into 23 tokens, so the output is a 23 × 1 024 matrix.</p><p>Search needs one vector for the whole text. Next we look at how to get it from the matrix.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> a transformer outputs one vector per token, and the vector depends on the sentence. In the sentences about the aircraft and about the manicure the “салон” vector is identical at the input (cos 1), and at the output of layer 28 cos is 0.427. Qwen reads from left to right: only the last token sees the whole text.
</div>

---

## Part 14. One vector per text: pooling

<p>
  Search needs one vector for a whole text, but the model outputs a matrix, one row per token. We will test on a traveler’s guide: 12 short paragraphs about hand luggage, baggage, ticket refunds and the weather in Astana, and 27 questions about them, worded the way people ask. The correct paragraph is known for every question. The guide and the questions were written in Russian; here they are shown in translation, and all the numbers were computed on the Russian originals.
</p>

<div class="stage" id="stagePool" tabindex="0">
  <div class="stage-figure">
<svg id="pol" viewBox="0 0 960 470" role="img" aria-label="Pooling: the mean, the first token and the last token from a matrix of token vectors"><style>#pol { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="pol-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="pol-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="pol-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="pol-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="pol-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="mat"><rect x="16" y="14" width="420" height="230" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">MODEL OUTPUT: 4 TOKENS × 3 NUMBERS</text><text x="188" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">number 1</text><text x="264" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">number 2</text><text x="340" y="62" font-size="12" fill="#5E5850" text-anchor="middle" font-weight="400">number 3</text><text x="138" y="94" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Hand</text><rect x="152" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.2</text><rect x="228" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.9</text><rect x="304" y="72" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="95" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">−0.1</text><text x="138" y="132" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·luggage</text><rect x="152" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.6</text><rect x="228" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.3</text><rect x="304" y="110" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="133" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.4</text><text x="138" y="170" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">:</text><rect x="152" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.1</text><rect x="228" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">−0.2</text><rect x="304" y="148" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="171" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.8</text><text x="138" y="208" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">end</text><rect x="152" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="188" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.5</text><rect x="228" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="264" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.4</text><rect x="304" y="186" width="72" height="34" rx="4" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.1"/><text x="340" y="209" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.6</text></g><g data-key="hlf" data-only="1"><rect x="150" y="70" width="228" height="38" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="hll" data-only="1"><rect x="150" y="184" width="228" height="38" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="hlm" data-only="1"><rect x="150" y="70" width="228" height="152" rx="5" fill="none" stroke="#8F7406" stroke-width="2.6"/></g><g data-key="mask"><rect x="16" y="256" width="420" height="160" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="280" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">WHAT EACH TOKEN SEES (READS LEFT TO RIGHT)</text><text x="140" y="296" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">Hand</text><rect x="152" y="280" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="212" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="242" y="280" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="324" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">·luggage</text><rect x="152" y="308" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="308" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="308" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><rect x="242" y="308" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="352" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">:</text><rect x="152" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="336" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="242" y="336" width="26" height="24" rx="3" fill="#FFFFFF" stroke="#E4E0D6" stroke-width="1"/><text x="140" y="380" font-size="12.5" fill="#111111" text-anchor="end" font-weight="400" font-family="Menlo, Consolas, monospace" style="white-space:pre">end</text><rect x="152" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="182" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="212" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><rect x="242" y="364" width="26" height="24" rx="3" fill="#E6F2D8" stroke="#73B222" stroke-width="1"/><text x="290" y="300" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">row: a token</text><text x="290" y="320" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">green: what it sees</text><text x="290" y="340" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400"></text><text x="290" y="360" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">the first sees itself,</text><text x="290" y="380" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">the last sees all</text></g><g data-key="mrow0" data-only="1"><rect x="150" y="278" width="124" height="28" rx="4" fill="none" stroke="#C30B0A" stroke-width="2.4"/></g><g data-key="mrow3" data-only="1"><rect x="150" y="362" width="124" height="28" rx="4" fill="none" stroke="#73B222" stroke-width="2.6"/></g><g data-key="rp"><rect x="452" y="14" width="492" height="402" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="v0" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">WE NEED ONE VECTOR PER TEXT</text><text x="472" y="80" font-size="15" fill="#111111" text-anchor="start" font-weight="400">turn a T × d matrix into a vector of length d</text><text x="472" y="106" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="132" font-size="15" fill="#111111" text-anchor="start" font-weight="400">three ways:</text><text x="472" y="158" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· average over all tokens (mean)</text><text x="472" y="184" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· vector of the first token (CLS)</text><text x="472" y="210" font-size="15" fill="#111111" text-anchor="start" font-weight="400">· vector of the last token (last token)</text><text x="472" y="236" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="262" font-size="15" fill="#111111" text-anchor="start" font-weight="400">here T = 4, d = 3; in Qwen3-Embedding</text><text x="472" y="288" font-size="15" fill="#111111" text-anchor="start" font-weight="400">T depends on the text, d = 1 024</text></g><g data-key="vm" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">MEAN: AVERAGE OVER COLUMNS</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">mean</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.35</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.35</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#E6EEF8" stroke="#3576C0" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.425</text><text x="472" y="150" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">each column: the sum divided by 4</text><text x="472" y="174" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="198" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">all tokens contribute equally,</text><text x="472" y="222" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">including the special ones</text></g><g data-key="vf" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">FIRST TOKEN (CLS)</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">first</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.2</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.9</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#FBE4E4" stroke="#C30B0A" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">-0.1</text><text x="472" y="150" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">in BERT the first token [CLS] sees it all</text><text x="472" y="174" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">and is trained to describe the text</text><text x="472" y="198" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="222" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">in Qwen the first token sees only itself:</text><text x="472" y="246" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">texts with the same beginning</text><text x="472" y="270" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">get the same vector</text></g><g data-key="vl" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">LAST TOKEN</text><text x="472" y="94" font-size="14" fill="#111111" text-anchor="start" font-weight="700">last</text><rect x="640" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="682" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.5</text><rect x="730" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="772" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.4</text><rect x="820" y="70" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="862" y="94" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.6</text><text x="472" y="150" font-size="14" fill="#111111" text-anchor="start" font-weight="700">length 1</text><rect x="640" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="682" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.57</text><rect x="730" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="772" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.456</text><rect x="820" y="126" width="84" height="36" rx="5" fill="#E6F2D8" stroke="#73B222" stroke-width="1.3"/><text x="862" y="150" font-size="14.5" fill="#111111" text-anchor="middle" font-weight="700">0.684</text><text x="472" y="210" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">length of the vector: 0.877</text><text x="472" y="234" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">divide each number by the length</text><text x="472" y="258" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="472" y="282" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">the tokenizer adds the “end” token;</text><text x="472" y="306" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">it sees the whole text: this is used by</text><text x="472" y="330" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">Qwen3-Embedding</text></g><g data-key="vr" data-only="1"><text x="468" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">SEARCH OVER 27 QUESTIONS: CORRECT ONE FIRST</text><text x="560" y="106" font-size="15" fill="#111111" text-anchor="end" font-weight="700">last</text><rect x="576" y="80" width="244.44" height="38" rx="5" fill="#73B222" stroke="#73B222" stroke-width="1"/><text x="828.44" y="106" font-size="15" fill="#111111" text-anchor="start" font-weight="700">22 of 27</text><text x="560" y="170" font-size="15" fill="#111111" text-anchor="end" font-weight="700">mean</text><rect x="576" y="144" width="122.22" height="38" rx="5" fill="#3576C0" stroke="#3576C0" stroke-width="1"/><text x="706.22" y="170" font-size="15" fill="#111111" text-anchor="start" font-weight="700">11 of 27</text><text x="560" y="234" font-size="15" fill="#111111" text-anchor="end" font-weight="700">first</text><rect x="576" y="208" width="33.33" height="38" rx="5" fill="#C30B0A" stroke="#C30B0A" stroke-width="1"/><text x="617.33" y="234" font-size="15" fill="#111111" text-anchor="start" font-weight="700">3 of 27</text><text x="472" y="300" font-size="14" fill="#111111" text-anchor="start" font-weight="400">the same model, only the way of folding</text><text x="472" y="323" font-size="14" fill="#111111" text-anchor="start" font-weight="400">the matrix into a vector changes</text><text x="472" y="346" font-size="14" fill="#111111" text-anchor="start" font-weight="400">every question has “In” as its first token:</text><text x="472" y="369" font-size="14" fill="#111111" text-anchor="start" font-weight="400">cos of any two questions = 1.000</text></g><g data-key="legend"><text x="480" y="452" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">the matrix numbers are made up (3 instead of 1024) · the search result on the right is real: Qwen3-Embedding-0.6B on 27 questions</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="mat mask rp legend v0" data-focus="mat">
      <div class="step-kicker">Step 1 · task</div>
      <h4>Turn a matrix into one vector</h4>
      <p>The model returned one vector per token. Search needs one vector per text, which is compared with the vector of the question. The operation that folds a matrix into a vector is called pooling.</p><p>Let’s look at three ways on a small matrix: 4 tokens, 3 numbers in each vector. The numbers are made up; the real result of each way is in the last step.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vm hlm" data-focus="vm hlm">
      <div class="step-kicker">Step 2 · mean</div>
      <h4>Mean pooling: the average over tokens</h4>
      <p>The simplest way: add up the vectors of all tokens and divide by their number. The first number: <span class="math-inline" data-tex="(0.2 + 0.6 + 0.1 + 0.5)/4 = 0.35"></span>. The second and the third come out the same way: 0.35 and 0.425.</p><p>All tokens enter with the same weight. Mean pooling is used by models trained with it, for example many sentence-transformers models built on BERT.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vf hlf mrow0" data-focus="vf hlf mrow0">
      <div class="step-kicker">Step 3 · first</div>
      <h4>The first token: works in BERT, fails in Qwen</h4>
      <p>In BERT the first token is a special one, [CLS]. BERT sees the text in both directions, and during training [CLS] learns to describe the whole text. Its vector is taken as the vector of the text.</p><p>In Qwen the first token sees only itself: the first row of the mask at the bottom left. Its vector depends on nothing but the first token of the text.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vl hll mrow3" data-focus="vl hll mrow3">
      <div class="step-kicker">Step 4 · last</div>
      <h4>The last token sees the whole text</h4>
      <p>The Qwen3-Embedding tokenizer appends a special token “&lt;|endoftext|&gt;” to the end of the text. It is the last one and sees all the tokens on its left: the bottom row of the mask. Its vector is the vector of the text: this is how the model was trained, and its settings say <code>pooling_mode_lasttoken: true</code>.</p><p>Then the vector is divided by its length: <span class="math-inline" data-tex="\sqrt{0.5^2 + 0.4^2 + 0.6^2} = 0.877"></span>. All vectors have length 1, and the cosine equals a plain dot product.</p>
    </div>
    <div class="step-panel" data-on="mat mask rp legend vr" data-focus="vr">
      <div class="step-kicker">Step 5 · test</div>
      <h4>Last token: 22 of 27, first token: 3</h4>
      <p>Let’s take the real Qwen3-Embedding and the 27 questions about the guide. The last token found the correct paragraph for 22 questions, the mean for 11, the first token for 3.</p><p>The result of the first token is easy to explain: every question starts with the instruction “Instruct: …”, the first token is “In” for all of them, and the vectors of all the questions coincided (cosine 1.000). Conclusion: use the pooling the model was trained with.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="worked-example">
<div class="worked-label">Pooling on a 4 × 3 matrix</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">number 1</div><div class="math-display worked-trace-math" data-tex="\dfrac{0.2 + 0.6 + 0.1 + 0.5}{4} = 0.35"></div><div class="worked-trace-note">column mean</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">number 2</div><div class="math-display worked-trace-math" data-tex="\dfrac{0.9 + 0.3 + -0.2 + 0.4}{4} = 0.35"></div><div class="worked-trace-note">column mean</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">number 3</div><div class="math-display worked-trace-math" data-tex="\dfrac{-0.1 + 0.4 + 0.8 + 0.6}{4} = 0.425"></div><div class="worked-trace-note">column mean</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">length</div><div class="math-display worked-trace-math" data-tex="|\mathbf h_4| = \sqrt{0.5^2 + 0.4^2 + 0.6^2} = \sqrt{0.77} = 0.877"></div><div class="worked-trace-note">last token</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">norm</div><div class="math-display worked-trace-math" data-tex="\dfrac{\mathbf h_4}{|\mathbf h_4|} = (0.57,\ 0.456,\ 0.684)"></div><div class="worked-trace-note">the length is now 1</div></div>
</div>
<p class="worked-reading">After normalization the cosine of two vectors equals their dot product: there is no need to divide by lengths of 1. This is why vector databases often compute a plain dot product.</p>
</div>

<div class="callout">
  <strong>Key point of this part:</strong> pooling folds the matrix of token vectors into one vector: the mean, the first token or the last one. Use the one the model was trained with. Qwen3-Embedding was trained with the last token and normalization to length 1: this way it answers 22 questions out of 27, with the mean 11, with the first token 3.
</div>

---

## Part 15. A language model and an embedding model

<p>
  If a transformer gives good token vectors, maybe any language model will do? Let’s test Qwen3-0.6B: it has the same architecture and the same size as Qwen3-Embedding-0.6B. An embedder is trained in the same way as the negative sampling from part 8, except that the pairs are a question and a matching text.
</p>

<div class="stage" id="stageLm" tabindex="0">
  <div class="stage-figure">
<svg id="lme" viewBox="0 0 960 500" role="img" aria-label="A language model and an embedding model of the same size: cosines, probabilities and the contrastive loss"><style>#lme { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lme-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lme-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lme-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="lme-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="lme-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="frL"><rect x="16" y="14" width="456" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3-0.6B: A LANGUAGE MODEL</text></g><g data-key="spL" data-only="1"><text x="36" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">28 layers, a vector of 1024 numbers</text><text x="36" y="101" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">0.6 billion parameters</text><text x="36" y="126" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="36" y="151" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">trained to guess the next token</text><text x="36" y="176" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">vector: the last token</text><text x="36" y="201" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="36" y="226" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">same architecture as on the right</text></g><g data-key="hmL" data-only="1"><text x="196" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">#7</text><text x="296" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">#8</text><text x="396" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">#9</text><text x="136" y="102" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">cat</text><rect x="148" y="76" width="96" height="40" rx="5" fill="#94B6DE" stroke="#73B222" stroke-width="2.2"/><text x="196" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0.977</text><rect x="248" y="76" width="96" height="40" rx="5" fill="#CCDCEF" stroke="#FFFFFF" stroke-width="1"/><text x="296" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.963</text><rect x="348" y="76" width="96" height="40" rx="5" fill="#B4CCE8" stroke="#FFFFFF" stroke-width="1"/><text x="396" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.969</text><text x="136" y="146" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">weather</text><rect x="148" y="120" width="96" height="40" rx="5" fill="#8AB0DB" stroke="#FFFFFF" stroke-width="1"/><text x="196" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0.979</text><rect x="248" y="120" width="96" height="40" rx="5" fill="#B2CBE7" stroke="#73B222" stroke-width="2.2"/><text x="296" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0.969</text><rect x="348" y="120" width="96" height="40" rx="5" fill="#A3C1E2" stroke="#FFFFFF" stroke-width="1"/><text x="396" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.973</text><text x="136" y="190" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">airport</text><rect x="148" y="164" width="96" height="40" rx="5" fill="#8FB3DC" stroke="#FFFFFF" stroke-width="1"/><text x="196" y="190" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0.978</text><rect x="248" y="164" width="96" height="40" rx="5" fill="#CCDCEF" stroke="#FFFFFF" stroke-width="1"/><text x="296" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.963</text><rect x="348" y="164" width="96" height="40" rx="5" fill="#AFC9E6" stroke="#73B222" stroke-width="2.2"/><text x="396" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">0.970</text><text x="36" y="232" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">cos(question, paragraph); diagonal: correct</text></g><g data-key="pL"><text x="36" y="266" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ROW SOFTMAX WITH τ = 0.05 AND LOSS</text><text x="136" y="296" font-size="13" fill="#111111" text-anchor="end" font-weight="700">cat</text><text x="196" y="296" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0.383</text><text x="276" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.290</text><text x="356" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.326</text><text x="436" y="296" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0.959</text><text x="136" y="322" font-size="13" fill="#111111" text-anchor="end" font-weight="700">weather</text><text x="196" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.369</text><text x="276" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0.304</text><text x="356" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.327</text><text x="436" y="322" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">1.191</text><text x="136" y="348" font-size="13" fill="#111111" text-anchor="end" font-weight="700">airport</text><text x="196" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.386</text><text x="276" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.286</text><text x="356" y="348" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0.329</text><text x="436" y="348" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">1.112</text><text x="436" y="270" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">loss</text><text x="36" y="386" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">average loss L = 1.088</text></g><g data-key="sumL"><text x="36" y="424" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">27 questions: 4 correct, all cos from 0.932 to 0.981</text></g><g data-key="frR"><rect x="488" y="14" width="456" height="430" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="504" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3-EMBEDDING-0.6B: AN EMBEDDER</text></g><g data-key="spR" data-only="1"><text x="508" y="76" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">28 layers, a vector of 1024 numbers</text><text x="508" y="101" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">0.6 billion parameters</text><text x="508" y="126" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="508" y="151" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">fine-tuned to bring a question</text><text x="508" y="176" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">and its matching answer closer</text><text x="508" y="201" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400"></text><text x="508" y="226" font-size="14.5" fill="#111111" text-anchor="start" font-weight="400">vector: the last token</text></g><g data-key="hmR" data-only="1"><text x="668" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">#7</text><text x="768" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">#8</text><text x="868" y="66" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">#9</text><text x="608" y="102" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">cat</text><rect x="620" y="76" width="96" height="40" rx="5" fill="#90B4DC" stroke="#73B222" stroke-width="2.2"/><text x="668" y="102" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0.440</text><rect x="720" y="76" width="96" height="40" rx="5" fill="#CFDEF0" stroke="#FFFFFF" stroke-width="1"/><text x="768" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.191</text><rect x="820" y="76" width="96" height="40" rx="5" fill="#B3CCE7" stroke="#FFFFFF" stroke-width="1"/><text x="868" y="102" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.299</text><text x="608" y="146" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">weather</text><rect x="620" y="120" width="96" height="40" rx="5" fill="#D9E5F3" stroke="#FFFFFF" stroke-width="1"/><text x="668" y="146" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.152</text><rect x="720" y="120" width="96" height="40" rx="5" fill="#3878C1" stroke="#73B222" stroke-width="2.2"/><text x="768" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0.787</text><rect x="820" y="120" width="96" height="40" rx="5" fill="#85ADD9" stroke="#FFFFFF" stroke-width="1"/><text x="868" y="146" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="400">0.482</text><text x="608" y="190" font-size="13.5" fill="#111111" text-anchor="end" font-weight="700">airport</text><rect x="620" y="164" width="96" height="40" rx="5" fill="#B5CDE8" stroke="#FFFFFF" stroke-width="1"/><text x="668" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.291</text><rect x="720" y="164" width="96" height="40" rx="5" fill="#C1D5EC" stroke="#FFFFFF" stroke-width="1"/><text x="768" y="190" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">0.246</text><rect x="820" y="164" width="96" height="40" rx="5" fill="#719FD3" stroke="#73B222" stroke-width="2.2"/><text x="868" y="190" font-size="14" fill="#FFFFFF" text-anchor="middle" font-weight="700">0.563</text><text x="508" y="232" font-size="12.5" fill="#5E5850" text-anchor="start" font-weight="400">cos(question, paragraph); diagonal: correct</text></g><g data-key="pR"><text x="508" y="266" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ROW SOFTMAX WITH τ = 0.05 AND LOSS</text><text x="608" y="296" font-size="13" fill="#111111" text-anchor="end" font-weight="700">cat</text><text x="668" y="296" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0.938</text><text x="748" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.006</text><text x="828" y="296" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.056</text><text x="908" y="296" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0.064</text><text x="608" y="322" font-size="13" fill="#111111" text-anchor="end" font-weight="700">weather</text><text x="668" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.000</text><text x="748" y="322" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0.998</text><text x="828" y="322" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.002</text><text x="908" y="322" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0.002</text><text x="608" y="348" font-size="13" fill="#111111" text-anchor="end" font-weight="700">airport</text><text x="668" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.004</text><text x="748" y="348" font-size="13.5" fill="#5E5850" text-anchor="middle" font-weight="400">0.002</text><text x="828" y="348" font-size="13.5" fill="#5F9420" text-anchor="middle" font-weight="700">0.994</text><text x="908" y="348" font-size="13.5" fill="#111111" text-anchor="end" font-weight="400">0.006</text><text x="908" y="270" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">loss</text><text x="508" y="386" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">average loss L = 0.024</text></g><g data-key="sumR"><text x="508" y="424" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">27 questions: 22 correct, cos from 0.083 to 0.787</text></g><g data-key="legend"><text x="480" y="482" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">rows: questions about the cat, weather, airport · columns: their correct paragraphs · blue: larger cosine (each model has its own scale)</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="frL frR legend spL spR" data-focus="frL frR">
      <div class="step-kicker">Step 1 · two models</div>
      <h4>Identical networks, different training</h4>
      <p>On the left is Qwen3-0.6B, the language model from the earlier articles of the series. On the right is Qwen3-Embedding-0.6B. They are built the same way: 28 transformer layers, a token vector of 1024 numbers, about 600 million parameters. The embedder was made by fine-tuning a language model of the same family.</p><p>Only the training task differs. The language model was trained to guess the next token. The embedder was trained so that the vector of a question is close to the vector of a matching answer.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR" data-focus="hmL">
      <div class="step-kicker">Step 2 · language model</div>
      <h4>Language model: everything looks like everything</h4>
      <p>Let’s take the last token vector from the language model, just as we do with the embedder, and compare three questions with three paragraphs. All nine cosines are between 0.963 and 0.979.</p><p>The vectors of a language model point in almost the same direction: this is a known property called anisotropy. The last token of such a model is getting ready to predict the next word, not to describe the meaning of the text.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR sumL" data-focus="sumL">
      <div class="step-kicker">Step 3 · the whole guide</div>
      <h4>Language model: 4 of 27</h4>
      <p>Over all 27 questions the language model found the correct paragraph in 4 cases, which is worse than TF-IDF (10). All its cosines lie between 0.932 and 0.981.</p><p>So taking a large model is not enough: it has to be taught to make vectors.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL spR sumL pL" data-focus="pL">
      <div class="step-kicker">Step 4 · contrastive loss</div>
      <h4>How an embedder is trained: the correct answer against the others</h4>
      <p>An embedder is trained on pairs “question, matching paragraph”. In a batch of several pairs every question has its own correct paragraph, and the paragraphs of the other pairs serve as wrong ones. The row of cosines is divided by the temperature <span class="math-inline" data-tex="\tau"></span> and passed through softmax, as in <a href="article.html?slug=softmax-regression-full-cycle">softmax regression</a>: this gives the probability of each paragraph. The loss equals <span class="math-inline" data-tex="-\ln"></span> of the probability of the correct one.</p><p>For the language model the probabilities are almost equal, about 1/3, and the loss is 1.088, almost <span class="math-inline" data-tex="\ln 3 \approx 1.099"></span>: the model does not tell the correct paragraph from the others.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL hmR sumL pL pR" data-focus="hmR pR">
      <div class="step-kicker">Step 5 · embedder</div>
      <h4>Embedder: loss 0.024</h4>
      <p>For the embedder the diagonal has 0.440, 0.787 and 0.563, and the values off the diagonal are smaller. Dividing by <span class="math-inline" data-tex="\tau = 0.05"></span> makes the difference 20 times larger, and the probabilities of the correct paragraphs become 0.938, 0.998 and 0.994. The loss is 0.024.</p><p>Such training is called contrastive: it brings the vectors of correct pairs together and pushes the others apart. Real training uses millions of such pairs.</p>
    </div>
    <div class="step-panel" data-on="frL frR legend hmL hmR pL pR sumL sumR" data-focus="sumR">
      <div class="step-kicker">Step 6 · result</div>
      <h4>Embedder: 22 of 27</h4>
      <p>Over all 27 questions the embedder found the correct paragraph in 22 cases. The cosines spread from 0.083 to 0.787: the model now has a “near, far” scale.</p><p>An encoder in the broad sense turns a text into token vectors. An embedder consists of an encoder, pooling and normalization trained together on a similarity task. Only models like this are used for search.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


### Working it out by hand: the contrastive loss for the question about the cat

<p>
  Divide the row of cosines <span class="math-inline" data-tex="\mathbf s"></span> by the temperature <span class="math-inline" data-tex="\tau"></span>, turn it into probabilities with softmax and take minus the logarithm of the probability of the correct paragraph: <span class="math-inline" data-tex="\ell = -\ln \frac{e^{s_{\text{corr}}/\tau}}{\sum_j e^{s_j/\tau}}"></span>. This loss is called InfoNCE. A small <span class="math-inline" data-tex="\tau"></span> stretches the difference between cosines: 0.1 becomes 2.
</p>


<div class="worked-example">
<div class="worked-label">Embedder</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">embedder</div><div class="math-display worked-trace-math" data-tex="\mathbf s = (0.44,\ 0.191,\ 0.299)"></div><div class="worked-trace-note">cat: #7, #8, #9</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">divide</div><div class="math-display worked-trace-math" data-tex="\mathbf s / \tau = (8.81,\ 3.83,\ 5.99)"></div><div class="worked-trace-note">τ = 0.05</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">softmax</div><div class="math-display worked-trace-math" data-tex="p_7 = \dfrac{e^{8.81}}{e^{8.81} + e^{3.83} + e^{5.99}} = \dfrac{1}{1 + e^{-4.98} + e^{-2.82}} = 0.938"></div><div class="worked-trace-note">divide the top and bottom by the first exponential</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">loss</div><div class="math-display worked-trace-math" data-tex="\ell = -\ln 0.938 = 0.064"></div><div class="worked-trace-note">for the first question</div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Language model</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">language model</div><div class="math-display worked-trace-math" data-tex="\mathbf s = (0.977,\ 0.963,\ 0.969)"></div><div class="worked-trace-note">cat: #7, #8, #9</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">divide</div><div class="math-display worked-trace-math" data-tex="\mathbf s / \tau = (19.53,\ 19.25,\ 19.37)"></div><div class="worked-trace-note">τ = 0.05</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">softmax</div><div class="math-display worked-trace-math" data-tex="p_7 = \dfrac{e^{19.53}}{e^{19.53} + e^{19.25} + e^{19.37}} = \dfrac{1}{1 + e^{-0.28} + e^{-0.16}} = 0.383"></div><div class="worked-trace-note">divide the top and bottom by the first exponential</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">loss</div><div class="math-display worked-trace-math" data-tex="\ell = -\ln 0.383 = 0.959"></div><div class="worked-trace-note">for the first question</div></div>
</div>
<p class="worked-reading">For the language model the cosines differ in the third decimal place, and even after dividing by τ the probability of the correct paragraph is 0.383, almost 1/3. The average loss over the three questions: embedder 0.024, language model 1.088. Training an embedder is descent on this loss.</p>
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a language model and an embedder of the same size give very different vectors: 4 and 22 correct out of 27. An embedder is fine-tuned with a contrastive loss: the vector of a question is pulled toward its own text and pushed away from the others, like the center and the context in word2vec.
</div>

---

## Part 16. The guide as vectors

<p>
  Let’s put it all together. Qwen3-Embedding turns each paragraph into a vector of 1024 numbers with length 1, the instruction “find paragraphs that answer the query” is added to the question, and similarity is computed as a dot product. For comparison we run the same search with TF-IDF from <a href="article.html?slug=word-vectors-count-based">the article about counts</a>, where the paragraph vector is made of word weights.
</p>

<div class="stage" id="stageMap" tabindex="0">
  <div class="stage-figure">
<svg id="map" viewBox="0 0 960 520" role="img" aria-label="The paragraphs of the guide on a map and the paragraphs closest to four questions"><style>#map { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="map-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="map-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="map-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker><marker id="map-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker><marker id="map-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker></defs>
<g data-key="fr"><rect x="16" y="14" width="584" height="470" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/><text x="32" y="38" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">PARAGRAPH MAP: 1024 NUMBERS → 2 (PCA)</text><circle cx="60.0" cy="110.3" r="7" fill="#3576C0"/><text x="54" y="94.25" font-size="13" fill="#111111" text-anchor="start" font-weight="400">#1 hand luggage</text><circle cx="150.5" cy="161.0" r="7" fill="#3576C0"/><text x="162.49" y="165.98" font-size="13" fill="#111111" text-anchor="start" font-weight="400">#2 baggage</text><circle cx="296.2" cy="407.0" r="7" fill="#8F7406"/><text x="308.21" y="411.98" font-size="13" fill="#111111" text-anchor="start" font-weight="400">#3 ticket refund</text><circle cx="286.6" cy="378.8" r="7" fill="#8F7406"/><text x="298.6" y="383.8" font-size="13" fill="#111111" text-anchor="start" font-weight="400">#4 check-in</text><circle cx="326.4" cy="440.0" r="7" fill="#8F7406"/><text x="338.44" y="445" font-size="13" fill="#111111" text-anchor="start" font-weight="400">#5 being late</text><circle cx="103.0" cy="113.2" r="7" fill="#3576C0"/><text x="116.96" y="116.18" font-size="13" fill="#111111" text-anchor="start" font-weight="400">#6 liquids</text><circle cx="115.2" cy="129.8" r="7" fill="#3576C0"/><text x="111.18" y="155.83" font-size="13" fill="#111111" text-anchor="end" font-weight="400">#7 animals</text><circle cx="555.7" cy="60.0" r="7" fill="#73B222"/><text x="543.66" y="65" font-size="13" fill="#111111" text-anchor="end" font-weight="400">#8 weather</text><circle cx="531.9" cy="175.3" r="7" fill="#73B222"/><text x="519.92" y="180.32" font-size="13" fill="#111111" text-anchor="end" font-weight="400">#9 taxi</text><circle cx="536.3" cy="103.3" r="7" fill="#73B222"/><text x="524.31" y="108.3" font-size="13" fill="#111111" text-anchor="end" font-weight="400">#10 Baiterek</text><circle cx="560.0" cy="219.4" r="7" fill="#73B222"/><text x="548" y="224.44" font-size="13" fill="#111111" text-anchor="end" font-weight="400">#11 hotel</text><circle cx="183.3" cy="203.5" r="7" fill="#3576C0"/><text x="195.3" y="208.53" font-size="13" fill="#111111" text-anchor="start" font-weight="400">#12 power bank</text></g><g data-key="rp"><rect x="616" y="14" width="328" height="470" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.3"/></g><g data-key="intro" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">HOW TO READ THE MAP</text><text x="632" y="72" font-size="15" fill="#111111" text-anchor="start" font-weight="400">each paragraph: 1024 numbers</text><text x="632" y="97" font-size="15" fill="#111111" text-anchor="start" font-weight="400">the map has only two: PCA</text><text x="632" y="122" font-size="15" fill="#111111" text-anchor="start" font-weight="400">keeps 38 % of the variance</text><text x="632" y="147" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="632" y="172" font-size="15" fill="#111111" text-anchor="start" font-weight="400">blue: what to take on a plane</text><text x="632" y="197" font-size="15" fill="#111111" text-anchor="start" font-weight="400">yellow: ticket and flight</text><text x="632" y="222" font-size="15" fill="#111111" text-anchor="start" font-weight="400">green: Astana</text><text x="632" y="247" font-size="15" fill="#111111" text-anchor="start" font-weight="400"></text><text x="632" y="272" font-size="15" fill="#111111" text-anchor="start" font-weight="400">the cosine is computed in all</text><text x="632" y="297" font-size="15" fill="#111111" text-anchor="start" font-weight="400">1024 numbers, not on the map</text></g><g data-key="q1" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QUESTION 15</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">“How much does it cost</text><text x="632" y="92" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">to transport a cat?”</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: CLOSEST</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. #7 animals</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.440</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. #2 baggage</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.343</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. #9 taxi</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.299</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: CLOSEST</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">all 12 cosines are 0</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">correct paragraph: #7 animals</text></g><g data-key="q1r" data-only="1"><circle cx="115.2" cy="129.8" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="150.5" cy="161.0" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="531.9" cy="175.3" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q2" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QUESTION 17</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">“What is the weather in Astana in winter?”</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: CLOSEST</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. #8 weather</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.787</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. #11 hotel</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.518</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. #10 Baiterek</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.514</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: CLOSEST</text><text x="632" y="288" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1. #9 taxi</text><text x="928" y="288" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.306</text><text x="632" y="312" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. #11 hotel</text><text x="928" y="312" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.291</text><text x="632" y="336" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. #10 Baiterek</text><text x="928" y="336" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.273</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">correct paragraph: #8 weather</text></g><g data-key="q2r" data-only="1"><circle cx="555.7" cy="60.0" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="560.0" cy="219.4" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="536.3" cy="103.3" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q3" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QUESTION 24</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">“Where can I spend the night?”</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: CLOSEST</text><text x="632" y="168" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">1. #11 hotel</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.381</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. #5 being late</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.314</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. #7 animals</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.293</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: CLOSEST</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">all 12 cosines are 0</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">correct paragraph: #11 hotel</text><text x="632" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">one word, and none shared</text><text x="632" y="430" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">with the paragraph</text></g><g data-key="q3r" data-only="1"><circle cx="560.0" cy="219.4" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="326.4" cy="440.0" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="115.2" cy="129.8" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="q4" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QUESTION 12</text><text x="632" y="70" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">“Can I take shampoo</text><text x="632" y="92" font-size="15" fill="#1F47B0" text-anchor="start" font-weight="700">on the plane?”</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3: CLOSEST</text><text x="632" y="168" font-size="14" fill="#111111" text-anchor="start" font-weight="400">1. #12 power bank</text><text x="928" y="168" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.428</text><text x="632" y="192" font-size="14" fill="#111111" text-anchor="start" font-weight="400">2. #7 animals</text><text x="928" y="192" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.363</text><text x="632" y="216" font-size="14" fill="#111111" text-anchor="start" font-weight="400">3. #3 ticket refund</text><text x="928" y="216" font-size="14" fill="#111111" text-anchor="end" font-weight="400">0.361</text><text x="632" y="260" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">TF-IDF: CLOSEST</text><text x="632" y="288" font-size="14" fill="#9C0908" text-anchor="start" font-weight="700">all 12 cosines are 0</text><text x="632" y="380" font-size="14" fill="#5F9420" text-anchor="start" font-weight="700">correct paragraph: #6 liquids</text><text x="632" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">shampoo is a liquid, but the vector</text><text x="632" y="430" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">chose a neighbor on the topic</text></g><g data-key="q4r" data-only="1"><circle cx="183.3" cy="203.5" r="16" fill="none" stroke="#73B222" stroke-width="3.0"/><circle cx="115.2" cy="129.8" r="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><circle cx="296.2" cy="407.0" r="10" fill="none" stroke="#B8B2A6" stroke-width="1.8"/></g><g data-key="sum" data-only="1"><text x="632" y="40" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">ALL 27 QUESTIONS</text><text x="632" y="76" font-size="16" fill="#5F9420" text-anchor="start" font-weight="700">Qwen3: 22 of 27 correct</text><text x="632" y="102" font-size="16" fill="#9C0908" text-anchor="start" font-weight="700">TF-IDF: 10 of 27 correct</text><text x="632" y="140" font-size="12.5" fill="#8A8A95" text-anchor="start" font-weight="400" letter-spacing="1">QWEN3 ERRORS: QUESTION → CHOICE</text><text x="632" y="168" font-size="13" fill="#111111" text-anchor="start" font-weight="400">How many kilograms of things can…</text><text x="648" y="186" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ #7 animals (should be #1)</text><text x="632" y="212" font-size="13" fill="#111111" text-anchor="start" font-weight="400">What is allowed on board?</text><text x="648" y="230" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ #12 power bank (should be #1)</text><text x="632" y="256" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Can I return a ticket?</text><text x="648" y="274" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ #5 being late (should be #3)</text><text x="632" y="300" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Can I take shampoo on the plane?</text><text x="648" y="318" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ #12 power bank (should be #6)</text><text x="632" y="344" font-size="13" fill="#111111" text-anchor="start" font-weight="400">Can I carry perfume in the cabin?</text><text x="648" y="362" font-size="13" fill="#9C0908" text-anchor="start" font-weight="400">→ #12 power bank (should be #6)</text></g><g data-key="legend"><text x="480" y="506" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">rings: the three closest paragraphs by Qwen3 (green first, blue second, gray third) · right: the same as a list, with TF-IDF for comparison</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="fr rp legend intro" data-focus="fr">
      <div class="step-kicker">Step 1 · map</div>
      <h4>Twelve paragraphs as points</h4>
      <p>Let’s turn all 12 paragraphs into Qwen3-Embedding vectors. To see them, we compress 1024 numbers to two with <a href="article.html?slug=pca-full-cycle">principal component analysis</a>. The map keeps 38 % of the variance, so it is rough, but the groups are visible: what to take on a plane is on the left, Astana on the right, tickets and flights at the bottom.</p><p>Nobody told the model about topics: the groups formed from the meaning of the texts.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q1 q1r" data-focus="q1 q1r">
      <div class="step-kicker">Step 2 · cat</div>
      <h4>The question about the cat</h4>
      <p>A question about transporting a cat. The closest paragraph is #7 about animals (0.440), then #2 about baggage and #9 about taxis. TF-IDF has no nonzero cosine for this question.</p><p>The rings show the three closest paragraphs. Similarity is computed in all 1024 numbers: the position on the map is only a hint.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q2 q2r" data-focus="q2 q2r">
      <div class="step-kicker">Step 3 · weather</div>
      <h4>The question about the weather</h4>
      <p>“What is the weather in Astana in winter?” Qwen3 confidently chooses #8 about frost: 0.787, and the second paragraph is behind by 0.269. TF-IDF chose the paragraph about taxis because of the word “Astana”.</p><p>The model linked “in winter” with “in December”, and “weather” with “frost” and “wind”, although there are no shared words.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q3 q3r" data-focus="q3 q3r">
      <div class="step-kicker">Step 4 · spending the night</div>
      <h4>One word in the question</h4>
      <p>“Where can I spend the night?” In Russian, after preprocessing, one word is left of this question, “переночевать” (to spend the night), and it does not occur in the guide. Qwen3 chose #11 about the hotel: 0.381.</p><p>The cosine is not high, but for search it only matters that the correct paragraph is above the others.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend q4 q4r" data-focus="q4 q4r">
      <div class="step-kicker">Step 5 · error</div>
      <h4>Where the embedding is wrong</h4>
      <p>“Can I take shampoo on the plane?” The right one is #6 about liquids up to 100 ml. Qwen3 put #12 about the power bank first (0.428), and #6 only 5th (0.337).</p><p>The vector caught the topic “what can be taken into the cabin” but not the fact that shampoo is a liquid. Such errors are fixed in the next articles, with hybrid search that adds words and with reranking.</p>
    </div>
    <div class="step-panel" data-on="fr rp legend sum" data-focus="sum">
      <div class="step-kicker">Step 6 · result</div>
      <h4>Result: 22 versus 10</h4>
      <p>Over all 27 questions Qwen3 put the correct paragraph first in 22, TF-IDF in 10. All five Qwen3 errors stay within one topic: questions about hand luggage and liquids went to neighboring paragraphs about the cabin, and “return a ticket” went to being late for a flight.</p><p>TF-IDF errors are different: there are no shared words, or the wrong word matched. The methods make different mistakes, so in search they are often combined.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  Now all the questions. Compare where the methods go wrong: TF-IDF where there are no shared words, the embedding where another paragraph on the same topic is close.
</p>

<div class="sv-live" id="cmpLive">
  <div class="sv-live-head"><strong>Interactive: TF-IDF versus embeddings on 27 questions</strong>
    <p>Choose a question (they are translated; the numbers were computed on the Russian texts). On the left are the TF-IDF cosines, on the right the Qwen3-Embedding-0.6B cosines; the correct paragraph is green. The numbers were computed in advance by the same models as in the article. The methods have different scales, so compare the order of the paragraphs, not the values.</p></div>
  <select class="tv-sel" id="cmpQ"></select>
  <div class="sv-btns" id="cmpPre" style="margin-top:10px"></div>
  <div class="tv-two"><div><h5>TF-IDF</h5><div class="tv-rows" id="cmpTf"></div></div><div><h5>Qwen3-Embedding</h5><div class="tv-rows" id="cmpEm"></div></div></div>
  <div class="sv-metrics" style="margin-top:12px"><div class="sv-metric"><span>TF-IDF: place of the correct one</span><strong id="cmpTfR">—</strong></div><div class="sv-metric"><span>Qwen3: place of the correct one</span><strong id="cmpEmR">—</strong></div></div>
  <p class="sv-note" id="cmpNote"></p>
</div>
<script>
(function () {
  var root = document.getElementById('cmpLive'); if (!root) return;
  var DATA = {"q": ["How many kilograms of things can I take on the plane?", "What is allowed on board?", "What bag is allowed in the cabin?", "How much does a checked suitcase weigh?", "How many kilograms can I check in as baggage?", "Can I return a ticket?", "Give me my ticket money back", "I want to cancel my trip, will I get my money back?", "When do I need to be at the airport?", "Until what time can I check in?", "I missed my plane, what should I do?", "Can I take shampoo on the plane?", "How much water can I bring through?", "Can I carry perfume in the cabin?", "How much does it cost to transport a cat?", "Can I fly with a dog?", "What is the weather in Astana in winter?", "Do I need a warm jacket?", "Is it cold there in December?", "How do I get from the airport to the city?", "How long does it take to get to the center?", "Where can I see the city from above?", "What is there to see in Astana?", "Where can I spend the night?", "When should I book a hotel?", "Can I check in a phone charger as baggage?", "Where do I put an external battery?"], "t": [0, 0, 0, 1, 1, 2, 2, 2, 3, 3, 4, 5, 5, 5, 6, 6, 7, 7, 7, 8, 8, 9, 9, 10, 10, 11, 11], "tf": [[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.553548, 0.0, 0.0, 0.0, 0.0, 0.186983, 0.190696, 0.0, 0.0, 0.0, 0.0, 0.172456], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.0, 0.3375, 0.0, 0.30974, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.518019, 0.0, 0.201802, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.277883, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.302512, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.449976, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.360661, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.175357, 0.0, 0.0, 0.0, 0.0, 0.186983, 0.190696, 0.0, 0.0, 0.0, 0.0, 0.544392], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.497568, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.267834, 0.306405, 0.273443, 0.291315, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.393333, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.449976, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.593143, 0.224692, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.267834, 0.306405, 0.273443, 0.291315, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.427817, 0.0], [0.0, 0.356965, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.386445], [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]], "em": [[0.529673, 0.497613, 0.405726, 0.305817, 0.216547, 0.324305, 0.534721, 0.1275, 0.259161, 0.135586, 0.197981, 0.374327], [0.366024, 0.386888, 0.371125, 0.277422, 0.291975, 0.298255, 0.456635, 0.144714, 0.238347, 0.168024, 0.21619, 0.477509], [0.563409, 0.337857, 0.228785, 0.243327, 0.216955, 0.53385, 0.329096, 0.165463, 0.167009, 0.156244, 0.129611, 0.429054], [0.538876, 0.618966, 0.31135, 0.160637, 0.203797, 0.207444, 0.41436, 0.179584, 0.228518, 0.182271, 0.150584, 0.367195], [0.494112, 0.657338, 0.370218, 0.266931, 0.2253, 0.314843, 0.527276, 0.138171, 0.241733, 0.15688, 0.184435, 0.437581], [0.22286, 0.34513, 0.4735, 0.326499, 0.485168, 0.15901, 0.249636, 0.148048, 0.238604, 0.263885, 0.252371, 0.395462], [0.181803, 0.254033, 0.594605, 0.315471, 0.584762, 0.092612, 0.159423, 0.112619, 0.26373, 0.239867, 0.25367, 0.257643], [0.256499, 0.318051, 0.535802, 0.312584, 0.435045, 0.146801, 0.203534, 0.197645, 0.256688, 0.203638, 0.302302, 0.363533], [0.245019, 0.307103, 0.426349, 0.488947, 0.349348, 0.207137, 0.269104, 0.270828, 0.45034, 0.281408, 0.445972, 0.419555], [0.165518, 0.276337, 0.241368, 0.504597, 0.225506, 0.199944, 0.200834, 0.188725, 0.18165, 0.168103, 0.243863, 0.122781], [0.218123, 0.237097, 0.477197, 0.437106, 0.5119, 0.147877, 0.257446, 0.13228, 0.3334, 0.125679, 0.307116, 0.30742], [0.337193, 0.267466, 0.36129, 0.298348, 0.273223, 0.337122, 0.363361, 0.170347, 0.285473, 0.176331, 0.238819, 0.427728], [0.366969, 0.28126, 0.191288, 0.180455, 0.102269, 0.456147, 0.410433, 0.146908, 0.224534, 0.115937, 0.154755, 0.252309], [0.360648, 0.238625, 0.230394, 0.207543, 0.166798, 0.386744, 0.372223, 0.177422, 0.181156, 0.149514, 0.205697, 0.404167], [0.297953, 0.342955, 0.251437, 0.126502, 0.192588, 0.178683, 0.440385, 0.191401, 0.299448, 0.208042, 0.21879, 0.236507], [0.146451, 0.218631, 0.348408, 0.270719, 0.229534, 0.12324, 0.468962, 0.227552, 0.291257, 0.204242, 0.217686, 0.336902], [0.121782, 0.186931, 0.120779, 0.107887, 0.094461, 0.127442, 0.151548, 0.786872, 0.481518, 0.514269, 0.517979, 0.148248], [0.2093, 0.138918, 0.133434, 0.14176, 0.196451, 0.147446, 0.177915, 0.244637, 0.118399, 0.16342, 0.221408, 0.232001], [0.119732, 0.152436, 0.116366, 0.139524, 0.09232, 0.165628, 0.157727, 0.643568, 0.139421, 0.180884, 0.181973, 0.188573], [0.207915, 0.21796, 0.366637, 0.321908, 0.274384, 0.165962, 0.291399, 0.246196, 0.563138, 0.28419, 0.347938, 0.322394], [0.299915, 0.277318, 0.276428, 0.356204, 0.228617, 0.246075, 0.323556, 0.20677, 0.621746, 0.35928, 0.277733, 0.293343], [0.140763, 0.12859, 0.163511, 0.137731, 0.166308, 0.130158, 0.23525, 0.191048, 0.256053, 0.404437, 0.207908, 0.189741], [0.126143, 0.144994, 0.126113, 0.083, 0.120661, 0.113126, 0.133165, 0.520801, 0.4888, 0.644472, 0.529867, 0.170099], [0.149072, 0.175632, 0.284789, 0.206149, 0.313914, 0.181355, 0.293269, 0.272133, 0.233921, 0.279499, 0.380918, 0.284256], [0.167759, 0.199596, 0.319633, 0.35352, 0.317835, 0.126139, 0.17702, 0.20891, 0.236157, 0.201228, 0.539744, 0.280431], [0.359689, 0.42374, 0.326594, 0.212673, 0.260336, 0.242369, 0.390636, 0.138719, 0.242222, 0.157627, 0.233971, 0.432414], [0.30868, 0.243226, 0.145437, 0.127502, 0.159057, 0.238229, 0.18695, 0.137487, 0.164694, 0.164138, 0.168962, 0.318834]]}, SHORT = ["hand luggage", "baggage", "ticket refund", "check-in", "being late", "liquids", "animals", "weather", "taxi", "Baiterek", "hotel", "power bank"];
  function rows(el, scores, target, mx) {
    var h = '';
    scores.forEach(function (s, i) {
      h += '<div class="tv-row' + (i === target ? ' ok' : '') + '"><span>#' + (i + 1) + ' ' + SHORT[i] + '</span><div class="tv-bar"><i style="width:' + (mx > 0 ? 100 * Math.max(s, 0) / mx : 0) + '%"></i></div><b>' + s.toFixed(3).replace('.', '.') + '</b></div>';
    });
    el.innerHTML = h;
  }
  var s = document.getElementById('cmpQ'), pb = document.getElementById('cmpPre');
  DATA.q.forEach(function (q, i) { var o = document.createElement('option'); o.value = i; o.textContent = (i + 1) + '. ' + q; s.appendChild(o); });
  [[14, 'cat'], [16, 'weather'], [23, 'spend the night'], [11, 'shampoo'], [5, 'return a ticket']].forEach(function (p) {
    var b = document.createElement('button'); b.type = 'button'; b.textContent = p[1]; b.addEventListener('click', function () { s.value = p[0]; draw(); }); pb.appendChild(b); });
  s.addEventListener('change', draw);
  function rank(sc, t) { if (Math.max.apply(null, sc) <= 0) return 0; var r = 1; sc.forEach(function (x, i) { if (i !== t && x > sc[t]) r++; }); return r; }
  function draw() {
    var i = +s.value, t = DATA.t[i], a = DATA.tf[i], b = DATA.em[i];
    rows(document.getElementById('cmpTf'), a, t, Math.max.apply(null, a));
    rows(document.getElementById('cmpEm'), b, t, Math.max.apply(null, b));
    var ra = rank(a, t), rb = rank(b, t);
    document.getElementById('cmpTfR').textContent = ra ? ra + ' of 12' : 'all zeros';
    document.getElementById('cmpEmR').textContent = rb + ' of 12';
    var note;
    if (!ra) note = 'The question has no word from the guide’s vocabulary: TF-IDF cannot choose anything. The embedding ' + (rb === 1 ? 'found the correct paragraph by meaning.' : 'was wrong too, its correct paragraph is at place ' + rb + '.');
    else if (ra === 1 && rb === 1) note = 'Both methods found the correct paragraph: the question shares words with it, and the meaning is the same.';
    else if (rb === 1) note = 'TF-IDF caught on the wrong word, the embedding found the correct paragraph by meaning.';
    else if (ra === 1) note = 'Here a shared word helped TF-IDF, and the embedding went to a neighboring paragraph on the same topic.';
    else note = 'Both were wrong. See where the embedding went: usually to a paragraph on the same topic.';
    document.getElementById('cmpNote').textContent = note;
  }
  s.value = 14; draw();
})();
</script>

<p>
  An embedding model is chosen by the MTEB leaderboard and tested on your own questions: twenty or thirty labeled questions, like ours, are enough to see the difference.
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>what to look at</th><th>what it is</th><th>in Qwen3-Embedding-0.6B</th></tr>
  <tr><td>dimension</td><td>how many numbers in a vector: memory and search speed</td><td>1 024; can be cut to 32–1024</td></tr>
  <tr><td>text length</td><td>how many tokens the model will read</td><td>32 768 tokens</td></tr>
  <tr><td>languages</td><td>what the training pairs were in</td><td>more than 100 languages</td></tr>
  <tr><td>instruction</td><td>whether the question needs a prefix</td><td>“Instruct: … Query:” for questions</td></tr>
  <tr><td>pooling</td><td>how to fold the matrix</td><td>last token, length 1</td></tr>
  <tr><td>quality</td><td>MTEB score on a similar task</td><td>test on your own data</td></tr>
</table></div>

<p>
  The dimension determines memory use: a vector of 1024 numbers at 4 bytes each takes 4 KB, and a million paragraphs take 4 GB. Qwen3-Embedding is trained so that the first numbers of the vector matter more than the last ones (Matryoshka Representation Learning): the vector can be cut and normalized again. On our questions:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>numbers in the vector</th><th>32</th><th>64</th><th>128</th><th>256</th><th>512</th><th>1024</th></tr>
  <tr><td>correct out of 27</td><td>14</td><td>15</td><td>20</td><td>19</td><td>21</td><td>22</td></tr>
</table></div>

<p>
  With 128 numbers the correct paragraph is found for 20 questions, with all 1024 numbers for 22. How to find the nearest vectors among millions and where to store them is the subject of the next article in the series.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> Qwen3 embeddings found the correct paragraph for 22 questions out of 27, TF-IDF for 10. An embedding copes with synonyms and rewording but makes mistakes within a topic: “shampoo” went to the paragraph about the power bank. The methods make different mistakes, so in search they are combined.
</div>

---

## Part 17. From diagrams to code

<p>
  All the code of the article is in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">the Colab notebook</a>. The first piece repeats the forward pass of part 2 on the same weights: the probabilities 0.1204 and 0.1295 and the loss 2.0803 per pair.
</p>

```python
W_in = np.array([[-0.078, 0.018, 0.033], [0.068, 0.170, -0.109], [-0.158, -0.081, -0.151], [0.150, 0.064, 0.145],
                 [-0.097, -0.055, 0.188], [0.036, 0.071, 0.059], [0.168, -0.060, -0.058], [0.098, 0.015, 0.096]])   # weights from part 2
U = np.array([[0.192, 0.176, 0.012], [0.070, 0.061, -0.046], [-0.066, 0.117, 0.083], [0.014, 0.006, -0.044],
              [-0.012, 0.067, 0.147], [0.013, 0.111, -0.097], [0.016, 0.175, -0.198], [-0.028, -0.016, 0.148]])

def softmax(z):
    e = np.exp(z - z.max())
    return e / e.sum()

h = W_in[ix["passes"]]                         # multiplying by one-hot = taking a row
p = softmax(U @ h)
print("p:", {w: round(float(x), 4) for w, x in zip(vocab, p)})
loss = -np.log(p[ix["who"]]) - np.log(p[ix["the"]])
print("loss of two pairs:", loss.round(4), " per pair:", (loss / 2).round(4), " ln 8 =", np.log(8).round(4))

# output:
# p: {'man': 0.1282, 'passes': 0.1254, 'sentence': 0.1237, 'should': 0.1238, 'swing': 0.1223, 'sword': 0.1267, 'the': 0.1295, 'who': 0.1204}
# loss of two pairs: 4.1606  per pair: 2.0803  ln 8 = 2.0794
```

<p>
  The second one computes the error “prediction minus truth” and makes a step of 0.05 (part 4).
</p>

```python
e = 2 * p.copy()                               # two context words: the sum of two error vectors
e[ix["who"]] -= 1
e[ix["the"]] -= 1
grad_U = np.outer(e, h)
grad_h = U.T @ e
print("e =", e.round(4))
print("grad h =", grad_h.round(4))
W2, U2 = W_in.copy(), U - 0.05 * grad_U
W2[ix["passes"]] -= 0.05 * grad_h
p2 = softmax(U2 @ W2[ix["passes"]])
print("after a step of 0.05: p(who) =", p2[ix["who"]].round(4), " p(the) =", p2[ix["the"]].round(4))

# output:
# e = [ 0.2563  0.2509  0.2474  0.2475  0.2445  0.2534 -0.7409 -0.7592]
# grad h = [0.0637 0.0179 0.0469]
# after a step of 0.05: p(who) = 0.1206  p(the) = 0.1298
```

<p>
  The third one checks part 11: descent on the expected loss of skip-gram with <span class="math-inline" data-tex="k = 2"></span> brings the dot products to PMI − ln k.
</p>

```python
CORPUS = ["the cat ate the fish", "the dog ate the fish", "a cat ate a bone", "a dog ate a bone",
          "the cat sat on the mat", "the dog sat on the mat", "a cat sat on a sofa", "a dog sat on a sofa",
          "the cat ate the bone", "the dog sat on the sofa", "a cat sat on a mat", "a dog ate a fish"]   # corpus of the article about counts
V = sorted({w for s in CORPUS for w in s.split()})
jx = {w: i for i, w in enumerate(V)}
X = np.zeros((11, 11))
for s in CORPUS:
    t = s.split()
    for i, w in enumerate(t):
        for j in range(max(0, i - 2), min(len(t), i + 3)):
            if j != i:
                X[jx[w], jx[t[j]]] += 1
N, Nw, k = X.sum(), X.sum(1), 2
EXP = k * np.outer(Nw, Nw) / N                 # how many times the pair is expected to be drawn as a negative
sig = lambda z: 1 / (1 + np.exp(-z))

def sgns(d, steps=60000, lr=0.05, seed=0):
    """descent on the expected loss of skip-gram with k negative examples"""
    rng = np.random.default_rng(seed)
    Wv, Cu = rng.normal(0, 0.1, (11, d)), rng.normal(0, 0.1, (11, d))
    for _ in range(steps):
        S = Wv @ Cu.T
        G = X * (1 - sig(S)) - EXP * sig(S)
        Wv, Cu = Wv + lr * G @ Cu / N * 11, Cu + lr * G.T @ Wv / N * 11
    return Wv @ Cu.T

mask = X > 0
target = np.log(np.where(mask, X, 1) * N / np.outer(Nw, Nw)) - np.log(k)     # PMI − ln k
for d in (11, 3):
    S = sgns(d)
    print(f"d = {d:2d}: mat–on v·u = {S[jx['mat'], jx['on']]:.4f} (target {target[jx['mat'], jx['on']]:.4f}),",
          f"max deviation {np.abs(S - target)[mask].max():.5f}, correlation {np.corrcoef(S[mask], target[mask])[0, 1]:.3f}")

# output:
# d = 11: mat–on v·u = 0.6931 (target 0.6931), max deviation 0.00013, correlation 1.000
# d =  3: mat–on v·u = -0.4503 (target 0.6931), max deviation 1.14365, correlation 0.557
```

<p>
  The fourth one searches the guide with embeddings through sentence-transformers (part 16), and the fifth takes apart what is inside: the last token and normalization (part 14). The guide and the questions in the notebook are in Russian.
</p>

```python
from sentence_transformers import SentenceTransformer

emb = SentenceTransformer("Qwen/Qwen3-Embedding-0.6B", model_kwargs={"dtype": torch.float32})
D = emb.encode(DOCS)                                          # each vector has length 1
Q = emb.encode([q for q, _ in QUERIES], prompt_name="query")  # the instruction is added to the question
S_em = Q @ D.T
hits = sum(S_em[i].argmax() == t for i, (_, t) in enumerate(QUERIES))
print(D.shape, "vector length:", np.linalg.norm(D[6]).round(4))
print(f"Qwen3: correct paragraph first in {hits} of {len(QUERIES)}")
i = 14
print(QUERIES[i][0], "→ №", S_em[i].argmax() + 1, S_em[i].round(3))

# output:
# (12, 1024) vector length: 1.0
# Qwen3: correct paragraph first in 22 of 27
# Сколько стоит перевезти кошку? → № 7 [0.298 0.343 0.251 0.127 0.193 0.179 0.44  0.191 0.299 0.208 0.219 0.237]
```

```python
from transformers import AutoTokenizer, AutoModel

tok = AutoTokenizer.from_pretrained("Qwen/Qwen3-Embedding-0.6B", padding_side="left")
model = AutoModel.from_pretrained("Qwen/Qwen3-Embedding-0.6B", dtype=torch.float32).eval()

def embed(texts, pool="last"):
    batch = tok(texts, padding=True, return_tensors="pt")    # the tokenizer appends <|endoftext|> itself
    with torch.no_grad():
        H = model(**batch).last_hidden_state                  # (texts, tokens, 1024)
    mask = batch["attention_mask"]
    if pool == "last":                                        # left padding: the last token is at position -1 for all
        v = H[:, -1]
    elif pool == "mean":
        v = (H * mask[..., None]).sum(1) / mask.sum(1, keepdim=True)
    else:                                                     # the first real token
        v = H[torch.arange(len(texts)), mask.argmax(1)]
    return torch.nn.functional.normalize(v, dim=-1).numpy()

print(tok.convert_ids_to_tokens(tok("Ручная кладь")["input_ids"])[-1])
print("difference from sentence-transformers:", np.abs(embed(DOCS) - D).max())
prompt = emb.prompts["query"]
for pool in ["last", "mean", "first"]:
    s = embed([prompt + q for q, _ in QUERIES], pool) @ embed(DOCS, pool).T
    print(pool, "correct:", sum(s[i].argmax() == t for i, (_, t) in enumerate(QUERIES)))

# output:
# <|endoftext|>
# difference from sentence-transformers: 2.6635826e-07
# last correct: 22
# mean correct: 11
# first correct: 3
```

<div class="callout">
  <strong>Key point of this part:</strong> skip-gram fits into a dozen lines of NumPy: a matrix row, softmax, the error <span class="math-inline" data-tex="\hat{\mathbf y} - \mathbf y"></span> and two outer products. A text embedder is called with one line, <code>encode</code>, and inside it has the same token vectors, the last token and division by the length.
</div>

---

## Part 18. What you should be able to reproduce from memory

<div class="end-list"><ol>
<li><strong>The data come from the text.</strong> A sliding window turns a corpus into “center → context” pairs. No labeling is needed, so the corpus can be of any size.</li>
<li><strong>The model consists of two <code>V × N</code> matrices.</strong> A row of <code>W_in</code> holds the vector of a word as a center, a row of <code>U</code> as a context. The hidden layer equals a row of <code>W_in</code>: multiplying by one-hot is indexing.</li>
<li><strong>A word has two vectors for a reason.</strong> With a single set, the term <span class="math-inline" data-tex="\exp(\lVert v \rVert^2)"></span> in the denominator would push all vectors toward zero. After training, the cosine between the two vectors of the same word turned out to be −0.9751.</li>
<li><strong>The loss equals the average negative log-likelihood.</strong> The upper reference point is <code>ln V</code> (complete ignorance), the lower one is the conditional entropy of the corpus. In our example the way goes from 2.0782 to 0.9092, and 99.2 % of it is covered.</li>
<li><strong>The gradient equals <code>ŷ − y</code>.</strong> Hence <code>grad U = e ⊗ h</code> and <code>grad v_c = Uᵀ e</code>. The correct words are pulled toward the center vector, all the others are pushed away.</li>
<li><strong>Skip-gram and CBOW differ in one step.</strong> In CBOW the context vectors are averaged and the correction is divided by <code>C</code>; in skip-gram the errors over the context words add up, and the center row changes.</li>
<li><strong>Full softmax is unusable.</strong> 33.6 ms per pair with <code>V = 100 000</code> versus 13.2 µs for negative sampling: a factor of 2541.</li>
<li><strong>Negative sampling changes the task.</strong> Binary classification “real pair or fake”, <code>k</code> negative examples are drawn from the frequency distribution to the power 3/4, and the result no longer has a probabilistic interpretation.</li>
<li><strong>Close vectors mean close contexts.</strong> Words with the same neighbors get the same vectors; the main weakness of the method comes from here too: antonyms turn out to be similar.</li>
<li><strong>Analogies appear as a side effect.</strong> A feature that changes the context in the same way gives the same shift of the vector, and four words become the vertices of a parallelogram.</li>
<li>GloVe trains the dot product to match the logarithm of the count with a cell weight; on a small corpus the vectors are not determined.</li><li>At the optimum of skip-gram with k negative examples v·u = PMI − ln k: the count-based path and the trained path compress the same matrix.</li><li>Word vectors are tested by correlation with human ratings, by choosing a synonym and by analogies.</li><li>A transformer gives contextual vectors; one vector per text is obtained by pooling, and in Qwen3-Embedding this is the last token.</li><li>An embedder is fine-tuned with a contrastive loss on “question, text” pairs; without this a language model of the same size gives poor vectors (4 of 27 versus 22).</li></ol></div>

<p>
  The next article in the series is about finding the nearest vectors among millions: exact search, approximate search and vector databases.
</p>

<p class="tiny">
  All the numbers in the article were obtained by running NumPy code and rounded to four decimal places. The initial weights of corpus A match the accompanying walkthrough of the shapes; the analytic gradients were checked against central differences (discrepancy 1.4·10⁻¹⁰ for skip-gram and 1.6·10⁻¹⁰ for negative sampling). Corpus A is a sentence of ten tokens; corpus B is twelve synthetic sentences written specially to demonstrate the analogy; in both cases the data are for teaching. The speed was measured on one core and depends on the machine: compare the ratio, not the absolute value. The traveler’s guide and the questions about it are made up for the example; the text vectors were computed by the models Qwen3-Embedding-0.6B and Qwen3-0.6B on a CPU, the code is in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word2vec-from-zero.ipynb">the notebook</a>. GloVe: J. Pennington et al., 2014; word2vec and PMI: O. Levy, Y. Goldberg, 2014.</p>
