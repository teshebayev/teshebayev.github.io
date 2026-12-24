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

.prose .stage-figure svg text[text-anchor="start"] { text-anchor: start !important; } .prose .stage-figure svg text[text-anchor="end"] { text-anchor: end !important; }
</style>

<p class="lead">One toy corpus of twelve sentences will go through every formula in the article: from the embedding table and one-hot to the co-occurrence matrix, PPMI and truncated decomposition. By the end, eleven words will have computed vectors in which cat lands next to dog and far from mat.</p>

<p>A computer does not know that <code>cat</code> and <code>dog</code> are similar while <code>cat</code> and <code>table</code> are not. To a model they are just different tokens. Our task is to turn each token into a short numeric vector so that words with similar meanings and contexts get vectors close to each other.</p>

<p>We will follow the line of methods that trains nothing by gradient: the vectors are <strong>computed</strong> from corpus statistics. First we count who stands next to whom, then we separate the link between words from plain frequency, then we compress the result with a decomposition. At every step the matrix shapes are written out and the numbers are filled in.</p>

<div class="callout-blue"><strong>What is covered:</strong> trained vectors (word2vec, CBOW, skip-gram, negative sampling, GloVe) are explained in <a href="article.html?slug=word2vec-from-zero">the next article</a>. Here is everything that came before them and that they rest on: lookup, one-hot, the distributional hypothesis, co-occurrence, PPMI, SVD, LSA and the geometry of analogies. The code and all the numbers are in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">the Colab notebook</a>.</div>

### The running corpus

<p>Every number in the article is computed on these twelve sentences. The corpus is small on purpose: the 11 × 11 matrix fits on the screen, and you can check every figure by hand.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>#</th><th>Sentence</th><th>#</th><th>Sentence</th></tr></thead><tbody>
<tr><td>1</td><td><code>the cat ate the fish</code></td><td>7</td><td><code>a cat sat on a sofa</code></td></tr>
<tr><td>2</td><td><code>the dog ate the fish</code></td><td>8</td><td><code>a dog sat on a sofa</code></td></tr>
<tr><td>3</td><td><code>a cat ate a bone</code></td><td>9</td><td><code>the cat ate the bone</code></td></tr>
<tr><td>4</td><td><code>a dog ate a bone</code></td><td>10</td><td><code>the dog sat on the sofa</code></td></tr>
<tr><td>5</td><td><code>the cat sat on the mat</code></td><td>11</td><td><code>a cat sat on a mat</code></td></tr>
<tr><td>6</td><td><code>the dog sat on the mat</code></td><td>12</td><td><code>a dog ate a fish</code></td></tr>
</tbody></table></div>

<p>There are 66 tokens and <strong>11 distinct words</strong>: <code>a, ate, bone, cat, dog, fish, mat, on, sat, sofa, the</code>. Frequencies: <code>a</code> and <code>the</code> occur 12 times each, <code>ate, cat, dog, on, sat</code> 6 times each, <code>bone, fish, mat, sofa</code> 3 times each.</p>

<div aria-label="Color key" class="semantic-key">
<span><i style="background:#3576C0"></i> input, tokens and parameters</span> <span><i style="background:#73B222"></i> forward pass and useful signal</span> <span><i style="background:#C30B0A"></i> error and negative signal</span> <span><i style="background:#C29E08"></i> current operation and context</span>
</div>

<div class="callout-blue">
  <strong>How to use the interactives:</strong> in the step-by-step diagrams, press “Next” and read the description of the step below the diagram. The ← → keys work when the diagram is in focus.
</div>

---

## Part 1. From text to a vector: vocabulary, index and embedding lookup

<p>Let’s start with the transformation shared by all the methods in this article. Suppose we have the sentence <code>the cat sat on the mat</code>. Tokenization gives us a sequence of tokens. Every token has a number in the vocabulary: for example, <code>cat → 1</code>, <code>sat → 2</code>.</p>

<p>That number is then used as the address of a row in a table called the <strong>embedding matrix</strong>. If the vocabulary has <code>V</code> words and the vector has <code>D</code> dimensions, the table has the shape <code>V × D</code>. The row with the word’s index serves as its current vector.</p>

<div class="callout-blue"><strong>Note:</strong> a lookup computes nothing: we pick one row of the matrix by the token index. It is the values in this row that will be trained later.</div>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Object</th><th>What it stores</th><th>Shape</th></tr></thead><tbody><tr><td>vocabulary</td><td>the mapping token → index</td><td><code>V</code> entries</td></tr><tr><td>matrix E</td><td>the vectors of all words</td><td><code>V × D</code></td></tr><tr><td>E[index(cat)]</td><td>the vector of the word cat</td><td><code>1 × D</code></td></tr></tbody></table></div>

<p>Let’s fix the sizes for our corpus. The vocabulary has <code>|V| = 11</code> words, and we take the vector dimension <code>D = 3</code>, small enough for the whole table to fit on the screen. Indices are assigned alphabetically: <code>a → 0</code>, <code>ate → 1</code>, <code>bone → 2</code>, <code>cat → 3</code>, … , <code>the → 10</code>.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Object</th><th>What it stores</th><th>Shape</th><th>How many numbers</th></tr></thead><tbody>
<tr><td>vocabulary</td><td>the mapping token → index</td><td><code>11</code> entries</td><td>—</td></tr>
<tr><td>table <code>E</code></td><td>the vectors of all words</td><td><code>11 × 3</code></td><td>33</td></tr>
<tr><td><code>E[3]</code></td><td>the vector of the word <code>cat</code></td><td><code>1 × 3</code></td><td>3</td></tr>
<tr><td>a sentence of 6 tokens</td><td>the vectors of all its words</td><td><code>6 × 3</code></td><td>18</td></tr>
<tr><td>the same table with <code>|V| = 50 000</code>, <code>D = 300</code></td><td>the vectors of a real vocabulary</td><td><code>50 000 × 300</code></td><td>15 000 000</td></tr>
</tbody></table></div>

<p>All you need to remember about embeddings is the shape <code>V × D</code>: there are as many rows as words, and the length of a vector equals the width of the table and does not depend on the vocabulary size.</p>

<div class="stage" id="stageC00" tabindex="0">
  <div class="stage-figure">
<svg id="wordReprViz" data-part="" viewBox="0 156 960 423" role="img" aria-label="Step-by-step visualization: how text becomes word vectors"><style>
#wordReprViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#wordReprViz .title { font-size:24px; font-weight:800; fill:#111111; }
#wordReprViz .subtitle { font-size:15px; fill:#5E5850; }
#wordReprViz .tok { fill:#ffffff; stroke:#3576C0; stroke-width:1.4; }
#wordReprViz .tok-sel { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
#wordReprViz .tok-bad { fill:#FFF2F2; stroke:#C30B0A; stroke-width:2; }
#wordReprViz .tok-label { font-family:'Courier New', Courier, monospace; font-size:16px; fill:#111111;
text-anchor:middle; dominant-baseline:central; }
#wordReprViz .idx { font-size:18px; fill:#9a958d; text-anchor:middle; dominant-baseline:central; }
#wordReprViz .idx-sel { font-size:18px; fill:#4d7a14; font-weight:700; text-anchor:middle; dominant-baseline:central; }
#wordReprViz .vec { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#wordReprViz .algo { fill:#F4F4F2; stroke:#5E5850; stroke-width:1.4; }
#wordReprViz .matrix { fill:#ffffff; stroke:#73B222; stroke-width:1.6; }
#wordReprViz .matrix-line { stroke:#9fd06a; stroke-width:1; }
#wordReprViz .matrix-hi { fill:#CDE9A6; }
#wordReprViz .dimarrow { stroke:#5E5850; stroke-width:1.3; }
#wordReprViz .redarrow { stroke:#C30B0A; stroke-width:2; fill:none; }
#wordReprViz .lbl-muted  { fill:#8a857d; font-size:15px; }
#wordReprViz .lbl-active { fill:#111111; font-size:16px; font-weight:700; }
#wordReprViz .lbl-green  { fill:#5E8F1A; font-size:15px; }
#wordReprViz .lbl-green-active { fill:#4d7a14; font-size:16px; font-weight:700; }
#wordReprViz .note { fill:#5E5850; font-size:15px; }
#wordReprViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#wordReprViz .caption-red { fill:#C30B0A; font-size:15px; }
#wordReprViz .dimtext { fill:#5E5850; font-size:14px; }
#wordReprViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#wordReprViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#wordReprViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#wordReprViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="lvGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="lvGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
<marker id="lvRed" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#C30B0A"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text><text x="500" y="492" class="lbl-active">Text: the raw data</text>
<text x="500" y="232" class="note">A neural network works with numbers,</text>
<text x="500" y="254" class="note">not with raw characters. So every</text>
<text x="500" y="276" class="note">word has to be turned into a numeric vector.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect>
<text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect>
<text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect>
<text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect>
<text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect>
<text x="344" y="405" class="tok-label">.</text><text x="500" y="492" class="lbl-muted">Text: the raw data</text>
<text x="500" y="406" class="lbl-active">Sequence of tokens</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect>
<text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect>
<text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect>
<text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect>
<text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect>
<text x="344" y="405" class="tok-label">.</text>
<line x1="163" y1="386" x2="163" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="211" y1="386" x2="211" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="257" y1="386" x2="257" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="301" y1="386" x2="301" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="344" y1="386" x2="344" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<rect x="152" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="200" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="246" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="290" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="333" y="290" width="22" height="66" rx="6" class="vec"></rect><text x="500" y="492" class="lbl-muted">Text: the raw data</text>
<text x="500" y="406" class="lbl-muted">Sequence of tokens</text>
<text x="500" y="316" class="lbl-green-active">Word representation: a vector</text>
<text x="500" y="338" class="lbl-green">(what the model receives)</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect>
<text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect>
<text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect>
<text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect>
<text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect>
<text x="344" y="405" class="tok-label">.</text>
<line x1="163" y1="386" x2="163" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="211" y1="386" x2="211" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="257" y1="386" x2="257" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="301" y1="386" x2="301" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="344" y1="386" x2="344" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<rect x="152" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="200" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="246" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="290" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="333" y="290" width="22" height="66" rx="6" class="vec"></rect>
<line x1="163" y1="288" x2="163" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="211" y1="288" x2="211" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="257" y1="288" x2="257" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="301" y1="288" x2="301" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<line x1="344" y1="288" x2="344" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#lvGreen)"></line>
<rect x="146" y="196" width="216" height="54" rx="12" class="algo"></rect>
<text x="254" y="216" class="tok-label" font-size="15">Your model</text>
<text x="254" y="236" class="tok-label" font-size="14" fill="#5E5850">(e.g. neural network)</text><text x="500" y="492" class="lbl-muted">Text: the raw data</text>
<text x="500" y="406" class="lbl-muted">Sequence of tokens</text>
<text x="500" y="324" class="lbl-green">Word representation: a vector</text>
<text x="500" y="223" class="lbl-active">The algorithm that solves the task</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Token index</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">in the vocabulary</text><text x="103" y="362" class="idx-sel">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok-sel"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok"></rect><text x="302" y="437" class="tok-label">.</text><rect x="560" y="392" width="320" height="78" rx="12" fill="#FAFAFA" stroke="#E2DFDA" stroke-width="1.2"></rect>
<text x="582" y="422" class="note">Every token corresponds to one</text>
<text x="582" y="446" class="note">integer: its position</text>
<text x="582" y="468" class="note">in a fixed vocabulary.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Token index</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">in the vocabulary</text><text x="103" y="362" class="idx-sel">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok-sel"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok"></rect><text x="302" y="437" class="tok-label">.</text><rect x="600" y="300" width="180" height="180" rx="4" class="matrix"></rect><line x1="600" y1="318" x2="780" y2="318" class="matrix-line"></line><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><line x1="600" y1="372" x2="780" y2="372" class="matrix-line"></line><line x1="600" y1="390" x2="780" y2="390" class="matrix-line"></line><line x1="600" y1="408" x2="780" y2="408" class="matrix-line"></line><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><line x1="600" y1="462" x2="780" y2="462" class="matrix-line"></line><rect x="601" y="336" width="178" height="18" class="matrix-hi"></rect><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><text x="590" y="345" class="idx-sel" text-anchor="end">39</text><line x1="602" y1="288" x2="778" y2="288" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="690" y="280" class="dimtext" text-anchor="middle">Embedding dimension</text><line x1="802" y1="302" x2="802" y2="478" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="814" y="385" class="dimtext">Vocab</text><text x="814" y="403" class="dimtext">size</text><text x="430" y="540" class="note" text-anchor="middle">One row per word: each row holds its vector.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="202" y="298" class="lbl-muted" text-anchor="middle">Token index</text>
<text x="202" y="318" class="lbl-muted" text-anchor="middle">in the vocabulary</text><text x="103" y="362" class="idx">39</text><line x1="103" y1="418" x2="103" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="86" y="420" width="34" height="34" rx="5" class="tok"></rect><text x="103" y="437" class="tok-label">I</text><text x="154" y="362" class="idx">1592</text><line x1="154" y1="418" x2="154" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="128" y="420" width="52" height="34" rx="5" class="tok"></rect><text x="154" y="437" class="tok-label">saw</text><text x="205" y="362" class="idx">10</text><line x1="205" y1="418" x2="205" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="190" y="420" width="30" height="34" rx="5" class="tok"></rect><text x="205" y="437" class="tok-label">a</text><text x="254" y="362" class="idx">2548</text><line x1="254" y1="418" x2="254" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="230" y="420" width="48" height="34" rx="5" class="tok"></rect><text x="254" y="437" class="tok-label">cat</text><text x="302" y="362" class="idx-sel">5</text><line x1="302" y1="418" x2="302" y2="372" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="288" y="420" width="28" height="34" rx="5" class="tok-sel"></rect><text x="302" y="437" class="tok-label">.</text><rect x="600" y="300" width="180" height="180" rx="4" class="matrix"></rect><line x1="600" y1="318" x2="780" y2="318" class="matrix-line"></line><line x1="600" y1="336" x2="780" y2="336" class="matrix-line"></line><line x1="600" y1="354" x2="780" y2="354" class="matrix-line"></line><line x1="600" y1="372" x2="780" y2="372" class="matrix-line"></line><line x1="600" y1="390" x2="780" y2="390" class="matrix-line"></line><line x1="600" y1="408" x2="780" y2="408" class="matrix-line"></line><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><line x1="600" y1="462" x2="780" y2="462" class="matrix-line"></line><rect x="601" y="426" width="178" height="18" class="matrix-hi"></rect><line x1="600" y1="426" x2="780" y2="426" class="matrix-line"></line><line x1="600" y1="444" x2="780" y2="444" class="matrix-line"></line><text x="590" y="435" class="idx-sel" text-anchor="end">5</text><line x1="602" y1="288" x2="778" y2="288" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="690" y="280" class="dimtext" text-anchor="middle">Embedding dimension</text><line x1="802" y1="302" x2="802" y2="478" class="dimarrow" marker-start="url(#lvGray)" marker-end="url(#lvGray)"></line><text x="814" y="385" class="dimtext">Vocab</text><text x="814" y="403" class="dimtext">size</text><path d="M 302,374 C 360,478 510,478 596,438" class="redarrow" marker-end="url(#lvRed)"></path>
<text x="430" y="560" class="caption-red" text-anchor="middle">The index picks a row, and that row is the token’s vector</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><rect x="110" y="420" width="34" height="34" rx="5" class="tok"></rect>
<text x="127" y="437" class="tok-label">I</text>
<rect x="152" y="420" width="52" height="34" rx="5" class="tok"></rect>
<text x="178" y="437" class="tok-label">saw</text>
<rect x="214" y="420" width="30" height="34" rx="5" class="tok"></rect>
<text x="229" y="437" class="tok-label">a</text>
<rect x="254" y="420" width="58" height="34" rx="5" class="tok-bad"></rect>
<text x="283" y="437" class="tok-label">&amp;%!</text>
<rect x="322" y="420" width="28" height="34" rx="5" class="tok"></rect>
<text x="336" y="437" class="tok-label">.</text><line x1="127" y1="418" x2="127" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="178" y1="418" x2="178" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="229" y1="418" x2="229" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="283" y1="418" x2="283" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line>
<line x1="336" y1="418" x2="336" y2="338" stroke="#8a857d" stroke-width="1.2" marker-end="url(#lvGray)"></line><rect x="110" y="300" width="34" height="34" rx="5" class="tok"></rect>
<text x="127" y="317" class="tok-label">I</text>
<rect x="152" y="300" width="52" height="34" rx="5" class="tok"></rect>
<text x="178" y="317" class="tok-label">saw</text>
<rect x="214" y="300" width="30" height="34" rx="5" class="tok"></rect>
<text x="229" y="317" class="tok-label">a</text>
<rect x="252" y="300" width="62" height="34" rx="5" class="tok-sel"></rect>
<text x="283" y="317" class="tok-label">UNK</text>
<rect x="322" y="300" width="28" height="34" rx="5" class="tok"></rect>
<text x="336" y="317" class="tok-label">.</text><path d="M 460,440 L 318,438" class="redarrow" marker-end="url(#lvRed)"></path>
<text x="470" y="443" class="caption-red">token not in the vocabulary</text><text x="560" y="306" class="note">The vocabulary is fixed in advance,</text>
<text x="560" y="346" class="note">so some tokens will be unknown.</text>
<text x="560" y="382" class="note">We replace such tokens with the special</text>
<text x="560" y="404" class="note-em">UNK <tspan class="note" fill="#5E5850">token.</tspan></text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>Text goes in</h4>
      <p>The model works with numbers, not with letters</p><p class="stage-context">The diagram shows how a lookup works; the numbers below it come from the running corpus of the article.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Splitting the text into tokens</h4>
      <p>The text turns into a sequence of tokens</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>Each token → a vector</h4>
      <p>This vector is the word’s representation</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Passing the vectors to the model</h4>
      <p>What reaches the model’s input is already vectors</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>Token → index</h4>
      <p>Every token has an index in the vocabulary</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>The embedding table</h4>
      <p>The embedding matrix: vocabulary size × vector dimension</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · diagram</div>
      <h4>Fetching the vector we need</h4>
      <p>The index picks a row, and that row is the token’s vector</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Step 8 · diagram</div>
      <h4>Unknown tokens (UNK)</h4>
      <p>Tokens outside the vocabulary are replaced with the special UNK</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The sizes in the diagram are made up; in the numbers of the article it is always <code>|V| = 11</code> and <code>D = 3</code>.</p>

<p>Now let’s use real numbers. The vectors below are not invented: they are the same <code>11 × 3</code> table we will get at the end of part 5 by decomposing the PPMI matrix. For now, just watch how a row is taken from the table.</p>

<p>Let’s take one sentence of the running corpus and turn it step by step into a matrix of numbers.</p>

<div class="stage" id="stageC01" tabindex="0">
  <div class="stage-figure">
<svg id="lookupViz" data-part="" viewBox="0 100 960 471" role="img" aria-label="Step-by-step visualization: a sentence becomes a matrix of vectors"><style>
#lookupViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#lookupViz .title { font-size:24px; font-weight:800; fill:#111111; }
#lookupViz .subtitle { font-size:15px; fill:#5E5850; }
#lookupViz .note { fill:#5E5850; font-size:15px; }
#lookupViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#lookupViz .caption-red { fill:#C30B0A; font-size:15px; }
#lookupViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#lookupViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#lookupViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#lookupViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#lookupViz .idx { font-family:'Courier New', Courier, monospace; font-size:13px; fill:#8a857d; text-anchor:middle; }
#lookupViz .tok { fill:#ffffff; stroke:#3576C0; stroke-width:1.4; }
#lookupViz .tok-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
#lookupViz .cell { fill:#F0F6FC; stroke:#3576C0; stroke-width:1.1; }
#lookupViz .cell-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#lookupViz .cell-off { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1; }
#lookupViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#lookupViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#lookupViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#lookupViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#lookupViz .arw { stroke:#73B222; stroke-width:1.6; fill:none; }
#lookupViz .arw-gray { stroke:#8a857d; stroke-width:1.2; fill:none; }
#lookupViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#lookupViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#lookupViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#lookupViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="lkGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8"><path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path></marker>
<marker id="lkGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8"><path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path></marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><rect x="90" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="166" class="mono" text-anchor="middle">the</text><rect x="220" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="166" class="mono" text-anchor="middle">cat</text><rect x="350" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="166" class="mono" text-anchor="middle">sat</text><rect x="480" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="166" class="mono" text-anchor="middle">on</text><rect x="610" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="166" class="mono" text-anchor="middle">the</text><rect x="740" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="166" class="mono" text-anchor="middle">mat</text><rect x="90" y="240" width="780" height="150" rx="12" class="box"></rect>
<text x="118" y="284" class="lbl-b">Six tokens, five distinct words</text>
<text x="118" y="322" class="note">The word the occurs twice and gets the same vector both times.</text>
<text x="118" y="356" class="note">The model knows nothing about these words yet: to it they are just strings of characters.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="90" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="166" class="mono" text-anchor="middle">the</text><rect x="220" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="166" class="mono" text-anchor="middle">cat</text><rect x="350" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="166" class="mono" text-anchor="middle">sat</text><rect x="480" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="166" class="mono" text-anchor="middle">on</text><rect x="610" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="166" class="mono" text-anchor="middle">the</text><rect x="740" y="140" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="166" class="mono" text-anchor="middle">mat</text><text x="45" y="240" class="hdr">VOCABULARY: 11 ENTRIES, ALPHABETICAL INDICES</text><rect x="45" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="82" y="278" class="val">a</text><text x="82" y="298" class="idx">0</text><rect x="125" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="162" y="278" class="val">ate</text><text x="162" y="298" class="idx">1</text><rect x="205" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="242" y="278" class="val">bone</text><text x="242" y="298" class="idx">2</text><rect x="285" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="322" y="278" class="val">cat</text><text x="322" y="298" class="idx">3</text><rect x="365" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="402" y="278" class="val">dog</text><text x="402" y="298" class="idx">4</text><rect x="445" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="482" y="278" class="val">fish</text><text x="482" y="298" class="idx">5</text><rect x="525" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="562" y="278" class="val">mat</text><text x="562" y="298" class="idx">6</text><rect x="605" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="642" y="278" class="val">on</text><text x="642" y="298" class="idx">7</text><rect x="685" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="722" y="278" class="val">sat</text><text x="722" y="298" class="idx">8</text><rect x="765" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="802" y="278" class="val">sofa</text><text x="802" y="298" class="idx">9</text><rect x="845" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="882" y="278" class="val">the</text><text x="882" y="298" class="idx">10</text><text x="45" y="360" class="note">The vocabulary only stores the mapping “string → number”. It holds no numbers about meaning.</text>
<text x="45" y="392" class="note">Green marks the five words that occur in our sentence.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="90" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="156" class="mono" text-anchor="middle">the</text><line x1="150" y1="174" x2="150" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="120" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="150" y="218" class="val">10</text><rect x="220" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="156" class="mono" text-anchor="middle">cat</text><line x1="280" y1="174" x2="280" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="250" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="280" y="218" class="val">3</text><rect x="350" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="156" class="mono" text-anchor="middle">sat</text><line x1="410" y1="174" x2="410" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="380" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="410" y="218" class="val">8</text><rect x="480" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="156" class="mono" text-anchor="middle">on</text><line x1="540" y1="174" x2="540" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="510" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="540" y="218" class="val">7</text><rect x="610" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="156" class="mono" text-anchor="middle">the</text><line x1="670" y1="174" x2="670" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="640" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="670" y="218" class="val">10</text><rect x="740" y="130" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="156" class="mono" text-anchor="middle">mat</text><line x1="800" y1="174" x2="800" y2="192" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="770" y="196" width="60" height="32" rx="6" class="cell"></rect><text x="800" y="218" class="val">6</text><text x="45" y="240" class="hdr">VOCABULARY: 11 ENTRIES, ALPHABETICAL INDICES</text><rect x="45" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="82" y="278" class="val">a</text><text x="82" y="298" class="idx">0</text><rect x="125" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="162" y="278" class="val">ate</text><text x="162" y="298" class="idx">1</text><rect x="205" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="242" y="278" class="val">bone</text><text x="242" y="298" class="idx">2</text><rect x="285" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="322" y="278" class="val">cat</text><text x="322" y="298" class="idx">3</text><rect x="365" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="402" y="278" class="val">dog</text><text x="402" y="298" class="idx">4</text><rect x="445" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="482" y="278" class="val">fish</text><text x="482" y="298" class="idx">5</text><rect x="525" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="562" y="278" class="val">mat</text><text x="562" y="298" class="idx">6</text><rect x="605" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="642" y="278" class="val">on</text><text x="642" y="298" class="idx">7</text><rect x="685" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="722" y="278" class="val">sat</text><text x="722" y="298" class="idx">8</text><rect x="765" y="256" width="74" height="52" rx="7" class="cell"></rect><text x="802" y="278" class="val">sofa</text><text x="802" y="298" class="idx">9</text><rect x="845" y="256" width="74" height="52" rx="7" class="cell-hot"></rect><text x="882" y="278" class="val">the</text><text x="882" y="298" class="idx">10</text><text x="45" y="360" class="note">Two identical words gave two identical indices, so their vectors are identical too.</text>
<text x="45" y="392" class="note-em">The text ends here: from now on only the numbers are used.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="520" y="128" class="hdr">TABLE E: 11 × 3</text>
<text x="640" y="152" class="idx">d₁</text>
<text x="720" y="152" class="idx">d₂</text>
<text x="800" y="152" class="idx">d₃</text>
<line x1="520" y1="160" x2="850" y2="160" class="rowline"></line><text x="520" y="186" class="val" text-anchor="start">a</text><text x="597" y="186" class="idx">0</text><text x="640" y="186" class="val" fill="#b9b5ae">−1.4052</text><text x="720" y="186" class="val" fill="#b9b5ae">−0.9765</text><text x="800" y="186" class="val" fill="#b9b5ae">0.1186</text><line x1="520" y1="194" x2="850" y2="194" class="rowline"></line><text x="520" y="214" class="val" text-anchor="start">ate</text><text x="597" y="214" class="idx">1</text><text x="640" y="214" class="val" fill="#b9b5ae">−1.8507</text><text x="720" y="214" class="val" fill="#b9b5ae">−0.3529</text><text x="800" y="214" class="val" fill="#b9b5ae">1.3248</text><line x1="520" y1="222" x2="850" y2="222" class="rowline"></line><text x="520" y="242" class="val" text-anchor="start">bone</text><text x="597" y="242" class="idx">2</text><text x="640" y="242" class="val" fill="#b9b5ae">−1.2813</text><text x="720" y="242" class="val" fill="#b9b5ae">0.5276</text><text x="800" y="242" class="val" fill="#b9b5ae">0.9475</text><line x1="520" y1="250" x2="850" y2="250" class="rowline"></line><rect x="514" y="251" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="270" class="val" text-anchor="start" font-weight="700">cat</text><text x="597" y="270" class="idx">3</text><text x="640" y="270" class="val">−0.8711</text><text x="720" y="270" class="val">0.5549</text><text x="800" y="270" class="val">−0.0594</text><line x1="520" y1="278" x2="850" y2="278" class="rowline"></line><text x="520" y="298" class="val" text-anchor="start">dog</text><text x="597" y="298" class="idx">4</text><text x="640" y="298" class="val" fill="#b9b5ae">−0.8711</text><text x="720" y="298" class="val" fill="#b9b5ae">0.5549</text><text x="800" y="298" class="val" fill="#b9b5ae">−0.0594</text><line x1="520" y1="306" x2="850" y2="306" class="rowline"></line><text x="520" y="326" class="val" text-anchor="start">fish</text><text x="597" y="326" class="idx">5</text><text x="640" y="326" class="val" fill="#b9b5ae">−1.2813</text><text x="720" y="326" class="val" fill="#b9b5ae">0.5276</text><text x="800" y="326" class="val" fill="#b9b5ae">0.9475</text><line x1="520" y1="334" x2="850" y2="334" class="rowline"></line><rect x="514" y="335" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="354" class="val" text-anchor="start" font-weight="700">mat</text><text x="597" y="354" class="idx">6</text><text x="640" y="354" class="val">−1.0857</text><text x="720" y="354" class="val">1.4859</text><text x="800" y="354" class="val">−1.0508</text><line x1="520" y1="362" x2="850" y2="362" class="rowline"></line><rect x="514" y="363" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="382" class="val" text-anchor="start" font-weight="700">on</text><text x="597" y="382" class="idx">7</text><text x="640" y="382" class="val">−1.4410</text><text x="720" y="382" class="val">−2.0457</text><text x="800" y="382" class="val">−1.6177</text><line x1="520" y1="390" x2="850" y2="390" class="rowline"></line><rect x="514" y="391" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="410" class="val" text-anchor="start" font-weight="700">sat</text><text x="597" y="410" class="idx">8</text><text x="640" y="410" class="val">−0.9714</text><text x="720" y="410" class="val">0.8235</text><text x="800" y="410" class="val">−0.5114</text><line x1="520" y1="418" x2="850" y2="418" class="rowline"></line><text x="520" y="438" class="val" text-anchor="start">sofa</text><text x="597" y="438" class="idx">9</text><text x="640" y="438" class="val" fill="#b9b5ae">−1.0857</text><text x="720" y="438" class="val" fill="#b9b5ae">1.4859</text><text x="800" y="438" class="val" fill="#b9b5ae">−1.0508</text><line x1="520" y1="446" x2="850" y2="446" class="rowline"></line><rect x="514" y="447" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="466" class="val" text-anchor="start" font-weight="700">the</text><text x="597" y="466" class="idx">10</text><text x="640" y="466" class="val">−1.4052</text><text x="720" y="466" class="val">−0.9765</text><text x="800" y="466" class="val">0.1186</text><line x1="520" y1="474" x2="850" y2="474" class="rowline"></line><text x="60" y="150" class="lbl-b">Sentence indices</text><text x="60" y="190" class="mono">the → 10</text><text x="60" y="220" class="mono">cat → 3</text><text x="60" y="250" class="mono">sat → 8</text><text x="60" y="280" class="mono">on → 7</text><text x="60" y="310" class="mono">the → 10</text><text x="60" y="340" class="mono">mat → 6</text><text x="60" y="400" class="note">The row number</text>
<text x="60" y="426" class="note">equals the word index.</text>
<text x="60" y="466" class="note">For now we take the</text>
<text x="60" y="492" class="note">numbers as given:</text>
<text x="60" y="518" class="note">they are computed in part 5.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="520" y="128" class="hdr">TABLE E: 11 × 3</text>
<text x="640" y="152" class="idx">d₁</text>
<text x="720" y="152" class="idx">d₂</text>
<text x="800" y="152" class="idx">d₃</text>
<line x1="520" y1="160" x2="850" y2="160" class="rowline"></line><text x="520" y="186" class="val" text-anchor="start">a</text><text x="597" y="186" class="idx">0</text><text x="640" y="186" class="val" fill="#b9b5ae">−1.4052</text><text x="720" y="186" class="val" fill="#b9b5ae">−0.9765</text><text x="800" y="186" class="val" fill="#b9b5ae">0.1186</text><line x1="520" y1="194" x2="850" y2="194" class="rowline"></line><text x="520" y="214" class="val" text-anchor="start">ate</text><text x="597" y="214" class="idx">1</text><text x="640" y="214" class="val" fill="#b9b5ae">−1.8507</text><text x="720" y="214" class="val" fill="#b9b5ae">−0.3529</text><text x="800" y="214" class="val" fill="#b9b5ae">1.3248</text><line x1="520" y1="222" x2="850" y2="222" class="rowline"></line><text x="520" y="242" class="val" text-anchor="start">bone</text><text x="597" y="242" class="idx">2</text><text x="640" y="242" class="val" fill="#b9b5ae">−1.2813</text><text x="720" y="242" class="val" fill="#b9b5ae">0.5276</text><text x="800" y="242" class="val" fill="#b9b5ae">0.9475</text><line x1="520" y1="250" x2="850" y2="250" class="rowline"></line><rect x="514" y="251" width="344" height="26" rx="5" fill="#EAF7D8"></rect><text x="520" y="270" class="val" text-anchor="start" font-weight="700">cat</text><text x="597" y="270" class="idx">3</text><text x="640" y="270" class="val">−0.8711</text><text x="720" y="270" class="val">0.5549</text><text x="800" y="270" class="val">−0.0594</text><line x1="520" y1="278" x2="850" y2="278" class="rowline"></line><text x="520" y="298" class="val" text-anchor="start">dog</text><text x="597" y="298" class="idx">4</text><text x="640" y="298" class="val" fill="#b9b5ae">−0.8711</text><text x="720" y="298" class="val" fill="#b9b5ae">0.5549</text><text x="800" y="298" class="val" fill="#b9b5ae">−0.0594</text><line x1="520" y1="306" x2="850" y2="306" class="rowline"></line><text x="520" y="326" class="val" text-anchor="start">fish</text><text x="597" y="326" class="idx">5</text><text x="640" y="326" class="val" fill="#b9b5ae">−1.2813</text><text x="720" y="326" class="val" fill="#b9b5ae">0.5276</text><text x="800" y="326" class="val" fill="#b9b5ae">0.9475</text><line x1="520" y1="334" x2="850" y2="334" class="rowline"></line><text x="520" y="354" class="val" text-anchor="start">mat</text><text x="597" y="354" class="idx">6</text><text x="640" y="354" class="val" fill="#b9b5ae">−1.0857</text><text x="720" y="354" class="val" fill="#b9b5ae">1.4859</text><text x="800" y="354" class="val" fill="#b9b5ae">−1.0508</text><line x1="520" y1="362" x2="850" y2="362" class="rowline"></line><text x="520" y="382" class="val" text-anchor="start">on</text><text x="597" y="382" class="idx">7</text><text x="640" y="382" class="val" fill="#b9b5ae">−1.4410</text><text x="720" y="382" class="val" fill="#b9b5ae">−2.0457</text><text x="800" y="382" class="val" fill="#b9b5ae">−1.6177</text><line x1="520" y1="390" x2="850" y2="390" class="rowline"></line><text x="520" y="410" class="val" text-anchor="start">sat</text><text x="597" y="410" class="idx">8</text><text x="640" y="410" class="val" fill="#b9b5ae">−0.9714</text><text x="720" y="410" class="val" fill="#b9b5ae">0.8235</text><text x="800" y="410" class="val" fill="#b9b5ae">−0.5114</text><line x1="520" y1="418" x2="850" y2="418" class="rowline"></line><text x="520" y="438" class="val" text-anchor="start">sofa</text><text x="597" y="438" class="idx">9</text><text x="640" y="438" class="val" fill="#b9b5ae">−1.0857</text><text x="720" y="438" class="val" fill="#b9b5ae">1.4859</text><text x="800" y="438" class="val" fill="#b9b5ae">−1.0508</text><line x1="520" y1="446" x2="850" y2="446" class="rowline"></line><text x="520" y="466" class="val" text-anchor="start">the</text><text x="597" y="466" class="idx">10</text><text x="640" y="466" class="val" fill="#b9b5ae">−1.4052</text><text x="720" y="466" class="val" fill="#b9b5ae">−0.9765</text><text x="800" y="466" class="val" fill="#b9b5ae">0.1186</text><line x1="520" y1="474" x2="850" y2="474" class="rowline"></line><text x="60" y="150" class="lbl-b">index(cat) = 3</text><rect x="60" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="119" y="205" class="val">−0.8711</text><rect x="186" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="245" y="205" class="val">0.5549</text><rect x="312" y="180" width="118" height="38" rx="6" class="cell-hot"></rect><text x="371" y="205" class="val">−0.0594</text><text x="60" y="256" class="note">Shape of the result: 1 × 3.</text>
<text x="60" y="292" class="lbl-b">index(mat) = 6</text><rect x="60" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="119" y="347" class="val">−1.0857</text><rect x="186" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="245" y="347" class="val">1.4859</text><rect x="312" y="322" width="118" height="38" rx="6" class="cell"></rect><text x="371" y="347" class="val">−1.0508</text><text x="60" y="398" class="note">Same shape, different numbers.</text>
<text x="60" y="440" class="note-em">If the numbers in the row change,</text>
<text x="60" y="466" class="note-em">the word’s representation changes.</text>
<text x="60" y="492" class="note-em">The index stays 3.</text>
<path d="M 200 236 C 320 236, 380 210, 508 200" class="arw" marker-end="url(#lkGreen)"></path></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><rect x="90" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="150" y="146" class="mono" text-anchor="middle">the</text><line x1="150" y1="164" x2="150" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="120" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="150" y="208" class="val">10</text><rect x="220" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="280" y="146" class="mono" text-anchor="middle">cat</text><line x1="280" y1="164" x2="280" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="250" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="280" y="208" class="val">3</text><rect x="350" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="410" y="146" class="mono" text-anchor="middle">sat</text><line x1="410" y1="164" x2="410" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="380" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="410" y="208" class="val">8</text><rect x="480" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="540" y="146" class="mono" text-anchor="middle">on</text><line x1="540" y1="164" x2="540" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="510" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="540" y="208" class="val">7</text><rect x="610" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="670" y="146" class="mono" text-anchor="middle">the</text><line x1="670" y1="164" x2="670" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="640" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="670" y="208" class="val">10</text><rect x="740" y="120" width="120" height="40" rx="7" class="tok"></rect><text x="800" y="146" class="mono" text-anchor="middle">mat</text><line x1="800" y1="164" x2="800" y2="182" class="arw-gray" marker-end="url(#lkGray)"></line><rect x="770" y="186" width="60" height="32" rx="6" class="cell"></rect><text x="800" y="208" class="val">6</text><text x="330" y="266" class="hdr">SENTENCE MATRIX: 6 × 3</text><text x="320" y="305" class="val" text-anchor="end">the</text><rect x="362" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="305" class="val">−1.4052</text><rect x="474" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="305" class="val">−0.9765</text><rect x="586" y="280" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="305" class="val">0.1186</text><text x="320" y="347" class="val" text-anchor="end">cat</text><rect x="362" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="347" class="val">−0.8711</text><rect x="474" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="347" class="val">0.5549</text><rect x="586" y="322" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="347" class="val">−0.0594</text><text x="320" y="389" class="val" text-anchor="end">sat</text><rect x="362" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="389" class="val">−0.9714</text><rect x="474" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="389" class="val">0.8235</text><rect x="586" y="364" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="389" class="val">−0.5114</text><text x="320" y="431" class="val" text-anchor="end">on</text><rect x="362" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="431" class="val">−1.4410</text><rect x="474" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="431" class="val">−2.0457</text><rect x="586" y="406" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="431" class="val">−1.6177</text><text x="320" y="473" class="val" text-anchor="end">the</text><rect x="362" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="473" class="val">−1.4052</text><rect x="474" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="473" class="val">−0.9765</text><rect x="586" y="448" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="473" class="val">0.1186</text><text x="320" y="515" class="val" text-anchor="end">mat</text><rect x="362" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="414" y="515" class="val">−1.0857</text><rect x="474" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="526" y="515" class="val">1.4859</text><rect x="586" y="490" width="104" height="38" rx="6" class="cell-hot"></rect><text x="638" y="515" class="val">−1.0508</text><text x="60" y="320" class="lbl-b">What we got</text>
<text x="60" y="358" class="note">6 tokens × 3 numbers</text>
<text x="60" y="386" class="note">= 18 numbers.</text>
<text x="60" y="428" class="note">The first and fifth rows</text>
<text x="60" y="456" class="note">match: it is the same</text>
<text x="60" y="484" class="note">word, the.</text>
<text x="60" y="526" class="note-em">Any model receives</text>
<text x="60" y="552" class="note-em">this matrix as input.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="60" y="150" class="hdr">ONE-HOT OF THE WORD cat: 1 × 11</text><rect x="60" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="96" y="195" class="val">0</text>
<text x="96" y="226" class="idx">0</text><rect x="138" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="174" y="195" class="val">0</text>
<text x="174" y="226" class="idx">1</text><rect x="216" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="195" class="val">0</text>
<text x="252" y="226" class="idx">2</text><rect x="294" y="170" width="72" height="38" rx="6" class="cell-hot"></rect>
<text x="330" y="195" class="val">1</text>
<text x="330" y="226" class="idx">3</text><rect x="372" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="408" y="195" class="val">0</text>
<text x="408" y="226" class="idx">4</text><rect x="450" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="486" y="195" class="val">0</text>
<text x="486" y="226" class="idx">5</text><rect x="528" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="564" y="195" class="val">0</text>
<text x="564" y="226" class="idx">6</text><rect x="606" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="642" y="195" class="val">0</text>
<text x="642" y="226" class="idx">7</text><rect x="684" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="720" y="195" class="val">0</text>
<text x="720" y="226" class="idx">8</text><rect x="762" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="798" y="195" class="val">0</text>
<text x="798" y="226" class="idx">9</text><rect x="840" y="170" width="72" height="38" rx="6" class="cell-off"></rect>
<text x="876" y="195" class="val">0</text>
<text x="876" y="226" class="idx">10</text><rect x="60" y="270" width="380" height="230" rx="12" class="box-yel"></rect>
<text x="88" y="312" class="lbl-b">(1 × 11) · (11 × 3) = 1 × 3</text>
<text x="88" y="352" class="note">Each output is a sum of 11 products,</text>
<text x="88" y="380" class="note">but 10 of them are multiplied by zero.</text>
<text x="88" y="420" class="note">In total 33 products for 3 numbers</text>
<text x="88" y="448" class="note">that already sit in row 3.</text>
<text x="88" y="484" class="note-em">So in practice we do a lookup.</text>
<rect x="480" y="270" width="420" height="230" rx="12" class="box-grn"></rect>
<text x="508" y="312" class="lbl-b">The result matches the row</text><rect x="508" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="567" y="365" class="val">−0.8711</text><rect x="634" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="693" y="365" class="val">0.5549</text><rect x="760" y="340" width="118" height="38" rx="6" class="cell-hot"></rect><text x="819" y="365" class="val">−0.0594</text><text x="508" y="424" class="note">A whole sentence works the same way:</text>
<text x="508" y="452" class="note">(6 × 11) · (11 × 3) = 6 × 3.</text>
<text x="508" y="484" class="note">One-hot is never stored: it is only needed</text>
<text x="508" y="512" class="note">to explain what a lookup does.</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">OBJECT</text>
<text x="440" y="150" class="hdr">OUR CORPUS</text>
<text x="680" y="150" class="hdr">|V| = 50 000, D = 300</text>
<line x1="70" y1="162" x2="900" y2="162" class="rowline"></line><text x="70" y="202" class="note">table E</text>
<text x="440" y="202" class="val" text-anchor="start">11 × 3 = 33</text>
<text x="680" y="202" class="val" text-anchor="start">50 000 × 300 = 15 000 000</text>
<line x1="70" y1="220" x2="900" y2="220" class="rowline"></line><text x="70" y="256" class="note">vector of one word</text>
<text x="440" y="256" class="val" text-anchor="start">1 × 3</text>
<text x="680" y="256" class="val" text-anchor="start">1 × 300</text>
<line x1="70" y1="274" x2="900" y2="274" class="rowline"></line><text x="70" y="310" class="note">a sentence of 6 tokens</text>
<text x="440" y="310" class="val" text-anchor="start">6 × 3 = 18</text>
<text x="680" y="310" class="val" text-anchor="start">6 × 300 = 1800</text>
<line x1="70" y1="328" x2="900" y2="328" class="rowline"></line><text x="70" y="364" class="note">one-hot of the same sentence</text>
<text x="440" y="364" class="val" text-anchor="start">6 × 11 = 66</text>
<text x="680" y="364" class="val" text-anchor="start">6 × 50 000 = 300 000</text>
<line x1="70" y1="382" x2="900" y2="382" class="rowline"></line><text x="70" y="450" class="note-em">The vocabulary only affects the height of the table. The width D is set separately,</text>
<text x="70" y="478" class="note-em">and it decides how many numbers the model sees for each word.</text>
<text x="70" y="524" class="note">From here on D = 3, so that the whole table can be written out.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>A sentence from the corpus</h4>
      <p>We take the fifth sentence: the cat sat on the mat</p><p class="stage-context">The numbers in table E are real: these are the vectors we will get in part 5 after decomposing the PPMI matrix.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>The vocabulary turns words into numbers</h4>
      <p>Eleven words of the corpus, indexed alphabetically</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>Tokens become indices</h4>
      <p>the cat sat on the mat → 10, 3, 8, 7, 10, 6</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Table E: one row per word</h4>
      <p>11 rows and 3 columns, 33 numbers in total</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>Row E[3]: the vector of the word cat</h4>
      <p>Out of the 33 numbers in the table the model takes exactly three</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>The whole sentence: a 6 × 3 matrix</h4>
      <p>Six indices give six rows; 18 numbers instead of 66</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · diagram</div>
      <h4>The same thing as matrix multiplication</h4>
      <p>One-hot 1 × 11 times E 11 × 3 gives the same row</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Step 8 · diagram</div>
      <h4>What it looks like with a real vocabulary</h4>
      <p>The number of rows grows, the vector length stays the same</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">Alphabetical indices are only a convenience: any other numbering would work just as well.</p>

---

## Part 2. One-hot: a good identifier, bad geometry

<p>Before trained embeddings there is an obvious option: give each word its own coordinate. In our vocabulary of 11 words, <code>cat</code> has index 3, so its vector is <code>[0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0]</code>. This representation is called <span class="term">one-hot</span>.</p>

<p>It answers the question “which word is this?” but not the question “what is it similar to?”. Any two different one-hot vectors are orthogonal: their dot product is zero, and the Euclidean distance between them is always the same.</p>

<div class="callout-red"><strong>The problem:</strong> with a vocabulary of 50 000 words every vector has 50 000 coordinates, and only one of them is useful. Besides, the distance <code>cat ↔ dog</code> is no different from <code>cat ↔ table</code>.</div>

<p>In our vocabulary of 11 words <code>cat</code> gets a one at position 3 and <code>dog</code> at position 4. The vector length equals the vocabulary size, and this is the first problem: the representation grows together with the language.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Object</th><th>Shape with <code>|V| = 11</code></th><th>Shape with <code>|V| = 50 000</code></th><th>Useful numbers</th></tr></thead><tbody>
<tr><td>one-hot of one word</td><td><code>1 × 11</code></td><td><code>1 × 50 000</code></td><td>1</td></tr>
<tr><td>a sentence of 6 tokens</td><td><code>6 × 11</code> = 66 cells</td><td><code>6 × 50 000</code> = 300 000</td><td>6</td></tr>
<tr><td>a batch of 1000 tokens</td><td><code>1000 × 11</code></td><td><code>1000 × 50 000</code> = 50 million</td><td>1000</td></tr>
<tr><td>dense vectors, <code>D = 300</code></td><td><code>1000 × 3</code></td><td><code>1000 × 300</code> = 300 000</td><td>all</td></tr>
</tbody></table></div>

<div class="stage" id="stageC02" tabindex="0">
  <div class="stage-figure">
<svg id="oneHotViz" data-part="" viewBox="0 156 960 380" role="img" aria-label="Step-by-step visualization: one-hot vectors and their problems"><style>
#oneHotViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#oneHotViz .title { font-size:24px; font-weight:800; fill:#111111; }
#oneHotViz .subtitle { font-size:15px; fill:#5E5850; }
#oneHotViz .tok { fill:#ffffff; stroke:#3576C0; stroke-width:1.4; }
#oneHotViz .tok-label { font-family:'Courier New', Courier, monospace; font-size:16px; fill:#111111;
text-anchor:middle; dominant-baseline:central; }
#oneHotViz .vec { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#oneHotViz .algo { fill:#F4F4F2; stroke:#5E5850; stroke-width:1.4; }
#oneHotViz .word { font-family:'Courier New', Courier, monospace; font-size:18px; fill:#111111;
text-anchor:end; dominant-baseline:central; }
#oneHotViz .ohbox { fill:none; stroke:#73B222; stroke-width:1.5; }
#oneHotViz .cell { fill:#ffffff; stroke:#E2E0DC; stroke-width:0.8; }
#oneHotViz .cell-hot { fill:#CDE9A6; stroke:#73B222; stroke-width:1; }
#oneHotViz .bit { font-size:13px; fill:#9a958d; text-anchor:middle; dominant-baseline:central; }
#oneHotViz .bit-hot { font-size:14px; font-weight:700; fill:#3d6310; text-anchor:middle; dominant-baseline:central; }
#oneHotViz .dimarrow { stroke:#5E5850; stroke-width:1.3; }
#oneHotViz .dimtext { fill:#5E5850; font-size:14px; text-anchor:middle; }
#oneHotViz .redarrow { stroke:#C30B0A; stroke-width:2; fill:none; }
#oneHotViz .grayedge { stroke:#5E5850; stroke-width:1.4; }
#oneHotViz .lbl-muted  { fill:#9a958d; font-size:16px; }
#oneHotViz .head { fill:#111111; font-size:18px; font-weight:700; }
#oneHotViz .item { fill:#111111; font-size:16px; }
#oneHotViz .item-muted { fill:#9a958d; font-size:16px; }
#oneHotViz .note { fill:#5E5850; font-size:15px; }
#oneHotViz .note-green { fill:#5E8F1A; font-size:15px; }
#oneHotViz .caption-red { fill:#C30B0A; font-size:16px; }
#oneHotViz .cap { fill:#5E5850; font-size:14px; text-anchor:middle; }
#oneHotViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#oneHotViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#oneHotViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#oneHotViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="ohGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="ohGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
<marker id="ohRed" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#C30B0A"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><line x1="470" y1="172" x2="470" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<rect x="170" y="470" width="164" height="40" rx="6" class="tok"></rect>
<text x="252" y="490" class="tok-label" font-size="17">I saw a cat.</text>
<line x1="252" y1="468" x2="163" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="211" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="257" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="301" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<line x1="252" y1="468" x2="344" y2="426" stroke="#8a857d" stroke-width="1.2" marker-end="url(#ohGray)"></line>
<rect x="146" y="388" width="34" height="34" rx="5" class="tok"></rect><text x="163" y="405" class="tok-label">I</text>
<rect x="186" y="388" width="50" height="34" rx="5" class="tok"></rect><text x="211" y="405" class="tok-label">saw</text>
<rect x="242" y="388" width="30" height="34" rx="5" class="tok"></rect><text x="257" y="405" class="tok-label">a</text>
<rect x="278" y="388" width="46" height="34" rx="5" class="tok"></rect><text x="301" y="405" class="tok-label">cat</text>
<rect x="330" y="388" width="28" height="34" rx="5" class="tok"></rect><text x="344" y="405" class="tok-label">.</text>
<line x1="163" y1="386" x2="163" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="211" y1="386" x2="211" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="257" y1="386" x2="257" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="301" y1="386" x2="301" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="344" y1="386" x2="344" y2="360" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<rect x="152" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="200" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="246" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="290" y="290" width="22" height="66" rx="6" class="vec"></rect>
<rect x="333" y="290" width="22" height="66" rx="6" class="vec"></rect>
<line x1="163" y1="288" x2="163" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="211" y1="288" x2="211" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="257" y1="288" x2="257" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="301" y1="288" x2="301" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<line x1="344" y1="288" x2="344" y2="252" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<rect x="146" y="196" width="216" height="54" rx="12" class="algo"></rect>
<text x="254" y="216" class="tok-label" font-size="15">Your model</text>
<text x="254" y="236" class="tok-label" font-size="14" fill="#5E5850">(e.g. neural network)</text><text x="540" y="240" class="head">The main question</text>
<line x1="540" y1="250" x2="724" y2="250" stroke="#111111" stroke-width="1"></line>
<text x="540" y="312" class="caption-red">How do we get useful word representations?</text>
<line x1="528" y1="322" x2="372" y2="322" class="redarrow" marker-end="url(#ohRed)"></line></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="128" y="345" class="word">dog</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell"></rect><text x="202" y="345" class="bit">0</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell-hot"></rect><text x="242" y="345" class="bit-hot">1</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><line x1="242" y1="262" x2="242" y2="326" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<text x="242" y="250" class="cap">One position is 1, the rest are 0</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><line x1="242" y1="222" x2="242" y2="284" stroke="#73B222" stroke-width="1.6" marker-end="url(#ohGreen)"></line>
<text x="242" y="210" class="cap">One position is 1, the rest are 0</text>
<text x="560" y="312" class="note">Every word has its own unique position.</text>
<text x="560" y="334" class="note">The vectors share no coordinates, so</text>
<text x="560" y="356" class="note">they are only labels, discrete numbers.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text>
<line x1="152" y1="416" x2="372" y2="416" class="dimarrow" marker-start="url(#ohGray)" marker-end="url(#ohGray)"></line>
<text x="262" y="436" class="dimtext">Vector dimension =</text>
<text x="262" y="454" class="dimtext">vocabulary size</text><text x="560" y="320" class="note">Add a word to the vocabulary, and</text>
<text x="560" y="342" class="note">every one-hot vector becomes</text>
<text x="560" y="364" class="note">one coordinate longer.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><text x="540" y="240" class="head">Problems</text>
<line x1="540" y1="250" x2="660" y2="250" stroke="#111111" stroke-width="1"></line>
<circle cx="548" cy="300" r="2.5" fill="#111"></circle>
<text x="562" y="305" class="item">The vector is too big</text>
<text x="562" y="346" class="note">A real vocabulary has tens of thousands</text>
<text x="562" y="368" class="note">of words (often 50 thousand or more),</text>
<text x="562" y="390" class="note">so every vector is huge</text>
<text x="562" y="412" class="note">and consists almost entirely of zeros.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="128" y="300" class="word">dog</text><rect x="149" y="284" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="287" width="20" height="26" class="cell"></rect><text x="162" y="300" class="bit">0</text><rect x="172" y="287" width="20" height="26" class="cell"></rect><text x="182" y="300" class="bit">0</text><rect x="192" y="287" width="20" height="26" class="cell"></rect><text x="202" y="300" class="bit">0</text><rect x="212" y="287" width="20" height="26" class="cell"></rect><text x="222" y="300" class="bit">0</text><rect x="232" y="287" width="20" height="26" class="cell-hot"></rect><text x="242" y="300" class="bit-hot">1</text><rect x="252" y="287" width="20" height="26" class="cell"></rect><text x="262" y="300" class="bit">0</text><rect x="272" y="287" width="20" height="26" class="cell"></rect><text x="282" y="300" class="bit">0</text><rect x="292" y="287" width="20" height="26" class="cell"></rect><text x="302" y="300" class="bit">0</text><rect x="312" y="287" width="20" height="26" class="cell"></rect><text x="322" y="300" class="bit">0</text><rect x="332" y="287" width="20" height="26" class="cell"></rect><text x="342" y="300" class="bit">0</text><rect x="352" y="287" width="20" height="26" class="cell"></rect><text x="362" y="300" class="bit">0</text><text x="128" y="345" class="word">cat</text><rect x="149" y="329" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="332" width="20" height="26" class="cell"></rect><text x="162" y="345" class="bit">0</text><rect x="172" y="332" width="20" height="26" class="cell"></rect><text x="182" y="345" class="bit">0</text><rect x="192" y="332" width="20" height="26" class="cell-hot"></rect><text x="202" y="345" class="bit-hot">1</text><rect x="212" y="332" width="20" height="26" class="cell"></rect><text x="222" y="345" class="bit">0</text><rect x="232" y="332" width="20" height="26" class="cell"></rect><text x="242" y="345" class="bit">0</text><rect x="252" y="332" width="20" height="26" class="cell"></rect><text x="262" y="345" class="bit">0</text><rect x="272" y="332" width="20" height="26" class="cell"></rect><text x="282" y="345" class="bit">0</text><rect x="292" y="332" width="20" height="26" class="cell"></rect><text x="302" y="345" class="bit">0</text><rect x="312" y="332" width="20" height="26" class="cell"></rect><text x="322" y="345" class="bit">0</text><rect x="332" y="332" width="20" height="26" class="cell"></rect><text x="342" y="345" class="bit">0</text><rect x="352" y="332" width="20" height="26" class="cell"></rect><text x="362" y="345" class="bit">0</text><text x="128" y="390" class="word">table</text><rect x="149" y="374" width="226" height="32" rx="3" class="ohbox"></rect><rect x="152" y="377" width="20" height="26" class="cell"></rect><text x="162" y="390" class="bit">0</text><rect x="172" y="377" width="20" height="26" class="cell"></rect><text x="182" y="390" class="bit">0</text><rect x="192" y="377" width="20" height="26" class="cell"></rect><text x="202" y="390" class="bit">0</text><rect x="212" y="377" width="20" height="26" class="cell"></rect><text x="222" y="390" class="bit">0</text><rect x="232" y="377" width="20" height="26" class="cell"></rect><text x="242" y="390" class="bit">0</text><rect x="252" y="377" width="20" height="26" class="cell"></rect><text x="262" y="390" class="bit">0</text><rect x="272" y="377" width="20" height="26" class="cell"></rect><text x="282" y="390" class="bit">0</text><rect x="292" y="377" width="20" height="26" class="cell"></rect><text x="302" y="390" class="bit">0</text><rect x="312" y="377" width="20" height="26" class="cell-hot"></rect><text x="322" y="390" class="bit-hot">1</text><rect x="332" y="377" width="20" height="26" class="cell"></rect><text x="342" y="390" class="bit">0</text><rect x="352" y="377" width="20" height="26" class="cell"></rect><text x="362" y="390" class="bit">0</text><text x="540" y="232" class="head">Problems</text>
<line x1="540" y1="242" x2="660" y2="242" stroke="#111111" stroke-width="1"></line>
<circle cx="548" cy="284" r="2.5" fill="#9a958d"></circle>
<text x="562" y="289" class="item-muted">The vector is too big</text>
<circle cx="548" cy="320" r="2.5" fill="#111"></circle>
<text x="562" y="325" class="item">Vectors know nothing about <tspan fill="#C30B0A">meaning</tspan></text>
<text x="562" y="356" class="note"><tspan font-family="'Courier New',monospace" fill="#111">cat</tspan> is as close to <tspan font-family="'Courier New',monospace" fill="#111">dog</tspan></text>
<text x="562" y="378" class="note">as it is to <tspan font-family="'Courier New',monospace" fill="#111">table</tspan>.</text>
<line x1="600" y1="432" x2="555" y2="500" class="grayedge"></line>
<line x1="600" y1="432" x2="700" y2="498" class="grayedge"></line>
<line x1="555" y1="500" x2="700" y2="498" class="grayedge"></line>
<circle cx="600" cy="432" r="6" fill="#73B222"></circle>
<circle cx="555" cy="500" r="6" fill="#73B222"></circle>
<circle cx="700" cy="498" r="6" fill="#73B222"></circle>
<text x="600" y="420" class="cap" font-family="'Courier New',monospace" fill="#111">dog</text>
<text x="540" y="516" class="cap" font-family="'Courier New',monospace" fill="#111">cat</text>
<text x="716" y="514" class="cap" font-family="'Courier New',monospace" fill="#111">table</text>
<text x="562" y="533" class="cap" fill="#5E5850" text-anchor="start">Any two words are equally far apart (√2).</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="90" y="252" class="cap" text-anchor="start">One-hot: long, sparse</text><rect x="87" y="284" width="204" height="32" rx="3" class="ohbox"></rect><rect x="90" y="287" width="18" height="26" class="cell"></rect><text x="99" y="300" class="bit">0</text><rect x="108" y="287" width="18" height="26" class="cell"></rect><text x="117" y="300" class="bit">0</text><rect x="126" y="287" width="18" height="26" class="cell"></rect><text x="135" y="300" class="bit">0</text><rect x="144" y="287" width="18" height="26" class="cell"></rect><text x="153" y="300" class="bit">0</text><rect x="162" y="287" width="18" height="26" class="cell"></rect><text x="171" y="300" class="bit">0</text><rect x="180" y="287" width="18" height="26" class="cell-hot"></rect><text x="189" y="300" class="bit-hot">1</text><rect x="198" y="287" width="18" height="26" class="cell"></rect><text x="207" y="300" class="bit">0</text><rect x="216" y="287" width="18" height="26" class="cell"></rect><text x="225" y="300" class="bit">0</text><rect x="234" y="287" width="18" height="26" class="cell"></rect><text x="243" y="300" class="bit">0</text><rect x="252" y="287" width="18" height="26" class="cell"></rect><text x="261" y="300" class="bit">0</text><rect x="270" y="287" width="18" height="26" class="cell"></rect><text x="279" y="300" class="bit">0</text><line x1="312" y1="300" x2="356" y2="300" stroke="#73B222" stroke-width="2" marker-end="url(#ohGreen)"></line>
<text x="334" y="286" class="cap">training</text>
<text x="370" y="252" class="cap" text-anchor="start">Embedding: short, dense</text>
<rect x="368" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="388" y="300" class="bit" fill="#3d6310" font-size="13">0.71</text>
<rect x="410" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="430" y="300" class="bit" fill="#3d6310" font-size="13">-0.4</text>
<rect x="452" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="472" y="300" class="bit" fill="#3d6310" font-size="13">0.93</text>
<rect x="494" y="287" width="40" height="26" rx="4" class="vec"></rect><text x="514" y="300" class="bit" fill="#3d6310" font-size="13">0.18</text>
<text x="448" y="346" class="cap">(made-up values)</text>
<text x="600" y="240" class="head">Next</text>
<line x1="600" y1="250" x2="724" y2="250" stroke="#111111" stroke-width="1"></line>
<circle cx="608" cy="292" r="2.5" fill="#111"></circle><text x="622" y="297" class="item">Distributional semantics</text>
<circle cx="608" cy="324" r="2.5" fill="#111"></circle><text x="622" y="329" class="item">Count-based methods</text>
<circle cx="608" cy="356" r="2.5" fill="#111"></circle><text x="622" y="361" class="item">PPMI and decomposition</text>
<circle cx="608" cy="388" r="2.5" fill="#111"></circle><text x="622" y="393" class="item">LSA and tf-idf</text>
<text x="600" y="436" class="note-green">All these methods build dense vectors</text>
<text x="600" y="458" class="note-green">in which similar words end up close.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>The pipeline is clear by now…</h4>
      <p>…but where do word vectors come from?</p><p class="stage-context">The numbers below the diagram are computed on the 11-word vocabulary of the running corpus.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>The idea of one-hot</h4>
      <p>All coordinates are 0 except for a single one</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>One word, one position</h4>
      <p>Each word gets its own position: so far these are only identifiers</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Length = vocabulary size</h4>
      <p>The length of every vector equals the number of words in the vocabulary</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>Problem 1: the vector is too big</h4>
      <p>Real vocabularies are huge, so one-hot vectors are long and sparse</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>Problem 2: no information about meaning</h4>
      <p>Any two different one-hot vectors are equally far apart, so they do not reflect word similarity</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · diagram</div>
      <h4>What kind of vector we need</h4>
      <p>We need short dense vectors where similar words are close together</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">One-hot was designed as a word identifier, not as a measure of similarity, so orthogonality is part of its definition.</p>

<div class="stage" id="stageC03" tabindex="0">
  <div class="stage-figure">
<svg id="onehotNumViz" data-part="" viewBox="0 102 960 424" role="img" aria-label="Step-by-step numeric example: the geometry of one-hot"><style>
#onehotNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#onehotNumViz .note { fill:#5E5850; font-size:15px; }
#onehotNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#onehotNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#onehotNumViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#onehotNumViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#onehotNumViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#onehotNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#onehotNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#onehotNumViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#onehotNumViz .cell-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#onehotNumViz .cell-off { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1; }
#onehotNumViz .cell-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.6; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">POSITION</text><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">dog</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="462" y="235" class="val">1</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="235" class="val">0</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="296" class="val" text-anchor="start">mat</text><rect x="150" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="295" class="val">0</text><rect x="220" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="295" class="val">0</text><rect x="290" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="295" class="val">0</text><rect x="360" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="295" class="val">0</text><rect x="430" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="295" class="val">0</text><rect x="500" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="295" class="val">0</text><rect x="570" y="270" width="64" height="38" rx="6" class="cell-hot"></rect><text x="602" y="295" class="val">1</text><rect x="640" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="295" class="val">0</text><rect x="710" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="295" class="val">0</text><rect x="780" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="295" class="val">0</text><rect x="850" y="270" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="295" class="val">0</text><text x="60" y="350" class="note">cat has its one at position 3, dog at 4, mat at 6.</text>
<text x="60" y="382" class="note">The other 10 numbers in every vector are zeros.</text>
<text x="60" y="426" class="note-em">“Which word is this” is solved. Next we check “what is it similar to”.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">dog</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="462" y="235" class="val">1</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="235" class="val">0</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="300" class="hdr">ELEMENTWISE PRODUCT</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="182" y="341" class="val" fill="#b9b5ae">0</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="341" class="val" fill="#b9b5ae">0</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="392" y="341" class="val" fill="#b9b5ae">0</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="602" y="341" class="val" fill="#b9b5ae">0</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="672" y="341" class="val" fill="#b9b5ae">0</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="742" y="341" class="val" fill="#b9b5ae">0</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="882" y="341" class="val" fill="#b9b5ae">0</text><rect x="60" y="400" width="840" height="110" rx="12" class="box-red"></rect>
<text x="88" y="442" class="lbl-b">cat · dog = 0 + 0 + … + 0 = 0</text>
<text x="88" y="482" class="note">The ones stand at different positions, so the product of any two words is zero.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="182" y="130" class="tick">0</text><text x="252" y="130" class="tick">1</text><text x="322" y="130" class="tick">2</text><text x="392" y="130" class="tick">3</text><text x="462" y="130" class="tick">4</text><text x="532" y="130" class="tick">5</text><text x="602" y="130" class="tick">6</text><text x="672" y="130" class="tick">7</text><text x="742" y="130" class="tick">8</text><text x="812" y="130" class="tick">9</text><text x="882" y="130" class="tick">10</text><text x="60" y="176" class="val" text-anchor="start">cat</text><rect x="150" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="175" class="val">0</text><rect x="220" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="175" class="val">0</text><rect x="290" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="175" class="val">0</text><rect x="360" y="150" width="64" height="38" rx="6" class="cell-hot"></rect><text x="392" y="175" class="val">1</text><rect x="430" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="175" class="val">0</text><rect x="500" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="175" class="val">0</text><rect x="570" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="175" class="val">0</text><rect x="640" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="175" class="val">0</text><rect x="710" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="175" class="val">0</text><rect x="780" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="175" class="val">0</text><rect x="850" y="150" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="175" class="val">0</text><text x="60" y="236" class="val" text-anchor="start">mat</text><rect x="150" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="235" class="val">0</text><rect x="220" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="235" class="val">0</text><rect x="290" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="235" class="val">0</text><rect x="360" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="235" class="val">0</text><rect x="430" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="235" class="val">0</text><rect x="500" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="235" class="val">0</text><rect x="570" y="210" width="64" height="38" rx="6" class="cell-hot"></rect><text x="602" y="235" class="val">1</text><rect x="640" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="672" y="235" class="val">0</text><rect x="710" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="235" class="val">0</text><rect x="780" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="235" class="val">0</text><rect x="850" y="210" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="235" class="val">0</text><text x="60" y="300" class="hdr">DIFFERENCE cat − mat</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="182" y="341" class="val" fill="#b9b5ae">0</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="341" class="val" fill="#b9b5ae">0</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-red"></rect>
<text x="392" y="341" class="val">+1</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-red"></rect>
<text x="602" y="341" class="val">−1</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="672" y="341" class="val" fill="#b9b5ae">0</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="742" y="341" class="val" fill="#b9b5ae">0</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="882" y="341" class="val" fill="#b9b5ae">0</text><rect x="60" y="400" width="400" height="110" rx="12" class="box"></rect>
<text x="88" y="442" class="lbl-b">‖cat − mat‖ = √(1 + 1) = 1.4142</text>
<text x="88" y="480" class="note">same for cat − dog and any pair</text>
<rect x="500" y="400" width="400" height="110" rx="12" class="box-red"></rect>
<text x="528" y="442" class="lbl-b">All words are equally far apart</text>
<text x="528" y="480" class="note">A cat is no closer to a dog than to a mat.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="240" y="150" class="hdr">cat</text><text x="380" y="150" class="hdr">dog</text><text x="520" y="150" class="hdr">mat</text><text x="120" y="206" class="val" text-anchor="start">cat</text><rect x="210" y="180" width="120" height="40" rx="6" class="cell-hot"></rect>
<text x="270" y="206" class="val">1.0000</text><rect x="350" y="180" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="410" y="206" class="val">0.0000</text><rect x="490" y="180" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="550" y="206" class="val">0.0000</text><text x="120" y="266" class="val" text-anchor="start">dog</text><rect x="210" y="240" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="270" y="266" class="val">0.0000</text><rect x="350" y="240" width="120" height="40" rx="6" class="cell-hot"></rect>
<text x="410" y="266" class="val">1.0000</text><rect x="490" y="240" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="550" y="266" class="val">0.0000</text><text x="120" y="326" class="val" text-anchor="start">mat</text><rect x="210" y="300" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="270" y="326" class="val">0.0000</text><rect x="350" y="300" width="120" height="40" rx="6" class="cell-off"></rect>
<text x="410" y="326" class="val">0.0000</text><rect x="490" y="300" width="120" height="40" rx="6" class="cell-hot"></rect>
<text x="550" y="326" class="val">1.0000</text><text x="620" y="220" class="note">The similarity matrix</text>
<text x="620" y="248" class="note">is the identity:</text>
<text x="620" y="276" class="note">apart from “a word is</text>
<text x="620" y="304" class="note">similar to itself”,</text>
<text x="620" y="332" class="note">there is no information.</text>
<text x="120" y="420" class="note">Cosine is the dot product divided by the norms: 0 / (1 · 1) = 0.</text>
<text x="120" y="452" class="note-em">The problem is not the similarity formula but what the vector contains.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="150" class="hdr">PAIR</text><text x="400" y="150" class="hdr">ONE-HOT</text><text x="640" y="150" class="hdr">CONTEXT COUNTS (PART 3)</text>
<line x1="90" y1="162" x2="900" y2="162" class="rowline"></line><text x="90" y="206" class="val" text-anchor="start">cat–dog</text>
<text x="400" y="206" class="val" text-anchor="start" fill="#C30B0A">0.0000</text>
<text x="640" y="206" class="val" text-anchor="start" fill="#4d7a14">0.9853</text>
<line x1="90" y1="224" x2="900" y2="224" class="rowline"></line><text x="90" y="260" class="val" text-anchor="start">cat–mat</text>
<text x="400" y="260" class="val" text-anchor="start" fill="#C30B0A">0.0000</text>
<text x="640" y="260" class="val" text-anchor="start" fill="#4d7a14">0.7454</text>
<line x1="90" y1="278" x2="900" y2="278" class="rowline"></line><text x="90" y="314" class="val" text-anchor="start">cat–the</text>
<text x="400" y="314" class="val" text-anchor="start" fill="#C30B0A">0.0000</text>
<text x="640" y="314" class="val" text-anchor="start" fill="#4d7a14">0.4750</text>
<line x1="90" y1="332" x2="900" y2="332" class="rowline"></line><text x="90" y="400" class="note">The cosine formula is the same. Only what is written in the coordinates changes:</text>
<text x="90" y="432" class="note">not “I am word number 3” but “the stood next to me 5 times and sat 3 times”.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="150" class="hdr">WHAT WE STORE</text><text x="480" y="150" class="hdr">ONE-HOT</text><text x="700" y="150" class="hdr">DENSE VECTORS</text>
<line x1="90" y1="162" x2="900" y2="162" class="rowline"></line><text x="90" y="200" class="note">our corpus, 6 tokens</text>
<text x="480" y="200" class="val" text-anchor="start" fill="#C30B0A">6 × 11 = 66</text>
<text x="700" y="200" class="val" text-anchor="start" fill="#4d7a14">6 × 3 = 18</text>
<line x1="90" y1="218" x2="900" y2="218" class="rowline"></line><text x="90" y="252" class="note">vocabulary 50 000, 6 tokens</text>
<text x="480" y="252" class="val" text-anchor="start" fill="#C30B0A">6 × 50 000 = 300 000</text>
<text x="700" y="252" class="val" text-anchor="start" fill="#4d7a14">6 × 300 = 1800</text>
<line x1="90" y1="270" x2="900" y2="270" class="rowline"></line><text x="90" y="304" class="note">a batch of 1000 tokens</text>
<text x="480" y="304" class="val" text-anchor="start" fill="#C30B0A">50 000 000 cells</text>
<text x="700" y="304" class="val" text-anchor="start" fill="#4d7a14">300 000 numbers</text>
<line x1="90" y1="322" x2="900" y2="322" class="rowline"></line><text x="90" y="356" class="note">useful numbers in a batch</text>
<text x="480" y="356" class="val" text-anchor="start" fill="#C30B0A">1000 ones</text>
<text x="700" y="356" class="val" text-anchor="start" fill="#4d7a14">all 300 000</text>
<line x1="90" y1="374" x2="900" y2="374" class="rowline"></line><text x="90" y="450" class="note-em">166.7 times less memory, and every number means something.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · numeric example</div>
      <h4>Three words in one-hot encoding</h4>
      <p>The vector length equals the vocabulary size: 11 numbers, only one of them nonzero</p><p class="stage-context">All values are exact: with one-hot, the dot product of different words is zero by construction.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · numeric example</div>
      <h4>The dot product</h4>
      <p>cat · dog: multiply elementwise and add up</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · numeric example</div>
      <h4>The distance between words</h4>
      <p>The difference of two one-hot vectors has exactly two nonzero coordinates</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · numeric example</div>
      <h4>The cosine matrix</h4>
      <p>Ones on the diagonal, zeros in the other cells, and so for all 55 pairs</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · numeric example</div>
      <h4>What the next part will give us</h4>
      <p>The same pairs, but the vector is filled with context counts instead of an identifier</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · numeric example</div>
      <h4>What it costs in memory</h4>
      <p>Almost all the space a one-hot vector takes goes to zeros</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The orthogonality of one-hot is built into the definition of the encoding: it was designed as an identifier.</p>

---

## Part 3. The distributional hypothesis: looking for meaning in context

<p>How can we make numbers reflect meaning? We will not describe “catness”, “animalness” or “objectness” by hand. Instead, let’s look at <strong>the surroundings in which a word appears</strong>.</p>

<p>The distributional hypothesis says: words that occur in similar contexts usually have similar meanings. If two words often stand next to the same neighbors, their rows in the context matrix should become similar.</p>

<p>We no longer encode the name of the word. We encode <strong>its behavior in the corpus</strong>. So the information about meaning comes from usage statistics rather than from a dictionary.</p>

<p>Let’s turn the hypothesis into counting. Take a <code>±2</code> window: the neighbors of a word are the two words to its left and the two to its right within the sentence. The <strong>profile of a word</strong> is then a row of length <code>|V| = 11</code> that records how many times each other word turned out to be its neighbor.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th><th>sum</th></tr></thead><tbody><tr><th>cat</th><td>4</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>5</td><td><strong>18</strong></td></tr><tr><th>dog</th><td>5</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>4</td><td><strong>18</strong></td></tr><tr><th>mat</th><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td><strong>6</strong></td></tr><tr><th>the</th><td style="color:#b9b5ae">0</td><td>6</td><td>1</td><td>5</td><td>4</td><td>2</td><td>2</td><td>3</td><td>6</td><td>1</td><td style="color:#b9b5ae">0</td><td><strong>30</strong></td></tr></tbody></table></div>

<p>The rows of <code>cat</code> and <code>dog</code> almost coincide: both words stand between an article and a verb. The row of <code>mat</code> is different: next to it there is <code>on</code>, not <code>sat</code>. This is how the phrase “words with similar neighbors have similar meanings” is written in numbers.</p>

<div class="stage" id="stageC04" tabindex="0">
  <div class="stage-figure">
<svg id="distHypViz" data-part="" viewBox="0 131 960 391" role="img" aria-label="Step-by-step visualization: the distributional hypothesis"><style>
#distHypViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#distHypViz .title { font-size:24px; font-weight:800; fill:#111111; }
#distHypViz .subtitle { font-size:15px; fill:#5E5850; }
#distHypViz .lead { fill:#5E5850; font-size:16px; }
#distHypViz .story { fill:#111111; font-size:18px; }
#distHypViz .bigq { fill:#C30B0A; font-size:22px; }
#distHypViz .tz-red { fill:#C30B0A; }
#distHypViz .tz-grn { fill:#5E8F1A; }
#distHypViz .smallgray { fill:#8a857d; font-size:15px; }
#distHypViz .result-grn { fill:#5E8F1A; font-size:17px; }
#distHypViz .note { fill:#5E5850; font-size:15px; }
#distHypViz .head { fill:#111111; font-size:18px; font-weight:700; }
#distHypViz .boxlabel { fill:#111111; font-size:18px; }
#distHypViz .gbox { fill:none; stroke:#73B222; stroke-width:1.6; }
#distHypViz .hl-bg { fill:#F2F8E8; }
#distHypViz .hl-bar { fill:#73B222; }
#distHypViz .ctx-faded { font-family:'Courier New', monospace; font-size:13px; fill:#b3afa9; }
#distHypViz .blank { font-family:'Courier New', monospace; font-size:18px; fill:#111111; }
#distHypViz .tword { font-family:'Courier New', monospace; font-size:16px; fill:#111111;
text-anchor:end; dominant-baseline:central; }
#distHypViz .tval  { font-family:'Courier New', monospace; font-size:17px; fill:#111111;
text-anchor:middle; dominant-baseline:central; }
#distHypViz .thead { font-family:'Courier New', monospace; font-size:15px; fill:#5E5850;
text-anchor:middle; }
#distHypViz .ann { fill:#8a857d; font-size:14px; }
#distHypViz .grnarrow { stroke:#73B222; stroke-width:3; fill:none; }
#distHypViz .grayarrow { stroke:#8a857d; stroke-width:1.3; fill:none; }
#distHypViz .uline { stroke:#111111; stroke-width:1; }
#distHypViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#distHypViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#distHypViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#distHypViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="dhGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="dhGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="250" class="story">Do you know what the word <tspan class="tz-red">tezgüino</tspan> means?</text>
<text x="180" y="300" class="smallgray">(let’s assume you don’t)</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="80" y="186" class="lead">Now look at the sentences where this word occurs:</text>
<text x="110" y="244" class="story">A bottle of <tspan class="tz-red">tezgüino</tspan> is on the table.</text>
<text x="110" y="282" class="story">Everyone likes <tspan class="tz-red">tezgüino</tspan>.</text>
<text x="110" y="320" class="story"><tspan class="tz-red">Tezgüino</tspan> makes you drunk.</text>
<text x="110" y="358" class="story">We make <tspan class="tz-red">tezgüino</tspan> out of corn.</text>
<text x="80" y="430" class="story" font-size="20">Can you guess now what <tspan class="tz-red">tezgüino</tspan> means?</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="100" y="232" class="story">A bottle of <tspan class="tz-grn">tezgüino</tspan> is on the table.</text>
<text x="100" y="268" class="story">Everyone likes <tspan class="tz-grn">tezgüino</tspan>.</text>
<text x="100" y="304" class="story"><tspan class="tz-grn">Tezgüino</tspan> makes you drunk.</text>
<text x="100" y="340" class="story">We make <tspan class="tz-grn">tezgüino</tspan> out of corn.</text>
<line x1="470" y1="285" x2="525" y2="285" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="545" y="278" class="result-grn"><tspan class="tz-grn" font-weight="700">tezgüino</tspan> looks like</text>
<text x="545" y="300" class="result-grn">an alcoholic drink made from corn</text>
<rect x="100" y="430" width="500" height="42" rx="5" class="gbox"></rect>
<text x="120" y="456" class="boxlabel" fill="#5E8F1A">Context helps recover the meaning!</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M842,398 Q850,407 858,398" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="820" y2="416" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="880" y2="416" stroke="#7e8a91" stroke-width="2"></line></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="430" y="360" text-anchor="middle" class="bigq">How did we do that?</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="100" y="214" class="blank">(1) A bottle of _______ is on the table.</text>
<text x="100" y="258" class="blank">(2) Everyone likes _______.</text>
<text x="100" y="302" class="blank">(3) _______ makes you drunk.</text>
<text x="100" y="346" class="blank">(4) We make _______ out of corn.</text>
<text x="600" y="250" class="note" font-size="17">What other words</text>
<text x="600" y="276" class="note" font-size="17">fit these contexts?</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<text x="90" y="158" class="ctx-faded">(1) A bottle of _______ is on the table.</text>
<text x="90" y="180" class="ctx-faded">(2) Everyone likes _______.</text>
<text x="90" y="202" class="ctx-faded">(3) _______ makes you drunk.</text>
<text x="90" y="224" class="ctx-faded">(4) We make _______ out of corn.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">loud</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">motor oil</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">tortillas</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><text x="216" y="444" class="tword">wine</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><line x1="455" y1="291" x2="420" y2="291" class="grayarrow" marker-end="url(#dhGray)"></line>
<text x="462" y="296" class="ann">four contexts</text>
<line x1="455" y1="372" x2="418" y2="384" class="grayarrow" marker-end="url(#dhGray)"></line>
<text x="462" y="356" class="ann">each row shows</text>
<text x="462" y="376" class="ann">where the word can occur:</text>
<text x="462" y="396" class="ann">1 = fits, 0 = does not fit</text>
<ellipse cx="850" cy="448" rx="17" ry="28" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></ellipse>
<circle cx="850" cy="392" r="20" fill="#D8E2EA" stroke="#7e8a91" stroke-width="2"></circle>
<circle cx="843" cy="389" r="2" fill="#5a6469"></circle>
<circle cx="857" cy="389" r="2" fill="#5a6469"></circle>
<line x1="843" y1="474" x2="836" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<line x1="857" y1="474" x2="864" y2="506" stroke="#7e8a91" stroke-width="2"></line>
<path d="M843,401 Q850,395 857,401" fill="none" stroke="#5a6469" stroke-width="1.6"></path>
<line x1="836" y1="438" x2="816" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<line x1="864" y1="438" x2="884" y2="454" stroke="#7e8a91" stroke-width="2"></line>
<text x="850" y="352" text-anchor="middle" font-size="30" fill="#9aa6ad" font-weight="700">?</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene">
<text x="90" y="158" class="ctx-faded">(1) A bottle of _______ is on the table.</text>
<text x="90" y="180" class="ctx-faded">(2) Everyone likes _______.</text>
<text x="90" y="202" class="ctx-faded">(3) _______ makes you drunk.</text>
<text x="90" y="224" class="ctx-faded">(4) We make _______ out of corn.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><rect x="232" y="310" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">loud</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">motor oil</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">tortillas</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><rect x="232" y="430" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="444" class="tword">wine</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><text x="560" y="392" class="boxlabel">These rows are <tspan font-weight="700">almost the same</tspan></text>
<line x1="560" y1="400" x2="612" y2="400" class="uline"></line>
<text x="560" y="430" class="note">tezgüino = 1 1 1 1, wine = 1 1 1 0</text>
<text x="560" y="462" class="note">But the word <tspan font-family="'Courier New',monospace">loud</tspan> = 0 0 0 0: a very different profile.</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene">
<text x="90" y="158" class="ctx-faded">(1) A bottle of _______ is on the table.</text>
<text x="90" y="180" class="ctx-faded">(2) Everyone likes _______.</text>
<text x="90" y="202" class="ctx-faded">(3) _______ makes you drunk.</text>
<text x="90" y="224" class="ctx-faded">(4) We make _______ out of corn.</text><text x="250" y="296" class="thead">(1)</text>
<text x="290" y="296" class="thead">(2)</text>
<text x="330" y="296" class="thead">(3)</text>
<text x="370" y="296" class="thead">(4)</text>
<text x="405" y="296" class="thead">…</text><rect x="232" y="310" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="324" class="tword">tezgüino</text><text x="250" y="324" class="tval">1</text><text x="290" y="324" class="tval">1</text><text x="330" y="324" class="tval">1</text><text x="370" y="324" class="tval">1</text><text x="216" y="354" class="tword">loud</text><text x="250" y="354" class="tval">0</text><text x="290" y="354" class="tval">0</text><text x="330" y="354" class="tval">0</text><text x="370" y="354" class="tval">0</text><text x="216" y="384" class="tword">motor oil</text><text x="250" y="384" class="tval">1</text><text x="290" y="384" class="tval">0</text><text x="330" y="384" class="tval">0</text><text x="370" y="384" class="tval">1</text><text x="216" y="414" class="tword">tortillas</text><text x="250" y="414" class="tval">0</text><text x="290" y="414" class="tval">1</text><text x="330" y="414" class="tval">0</text><text x="370" y="414" class="tval">1</text><rect x="232" y="430" width="156" height="28" rx="4" class="gbox"></rect><text x="216" y="444" class="tword">wine</text><text x="250" y="444" class="tval">1</text><text x="290" y="444" class="tval">1</text><text x="330" y="444" class="tval">1</text><text x="370" y="444" class="tval">0</text><rect x="460" y="294" width="448" height="46" rx="6" class="gbox"></rect>
<text x="478" y="323" class="boxlabel">This is the <tspan font-weight="700">distributional hypothesis</tspan></text>
<line x1="640" y1="340" x2="640" y2="418" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="470" y="432" class="note">rows</text>
<line x1="470" y1="439" x2="512" y2="439" class="uline"></line>
<text x="470" y="454" class="note">similar</text>
<line x1="548" y1="444" x2="612" y2="444" class="grnarrow" marker-end="url(#dhGreen)"></line>
<text x="630" y="432" class="note">word meanings</text>
<line x1="630" y1="439" x2="700" y2="439" class="uline"></line>
<text x="630" y="454" class="note">similar too</text>
<text x="560" y="492" class="result-grn" font-style="italic">Does this idea work?</text></g>
</g><g data-key="s8" data-only="1">
<g id="scene"><rect x="120" y="232" width="6" height="52" class="hl-bar"></rect>
<rect x="126" y="232" width="714" height="52" class="hl-bg"></rect>
<text x="150" y="264" class="boxlabel">Words in <tspan font-weight="700">similar contexts</tspan> usually have <tspan font-weight="700">similar meanings</tspan>.</text>
<text x="150" y="306" class="smallgray">(Harris 1954, Firth 1957)</text>
<text x="120" y="368" class="head">Main idea</text>
<line x1="120" y1="376" x2="208" y2="376" class="uline"></line>
<rect x="120" y="388" width="6" height="40" class="hl-bar"></rect>
<rect x="126" y="388" width="600" height="40" class="hl-bg"></rect>
<text x="150" y="413" class="boxlabel">Pack the information about a word’s contexts into its vector.</text>
<text x="120" y="476" class="note" font-size="16">Next we will see how to do it: context counts, PPMI and decomposition.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>An unfamiliar word</h4>
      <p>The meaning of words seems obvious until you meet a completely new one</p><p class="stage-context">The profiles and cosines are computed on the running corpus with a ±2 window.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Looking at the context</h4>
      <p>One unfamiliar word occurs in several different sentences</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>The meaning gets clearer</h4>
      <p>Even without a definition, the neighbors let us roughly recover the meaning</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>How did we figure it out?</h4>
      <p>There was no definition; the meaning was recovered from the contexts</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>Turning contexts into templates</h4>
      <p>Remove the word: what other words could stand in its place?</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>Building a table of contexts</h4>
      <p>For each word we mark 1 if it fits the context and 0 if it does not</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · diagram</div>
      <h4>Similar words give similar rows</h4>
      <p>tezgüino and “wine” have almost the same context profile</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Step 8 · diagram</div>
      <h4>The main step</h4>
      <p>If words fit the same contexts, their meanings may be similar</p>
    </div>
    <div class="step-panel" data-on="s8" data-focus="s8">
      <div class="step-kicker">Step 9 · diagram</div>
      <h4>The distributional hypothesis</h4>
      <p>Modern vector representations of words are built on this idea</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The window width is the first setting of the method. A narrow window captures syntax, a wide one captures topic.</p>

<div class="stage" id="stageC05" tabindex="0">
  <div class="stage-figure">
<svg id="cosineViz" data-part="" viewBox="0 102 960 414" role="img" aria-label="Step-by-step numeric example: the cosine between context profiles"><style>
#cosineViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#cosineViz .note { fill:#5E5850; font-size:15px; }
#cosineViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#cosineViz .caption-red { fill:#C30B0A; font-size:15px; }
#cosineViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#cosineViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#cosineViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#cosineViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#cosineViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#cosineViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#cosineViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#cosineViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#cosineViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#cosineViz .cell { fill:#F0F6FC; stroke:#3576C0; stroke-width:1.1; }
#cosineViz .cell-hot { fill:#F0FAF0; stroke:#73B222; stroke-width:1.6; }
#cosineViz .cell-off { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">NEIGHBOR</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="923" y="174" class="val" text-anchor="start">= 18</text><text x="60" y="234" class="val" text-anchor="start">dog</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">5</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">3</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">3</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">4</text><text x="923" y="234" class="val" text-anchor="start">= 18</text><text x="60" y="294" class="val" text-anchor="start">mat</text><rect x="150" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="293" class="val">1</text><rect x="220" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="293" class="val" fill="#b9b5ae">0</text><rect x="290" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="293" class="val" fill="#b9b5ae">0</text><rect x="360" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="293" class="val" fill="#b9b5ae">0</text><rect x="430" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="293" class="val" fill="#b9b5ae">0</text><rect x="500" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="293" class="val" fill="#b9b5ae">0</text><rect x="570" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="293" class="val" fill="#b9b5ae">0</text><rect x="640" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="293" class="val">3</text><rect x="710" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="293" class="val" fill="#b9b5ae">0</text><rect x="780" y="268" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="293" class="val" fill="#b9b5ae">0</text><rect x="850" y="268" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="293" class="val">2</text><text x="923" y="294" class="val" text-anchor="start">= 6</text><text x="60" y="360" class="note">On the right is the row sum: how many neighbors the word has in total.</text>
<text x="60" y="392" class="note">cat and dog have 18 each, mat has only 6, a third as many neighbors.</text>
<text x="60" y="436" class="note-em">The rows of cat and dog differ in only two places: 4/5 at a and 5/4 at the.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">NEIGHBOR</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">dog</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">5</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">3</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">3</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">4</text><text x="60" y="300" class="hdr">PRODUCTS</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="182" y="341" class="val">20</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="252" y="341" class="val">9</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="392" y="341" class="val" fill="#b9b5ae">0</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="602" y="341" class="val" fill="#b9b5ae">0</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="672" y="341" class="val">9</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="742" y="341" class="val">9</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="882" y="341" class="val">20</text><rect x="60" y="400" width="840" height="100" rx="12" class="box-grn"></rect>
<text x="88" y="442" class="lbl-b">cat · dog = 20 + 9 + 9 + 9 + 20 = 67</text>
<text x="88" y="478" class="note">4·5 = 20 for the neighbor a, 3·3 = 9 for ate, on and sat, 5·4 = 20 for the.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="88" y="182" class="lbl-b">‖cat‖</text>
<text x="88" y="222" class="mono">4² + 3² + 3² + 3² + 5² = 68</text>
<text x="88" y="258" class="mono">√68 = 8.2462</text>
<text x="88" y="298" class="note">same for dog: 25 + 9 + 9 + 9 + 16 = 68</text>
<rect x="500" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="528" y="182" class="lbl-b">‖mat‖</text>
<text x="528" y="222" class="mono">1² + 3² + 2² = 14</text>
<text x="528" y="258" class="mono">√14 = 3.7417</text>
<text x="528" y="298" class="note">‖the‖ = √132 = 11.4891, the longest</text>
<text x="60" y="380" class="note">Without dividing by the norms, any frequent word would look “similar” to everything:</text>
<text x="60" y="412" class="note">it simply has larger counts.</text>
<text x="60" y="456" class="note-em">Cosine looks at the direction of the profile, not at its length.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="60" y="150" width="840" height="140" rx="12" class="box-grn"></rect>
<text x="88" y="196" class="lbl-b">cos(cat, dog) = 67 / (8.2462 · 8.2462) = 67 / 68 = 0.9853</text>
<text x="88" y="240" class="note">The denominator is exactly 68 because both norms are the same: the sums of squares match.</text>
<text x="88" y="272" class="note">The value is close to one: the directions of the profiles almost coincide.</text>
<text x="60" y="340" class="note">cat and dog have the same neighbors in almost the same proportions.</text>
<text x="60" y="372" class="note">Both words stand after an article and before a verb; the corpus gives no reason to tell them</text>
<text x="60" y="404" class="note">apart, except for a small imbalance between a and the.</text>
<text x="60" y="456" class="note-em">The method never knew the words “animal” or “noun”, only the neighbor counts.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">NEIGHBOR</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">mat</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="233" class="val">1</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="252" y="233" class="val" fill="#b9b5ae">0</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="233" class="val" fill="#b9b5ae">0</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="233" class="val" fill="#b9b5ae">0</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="233" class="val" fill="#b9b5ae">0</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="233" class="val" fill="#b9b5ae">0</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="233" class="val" fill="#b9b5ae">0</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="742" y="233" class="val" fill="#b9b5ae">0</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="233" class="val" fill="#b9b5ae">0</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="233" class="val">2</text><text x="60" y="300" class="hdr">PRODUCTS</text><rect x="150" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="182" y="341" class="val">4</text><rect x="220" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="252" y="341" class="val" fill="#b9b5ae">0</text><rect x="290" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="322" y="341" class="val" fill="#b9b5ae">0</text><rect x="360" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="392" y="341" class="val" fill="#b9b5ae">0</text><rect x="430" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="462" y="341" class="val" fill="#b9b5ae">0</text><rect x="500" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="532" y="341" class="val" fill="#b9b5ae">0</text><rect x="570" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="602" y="341" class="val" fill="#b9b5ae">0</text><rect x="640" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="672" y="341" class="val">9</text><rect x="710" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="742" y="341" class="val" fill="#b9b5ae">0</text><rect x="780" y="316" width="64" height="38" rx="6" class="cell-off"></rect>
<text x="812" y="341" class="val" fill="#b9b5ae">0</text><rect x="850" y="316" width="64" height="38" rx="6" class="cell-hot"></rect>
<text x="882" y="341" class="val">10</text><rect x="60" y="400" width="840" height="100" rx="12" class="box"></rect>
<text x="88" y="442" class="lbl-b">cat · mat = 4 + 9 + 10 = 23 → 23 / (8.2462 · 3.7417) = 0.7454</text>
<text x="88" y="478" class="note">There are shared neighbors: a, on, the, but the verbs ate and sat never occur near mat.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="60" y="130" class="hdr">NEIGHBOR</text><text x="182" y="130" class="tick">a</text><text x="252" y="130" class="tick">ate</text><text x="322" y="130" class="tick">bone</text><text x="392" y="130" class="tick">cat</text><text x="462" y="130" class="tick">dog</text><text x="532" y="130" class="tick">fish</text><text x="602" y="130" class="tick">mat</text><text x="672" y="130" class="tick">on</text><text x="742" y="130" class="tick">sat</text><text x="812" y="130" class="tick">sofa</text><text x="882" y="130" class="tick">the</text><text x="60" y="174" class="val" text-anchor="start">cat</text><rect x="150" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="182" y="173" class="val">4</text><rect x="220" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="173" class="val">3</text><rect x="290" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="322" y="173" class="val" fill="#b9b5ae">0</text><rect x="360" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="392" y="173" class="val" fill="#b9b5ae">0</text><rect x="430" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="462" y="173" class="val" fill="#b9b5ae">0</text><rect x="500" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="532" y="173" class="val" fill="#b9b5ae">0</text><rect x="570" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="602" y="173" class="val" fill="#b9b5ae">0</text><rect x="640" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="173" class="val">3</text><rect x="710" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="173" class="val">3</text><rect x="780" y="148" width="64" height="38" rx="6" class="cell-off"></rect><text x="812" y="173" class="val" fill="#b9b5ae">0</text><rect x="850" y="148" width="64" height="38" rx="6" class="cell"></rect><text x="882" y="173" class="val">5</text><text x="60" y="234" class="val" text-anchor="start">the</text><rect x="150" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="182" y="233" class="val" fill="#b9b5ae">0</text><rect x="220" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="252" y="233" class="val">6</text><rect x="290" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="322" y="233" class="val">1</text><rect x="360" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="392" y="233" class="val">5</text><rect x="430" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="462" y="233" class="val">4</text><rect x="500" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="532" y="233" class="val">2</text><rect x="570" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="602" y="233" class="val">2</text><rect x="640" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="672" y="233" class="val">3</text><rect x="710" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="742" y="233" class="val">6</text><rect x="780" y="208" width="64" height="38" rx="6" class="cell"></rect><text x="812" y="233" class="val">1</text><rect x="850" y="208" width="64" height="38" rx="6" class="cell-off"></rect><text x="882" y="233" class="val" fill="#b9b5ae">0</text><text x="923" y="234" class="val" text-anchor="start">= 30</text><rect x="60" y="290" width="400" height="120" rx="12" class="box-red"></rect>
<text x="88" y="332" class="lbl-b">cat · the = 45</text>
<text x="88" y="372" class="mono">45 / (8.2462 · 11.4891) = 0.4750</text>
<rect x="500" y="290" width="400" height="120" rx="12" class="box"></rect>
<text x="528" y="332" class="lbl-b">Where it comes from</text>
<text x="528" y="372" class="note">the has 30 neighbors, the maximum.</text>
<text x="60" y="452" class="caption-red">A frequent word stands next to almost everything, so any profile shares coordinates with it.</text>
<text x="60" y="484" class="note-em">Part 5 fixes this: PMI compares the joint frequency with the one expected by chance.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">PAIR</text><text x="360" y="160" class="hdr">DOT PRODUCT</text><text x="560" y="160" class="hdr">COSINE</text><text x="740" y="160" class="hdr">VERDICT</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="216" class="val" text-anchor="start">cat–dog</text>
<text x="360" y="216" class="val" text-anchor="start">67</text>
<text x="560" y="216" class="val" text-anchor="start">0.9853</text>
<text x="740" y="216" class="note" fill="#4d7a14">correct</text>
<line x1="90" y1="236" x2="900" y2="236" class="rowline"></line><text x="90" y="272" class="val" text-anchor="start">cat–mat</text>
<text x="360" y="272" class="val" text-anchor="start">23</text>
<text x="560" y="272" class="val" text-anchor="start">0.7454</text>
<text x="740" y="272" class="note" fill="#4d7a14">correct</text>
<line x1="90" y1="292" x2="900" y2="292" class="rowline"></line><text x="90" y="328" class="val" text-anchor="start">cat–the</text>
<text x="360" y="328" class="val" text-anchor="start">45</text>
<text x="560" y="328" class="val" text-anchor="start">0.4750</text>
<text x="740" y="328" class="note" fill="#C30B0A">garbage</text>
<line x1="90" y1="348" x2="900" y2="348" class="rowline"></line><text x="90" y="420" class="note">Look at rows two and three: the pair cat–the has a larger dot product</text>
<text x="90" y="452" class="note">than the pair cat–mat, and only dividing by the long norm of the saves the day.</text>
<text x="90" y="496" class="note-em">So the weighting has to happen in the matrix cell itself, not at the end.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · numeric example</div>
      <h4>A word profile: a row of 11 counts</h4>
      <p>How many times each word was a neighbor with a ±2 window</p><p class="stage-context">All counts come from the co-occurrence matrix of the running corpus with a ±2 window.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · numeric example</div>
      <h4>Multiplying the profiles elementwise</h4>
      <p>Only shared neighbors give a nonzero contribution</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · numeric example</div>
      <h4>Computing the vector lengths</h4>
      <p>The norm is needed so that word frequency does not pass for similarity</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · numeric example</div>
      <h4>The cosine for the pair cat–dog</h4>
      <p>67 / (8.2462 · 8.2462) = 0.9853</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · numeric example</div>
      <h4>The pair cat–mat for comparison</h4>
      <p>Fewer shared neighbors: 0.7454 instead of 0.9853</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · numeric example</div>
      <h4>The suspicious pair cat–the</h4>
      <p>0.4750 is too much for words that have nothing in common</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · numeric example</div>
      <h4>Summary of the three pairs</h4>
      <p>The order is right, but the values are distorted by frequency</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The window width is the first setting of the method. A narrow window captures syntax, a wide one captures topic.</p>

<p>The shape of a profile is <code>1 × |V|</code>, so with a real vocabulary of 50 000 words the vector has fifty thousand coordinates again. The difference from one-hot is that it now has many nonzero numbers, and they are tied to how the word is used: compressing such a row makes sense.</p>

---

## Part 4. The word × context matrix: the first way to build vectors

<p>The first way to implement this idea is to train no neural network and build a <strong>word × context</strong> table directly. A row stands for a target word, a column for a possible context, and a cell shows the strength of the link between them.</p>

<p>If there are many contexts, the row is huge again. So once the matrix is built, it can be compressed to <code>D</code> hidden directions with a truncated SVD. Instead of thousands of context coordinates, a few hundred dense numbers remain.</p>

<div class="callout-yellow"><strong>The method has two settings:</strong> (1) what counts as a context; (2) what number goes into a cell. PPMI and LSA differ in exactly these two choices.</div>

<p>Let’s collect the profiles of all eleven words into one table. Row: target word, column: context, cell: how many times they were in the same window. The shape of the matrix is <code>|V| × |C|</code>, in our case <code>11 × 11</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0</td><td>6</td><td>2</td><td>4</td><td>5</td><td>1</td><td>1</td><td>3</td><td>6</td><td>2</td><td style="color:#b9b5ae">0</td></tr><tr><th>ate</th><td>6</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td></tr><tr><th>bone</th><td>2</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td></tr><tr><th>cat</th><td>4</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">5</td></tr><tr><th>dog</th><td>5</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td>4</td></tr><tr><th>fish</th><td>1</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td></tr><tr><th>mat</th><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td></tr><tr><th>on</th><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="background:#F0FAF0;font-weight:700">3</td><td style="color:#b9b5ae">0</td><td>6</td><td>3</td><td>3</td></tr><tr><th>sat</th><td>6</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td></tr><tr><th>sofa</th><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td></tr><tr><th>the</th><td style="color:#b9b5ae">0</td><td>6</td><td>1</td><td style="background:#F0FAF0;font-weight:700">5</td><td>4</td><td>2</td><td>2</td><td>3</td><td>6</td><td>1</td><td style="color:#b9b5ae">0</td></tr></tbody></table></div>

<p>The matrix has 121 cells, 63 of them zeros, more than half. The sum of all cells is 192: this is how many ordered pairs “word, neighbor” the corpus of 66 tokens produced. The matrix is symmetric because the window is symmetric: if <code>cat</code> is a neighbor of <code>the</code>, then the reverse is true as well.</p>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th>Step</th><th>Shape in our case</th><th>Shape with <code>|V| = 50 000</code></th></tr></thead><tbody>
<tr><td>co-occurrence matrix <code>M</code></td><td><code>11 × 11</code> = 121</td><td><code>50 000 × 50 000</code> = 2.5 billion cells</td></tr>
<tr><td>decomposition <code>M = U · Σ · Vᵀ</code></td><td><code>11×11</code> · <code>11×11</code> · <code>11×11</code></td><td>only computed in truncated form</td></tr>
<tr><td>keep <code>d</code> directions</td><td><code>11 × 3</code> = 33 numbers</td><td><code>50 000 × 300</code> = 15 million</td></tr>
</tbody></table></div>

<p>So the whole method comes down to two settings and one compression: what to put in a cell, what counts as a context, and how many directions to squeeze the result into.</p>

<div class="stage" id="stageC06" tabindex="0">
  <div class="stage-figure">
<svg id="countBasedViz" data-part="" viewBox="0 131 960 405" role="img" aria-label="Step-by-step visualization: count-based methods"><style>
#countBasedViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#countBasedViz .title { font-size:24px; font-weight:800; fill:#111111; }
#countBasedViz .subtitle { font-size:15px; fill:#5E5850; }
#countBasedViz .lead { fill:#5E5850; font-size:16px; }
#countBasedViz .body { fill:#111111; font-size:18px; }
#countBasedViz .note { fill:#5E5850; font-size:15px; }
#countBasedViz .head { fill:#111111; font-size:18px; font-weight:700; }
#countBasedViz .item { fill:#111111; font-size:17px; }
#countBasedViz .hl-bar { fill:#73B222; }
#countBasedViz .hl-bg  { fill:#F2F8E8; }
#countBasedViz .uline  { stroke:#111111; stroke-width:1; }
#countBasedViz .mat   { fill:#ededed; stroke:#cccccc; stroke-width:1; }
#countBasedViz .band  { fill:#DCEFC0; }
#countBasedViz .cross { fill:#9fd06a; }
#countBasedViz .vblock { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#countBasedViz .vstripe { stroke:#73B222; stroke-width:3; }
#countBasedViz .ublock { fill:#dedede; stroke:#aaaaaa; stroke-width:1.2; }
#countBasedViz .ustripe { stroke:#8a857d; stroke-width:3; }
#countBasedViz .sigma { fill:#ffffff; stroke:#9a958d; stroke-width:1.2; }
#countBasedViz .diag  { stroke:#73B222; stroke-width:2.4; }
#countBasedViz .grn { fill:#5E8F1A; }
#countBasedViz .gry { fill:#5E5850; }
#countBasedViz .lblg { fill:#5E8F1A; font-size:15px; text-anchor:middle; }
#countBasedViz .lblk { fill:#5E5850; font-size:15px; text-anchor:middle; }
#countBasedViz .mlabel { font-style:italic; font-size:16px; text-anchor:middle; fill:#111; }
#countBasedViz .approx { font-size:24px; fill:#111; text-anchor:middle; }
#countBasedViz .grnarrow { stroke:#73B222; stroke-width:1.5; fill:none; }
#countBasedViz .gryarrow { stroke:#8a857d; stroke-width:1.3; fill:none; }
#countBasedViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#countBasedViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#countBasedViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#countBasedViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="cbGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="cbGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="226" class="lead">Recall the main idea:</text>
<rect x="100" y="246" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="246" width="660" height="44" class="hl-bg"></rect>
<text x="128" y="274" class="body">Pack the information about a word’s contexts into its vector.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="90" y="186" class="lead">Recall the main idea:</text>
<rect x="100" y="204" width="6" height="42" class="hl-bar"></rect>
<rect x="106" y="204" width="660" height="42" class="hl-bg"></rect>
<text x="128" y="231" class="body">Pack the information about a word’s contexts into its vector.</text>
<text x="90" y="320" class="lead" font-size="17">Count-based methods take this idea literally:</text>
<rect x="100" y="344" width="6" height="42" class="hl-bar"></rect>
<rect x="106" y="344" width="700" height="42" class="hl-bg"></rect>
<text x="128" y="371" class="body"><tspan font-weight="700">How:</tspan> fill the vectors <tspan font-weight="700">directly</tspan> from corpus statistics.</text>
<line x1="128" y1="375" x2="172" y2="375" class="uline"></line></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">rows</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">are</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">words</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">columns:</text>
<text x="134" y="177" class="lblk">possible contexts</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line><text x="600" y="250" class="note">Every word has its own row.</text>
<text x="600" y="276" class="note">Every possible context</text>
<text x="600" y="298" class="note">has its own column.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">rows</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">are</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">words</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">columns:</text>
<text x="134" y="177" class="lblk">possible contexts</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">each cell scores</text>
<text x="134" y="371" class="lblk">the link between</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">context</tspan></text><text x="260" y="244" class="note">Read one row in full and you get</text>
<text x="260" y="266" class="note">a <tspan class="grn" font-weight="700">word vector</tspan>: its profile</text>
<text x="260" y="288" class="note">over all contexts.</text>
<text x="260" y="324" class="note">But there are as many columns</text>
<text x="260" y="346" class="note">as contexts, so the vector is huge</text>
<text x="260" y="368" class="note">and almost all zeros: the one-hot problem again.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">rows</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">are</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">words</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">columns:</text>
<text x="134" y="177" class="lblk">possible contexts</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">each cell scores</text>
<text x="134" y="371" class="lblk">the link between</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">context</tspan></text>
<text x="216" y="278" class="approx">≈</text>
<!-- V_d : векторы слов -->
<rect x="242" y="205" width="32" height="128" class="vblock"></rect>
<line x1="244" y1="226" x2="272" y2="226" class="vstripe"></line>
<line x1="244" y1="252" x2="272" y2="252" class="vstripe"></line>
<line x1="244" y1="288" x2="272" y2="288" class="vstripe"></line>
<line x1="244" y1="312" x2="272" y2="312" class="vstripe"></line>
<text x="258" y="170" class="lblg">word</text>
<text x="258" y="187" class="lblg">vectors</text>
<line x1="258" y1="192" x2="252" y2="222" class="grnarrow" marker-end="url(#cbGreen)"></line>
<line x1="258" y1="192" x2="258" y2="248" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="258" y="354" class="mlabel">V <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="290" y="278" class="approx" font-size="20">×</text>
<!-- Sigma_d -->
<rect x="306" y="251" width="36" height="36" class="sigma"></rect>
<line x1="307" y1="252" x2="341" y2="286" class="diag"></line>
<text x="324" y="308" class="mlabel">Σ <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="356" y="278" class="approx" font-size="20">×</text>
<!-- U_d^T : контекстные слов -->
<rect x="372" y="251" width="132" height="36" class="ublock"></rect>
<line x1="400" y1="253" x2="400" y2="285" class="ustripe"></line>
<line x1="426" y1="253" x2="426" y2="285" class="ustripe"></line>
<line x1="460" y1="253" x2="460" y2="285" class="ustripe"></line>
<line x1="486" y1="253" x2="486" y2="285" class="ustripe"></line>
<text x="438" y="170" class="lblk">context</text>
<text x="438" y="187" class="lblk">vectors</text>
<line x1="438" y1="192" x2="408" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<line x1="438" y1="192" x2="470" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="438" y="308" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="300" y="412" class="lblk" font-size="14">Reducing the dimension: truncated SVD</text><text x="300" y="448" class="note" text-anchor="middle">Keep the <tspan font-weight="700">d</tspan> main dimensions to get short dense <tspan class="grn" font-weight="700">word vectors</tspan>.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<rect x="70" y="205" width="128" height="128" class="mat"></rect>
<rect x="128" y="205" width="15" height="128" class="band"></rect>
<rect x="70" y="255" width="128" height="15" class="band"></rect>
<rect x="128" y="255" width="15" height="15" class="cross"></rect>
<text x="62" y="247" class="grn" font-size="15" text-anchor="end">rows</text>
<text x="62" y="263" class="grn" font-size="15" text-anchor="end">are</text>
<text x="62" y="279" class="grn" font-size="15" text-anchor="end">words</text>
<line x1="64" y1="262" x2="70" y2="262" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="134" y="160" class="lblk">columns:</text>
<text x="134" y="177" class="lblk">possible contexts</text>
<line x1="135" y1="183" x2="135" y2="203" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="134" y="354" class="lblk">each cell scores</text>
<text x="134" y="371" class="lblk">the link between</text>
<text x="134" y="388" class="lblk"><tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">context</tspan></text>
<text x="216" y="278" class="approx">≈</text>
<!-- V_d : векторы слов -->
<rect x="242" y="205" width="32" height="128" class="vblock"></rect>
<line x1="244" y1="226" x2="272" y2="226" class="vstripe"></line>
<line x1="244" y1="252" x2="272" y2="252" class="vstripe"></line>
<line x1="244" y1="288" x2="272" y2="288" class="vstripe"></line>
<line x1="244" y1="312" x2="272" y2="312" class="vstripe"></line>
<text x="258" y="170" class="lblg">word</text>
<text x="258" y="187" class="lblg">vectors</text>
<line x1="258" y1="192" x2="252" y2="222" class="grnarrow" marker-end="url(#cbGreen)"></line>
<line x1="258" y1="192" x2="258" y2="248" class="grnarrow" marker-end="url(#cbGreen)"></line>
<text x="258" y="354" class="mlabel">V <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="290" y="278" class="approx" font-size="20">×</text>
<!-- Sigma_d -->
<rect x="306" y="251" width="36" height="36" class="sigma"></rect>
<line x1="307" y1="252" x2="341" y2="286" class="diag"></line>
<text x="324" y="308" class="mlabel">Σ <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="356" y="278" class="approx" font-size="20">×</text>
<!-- U_d^T : контекстные слов -->
<rect x="372" y="251" width="132" height="36" class="ublock"></rect>
<line x1="400" y1="253" x2="400" y2="285" class="ustripe"></line>
<line x1="426" y1="253" x2="426" y2="285" class="ustripe"></line>
<line x1="460" y1="253" x2="460" y2="285" class="ustripe"></line>
<line x1="486" y1="253" x2="486" y2="285" class="ustripe"></line>
<text x="438" y="170" class="lblk">context</text>
<text x="438" y="187" class="lblk">vectors</text>
<line x1="438" y1="192" x2="408" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<line x1="438" y1="192" x2="470" y2="248" class="gryarrow" marker-end="url(#cbGray)"></line>
<text x="438" y="308" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="300" y="412" class="lblk" font-size="14">Reducing the dimension: truncated SVD</text>
<line x1="540" y1="150" x2="540" y2="520" stroke="#D8D5D0" stroke-width="1.5"></line>
<text x="568" y="206" class="head">We need to decide</text>
<line x1="568" y1="214" x2="720" y2="214" class="uline"></line>
<circle cx="576" cy="268" r="2.5" fill="#111"></circle>
<text x="590" y="273" class="item">what counts as a context</text>
<circle cx="576" cy="320" r="2.5" fill="#111"></circle>
<text x="590" y="325" class="item">how to score each</text>
<text x="590" y="350" class="item">matrix cell</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>Recalling the goal</h4>
      <p>The distributional hypothesis has already told us what to keep</p><p class="stage-context">The 11 × 11 matrix below the diagram is real, computed on the running corpus.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Count-based methods count contexts directly</h4>
      <p>We fill the representations directly with corpus statistics</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>The “word × context” matrix</h4>
      <p>Rows correspond to words, columns to possible contexts</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Each cell = strength of the link</h4>
      <p>A whole row already serves as a word vector, still huge and sparse</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>Compressing the matrix with SVD</h4>
      <p>We decompose the matrix: the rows of V become short dense vectors</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>Two decisions remain</h4>
      <p>The general scheme is ready, but two choices remain</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">Raw counts are not enough: the most frequent words affect them the most, not the most informative ones.</p>

<div class="stage" id="stageC07" tabindex="0">
  <div class="stage-figure">
<svg id="matrixNumViz" data-part="" viewBox="0 117 960 408" role="img" aria-label="Step-by-step numeric example: the co-occurrence matrix and the cosine matrix"><style>
#matrixNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#matrixNumViz .note { fill:#5E5850; font-size:15px; }
#matrixNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#matrixNumViz .caption-red { fill:#C30B0A; font-size:15px; }
#matrixNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#matrixNumViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#matrixNumViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#matrixNumViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#matrixNumViz .cellv { font-family:'Courier New', Courier, monospace; font-size:11px; fill:#111111; text-anchor:middle; }
#matrixNumViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#matrixNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#matrixNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#matrixNumViz .cellbox { stroke:#ffffff; stroke-width:1.1; }
#matrixNumViz .rowline { stroke:#ECE9E0; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="770" y="170" class="val">30</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="770" y="202" class="val">24</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="770" y="234" class="val">6</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="729" y="266" class="cellv">5</text><text x="770" y="266" class="val">18</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="770" y="298" class="val">18</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="770" y="330" class="val">6</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="770" y="362" class="val">6</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="770" y="394" class="val">24</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="770" y="426" class="val">24</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="770" y="458" class="val">6</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><text x="770" y="490" class="val">30</text><text x="770" y="142" class="tick">N(w)</text><text x="60" y="180" class="lbl-b">Row: word</text>
<text x="60" y="208" class="lbl-b">Column: neighbor</text>
<text x="60" y="252" class="note">On the right, the row sum:</text>
<text x="60" y="280" class="note">how many neighbors</text>
<text x="60" y="308" class="note">the word has in total.</text>
<text x="60" y="352" class="note">a and the have 30 each,</text>
<text x="60" y="380" class="note">bone, fish, mat and</text>
<text x="60" y="408" class="note">sofa have 6 each.</text>
<text x="60" y="452" class="note-em">We will need these sums</text>
<text x="60" y="480" class="note-em">in part 5 as N(w).</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)" stroke="#C30B0A" stroke-width="2"></rect><text x="729" y="266" class="cellv">5</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)" stroke="#C30B0A" stroke-width="2"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><text x="60" y="200" class="mono">M[cat][the] = 5</text>
<text x="60" y="236" class="mono">M[the][cat] = 5</text>
<text x="60" y="292" class="note">If the is in the window</text>
<text x="60" y="320" class="note">of cat, then cat is</text>
<text x="60" y="348" class="note">in the window of the.</text>
<text x="60" y="404" class="note">With a one-sided window</text>
<text x="60" y="432" class="note">(left neighbor only)</text>
<text x="60" y="460" class="note">this would not hold.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="170" class="cellv" fill="#c9c5be">·</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="170" class="cellv">6</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="425" y="170" class="cellv">2</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="463" y="170" class="cellv">4</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="501" y="170" class="cellv">5</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="539" y="170" class="cellv">1</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="577" y="170" class="cellv">1</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="170" class="cellv">3</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="170" class="cellv">6</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="691" y="170" class="cellv">2</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="170" class="cellv" fill="#c9c5be">·</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="202" class="cellv">6</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="202" class="cellv" fill="#c9c5be">·</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="425" y="202" class="cellv">3</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="202" class="cellv">3</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="202" class="cellv">3</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="539" y="202" class="cellv">3</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="202" class="cellv" fill="#c9c5be">·</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="202" class="cellv" fill="#c9c5be">·</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="202" class="cellv" fill="#c9c5be">·</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="202" class="cellv" fill="#c9c5be">·</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="202" class="cellv">6</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="234" class="cellv">2</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="234" class="cellv">3</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="234" class="cellv" fill="#c9c5be">·</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="234" class="cellv" fill="#c9c5be">·</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="234" class="cellv" fill="#c9c5be">·</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="234" class="cellv" fill="#c9c5be">·</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="234" class="cellv" fill="#c9c5be">·</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="234" class="cellv" fill="#c9c5be">·</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="234" class="cellv" fill="#c9c5be">·</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="234" class="cellv" fill="#c9c5be">·</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="234" class="cellv">1</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="349" y="266" class="cellv">4</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="266" class="cellv">3</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="266" class="cellv" fill="#c9c5be">·</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="266" class="cellv" fill="#c9c5be">·</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="266" class="cellv" fill="#c9c5be">·</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="266" class="cellv" fill="#c9c5be">·</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="266" class="cellv" fill="#c9c5be">·</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="266" class="cellv">3</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="266" class="cellv">3</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="266" class="cellv" fill="#c9c5be">·</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="729" y="266" class="cellv">5</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="349" y="298" class="cellv">5</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="298" class="cellv">3</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="298" class="cellv" fill="#c9c5be">·</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="298" class="cellv" fill="#c9c5be">·</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="298" class="cellv" fill="#c9c5be">·</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="298" class="cellv" fill="#c9c5be">·</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="298" class="cellv" fill="#c9c5be">·</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="298" class="cellv">3</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="653" y="298" class="cellv">3</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="298" class="cellv" fill="#c9c5be">·</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="729" y="298" class="cellv">4</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="330" class="cellv">1</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="387" y="330" class="cellv">3</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="330" class="cellv" fill="#c9c5be">·</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="330" class="cellv" fill="#c9c5be">·</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="330" class="cellv" fill="#c9c5be">·</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="330" class="cellv" fill="#c9c5be">·</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="330" class="cellv" fill="#c9c5be">·</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="330" class="cellv" fill="#c9c5be">·</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="330" class="cellv" fill="#c9c5be">·</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="330" class="cellv" fill="#c9c5be">·</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="330" class="cellv">2</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="349" y="362" class="cellv">1</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="362" class="cellv" fill="#c9c5be">·</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="362" class="cellv" fill="#c9c5be">·</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="362" class="cellv" fill="#c9c5be">·</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="362" class="cellv" fill="#c9c5be">·</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="362" class="cellv" fill="#c9c5be">·</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="362" class="cellv" fill="#c9c5be">·</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="362" class="cellv">3</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="362" class="cellv" fill="#c9c5be">·</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="362" class="cellv" fill="#c9c5be">·</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="729" y="362" class="cellv">2</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="349" y="394" class="cellv">3</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="394" class="cellv" fill="#c9c5be">·</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="394" class="cellv" fill="#c9c5be">·</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="394" class="cellv">3</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="394" class="cellv">3</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="394" class="cellv" fill="#c9c5be">·</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="577" y="394" class="cellv">3</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="615" y="394" class="cellv" fill="#c9c5be">·</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="394" class="cellv">6</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="691" y="394" class="cellv">3</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="729" y="394" class="cellv">3</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="349" y="426" class="cellv">6</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="426" class="cellv" fill="#c9c5be">·</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="426" class="cellv" fill="#c9c5be">·</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="463" y="426" class="cellv">3</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="501" y="426" class="cellv">3</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="426" class="cellv" fill="#c9c5be">·</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="426" class="cellv" fill="#c9c5be">·</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="615" y="426" class="cellv">6</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="426" class="cellv" fill="#c9c5be">·</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="426" class="cellv" fill="#c9c5be">·</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="729" y="426" class="cellv">6</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="349" y="458" class="cellv">2</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="387" y="458" class="cellv" fill="#c9c5be">·</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="425" y="458" class="cellv" fill="#c9c5be">·</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="463" y="458" class="cellv" fill="#c9c5be">·</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="501" y="458" class="cellv" fill="#c9c5be">·</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="539" y="458" class="cellv" fill="#c9c5be">·</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="577" y="458" class="cellv" fill="#c9c5be">·</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="458" class="cellv">3</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="653" y="458" class="cellv" fill="#c9c5be">·</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="691" y="458" class="cellv" fill="#c9c5be">·</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="729" y="458" class="cellv">1</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="349" y="490" class="cellv" fill="#c9c5be">·</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="387" y="490" class="cellv">6</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="425" y="490" class="cellv">1</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.79)"></rect><text x="463" y="490" class="cellv">5</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.65)"></rect><text x="501" y="490" class="cellv">4</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="539" y="490" class="cellv">2</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.39)"></rect><text x="577" y="490" class="cellv">2</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.52)"></rect><text x="615" y="490" class="cellv">3</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.92)"></rect><text x="653" y="490" class="cellv">6</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(115,178,34,0.25)"></rect><text x="691" y="490" class="cellv">1</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="#F4F3F0"></rect><text x="729" y="490" class="cellv" fill="#c9c5be">·</text><rect x="50" y="170" width="236" height="130" rx="12" class="box"></rect>
<text x="74" y="212" class="lbl-b">Our corpus</text>
<text x="74" y="248" class="mono" style="font-size:14px">121 cells</text>
<text x="74" y="280" class="mono" style="font-size:14px">63 zeros (52 %)</text>
<rect x="50" y="330" width="236" height="150" rx="12" class="box-red"></rect>
<text x="74" y="372" class="lbl-b">|V| = 50 000</text>
<text x="74" y="408" class="mono" style="font-size:14px">2 500 000 000</text>
<text x="74" y="440" class="note">cells, with less</text>
<text x="74" y="468" class="note">than one percent filled</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="349" y="170" class="cellv">1.00</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="170" class="cellv">0.30</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="170" class="cellv">0.42</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="170" class="cellv">0.47</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="170" class="cellv">0.47</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="170" class="cellv">0.42</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="170" class="cellv">0.21</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="170" class="cellv">0.66</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="170" class="cellv">0.35</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="170" class="cellv">0.21</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="729" y="170" class="cellv">0.98</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="349" y="202" class="cellv">0.30</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="387" y="202" class="cellv">1.00</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="425" y="202" class="cellv">0.46</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="463" y="202" class="cellv">0.63</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="501" y="202" class="cellv">0.63</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="539" y="202" class="cellv">0.46</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="577" y="202" class="cellv">0.46</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="615" y="202" class="cellv">0.55</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="653" y="202" class="cellv">0.77</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="691" y="202" class="cellv">0.46</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="729" y="202" class="cellv">0.30</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="234" class="cellv">0.42</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="234" class="cellv">0.46</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="425" y="234" class="cellv">1.00</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="234" class="cellv">0.71</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="234" class="cellv">0.75</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="539" y="234" class="cellv">0.93</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="577" y="234" class="cellv">0.29</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="234" class="cellv">0.25</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="234" class="cellv">0.43</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="691" y="234" class="cellv">0.36</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="234" class="cellv">0.42</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="266" class="cellv">0.47</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="266" class="cellv">0.63</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="425" y="266" class="cellv">0.71</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="463" y="266" class="cellv">1.00</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="501" y="266" class="cellv">0.99</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="539" y="266" class="cellv">0.75</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="577" y="266" class="cellv">0.75</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="266" class="cellv">0.58</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="266" class="cellv">0.78</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="691" y="266" class="cellv">0.71</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="266" class="cellv">0.47</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="298" class="cellv">0.47</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="298" class="cellv">0.63</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="425" y="298" class="cellv">0.75</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="463" y="298" class="cellv">0.99</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="501" y="298" class="cellv">1.00</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="539" y="298" class="cellv">0.71</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="577" y="298" class="cellv">0.71</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="298" class="cellv">0.58</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="298" class="cellv">0.78</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="691" y="298" class="cellv">0.75</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="298" class="cellv">0.47</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="330" class="cellv">0.42</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="330" class="cellv">0.46</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="425" y="330" class="cellv">0.93</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="330" class="cellv">0.75</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="330" class="cellv">0.71</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="539" y="330" class="cellv">1.00</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="577" y="330" class="cellv">0.36</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="330" class="cellv">0.25</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="330" class="cellv">0.43</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="691" y="330" class="cellv">0.29</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="330" class="cellv">0.42</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="362" class="cellv">0.21</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="362" class="cellv">0.46</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="425" y="362" class="cellv">0.29</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="362" class="cellv">0.75</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="362" class="cellv">0.71</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="539" y="362" class="cellv">0.36</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="577" y="362" class="cellv">1.00</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="362" class="cellv">0.25</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="362" class="cellv">0.86</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="691" y="362" class="cellv">0.93</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="362" class="cellv">0.21</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="349" y="394" class="cellv">0.66</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="387" y="394" class="cellv">0.55</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="425" y="394" class="cellv">0.25</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="463" y="394" class="cellv">0.58</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="501" y="394" class="cellv">0.58</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="539" y="394" class="cellv">0.25</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="577" y="394" class="cellv">0.25</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="615" y="394" class="cellv">1.00</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="653" y="394" class="cellv">0.51</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="691" y="394" class="cellv">0.25</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="729" y="394" class="cellv">0.66</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="349" y="426" class="cellv">0.35</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="387" y="426" class="cellv">0.77</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="425" y="426" class="cellv">0.43</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="463" y="426" class="cellv">0.78</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="501" y="426" class="cellv">0.78</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="539" y="426" class="cellv">0.43</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="577" y="426" class="cellv">0.86</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="615" y="426" class="cellv">0.51</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="653" y="426" class="cellv">1.00</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="691" y="426" class="cellv">0.86</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="729" y="426" class="cellv">0.35</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="458" class="cellv">0.21</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="458" class="cellv">0.46</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="425" y="458" class="cellv">0.36</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="458" class="cellv">0.71</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="458" class="cellv">0.75</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="539" y="458" class="cellv">0.29</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="577" y="458" class="cellv">0.93</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="458" class="cellv">0.25</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="458" class="cellv">0.86</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="691" y="458" class="cellv">1.00</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="458" class="cellv">0.21</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="349" y="490" class="cellv">0.98</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="490" class="cellv">0.30</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="490" class="cellv">0.42</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="490" class="cellv">0.47</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="490" class="cellv">0.47</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="490" class="cellv">0.42</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="490" class="cellv">0.21</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="490" class="cellv">0.66</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="490" class="cellv">0.35</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="490" class="cellv">0.21</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="729" y="490" class="cellv">1.00</text><text x="60" y="190" class="note">The same calculation as</text>
<text x="60" y="218" class="note">in part 3, but for all</text>
<text x="60" y="246" class="note">55 pairs at once.</text>
<text x="60" y="300" class="note">Dark cells:</text>
<text x="60" y="328" class="note">similar words.</text>
<text x="60" y="382" class="note-em">No labels at all:</text>
<text x="60" y="410" class="note-em">the groups emerged</text>
<text x="60" y="438" class="note-em">from counts alone.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">PAIR</text><text x="380" y="160" class="hdr">COSINE</text><text x="580" y="160" class="hdr">WHAT KIND OF GROUP</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">cat–dog</text>
<text x="380" y="212" class="val" text-anchor="start" fill="#4d7a14">0.9853</text>
<text x="580" y="212" class="note">animals</text>
<line x1="90" y1="230" x2="900" y2="230" class="rowline"></line><text x="90" y="262" class="val" text-anchor="start">the–a</text>
<text x="380" y="262" class="val" text-anchor="start" fill="#4d7a14">0.9773</text>
<text x="580" y="262" class="note">articles</text>
<line x1="90" y1="280" x2="900" y2="280" class="rowline"></line><text x="90" y="312" class="val" text-anchor="start">mat–sofa</text>
<text x="380" y="312" class="val" text-anchor="start" fill="#4d7a14">0.9286</text>
<text x="580" y="312" class="note">furniture</text>
<line x1="90" y1="330" x2="900" y2="330" class="rowline"></line><text x="90" y="362" class="val" text-anchor="start">fish–bone</text>
<text x="380" y="362" class="val" text-anchor="start" fill="#4d7a14">0.9286</text>
<text x="580" y="362" class="note">food</text>
<line x1="90" y1="380" x2="900" y2="380" class="rowline"></line><text x="90" y="412" class="val" text-anchor="start">sat–sofa</text>
<text x="380" y="412" class="val" text-anchor="start" fill="#8a857d">0.8571</text>
<text x="580" y="412" class="note">different groups, but a shared neighbor on</text>
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="470" class="note">The last row shows the limit of the method: sharing one frequent word as a neighbor</text>
<text x="90" y="502" class="note">already lifts the cosine to almost 0.9, although sat and sofa are not in one group.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="349" y="142" class="tick">a</text><text x="387" y="142" class="tick">ate</text><text x="425" y="142" class="tick">bon</text><text x="463" y="142" class="tick">cat</text><text x="501" y="142" class="tick">dog</text><text x="539" y="142" class="tick">fis</text><text x="577" y="142" class="tick">mat</text><text x="615" y="142" class="tick">on</text><text x="653" y="142" class="tick">sat</text><text x="691" y="142" class="tick">sof</text><text x="729" y="142" class="tick">the</text><text x="322" y="170" class="tick" text-anchor="end">a</text><rect x="330" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="349" y="170" class="cellv">1.00</text><rect x="368" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="170" class="cellv">0.30</text><rect x="406" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="170" class="cellv">0.42</text><rect x="444" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="463" y="170" class="cellv">0.47</text><rect x="482" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="501" y="170" class="cellv">0.47</text><rect x="520" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="539" y="170" class="cellv">0.42</text><rect x="558" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="577" y="170" class="cellv">0.21</text><rect x="596" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="170" class="cellv">0.66</text><rect x="634" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="170" class="cellv">0.35</text><rect x="672" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="170" class="cellv">0.21</text><rect x="710" y="150" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="729" y="170" class="cellv">0.98</text><text x="322" y="202" class="tick" text-anchor="end">ate</text><rect x="330" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="349" y="202" class="cellv">0.30</text><rect x="368" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="387" y="202" class="cellv">1.00</text><rect x="406" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="425" y="202" class="cellv">0.46</text><rect x="444" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="463" y="202" class="cellv">0.63</text><rect x="482" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="501" y="202" class="cellv">0.63</text><rect x="520" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="539" y="202" class="cellv">0.46</text><rect x="558" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="577" y="202" class="cellv">0.46</text><rect x="596" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="615" y="202" class="cellv">0.55</text><rect x="634" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="653" y="202" class="cellv">0.77</text><rect x="672" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="691" y="202" class="cellv">0.46</text><rect x="710" y="182" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="729" y="202" class="cellv">0.30</text><text x="322" y="234" class="tick" text-anchor="end">bone</text><rect x="330" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="234" class="cellv">0.42</text><rect x="368" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="234" class="cellv">0.46</text><rect x="406" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="425" y="234" class="cellv">1.00</text><rect x="444" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="234" class="cellv">0.71</text><rect x="482" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="234" class="cellv">0.75</text><rect x="520" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="539" y="234" class="cellv">0.93</text><rect x="558" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="577" y="234" class="cellv">0.29</text><rect x="596" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="234" class="cellv">0.25</text><rect x="634" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="234" class="cellv">0.43</text><rect x="672" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="691" y="234" class="cellv">0.36</text><rect x="710" y="214" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="234" class="cellv">0.42</text><text x="322" y="266" class="tick" text-anchor="end">cat</text><rect x="330" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="266" class="cellv">0.47</text><rect x="368" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="266" class="cellv">0.63</text><rect x="406" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="425" y="266" class="cellv">0.71</text><rect x="444" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="463" y="266" class="cellv">1.00</text><rect x="482" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="501" y="266" class="cellv">0.99</text><rect x="520" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="539" y="266" class="cellv">0.75</text><rect x="558" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="577" y="266" class="cellv">0.75</text><rect x="596" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="266" class="cellv">0.58</text><rect x="634" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="266" class="cellv">0.78</text><rect x="672" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="691" y="266" class="cellv">0.71</text><rect x="710" y="246" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="729" y="266" class="cellv">0.47</text><text x="322" y="298" class="tick" text-anchor="end">dog</text><rect x="330" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="349" y="298" class="cellv">0.47</text><rect x="368" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.55)"></rect><text x="387" y="298" class="cellv">0.63</text><rect x="406" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="425" y="298" class="cellv">0.75</text><rect x="444" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.91)"></rect><text x="463" y="298" class="cellv">0.99</text><rect x="482" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="501" y="298" class="cellv">1.00</text><rect x="520" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="539" y="298" class="cellv">0.71</text><rect x="558" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="577" y="298" class="cellv">0.71</text><rect x="596" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="615" y="298" class="cellv">0.58</text><rect x="634" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="653" y="298" class="cellv">0.78</text><rect x="672" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="691" y="298" class="cellv">0.75</text><rect x="710" y="278" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)"></rect><text x="729" y="298" class="cellv">0.47</text><text x="322" y="330" class="tick" text-anchor="end">fish</text><rect x="330" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="349" y="330" class="cellv">0.42</text><rect x="368" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="330" class="cellv">0.46</text><rect x="406" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="425" y="330" class="cellv">0.93</text><rect x="444" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="330" class="cellv">0.75</text><rect x="482" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="330" class="cellv">0.71</text><rect x="520" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="539" y="330" class="cellv">1.00</text><rect x="558" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="577" y="330" class="cellv">0.36</text><rect x="596" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="330" class="cellv">0.25</text><rect x="634" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="653" y="330" class="cellv">0.43</text><rect x="672" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="691" y="330" class="cellv">0.29</text><rect x="710" y="310" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="729" y="330" class="cellv">0.42</text><text x="322" y="362" class="tick" text-anchor="end">mat</text><rect x="330" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="362" class="cellv">0.21</text><rect x="368" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="362" class="cellv">0.46</text><rect x="406" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="425" y="362" class="cellv">0.29</text><rect x="444" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="463" y="362" class="cellv">0.75</text><rect x="482" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="501" y="362" class="cellv">0.71</text><rect x="520" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="539" y="362" class="cellv">0.36</text><rect x="558" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="577" y="362" class="cellv">1.00</text><rect x="596" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="362" class="cellv">0.25</text><rect x="634" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="362" class="cellv">0.86</text><rect x="672" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="691" y="362" class="cellv">0.93</text><rect x="710" y="342" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="362" class="cellv">0.21</text><text x="322" y="394" class="tick" text-anchor="end">on</text><rect x="330" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="349" y="394" class="cellv">0.66</text><rect x="368" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.47)"></rect><text x="387" y="394" class="cellv">0.55</text><rect x="406" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="425" y="394" class="cellv">0.25</text><rect x="444" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="463" y="394" class="cellv">0.58</text><rect x="482" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.50)"></rect><text x="501" y="394" class="cellv">0.58</text><rect x="520" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="539" y="394" class="cellv">0.25</text><rect x="558" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="577" y="394" class="cellv">0.25</text><rect x="596" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="615" y="394" class="cellv">1.00</text><rect x="634" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="653" y="394" class="cellv">0.51</text><rect x="672" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="691" y="394" class="cellv">0.25</text><rect x="710" y="374" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="729" y="394" class="cellv">0.66</text><text x="322" y="426" class="tick" text-anchor="end">sat</text><rect x="330" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="349" y="426" class="cellv">0.35</text><rect x="368" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.69)"></rect><text x="387" y="426" class="cellv">0.77</text><rect x="406" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="425" y="426" class="cellv">0.43</text><rect x="444" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="463" y="426" class="cellv">0.78</text><rect x="482" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.70)"></rect><text x="501" y="426" class="cellv">0.78</text><rect x="520" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.35)"></rect><text x="539" y="426" class="cellv">0.43</text><rect x="558" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="577" y="426" class="cellv">0.86</text><rect x="596" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.43)"></rect><text x="615" y="426" class="cellv">0.51</text><rect x="634" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="653" y="426" class="cellv">1.00</text><rect x="672" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="691" y="426" class="cellv">0.86</text><rect x="710" y="406" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="729" y="426" class="cellv">0.35</text><text x="322" y="458" class="tick" text-anchor="end">sofa</text><rect x="330" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="349" y="458" class="cellv">0.21</text><rect x="368" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.38)"></rect><text x="387" y="458" class="cellv">0.46</text><rect x="406" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.28)"></rect><text x="425" y="458" class="cellv">0.36</text><rect x="444" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.63)"></rect><text x="463" y="458" class="cellv">0.71</text><rect x="482" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.67)"></rect><text x="501" y="458" class="cellv">0.75</text><rect x="520" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.21)"></rect><text x="539" y="458" class="cellv">0.29</text><rect x="558" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.85)"></rect><text x="577" y="458" class="cellv">0.93</text><rect x="596" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.17)"></rect><text x="615" y="458" class="cellv">0.25</text><rect x="634" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.78)"></rect><text x="653" y="458" class="cellv">0.86</text><rect x="672" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="691" y="458" class="cellv">1.00</text><rect x="710" y="438" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="729" y="458" class="cellv">0.21</text><text x="322" y="490" class="tick" text-anchor="end">the</text><rect x="330" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.90)"></rect><text x="349" y="490" class="cellv">0.98</text><rect x="368" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.22)"></rect><text x="387" y="490" class="cellv">0.30</text><rect x="406" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)"></rect><text x="425" y="490" class="cellv">0.42</text><rect x="444" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="463" y="490" class="cellv">0.47</text><rect x="482" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.39)" stroke="#C30B0A" stroke-width="2"></rect><text x="501" y="490" class="cellv">0.47</text><rect x="520" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.34)" stroke="#C30B0A" stroke-width="2"></rect><text x="539" y="490" class="cellv">0.42</text><rect x="558" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)" stroke="#C30B0A" stroke-width="2"></rect><text x="577" y="490" class="cellv">0.21</text><rect x="596" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.58)"></rect><text x="615" y="490" class="cellv">0.66</text><rect x="634" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.27)"></rect><text x="653" y="490" class="cellv">0.35</text><rect x="672" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.13)"></rect><text x="691" y="490" class="cellv">0.21</text><rect x="710" y="470" width="38" height="32" class="cellbox" fill="rgba(53,118,192,0.92)"></rect><text x="729" y="490" class="cellv">1.00</text><text x="60" y="200" class="caption-red">the has a nonzero</text>
<text x="60" y="228" class="caption-red">similarity to every word:</text>
<text x="60" y="256" class="mono" style="font-size:13px">the–cat 0.47</text>
<text x="60" y="284" class="mono" style="font-size:13px">the–on&nbsp;&nbsp;0.66</text>
<text x="60" y="340" class="note">The reason is not meaning</text>
<text x="60" y="368" class="note">but that the stands</text>
<text x="60" y="396" class="note">next to everything.</text>
<text x="60" y="450" class="note-em">So a cell should hold</text>
<text x="60" y="478" class="note-em">a measure of the link</text>
<text x="60" y="506" class="note-em">instead of a count.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · numeric example</div>
      <h4>All profiles in one table</h4>
      <p>11 rows × 11 columns, the sum of all cells is 192 pairs</p><p class="stage-context">Both tables are computed on the running corpus with a ±2 window; cosines are rounded to two digits.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · numeric example</div>
      <h4>The matrix is symmetric</h4>
      <p>Cell (cat, the) equals cell (the, cat): the window looks both ways</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · numeric example</div>
      <h4>Half of the table is zeros</h4>
      <p>63 empty cells out of 121; with a real vocabulary the share of zeros is even higher</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · numeric example</div>
      <h4>The cosine matrix between rows</h4>
      <p>Every pair of words is compared by profile, and blocks show up</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · numeric example</div>
      <h4>What emerged on its own</h4>
      <p>Four pairs with a cosine above 0.9 form ready-made word classes</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · numeric example</div>
      <h4>Why raw counts are not enough</h4>
      <p>The row of the has no zeros at all: frequency looks like similarity</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">Raw counts are not enough: the most frequent words affect them the most, not the most informative ones.</p>

---

## Part 5. Co-occurrence and PPMI: separating the link from plain frequency

<p>In PPMI the context is usually the neighboring words in a window. With a ±2 window we take two words to the left of the center and two to the right. Then we count over the whole corpus how many times each pair <code>(word, context)</code> occurred together.</p>

<p>But a raw count is not enough. The word <code>the</code> is very frequent, so it will be a neighbor of almost everything. PMI compares the observed joint frequency with the one we would expect under independence. If a pair occurs more often than chance, PMI is positive.</p>

<p>
  Before computing PMI, here are two crude ways to deal with frequent words. We show them on another small corpus of four technical report titles, where the frequent word is <code>for</code>.
</p>

<div class="stage" id="stage-s10" tabindex="0"><div class="stage-figure"><svg aria-label="Stop words: remove or cap" class="sd" id="s10" role="img" style="max-width:501px;margin:0 auto" viewbox="8 138 464 224">
<style>#s10 { font-family: Helvetica, Arial, sans-serif; } #s10 text { fill: #111111; }</style>
<defs><marker id="s10-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs>
<g data-key="t0" data-only="1"><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>for</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>1</td><td>...</td><td>2</td></tr><tr><th>for</th><td>1</td><td>1</td><td>1</td><td>0</td><td>...</td><td>0</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>0</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
<g data-key="t1" data-only="1" style=""><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>...</td><td>2</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
<g data-key="t2" data-only="1" style=""><foreignobject height="200" width="440" x="20" y="150"><div class="sl" xmlns="http://www.w3.org/1999/xhtml"><table class="cm" style="font-size:12.5px"><tbody><tr><th></th><th>human</th><th>machine</th><th>system</th><th>for</th><th>...</th><th>user</th></tr><tr><th>human</th><td>0</td><td>1</td><td>0</td><td>x</td><td>...</td><td>0</td></tr><tr><th>machine</th><td>1</td><td>0</td><td>0</td><td>x</td><td>...</td><td>0</td></tr><tr><th>system</th><td>0</td><td>0</td><td>0</td><td>x</td><td>...</td><td>2</td></tr><tr><th>for</th><td>x</td><td>x</td><td>x</td><td>x</td><td>...</td><td>x</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>.</th><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td><td>.</td></tr><tr><th>user</th><td>0</td><td>0</td><td>2</td><td>x</td><td>...</td><td>0</td></tr></tbody></table></div></foreignobject></g>
</svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="t0 b1" data-on="t0 b1"><div class="step-kicker">Step 1 of 3</div><h4>Stop words inflate the counts</h4><div class="slide-points"><p><b>Some (fixable) problems</b></p><ul><li>Stop words (a, the, for and so on) are very frequent → their counts will be very large</li></ul></div><p>In the for column almost every word has a one. In a real corpus for, the and a will end up next to practically any word, and their columns will dominate the length and direction of every vector.</p></div>
<div class="step-panel" data-focus="t1 b2" data-on="b1 t1 b2"><div class="step-kicker">Step 2 of 3</div><h4>Fix 1: throw them out</h4><div class="slide-points"><ul><li>Fix 1: ignore very frequent words</li></ul></div><p>The row and column of for are gone from the table. This is the crudest way: along with the noise we lose the information that frequent words still carry.</p></div>
<div class="step-panel" data-focus="t2 b3" data-on="b1 b2 t2 b3"><div class="step-kicker">Step 3 of 3</div><h4>Fix 2: cap the counts</h4><div class="slide-points"><ul><li>Fix 2: use a threshold t (say, t = 100)</li></ul><div class="math-display" data-tex="X_{ij} = min(count(w_i, c_j), t),"></div><p>where <span class="math-inline" data-tex="w"></span> is a word and <span class="math-inline" data-tex="c"></span> is a context.</p></div><p>The row and column of for are back, but the values are replaced with x: every count is capped at the threshold <span class="math-inline" data-tex="t"></span>. The frequent word stays, it just stops drowning out the rest.</p></div>
</div>
</div>

<p>
  Both ways work, but they are crude: either a word is thrown out completely or the threshold <span class="math-inline" data-tex="t"></span> is set by hand. PMI is more precise: it compares each cell with the number of co-occurrences expected by chance.
</p>

<div class="notation-ledger"><div class="notation-card"><strong>PMI</strong><div class="eq">PMI(w,c) = log₂( P(w,c) / (P(w)·P(c)) )</div><p>A positive number means “together more often than expected by chance”.</p></div><div class="notation-card"><strong>PPMI</strong><div class="eq">PPMI(w,c) = max(0, PMI(w,c))</div><p>Negative values are set to zero: we care about the positive signal of a link.</p></div></div>

<p>Let’s plug in our numbers. The total number of pairs is <code>N = 192</code>, the row sums give <code>N(w)</code>, the column sums give <code>N(c)</code>. We estimate probabilities as shares: <code>P(w, c) = N(w, c) / N</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>a</th><th>ate</th><th>bone</th><th>cat</th><th>dog</th><th>fish</th><th>mat</th><th>on</th><th>sat</th><th>sofa</th><th>the</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0.000</td><td>0.678</td><td>1.093</td><td>0.508</td><td>0.830</td><td>0.093</td><td>0.093</td><td style="color:#b9b5ae">0.000</td><td>0.678</td><td>1.093</td><td style="color:#b9b5ae">0.000</td></tr><tr><th>ate</th><td>0.678</td><td style="color:#b9b5ae">0.000</td><td>2.000</td><td>0.415</td><td>0.415</td><td>2.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.678</td></tr><tr><th>bone</th><td>1.093</td><td>2.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.093</td></tr><tr><th>cat</th><td>0.508</td><td>0.415</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.415</td><td>0.415</td><td style="color:#b9b5ae">0.000</td><td style="background:#F0FAF0;font-weight:700">0.830</td></tr><tr><th>dog</th><td>0.830</td><td>0.415</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.415</td><td>0.415</td><td style="color:#b9b5ae">0.000</td><td>0.508</td></tr><tr><th>fish</th><td>0.093</td><td>2.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>1.093</td></tr><tr><th>mat</th><td>0.093</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="background:#F0FAF0;font-weight:700">2.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>1.093</td></tr><tr><th>on</th><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.415</td><td>0.415</td><td style="color:#b9b5ae">0.000</td><td style="background:#F0FAF0;font-weight:700">2.000</td><td style="color:#b9b5ae">0.000</td><td>1.000</td><td>2.000</td><td style="color:#b9b5ae">0.000</td></tr><tr><th>sat</th><td>0.678</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.415</td><td>0.415</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>1.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.678</td></tr><tr><th>sofa</th><td>1.093</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>2.000</td><td style="color:#b9b5ae">0.000</td><td style="color:#b9b5ae">0.000</td><td>0.093</td></tr><tr><th>the</th><td style="color:#b9b5ae">0.000</td><td>0.678</td><td>0.093</td><td style="background:#F0FAF0;font-weight:700">0.830</td><td>0.508</td><td>1.093</td><td>1.093</td><td style="color:#b9b5ae">0.000</td><td>0.678</td><td>0.093</td><td style="color:#b9b5ae">0.000</td></tr></tbody></table></div>

<p>After negative values are cut off, there are 67 zeros out of 121: the matrix has become sparser, but each remaining number now means “this pair occurs more often than chance” rather than just “this pair is frequent”.</p>

<div class="stage" id="stageC08" tabindex="0">
  <div class="stage-figure">
<svg id="ppmiViz" data-part="" viewBox="0 85 960 428" role="img" aria-label="Step-by-step visualization: co-occurrence counts and PPMI"><style>
#ppmiViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#ppmiViz .title { font-size:24px; font-weight:800; fill:#111111; }
#ppmiViz .subtitle { font-size:15px; fill:#5E5850; }
#ppmiViz .lead { fill:#5E5850; font-size:16px; }
#ppmiViz .body { fill:#111111; font-size:18px; }
#ppmiViz .note { fill:#5E5850; font-size:15px; }
#ppmiViz .head { fill:#111111; font-size:18px; }
#ppmiViz .item { fill:#111111; font-size:17px; }
#ppmiViz .formula { fill:#111111; font-size:18px; }
#ppmiViz .caption-red { fill:#C30B0A; font-size:16px; }
#ppmiViz .w { fill:#5E8F1A; }
#ppmiViz .c { fill:#8a857d; }
#ppmiViz .sent { font-family:'Courier New', Courier, monospace; font-size:18px; fill:#111;
text-anchor:middle; dominant-baseline:central; }
#ppmiViz .ctxbox  { fill:#e6e6e6; stroke:none; }
#ppmiViz .tgtbox  { fill:#CDE9A6; stroke:none; }
#ppmiViz .bracket { stroke:#8a857d; stroke-width:1.4; fill:none; }
#ppmiViz .winlbl  { fill:#5E5850; font-size:16px; text-anchor:middle; }
#ppmiViz .ctxlbl  { fill:#8a857d; font-size:16px; text-anchor:middle; }
#ppmiViz .thinarrow { stroke:#8a857d; stroke-width:1.1; fill:none; }
#ppmiViz .hl-bar { fill:#73B222; }
#ppmiViz .hl-bg  { fill:#F2F8E8; }
#ppmiViz .uline  { stroke:#111111; stroke-width:1; }
#ppmiViz .fbar   { stroke:#111111; stroke-width:1.2; }
#ppmiViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#ppmiViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#ppmiViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#ppmiViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="ppGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="196" class="lead">The general scheme left two open questions:</text>
<rect x="100" y="222" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="222" width="560" height="44" class="hl-bg"></rect>
<text x="128" y="250" class="body">1.&nbsp;&nbsp;What counts as a <tspan class="c" font-weight="700">context</tspan>?</text>
<rect x="100" y="296" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="296" width="560" height="44" class="hl-bg"></rect>
<text x="128" y="324" class="body">2.&nbsp;&nbsp;How do we score each matrix cell?</text>
<text x="90" y="404" class="lead" font-size="17">The next steps give one concrete recipe.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl">Window L=2 around <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">contexts of the word <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Context</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">neighboring words</text>
<text x="94" y="409" class="item">in a window of size L</text><text x="440" y="378" class="note">For <tspan class="w" font-weight="700">cat</tspan> the window L=2 gives four</text>
<text x="440" y="402" class="note">context words: cute, grey, playing, in.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl">Window L=2 around <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">contexts of the word <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Context</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">neighboring words</text>
<text x="94" y="409" class="item">in a window of size L</text>
<text x="440" y="330" class="head">Matrix cell</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><circle cx="450" cy="378" r="2.5" fill="#111"></circle>
<text x="464" y="383" class="formula">N(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = number of times</text>
<text x="464" y="410" class="note"><tspan class="w" font-weight="700">word w</tspan> occurs next to <tspan class="c" font-weight="700">context c</tspan></text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl">Window L=2 around <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">contexts of the word <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Context</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">neighboring words</text>
<text x="94" y="409" class="item">in a window of size L</text>
<text x="440" y="330" class="head">Matrix cell</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="440" y="378" class="note">A word like <tspan font-family="'Courier New',monospace">the</tspan> occurs next to</text>
<text x="440" y="401" class="note">almost everything, so it collects huge</text>
<text x="440" y="424" class="note">counts that say nothing about meaning.</text>
<text x="440" y="458" class="caption-red">We need to compare with the frequency</text>
<text x="440" y="480" class="caption-red">expected by chance, not just count.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl">Window L=2 around <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">contexts of the word <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Context</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">neighboring words</text>
<text x="94" y="409" class="item">in a window of size L</text>
<text x="440" y="330" class="head">Matrix cell</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="450" y="380" class="formula">PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = log</text>
<text x="650" y="364" class="formula" text-anchor="middle">P(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>)</text>
<line x1="600" y1="378" x2="700" y2="378" class="fbar"></line>
<text x="650" y="398" class="formula" text-anchor="middle">P(<tspan class="w">w</tspan>) · P(<tspan class="c">c</tspan>)</text>
<text x="440" y="456" class="caption-red">PMI shows how far a pair exceeds chance.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<text x="118" y="165" class="sent">…</text>
<text x="150" y="165" class="sent">I</text>
<text x="188" y="165" class="sent">saw</text>
<text x="224" y="165" class="sent">a</text>
<rect x="246" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="269" y="165" class="sent">cute</text>
<rect x="296" y="149" width="46" height="32" rx="3" class="ctxbox"></rect>
<text x="319" y="165" class="sent">grey</text>
<rect x="346" y="149" width="44" height="32" rx="3" class="tgtbox"></rect>
<text x="368" y="165" class="sent">cat</text>
<rect x="394" y="149" width="66" height="32" rx="3" class="ctxbox"></rect>
<text x="427" y="165" class="sent">playing</text>
<rect x="464" y="149" width="32" height="32" rx="3" class="ctxbox"></rect>
<text x="480" y="165" class="sent">in</text>
<text x="524" y="165" class="sent">the</text>
<text x="578" y="165" class="sent">garden</text>
<text x="628" y="165" class="sent">…</text>
<path d="M246,138 L246,132 L496,132 L496,138" class="bracket"></path>
<path d="M371,132 L371,126" class="bracket"></path>
<text x="371" y="115" class="winlbl">Window L=2 around <tspan class="w">cat</tspan></text>
<line x1="269" y1="184" x2="366" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="319" y1="184" x2="368" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="427" y1="184" x2="372" y2="221" class="thinarrow" marker-end="url(#ppGray)"></line>
<line x1="480" y1="184" x2="374" y2="219" class="thinarrow" marker-end="url(#ppGray)"></line>
<text x="371" y="244" class="ctxlbl">contexts of the word <tspan class="w">cat</tspan></text><line x1="60" y1="286" x2="900" y2="286" stroke="#D8D5D0" stroke-width="1.4"></line>
<text x="70" y="330" class="head">Context</text>
<line x1="70" y1="338" x2="146" y2="338" class="uline"></line>
<circle cx="80" cy="378" r="2.5" fill="#111"></circle>
<text x="94" y="383" class="item">neighboring words</text>
<text x="94" y="409" class="item">in a window of size L</text>
<text x="440" y="330" class="head">Matrix cell</text>
<line x1="440" y1="338" x2="592" y2="338" class="uline"></line><text x="450" y="372" class="formula">PPMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = max ( 0,&nbsp;PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) )</text>
<text x="450" y="422" class="formula">PMI(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) = log</text>
<text x="700" y="406" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">c</tspan>) · |(<tspan class="w">w</tspan>,<tspan class="c">c</tspan>)|</text>
<line x1="618" y1="420" x2="782" y2="420" class="fbar"></line>
<text x="700" y="440" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>) · N(<tspan class="c">c</tspan>)</text>
<text x="440" y="472" class="note">Negative PMI is treated as uninformative:</text>
<text x="440" y="494" class="note">PPMI cuts it off at 0.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>Two decisions to make</h4>
      <p>The general scheme left two questions, and now we answer them</p><p class="stage-context">All PMI values, cosines and singular values are computed on the running corpus; N = 192 pairs.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Context = a window of neighboring words</h4>
      <p>The context of a word: its neighbors inside a window of size L</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>The simplest score: the number of co-occurrences</h4>
      <p>A cell counts how many times the word occurred next to the context</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Why simple counts mislead</h4>
      <p>Frequent words occur with almost everything and carry little useful signal</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>PMI: a link stronger than chance</h4>
      <p>How much more often do w and c occur together than expected by chance?</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>PPMI: keeping only the positive signal</h4>
      <p>Compute PMI from the counts and set negative values to zero</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">PPMI cuts off negative values: we need the signal “together more often than chance”, not “together less often than chance”.</p>

<div class="stage" id="stageC09" tabindex="0">
  <div class="stage-figure">
<svg id="pmiNumViz" data-part="" viewBox="0 124 960 407" role="img" aria-label="Step-by-step numeric example: computing PMI and PPMI"><style>
#pmiNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#pmiNumViz .note { fill:#5E5850; font-size:15px; }
#pmiNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#pmiNumViz .caption-red { fill:#C30B0A; font-size:15px; }
#pmiNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#pmiNumViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#pmiNumViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#pmiNumViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#pmiNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#pmiNumViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#pmiNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#pmiNumViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#pmiNumViz .rowline { stroke:#ECE9E0; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="250" rx="12" class="box"></rect>
<text x="86" y="182" class="lbl-b">The pair mat–on</text><text x="86" y="222" class="mono" style="font-size:15px">N(mat, on) = 3, side by side</text><text x="86" y="254" class="mono" style="font-size:15px">N(mat) = 6, all neighbors of mat</text><text x="86" y="286" class="mono" style="font-size:15px">N(on) = 24, all neighbors of on</text><text x="86" y="318" class="mono" style="font-size:15px">N = 192, all pairs in the corpus</text><rect x="500" y="140" width="400" height="250" rx="12" class="box"></rect>
<text x="526" y="182" class="lbl-b">The pair cat–the</text><text x="526" y="222" class="mono" style="font-size:15px">N(cat, the) = 5, side by side</text><text x="526" y="254" class="mono" style="font-size:15px">N(cat) = 18</text><text x="526" y="286" class="mono" style="font-size:15px">N(the) = 30</text><text x="526" y="318" class="mono" style="font-size:15px">N = 192</text><text x="60" y="440" class="note">N(w) and N(c) are the row and column sums of the matrix from part 4.</text>
<text x="60" y="472" class="note-em">By raw counts the pair cat–the looks stronger: 5 co-occurrences against 3.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="210" rx="12" class="box-grn"></rect>
<text x="86" y="182" class="lbl-b">mat–on</text><text x="86" y="222" class="mono" style="font-size:15px">6 · 24 / 192 = 0.75</text><text x="86" y="254" class="mono" style="font-size:15px">actual: 3</text><text x="86" y="286" class="mono" style="font-size:15px">that is 4.0000 times more</text><rect x="500" y="140" width="400" height="210" rx="12" class="box-yel"></rect>
<text x="526" y="182" class="lbl-b">cat–the</text><text x="526" y="222" class="mono" style="font-size:15px">18 · 30 / 192 = 2.8125</text><text x="526" y="254" class="mono" style="font-size:15px">actual: 5</text><text x="526" y="286" class="mono" style="font-size:15px">that is 1.7778 times more</text><text x="60" y="410" class="note">The more frequent the words, the larger the expectation: for the it is almost three times that of on.</text>
<text x="60" y="442" class="note">So five co-occurrences with a frequent word are nearly expected, three with a rare one are not.</text>
<text x="60" y="490" class="note-em">The ratio “actual / expected” is what we want to measure.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><rect x="60" y="140" width="840" height="120" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">PMI(w, c) = log₂ [ N(w, c) · N / (N(w) · N(c)) ]</text>
<text x="88" y="228" class="note">inside the logarithm is that same ratio of actual to expected</text><rect x="60" y="290" width="400" height="170" rx="12" class="box-grn"></rect>
<text x="86" y="332" class="lbl-b">mat–on</text><text x="86" y="372" class="mono" style="font-size:15px">log₂ 4.0000 = 2.0000</text><text x="86" y="404" class="mono" style="font-size:15px">the link is four times chance</text><rect x="500" y="290" width="400" height="170" rx="12" class="box-yel"></rect>
<text x="526" y="332" class="lbl-b">cat–the</text><text x="526" y="372" class="mono" style="font-size:15px">log₂ 1.7778 = 0.8301</text><text x="526" y="404" class="mono" style="font-size:15px">weak link despite more counts</text><text x="60" y="510" class="note-em">Three co-occurrences turned out twice as informative as five: a count alone is not enough.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="210" rx="12" class="box-red"></rect>
<text x="86" y="182" class="lbl-b">the–on</text><text x="86" y="222" class="mono" style="font-size:15px">30 · 24 / 192 = 3.75 expected</text><text x="86" y="254" class="mono" style="font-size:15px">actual: 3</text><text x="86" y="286" class="mono" style="font-size:15px">log₂ 0.8000 = −0.3219</text><rect x="500" y="140" width="400" height="210" rx="12" class="box"></rect>
<text x="526" y="182" class="lbl-b">What the minus means</text><text x="526" y="222" class="note" style="font-size:15px">the words stand together</text><text x="526" y="254" class="note" style="font-size:15px">less often than chance,</text><text x="526" y="286" class="note" style="font-size:15px">but for rare pairs this is noise</text><rect x="60" y="390" width="840" height="120" rx="12" class="box-grn"></rect>
<text x="88" y="436" class="lbl-b">PPMI(w, c) = max(0, PMI(w, c))</text>
<text x="88" y="478" class="note">Negative values are set to zero: to claim “these words avoid each other” with confidence,</text>
<text x="88" y="504" class="note">you need a corpus orders of magnitude larger than ours.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">PAIR</text><text x="330" y="160" class="hdr">COUNT</text><text x="500" y="160" class="hdr">PMI</text><text x="660" y="160" class="hdr">PPMI</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">mat–on</text>
<text x="330" y="212" class="val" text-anchor="start">3</text>
<text x="500" y="212" class="val" text-anchor="start">2.0000</text>
<text x="660" y="212" class="val" text-anchor="start">2.0000</text>
<line x1="90" y1="230" x2="900" y2="230" class="rowline"></line><text x="90" y="262" class="val" text-anchor="start">ate–fish</text>
<text x="330" y="262" class="val" text-anchor="start">3</text>
<text x="500" y="262" class="val" text-anchor="start">2.0000</text>
<text x="660" y="262" class="val" text-anchor="start">2.0000</text>
<line x1="90" y1="280" x2="900" y2="280" class="rowline"></line><text x="90" y="312" class="val" text-anchor="start">a–bone</text>
<text x="330" y="312" class="val" text-anchor="start">2</text>
<text x="500" y="312" class="val" text-anchor="start">1.0931</text>
<text x="660" y="312" class="val" text-anchor="start">1.0931</text>
<line x1="90" y1="330" x2="900" y2="330" class="rowline"></line><text x="90" y="362" class="val" text-anchor="start">cat–the</text>
<text x="330" y="362" class="val" text-anchor="start">5</text>
<text x="500" y="362" class="val" text-anchor="start">0.8301</text>
<text x="660" y="362" class="val" text-anchor="start">0.8301</text>
<line x1="90" y1="380" x2="900" y2="380" class="rowline"></line><text x="90" y="412" class="val" text-anchor="start">the–on</text>
<text x="330" y="412" class="val" text-anchor="start">3</text>
<text x="500" y="412" class="val" text-anchor="start" fill="#C30B0A">−0.3219</text>
<text x="660" y="412" class="val" text-anchor="start" fill="#C30B0A">0.0000</text>
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="472" class="note">The matrix now has 67 zeros out of 121 instead of 63: the cutoff zeroed four cells.</text>
<text x="90" y="504" class="note-em">Look at the first two rows: three co-occurrences gave the maximum of the whole matrix.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">PAIR</text><text x="380" y="160" class="hdr">BY COUNTS</text><text x="620" y="160" class="hdr">BY PPMI</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">cat–dog</text>
<text x="380" y="212" class="val" text-anchor="start">0.9853</text>
<text x="620" y="212" class="val" text-anchor="start" fill="#4d7a14">0.9292</text>
<line x1="90" y1="230" x2="900" y2="230" class="rowline"></line><text x="90" y="262" class="val" text-anchor="start">mat–sofa</text>
<text x="380" y="262" class="val" text-anchor="start">0.9286</text>
<text x="620" y="262" class="val" text-anchor="start" fill="#4d7a14">0.8078</text>
<line x1="90" y1="280" x2="900" y2="280" class="rowline"></line><text x="90" y="312" class="val" text-anchor="start">fish–bone</text>
<text x="380" y="312" class="val" text-anchor="start">0.9286</text>
<text x="620" y="312" class="val" text-anchor="start" fill="#4d7a14">0.8078</text>
<line x1="90" y1="330" x2="900" y2="330" class="rowline"></line><text x="90" y="362" class="val" text-anchor="start">cat–the</text>
<text x="380" y="362" class="val" text-anchor="start">0.4750</text>
<text x="620" y="362" class="val" text-anchor="start" fill="#4d7a14">0.2250</text>
<line x1="90" y1="380" x2="900" y2="380" class="rowline"></line><text x="90" y="412" class="val" text-anchor="start">the–a</text>
<text x="380" y="412" class="val" text-anchor="start">0.9773</text>
<text x="620" y="412" class="val" text-anchor="start" fill="#C30B0A">0.5078</text>
<line x1="90" y1="430" x2="900" y2="430" class="rowline"></line><text x="90" y="480" class="caption-red">The last row shows the price of the method: the articles dropped too.</text>
<text x="90" y="512" class="note">PMI is biased toward rare pairs, and on a small corpus this is most noticeable.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · numeric example</div>
      <h4>What we take from the matrix</h4>
      <p>Three numbers per word pair plus the grand total N = 192</p><p class="stage-context">All counts come from the co-occurrence matrix of the running corpus; N = 192 pairs.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · numeric example</div>
      <h4>How many co-occurrences chance would give</h4>
      <p>N(w) · N(c) / N: the estimate for the case when the words are independent</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · numeric example</div>
      <h4>The logarithm of the ratio is called PMI</h4>
      <p>The logarithm makes “twice as often” and “half as often” symmetric</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · numeric example</div>
      <h4>Negative values</h4>
      <p>The pair the–on occurs less often than expected</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · numeric example</div>
      <h4>What happened to the matrix</h4>
      <p>There are more zeros, but each remaining number now means a link</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · numeric example</div>
      <h4>How the cosines changed</h4>
      <p>The cosine of similar words stayed high, while for cat–the it halved</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">PPMI cuts off negative values: we need the signal “together more often than chance”, not “together less often than chance”.</p>

### Compression: from 11 columns to 3 directions

<p>
  Let’s start with an analogy. Imagine that a color is encoded with eight bits and we may keep only four. Which ones should we keep?
</p>

<div class="stage" id="stage-s17" tabindex="0"><div class="stage-figure"><svg aria-label="Color analogy: 8 bits → 4 bits" class="sd" id="s17" role="img" style="max-width:540px;margin:0 auto" viewbox="30 8 500 480"><style>#s17 { font-family: Helvetica, Arial, sans-serif; } #s17 text { fill: #111111; }</style><defs><marker id="s17-a" markerheight="7" markerwidth="7" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"></path></marker></defs><rect fill="#CFEBBF" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="42"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="124">very light</text><rect fill="#9FD87F" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="146"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="228">light</text><rect fill="#4E9A33" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="250"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="332">dark</text><rect fill="#24561A" height="62" rx="12" stroke="#8A857C" stroke-width="1.5" width="62" x="54" y="354"></rect><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="85" y="436">very dark</text><text fill="#6B665E" font-size="12.5" font-weight="400" text-anchor="middle" x="238" y="26">shade</text><text fill="#4E7F12" font-size="12.5" font-weight="700" text-anchor="middle" x="432" y="26">color</text><g data-key="full" data-only="1"><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="76">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="50"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="76">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="180">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="154"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="180">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="284">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="258"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="284">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="150" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="169" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="194" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="213" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="238" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="257" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="282" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="301" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="344" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="363" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="388" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="407" y="388">0</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="432" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="451" y="388">1</text><rect fill="#FFFFFF" height="38" rx="9" stroke="#DDD8CC" stroke-width="1.3" width="38" x="476" y="362"></rect><text fill="#2A2926" font-size="16" font-weight="600" text-anchor="middle" x="495" y="388">1</text><text fill="#6B665E" font-size="12.5" font-style="italic" font-weight="400" text-anchor="middle" x="292" y="466">eight bits: the codes of the four greens differ</text></g><g data-key="fad" data-only="1"><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="76">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="50"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="76">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="76">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="50"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="76">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="180">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="180">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="180">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="154"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="180">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="180">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="180">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="180">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="154"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="180">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="284">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="284">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="284">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="258"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="284">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="284">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="284">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="284">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="258"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="284">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="150" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="169" y="388">1</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="194" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="213" y="388">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="238" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="257" y="388">0</text><rect fill="#F4F2ED" height="38" rx="9" stroke="#E6E2D8" stroke-width="1.2" width="38" x="282" y="362"></rect><text fill="#C5C0B5" font-size="16" font-weight="400" text-anchor="middle" x="301" y="388">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="344" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="363" y="388">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="388" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="407" y="388">0</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="432" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="451" y="388">1</text><rect fill="#EDF6E3" height="38" rx="9" stroke="#73B222" stroke-width="1.8" width="38" x="476" y="362"></rect><text fill="#4E7F12" font-size="16" font-weight="700" text-anchor="middle" x="495" y="388">1</text><rect fill="#EDF6E3" height="20.150000000000002" rx="10.14" stroke="none" stroke-width="0" width="332.0" x="126.0" y="453.65"></rect><text fill="#4E7F12" font-size="13" font-weight="600" text-anchor="middle" x="292" y="466.65">4 bits left: all have 1011, “green”</text></g></svg></div><div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div><div class="stage-notes">
<div class="step-panel" data-focus="full b1" data-on="full b1 b2 b3"><div class="step-kicker">Step 1 of 2</div><h4>Eight bits per color</h4><div class="slide-points"><ul><li>For the analogy, let colors be encoded with 8 bits</li></ul></div><p>The code of each color has two halves: the left 4 bits give the shade (very light … very dark), the right 4 bits give the color itself, green.</p><div class="slide-points"><ul><li>The representations of very light, light, dark and very dark green will look different</li></ul></div><p>If we compare the full eight-bit codes, the four greens differ from each other in two bits out of eight, just as a light green and a light red with a similar tail would, for example.</p><div class="slide-points"><ul><li>What if we need to compress them to 4 bits? (the counterpart of compressing <span class="math-inline" data-tex="m \times m"></span> values into <span class="math-inline" data-tex="m + m + 1"></span> values)</li></ul></div><p>The question carries over to SVD: our budget of numbers is smaller than the original, and we have to decide what to keep.</p></div>
<div class="step-panel" data-focus="fad b4" data-on="b1 b2 b3 fad b4 b5"><div class="step-kicker">Step 2 of 2</div><h4>Keep what matters, and the similarity shows</h4><div class="slide-points"><ul><li>Keep the 4 most important bits, and the (slightly) hidden similarity of the colors becomes obvious</li></ul></div><p>The left halves went dark: the shade was judged less important. All four codes became the same: 1011, “green”. The similarity that was spread over eight bits is now visible at once.</p><div class="slide-points"><ul><li>SVD guarantees something similar (keeping the most important information and revealing the latent similarity of words)</li></ul></div><p>The difference from the analogy: SVD does not pick existing bits, it builds new axes. These are linear combinations of the original columns, ordered by importance.</p></div>
</div>
</div>

<p>We decompose the PPMI matrix with a truncated SVD: <code>PPMI ≈ U<sub>d</sub> · Σ<sub>d</sub> · V<sub>d</sub>ᵀ</code>, and as the word vector we take a row of <code>U<sub>d</sub> · Σ<sub>d</sub></code> with the shape <code>1 × d</code>. Let’s go through it step by step: the shapes of all three factors, the singular values, and what happens to individual cells in the reconstruction.</p>

<div class="stage" id="stageC10" tabindex="0">
  <div class="stage-figure">
<svg id="svdViz" data-part="" viewBox="0 117 960 465" role="img" aria-label="Step-by-step visualization: the truncated decomposition of the PPMI matrix"><style>
#svdViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#svdViz .title { font-size:24px; font-weight:800; fill:#111111; }
#svdViz .subtitle { font-size:15px; fill:#5E5850; }
#svdViz .note { fill:#5E5850; font-size:15px; }
#svdViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#svdViz .caption-red { fill:#C30B0A; font-size:15px; }
#svdViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#svdViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#svdViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#svdViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#svdViz .cellv { font-family:'Courier New', Courier, monospace; font-size:11px; fill:#111111; text-anchor:middle; }
#svdViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#svdViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#svdViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#svdViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#svdViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#svdViz .blk { fill:#F0F6FC; stroke:#3576C0; stroke-width:1.5; }
#svdViz .blk-off { fill:#FAFAFA; stroke:#D8D4CD; stroke-width:1.2; }
#svdViz .keep { fill:#D6EEB4; stroke:#5A8C1C; stroke-width:1.6; }
#svdViz .drop { fill:#F6DEDE; stroke:#C30B0A; stroke-width:1.2; }
#svdViz .cellbox { stroke:#ffffff; stroke-width:1.1; }
#svdViz .bar { fill:#A9CDEE; stroke:#3576C0; stroke-width:1.2; }
#svdViz .bar-keep { fill:#D6EEB4; stroke:#5A8C1C; stroke-width:1.4; }
#svdViz .bar-zero { fill:#F2F1EE; stroke:#D8D4CD; stroke-width:1.2; }
#svdViz .rowline { stroke:#ECE9E0; stroke-width:1; }
#svdViz .axis { stroke:#5E5850; stroke-width:1.6; }
#svdViz .op { font-size:22px; font-weight:800; fill:#5E5850; text-anchor:middle; }
#svdViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#svdViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#svdViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#svdViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><g data-key="s0" data-only="1">
<g id="scene"><text x="380" y="142" class="tick">a</text><text x="420" y="142" class="tick">ate</text><text x="460" y="142" class="tick">bon</text><text x="500" y="142" class="tick">cat</text><text x="540" y="142" class="tick">dog</text><text x="580" y="142" class="tick">fis</text><text x="620" y="142" class="tick">mat</text><text x="660" y="142" class="tick">on</text><text x="700" y="142" class="tick">sat</text><text x="740" y="142" class="tick">sof</text><text x="780" y="142" class="tick">the</text><text x="352" y="171" class="tick" text-anchor="end">a</text><rect x="360" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="171" class="cellv" fill="#c9c5be">·</text><rect x="400" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="420" y="171" class="cellv">0.68</text><rect x="440" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="460" y="171" class="cellv">1.09</text><rect x="480" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="500" y="171" class="cellv">0.51</text><rect x="520" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="540" y="171" class="cellv">0.83</text><rect x="560" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="580" y="171" class="cellv">0.09</text><rect x="600" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="620" y="171" class="cellv">0.09</text><rect x="640" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="171" class="cellv" fill="#c9c5be">·</text><rect x="680" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="700" y="171" class="cellv">0.68</text><rect x="720" y="150" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="740" y="171" class="cellv">1.09</text><rect x="760" y="150" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="171" class="cellv" fill="#c9c5be">·</text><text x="352" y="205" class="tick" text-anchor="end">ate</text><rect x="360" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="380" y="205" class="cellv">0.68</text><rect x="400" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="205" class="cellv" fill="#c9c5be">·</text><rect x="440" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="460" y="205" class="cellv">2.00</text><rect x="480" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="205" class="cellv">0.41</text><rect x="520" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="205" class="cellv">0.41</text><rect x="560" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="580" y="205" class="cellv">2.00</text><rect x="600" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="205" class="cellv" fill="#c9c5be">·</text><rect x="640" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="205" class="cellv" fill="#c9c5be">·</text><rect x="680" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="205" class="cellv" fill="#c9c5be">·</text><rect x="720" y="184" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="205" class="cellv" fill="#c9c5be">·</text><rect x="760" y="184" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="780" y="205" class="cellv">0.68</text><text x="352" y="239" class="tick" text-anchor="end">bone</text><rect x="360" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="380" y="239" class="cellv">1.09</text><rect x="400" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="420" y="239" class="cellv">2.00</text><rect x="440" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="239" class="cellv" fill="#c9c5be">·</text><rect x="480" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="239" class="cellv" fill="#c9c5be">·</text><rect x="520" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="239" class="cellv" fill="#c9c5be">·</text><rect x="560" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="239" class="cellv" fill="#c9c5be">·</text><rect x="600" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="239" class="cellv" fill="#c9c5be">·</text><rect x="640" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="239" class="cellv" fill="#c9c5be">·</text><rect x="680" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="239" class="cellv" fill="#c9c5be">·</text><rect x="720" y="218" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="239" class="cellv" fill="#c9c5be">·</text><rect x="760" y="218" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="780" y="239" class="cellv">0.09</text><text x="352" y="273" class="tick" text-anchor="end">cat</text><rect x="360" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="380" y="273" class="cellv">0.51</text><rect x="400" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="420" y="273" class="cellv">0.41</text><rect x="440" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="273" class="cellv" fill="#c9c5be">·</text><rect x="480" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="273" class="cellv" fill="#c9c5be">·</text><rect x="520" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="273" class="cellv" fill="#c9c5be">·</text><rect x="560" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="273" class="cellv" fill="#c9c5be">·</text><rect x="600" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="273" class="cellv" fill="#c9c5be">·</text><rect x="640" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="660" y="273" class="cellv">0.41</text><rect x="680" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="700" y="273" class="cellv">0.41</text><rect x="720" y="252" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="273" class="cellv" fill="#c9c5be">·</text><rect x="760" y="252" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="780" y="273" class="cellv">0.83</text><text x="352" y="307" class="tick" text-anchor="end">dog</text><rect x="360" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="380" y="307" class="cellv">0.83</text><rect x="400" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="420" y="307" class="cellv">0.41</text><rect x="440" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="307" class="cellv" fill="#c9c5be">·</text><rect x="480" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="307" class="cellv" fill="#c9c5be">·</text><rect x="520" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="307" class="cellv" fill="#c9c5be">·</text><rect x="560" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="307" class="cellv" fill="#c9c5be">·</text><rect x="600" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="307" class="cellv" fill="#c9c5be">·</text><rect x="640" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="660" y="307" class="cellv">0.41</text><rect x="680" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="700" y="307" class="cellv">0.41</text><rect x="720" y="286" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="307" class="cellv" fill="#c9c5be">·</text><rect x="760" y="286" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="780" y="307" class="cellv">0.51</text><text x="352" y="341" class="tick" text-anchor="end">fish</text><rect x="360" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="380" y="341" class="cellv">0.09</text><rect x="400" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="420" y="341" class="cellv">2.00</text><rect x="440" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="341" class="cellv" fill="#c9c5be">·</text><rect x="480" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="341" class="cellv" fill="#c9c5be">·</text><rect x="520" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="341" class="cellv" fill="#c9c5be">·</text><rect x="560" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="341" class="cellv" fill="#c9c5be">·</text><rect x="600" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="341" class="cellv" fill="#c9c5be">·</text><rect x="640" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="341" class="cellv" fill="#c9c5be">·</text><rect x="680" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="341" class="cellv" fill="#c9c5be">·</text><rect x="720" y="320" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="341" class="cellv" fill="#c9c5be">·</text><rect x="760" y="320" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="780" y="341" class="cellv">1.09</text><text x="352" y="375" class="tick" text-anchor="end">mat</text><rect x="360" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="380" y="375" class="cellv">0.09</text><rect x="400" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="375" class="cellv" fill="#c9c5be">·</text><rect x="440" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="375" class="cellv" fill="#c9c5be">·</text><rect x="480" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="375" class="cellv" fill="#c9c5be">·</text><rect x="520" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="375" class="cellv" fill="#c9c5be">·</text><rect x="560" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="375" class="cellv" fill="#c9c5be">·</text><rect x="600" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="375" class="cellv" fill="#c9c5be">·</text><rect x="640" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="660" y="375" class="cellv">2.00</text><rect x="680" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="375" class="cellv" fill="#c9c5be">·</text><rect x="720" y="354" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="375" class="cellv" fill="#c9c5be">·</text><rect x="760" y="354" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="780" y="375" class="cellv">1.09</text><text x="352" y="409" class="tick" text-anchor="end">on</text><rect x="360" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="409" class="cellv" fill="#c9c5be">·</text><rect x="400" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="409" class="cellv" fill="#c9c5be">·</text><rect x="440" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="409" class="cellv" fill="#c9c5be">·</text><rect x="480" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="409" class="cellv">0.41</text><rect x="520" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="409" class="cellv">0.41</text><rect x="560" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="409" class="cellv" fill="#c9c5be">·</text><rect x="600" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="620" y="409" class="cellv">2.00</text><rect x="640" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="409" class="cellv" fill="#c9c5be">·</text><rect x="680" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.53)"></rect><text x="700" y="409" class="cellv">1.00</text><rect x="720" y="388" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="740" y="409" class="cellv">2.00</text><rect x="760" y="388" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="409" class="cellv" fill="#c9c5be">·</text><text x="352" y="443" class="tick" text-anchor="end">sat</text><rect x="360" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="380" y="443" class="cellv">0.68</text><rect x="400" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="443" class="cellv" fill="#c9c5be">·</text><rect x="440" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="443" class="cellv" fill="#c9c5be">·</text><rect x="480" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="500" y="443" class="cellv">0.41</text><rect x="520" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.31)"></rect><text x="540" y="443" class="cellv">0.41</text><rect x="560" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="443" class="cellv" fill="#c9c5be">·</text><rect x="600" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="443" class="cellv" fill="#c9c5be">·</text><rect x="640" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.53)"></rect><text x="660" y="443" class="cellv">1.00</text><rect x="680" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="443" class="cellv" fill="#c9c5be">·</text><rect x="720" y="422" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="443" class="cellv" fill="#c9c5be">·</text><rect x="760" y="422" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="780" y="443" class="cellv">0.68</text><text x="352" y="477" class="tick" text-anchor="end">sofa</text><rect x="360" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="380" y="477" class="cellv">1.09</text><rect x="400" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="420" y="477" class="cellv" fill="#c9c5be">·</text><rect x="440" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="460" y="477" class="cellv" fill="#c9c5be">·</text><rect x="480" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="500" y="477" class="cellv" fill="#c9c5be">·</text><rect x="520" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="540" y="477" class="cellv" fill="#c9c5be">·</text><rect x="560" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="580" y="477" class="cellv" fill="#c9c5be">·</text><rect x="600" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="620" y="477" class="cellv" fill="#c9c5be">·</text><rect x="640" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.90)"></rect><text x="660" y="477" class="cellv">2.00</text><rect x="680" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="700" y="477" class="cellv" fill="#c9c5be">·</text><rect x="720" y="456" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="740" y="477" class="cellv" fill="#c9c5be">·</text><rect x="760" y="456" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="780" y="477" class="cellv">0.09</text><text x="352" y="511" class="tick" text-anchor="end">the</text><rect x="360" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="380" y="511" class="cellv" fill="#c9c5be">·</text><rect x="400" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="420" y="511" class="cellv">0.68</text><rect x="440" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="460" y="511" class="cellv">0.09</text><rect x="480" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.46)"></rect><text x="500" y="511" class="cellv">0.83</text><rect x="520" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.34)"></rect><text x="540" y="511" class="cellv">0.51</text><rect x="560" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="580" y="511" class="cellv">1.09</text><rect x="600" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.56)"></rect><text x="620" y="511" class="cellv">1.09</text><rect x="640" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="660" y="511" class="cellv" fill="#c9c5be">·</text><rect x="680" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.40)"></rect><text x="700" y="511" class="cellv">0.68</text><rect x="720" y="490" width="40" height="34" class="cellbox" fill="rgba(115,178,34,0.18)"></rect><text x="740" y="511" class="cellv">0.09</text><rect x="760" y="490" width="40" height="34" class="cellbox" fill="#F4F3F0"></rect><text x="780" y="511" class="cellv" fill="#c9c5be">·</text><text x="60" y="170" class="lbl-b">Row: word,</text>
<text x="60" y="196" class="lbl-b">column: context</text>
<text x="60" y="240" class="note">Cell intensity:</text>
<text x="60" y="266" class="note">the PPMI value, from 0 (gray)</text>
<text x="60" y="292" class="note">to 2.00 (dark green).</text>
<text x="60" y="336" class="note">Dot: zero, the pair</text>
<text x="60" y="362" class="note">occurs no more often</text>
<text x="60" y="388" class="note">than by chance.</text>
<text x="60" y="432" class="note-em">Each word is described</text>
<text x="60" y="458" class="note-em">by eleven numbers, and more</text>
<text x="60" y="484" class="note-em">than half of the table is</text>
<text x="60" y="510" class="note-em">zeros. We will compress it.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="70" y="200" width="150" height="150" rx="6" class="blk"></rect><text x="145" y="281" class="lbl-b" text-anchor="middle">PPMI</text><text x="145" y="376" class="val">11 × 11</text><rect x="300" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="375" y="281" class="lbl-b" text-anchor="middle">U</text><text x="375" y="376" class="val">11 × 11</text><rect x="500" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="575" y="281" class="lbl-b" text-anchor="middle">Σ</text><text x="575" y="376" class="val">11 × 11</text><rect x="700" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="775" y="281" class="lbl-b" text-anchor="middle">Vᵀ</text><text x="775" y="376" class="val">11 × 11</text><text x="260" y="282" class="op">=</text><text x="475" y="282" class="op">·</text><text x="675" y="282" class="op">·</text><text x="70" y="150" class="note">U: new directions for rows, Vᵀ: for columns, Σ: the diagonal of importance.</text>
<rect x="70" y="410" width="380" height="150" rx="12" class="box"></rect>
<text x="96" y="450" class="lbl-b">Nothing gained yet</text>
<text x="96" y="486" class="note">Three 11 × 11 matrices instead of one:</text>
<text x="96" y="514" class="note">363 numbers against 121.</text>
<text x="96" y="542" class="note">It will pay off at step 4.</text>
<rect x="480" y="410" width="420" height="150" rx="12" class="box-yel"></rect>
<text x="506" y="450" class="lbl-b">Our matrix is symmetric</text>
<text x="506" y="486" class="note">Word and context share one vocabulary,</text>
<text x="506" y="514" class="note">so V equals U up to sign:</text>
<text x="506" y="542" class="note">looking at U is enough.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="70" y1="480" x2="900" y2="480" class="axis"></line><rect x="78" y="280" width="60" height="200" rx="4" class="bar"></rect><text x="108" y="270" class="tick">4.190</text><text x="108" y="500" class="tick">1</text><text x="108" y="522" class="tick" fill="#8a857d">33.02</text><rect x="152" y="311.3435329498532" width="60" height="168.65646705014677" rx="4" class="bar"></rect><text x="182" y="301.3435329498532" class="tick">3.533</text><text x="182" y="500" class="tick">2</text><text x="182" y="522" class="tick" fill="#8a857d">56.50</text><rect x="226" y="339.4171420388095" width="60" height="140.5828579611905" rx="4" class="bar"></rect><text x="256" y="329.4171420388095" class="tick">2.945</text><text x="256" y="500" class="tick">3</text><text x="256" y="522" class="tick" fill="#8a857d">72.81</text><rect x="300" y="342.5104422751033" width="60" height="137.48955772489674" rx="4" class="bar"></rect><text x="330" y="332.5104422751033" class="tick">2.880</text><text x="330" y="500" class="tick">4</text><text x="330" y="522" class="tick" fill="#8a857d">88.42</text><rect x="374" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="404" y="400.76353915554813" class="tick">1.450</text><text x="404" y="500" class="tick">5</text><text x="404" y="522" class="tick" fill="#8a857d">92.37</text><rect x="448" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="478" y="400.76353915554813" class="tick">1.450</text><text x="478" y="500" class="tick">6</text><text x="478" y="522" class="tick" fill="#8a857d">96.33</text><rect x="522" y="431.0752559849154" width="60" height="48.924744015084606" rx="4" class="bar"></rect><text x="552" y="421.0752559849154" class="tick">1.025</text><text x="552" y="500" class="tick">7</text><text x="552" y="522" class="tick" fill="#8a857d">98.31</text><rect x="596" y="441.553333174213" width="60" height="38.44666682578705" rx="4" class="bar"></rect><text x="626" y="431.553333174213" class="tick">0.805</text><text x="626" y="500" class="tick">8</text><text x="626" y="522" class="tick" fill="#8a857d">99.53</text><rect x="670" y="456.0412440031506" width="60" height="23.958755996849415" rx="4" class="bar"></rect><text x="700" y="446.0412440031506" class="tick">0.502</text><text x="700" y="500" class="tick">9</text><text x="700" y="522" class="tick" fill="#8a857d">100.00</text><rect x="744" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="774" y="470" class="tick">0.000</text><text x="774" y="500" class="tick">10</text><text x="774" y="522" class="tick" fill="#8a857d">100.00</text><rect x="818" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="848" y="470" class="tick">0.000</text><text x="848" y="500" class="tick">11</text><text x="848" y="522" class="tick" fill="#8a857d">100.00</text><text x="70" y="548" class="note">direction number (above: singular value, below: cumulative share of variance, %)</text><text x="70" y="150" class="note">The directions are sorted by importance. The contribution uses the squared value:</text>
<text x="70" y="180" class="note">4.1897² / (sum of squares) = 33.02 %: that is what the first direction alone explains.</text>
<text x="70" y="212" class="caption-red">The last two values are zero: the rank of the matrix is 9, not 11.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><rect x="70" y="200" width="150" height="150" rx="6" class="blk"></rect><text x="145" y="281" class="lbl-b" text-anchor="middle">PPMI</text><text x="145" y="376" class="val">11 × 11</text><rect x="300" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="375" y="281" class="lbl-b" text-anchor="middle">U</text><text x="375" y="376" class="val">11 × 3</text><rect x="500" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="575" y="281" class="lbl-b" text-anchor="middle">Σ</text><text x="575" y="376" class="val">3 × 3</text><rect x="700" y="200" width="150" height="150" rx="6" class="blk-off"></rect><text x="775" y="281" class="lbl-b" text-anchor="middle">Vᵀ</text><text x="775" y="376" class="val">3 × 11</text><text x="260" y="282" class="op">=</text><text x="475" y="282" class="op">·</text><text x="675" y="282" class="op">·</text><rect x="300" y="200" width="40.90909090909091" height="150" class="keep"></rect><text x="320.45454545454544" y="280" class="val">U₃</text><rect x="500" y="200" width="40.90909090909091" height="40.90909090909091" class="keep"></rect><rect x="700" y="200" width="150" height="40.90909090909091" class="keep"></rect><text x="775" y="225.45454545454544" class="val">V₃ᵀ</text><text x="70" y="150" class="note">We keep the green part and drop everything else.</text>
<rect x="70" y="410" width="380" height="150" rx="12" class="box-grn"></rect>
<text x="96" y="450" class="lbl-b">Storage</text>
<text x="96" y="486" class="note">33 + 3 + 33 = 69 numbers</text>
<text x="96" y="514" class="note">against 121 in the original matrix,</text>
<text x="96" y="542" class="note">and that is with |V| of only 11.</text>
<rect x="480" y="410" width="420" height="150" rx="12" class="box"></rect>
<text x="506" y="450" class="lbl-b">With |V| = 50 000</text>
<text x="506" y="486" class="note">2.5 billion cells against 15 million</text>
<text x="506" y="514" class="note">with D = 300: 166.7 times fewer.</text>
<text x="506" y="542" class="note">This is why we truncate.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">ROW OF U₃ FOR THE WORD cat</text><rect x="70" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="138" y="199" class="val">−0.2079</text><rect x="220" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="288" y="199" class="val">0.1571</text><rect x="370" y="170" width="136" height="44" rx="6" class="blk"></rect>
<text x="438" y="199" class="val">−0.0202</text><text x="70" y="266" class="hdr">SINGULAR VALUES Σ₃</text><rect x="70" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="138" y="315" class="val">4.1897</text><rect x="220" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="288" y="315" class="val">3.5331</text><rect x="370" y="286" width="136" height="44" rx="6" class="box-yel"></rect>
<text x="438" y="315" class="val">2.9450</text><text x="70" y="382" class="hdr">ELEMENTWISE PRODUCT: VECTOR OF cat</text><rect x="70" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="138" y="431" class="val">−0.8711</text><rect x="220" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="288" y="431" class="val">0.5549</text><rect x="370" y="402" width="136" height="44" rx="6" class="keep"></rect>
<text x="438" y="431" class="val">−0.0594</text><text x="70" y="486" class="note">−0.2079 · 4.1897 = −0.8711, and so on for each of the three coordinates.</text>
<text x="70" y="516" class="note">The factor Σ makes an important direction weigh more than a minor one.</text>
<text x="70" y="552" class="note-em">These same three numbers sat in table E in part 1.</text>
<rect x="560" y="150" width="340" height="300" rx="12" class="box"></rect>
<text x="586" y="192" class="lbl-b">The full formula</text>
<text x="586" y="234" class="mono" style="font-size:14px">E = U₃ · Σ₃</text>
<text x="586" y="272" class="note">shape (11 × 3) · (3 × 3) = 11 × 3</text>
<text x="586" y="320" class="note">Row i of this matrix:</text>
<text x="586" y="348" class="note">the vector of word i.</text>
<text x="586" y="396" class="note">The columns are no longer</text>
<text x="586" y="424" class="note">“contexts” but latent</text>
<text x="586" y="452" class="note">directions without names.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="70" y="150" class="hdr">CELL</text>
<text x="300" y="150" class="hdr">PPMI BEFORE</text>
<text x="480" y="150" class="hdr">AFTER d = 3</text>
<text x="700" y="150" class="hdr">WHAT HAPPENED</text>
<line x1="70" y1="162" x2="900" y2="162" class="rowline"></line><text x="70" y="202" class="val" text-anchor="start">mat–on</text>
<text x="300" y="202" class="val" text-anchor="start">2.0000</text>
<text x="480" y="202" class="val" text-anchor="start">1.8110</text>
<text x="700" y="202" class="note">kept</text>
<line x1="70" y1="218" x2="900" y2="218" class="rowline"></line><text x="70" y="248" class="val" text-anchor="start">cat–the</text>
<text x="300" y="248" class="val" text-anchor="start">0.8301</text>
<text x="480" y="248" class="val" text-anchor="start">0.4431</text>
<text x="700" y="248" class="note">weakened</text>
<line x1="70" y1="264" x2="900" y2="264" class="rowline"></line><text x="70" y="294" class="val" text-anchor="start">cat–sat</text>
<text x="300" y="294" class="val" text-anchor="start">0.4150</text>
<text x="480" y="294" class="val" text-anchor="start">0.0830</text>
<text x="700" y="294" class="note">almost lost</text>
<line x1="70" y1="310" x2="900" y2="310" class="rowline"></line><text x="70" y="340" class="val" text-anchor="start">fish–bone</text>
<text x="300" y="340" class="val" text-anchor="start">0.0000</text>
<text x="480" y="340" class="val" text-anchor="start">0.6179</text>
<text x="700" y="340" class="note" fill="#4d7a14">appeared</text>
<line x1="70" y1="356" x2="900" y2="356" class="rowline"></line><text x="70" y="386" class="val" text-anchor="start">cat–dog</text>
<text x="300" y="386" class="val" text-anchor="start">0.0000</text>
<text x="480" y="386" class="val" text-anchor="start">0.0952</text>
<text x="700" y="386" class="note" fill="#4d7a14">appeared</text>
<line x1="70" y1="402" x2="900" y2="402" class="rowline"></line><rect x="70" y="420" width="830" height="140" rx="12" class="box-grn"></rect>
<text x="96" y="462" class="lbl-b">Look at the last two rows</text>
<text x="96" y="500" class="note">fish and bone were never in the same window, so their cell was exactly zero.</text>
<text x="96" y="530" class="note">The decomposition restored it as 0.6179 from shared neighbors (both follow ate).</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><rect x="70" y="140" width="400" height="180" rx="12" class="box"></rect>
<text x="96" y="182" class="lbl-b">Reconstruction error</text>
<text x="96" y="224" class="mono">‖PPMI − U₃Σ₃V₃ᵀ‖² = 14.4537</text>
<text x="96" y="258" class="mono">‖PPMI‖² = 53.1627</text>
<text x="96" y="296" class="note-em">72.81 % kept</text>
<rect x="500" y="140" width="400" height="180" rx="12" class="box-yel"></rect>
<text x="526" y="182" class="lbl-b">Why this is not a loss</text>
<text x="526" y="222" class="note">We dropped the directions in which</text>
<text x="526" y="250" class="note">rare accidental pairs differ.</text>
<text x="526" y="288" class="note">Those that separate word classes stayed.</text><text x="70" y="368" class="hdr">PAIR</text>
<text x="330" y="368" class="hdr">cos BY PPMI (11 numbers)</text>
<text x="640" y="368" class="hdr">cos BY VECTORS (3 numbers)</text>
<line x1="70" y1="380" x2="900" y2="380" class="rowline"></line><text x="70" y="412" class="val" text-anchor="start">cat–dog</text>
<text x="330" y="412" class="val" text-anchor="start">0.9292</text>
<text x="640" y="412" class="val" text-anchor="start" fill="#4d7a14" font-weight="700">1.0000</text><text x="70" y="442" class="val" text-anchor="start">fish–bone</text>
<text x="330" y="442" class="val" text-anchor="start">0.8078</text>
<text x="640" y="442" class="val" text-anchor="start" fill="#4d7a14" font-weight="700">1.0000</text><text x="70" y="472" class="val" text-anchor="start">mat–sofa</text>
<text x="330" y="472" class="val" text-anchor="start">0.8078</text>
<text x="640" y="472" class="val" text-anchor="start" fill="#4d7a14" font-weight="700">1.0000</text><text x="70" y="502" class="val" text-anchor="start">cat–mat</text>
<text x="330" y="502" class="val" text-anchor="start">0.6466</text>
<text x="640" y="502" class="val" text-anchor="start">0.8360</text><text x="70" y="532" class="val" text-anchor="start">ate–sat</text>
<text x="330" y="532" class="val" text-anchor="start">0.2760</text>
<text x="640" y="532" class="val" text-anchor="start">0.2625</text><text x="70" y="562" class="val" text-anchor="start">cat–the</text>
<text x="330" y="562" class="val" text-anchor="start">0.2250</text>
<text x="640" y="562" class="val" text-anchor="start">0.3805</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><line x1="70" y1="480" x2="900" y2="480" class="axis"></line><rect x="78" y="280" width="60" height="200" rx="4" class="bar-keep"></rect><text x="108" y="270" class="tick">4.190</text><text x="108" y="500" class="tick">1</text><text x="108" y="522" class="tick" fill="#8a857d">33.02</text><rect x="152" y="311.3435329498532" width="60" height="168.65646705014677" rx="4" class="bar-keep"></rect><text x="182" y="301.3435329498532" class="tick">3.533</text><text x="182" y="500" class="tick">2</text><text x="182" y="522" class="tick" fill="#8a857d">56.50</text><rect x="226" y="339.4171420388095" width="60" height="140.5828579611905" rx="4" class="bar-keep"></rect><text x="256" y="329.4171420388095" class="tick">2.945</text><text x="256" y="500" class="tick">3</text><text x="256" y="522" class="tick" fill="#8a857d">72.81</text><rect x="300" y="342.5104422751033" width="60" height="137.48955772489674" rx="4" class="bar"></rect><text x="330" y="332.5104422751033" class="tick">2.880</text><text x="330" y="500" class="tick">4</text><text x="330" y="522" class="tick" fill="#8a857d">88.42</text><rect x="374" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="404" y="400.76353915554813" class="tick">1.450</text><text x="404" y="500" class="tick">5</text><text x="404" y="522" class="tick" fill="#8a857d">92.37</text><rect x="448" y="410.76353915554813" width="60" height="69.23646084445187" rx="4" class="bar"></rect><text x="478" y="400.76353915554813" class="tick">1.450</text><text x="478" y="500" class="tick">6</text><text x="478" y="522" class="tick" fill="#8a857d">96.33</text><rect x="522" y="431.0752559849154" width="60" height="48.924744015084606" rx="4" class="bar"></rect><text x="552" y="421.0752559849154" class="tick">1.025</text><text x="552" y="500" class="tick">7</text><text x="552" y="522" class="tick" fill="#8a857d">98.31</text><rect x="596" y="441.553333174213" width="60" height="38.44666682578705" rx="4" class="bar"></rect><text x="626" y="431.553333174213" class="tick">0.805</text><text x="626" y="500" class="tick">8</text><text x="626" y="522" class="tick" fill="#8a857d">99.53</text><rect x="670" y="456.0412440031506" width="60" height="23.958755996849415" rx="4" class="bar"></rect><text x="700" y="446.0412440031506" class="tick">0.502</text><text x="700" y="500" class="tick">9</text><text x="700" y="522" class="tick" fill="#8a857d">100.00</text><rect x="744" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="774" y="470" class="tick">0.000</text><text x="774" y="500" class="tick">10</text><text x="774" y="522" class="tick" fill="#8a857d">100.00</text><rect x="818" y="480" width="60" height="0" rx="4" class="bar-zero"></rect><text x="848" y="470" class="tick">0.000</text><text x="848" y="500" class="tick">11</text><text x="848" y="522" class="tick" fill="#8a857d">100.00</text><text x="70" y="548" class="note">direction number (above: singular value, below: cumulative share of variance, %)</text><text x="70" y="150" class="note">Green marks the three directions we kept: 72.81 % of the variance.</text>
<text x="70" y="182" class="note">The fourth would add another 15.61 % and raise the total to 88.42 %.</text>
<text x="70" y="214" class="caption-red">Too large a d brings back the noise of raw counts, too small a d glues different words together.</text></g>
</g><g data-key="s8" data-only="1">
<g id="scene"><rect x="70" y="140" width="830" height="170" rx="12" class="box-red"></rect>
<text x="96" y="182" class="lbl-b">Identical rows after truncation</text>
<text x="96" y="222" class="mono" style="font-size:14px">cat = dog = (−0.8711;  0.5549; −0.0594)</text>
<text x="96" y="252" class="mono" style="font-size:14px">fish = bone,  mat = sofa,  the = a</text>
<text x="96" y="288" class="note">The cosine between them is exactly 1.0000: no differences are left.</text>
<rect x="70" y="350" width="400" height="210" rx="12" class="box"></rect>
<text x="96" y="392" class="lbl-b">Why this happened</text>
<text x="96" y="430" class="note">The corpus is too regular: cat and dog</text>
<text x="96" y="458" class="note">differed only in which article</text>
<text x="96" y="486" class="note">stands next to them more often.</text>
<text x="96" y="514" class="note">This difference went entirely into</text>
<text x="96" y="542" class="note">the dropped directions.</text>
<rect x="500" y="350" width="400" height="210" rx="12" class="box-grn"></rect>
<text x="526" y="392" class="lbl-b">What follows from this</text>
<text x="526" y="430" class="note">Truncation decides</text>
<text x="526" y="458" class="note">which differences count as noise.</text>
<text x="526" y="496" class="note">A real corpus has no such</text>
<text x="526" y="524" class="note">exact matches, but</text>
<text x="526" y="552" class="note">the mechanism is the same.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>What we decompose</h4>
      <p>The PPMI matrix 11 × 11: 121 cells, 67 of them zeros</p><p class="stage-context">The singular values, reconstructed cells, error and cosines are computed with numpy on the PPMI matrix of the running corpus.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Decomposition into three factors</h4>
      <p>PPMI = U · Σ · Vᵀ: no compression yet, an exact equality</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>Singular values: how much each direction weighs</h4>
      <p>The first four carry 88.42 % of the variance, the last two are zero</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Keeping three directions</h4>
      <p>U₃ 11 × 3, Σ₃ 3 × 3, V₃ᵀ 3 × 11: 69 numbers are enough instead of 121</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>A word vector: a row of U₃ stretched by Σ₃</h4>
      <p>Multiply a row of U by the singular values and get those same three numbers</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>What happened to the original matrix</h4>
      <p>U₃ · Σ₃ · V₃ᵀ gives an approximation: some links weakened and some appeared</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · diagram</div>
      <h4>How accurate the approximation is</h4>
      <p>72.81 % is kept, and the losses turned out to be useful</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Step 8 · diagram</div>
      <h4>How the number of directions is chosen</h4>
      <p>Look for the point where the cumulative variance curve stops rising steeply</p>
    </div>
    <div class="step-panel" data-on="s8" data-focus="s8">
      <div class="step-kicker">Step 9 · diagram</div>
      <h4>A caveat about our corpus</h4>
      <p>With d = 3 some words became indistinguishable</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The decomposition is exact; the result becomes an approximation only after directions are dropped at step 4.</p>

<p>Below are the same numbers as a table, handy for checking as you read.</p>

<div class="eq" style="margin:16px 0">4.1897  3.5331  2.9450  2.8802  1.4504  1.4504  1.0249  0.8054  0.5019  0  0</div>

<div class="tbl-scroll"><table class="shape-table"><thead><tr><th><code>d</code></th><th>Table shape</th><th>Share of variance</th><th>Reconstruction error</th><th>cos(cat, dog)</th><th>cos(fish, bone)</th><th>cos(ate, sat)</th></tr></thead><tbody>
<tr><td>11 (no compression)</td><td><code>11 × 11</code></td><td>100 %</td><td>0</td><td>0.9292</td><td>0.8078</td><td>0.2760</td></tr>
<tr><td>4</td><td><code>11 × 4</code></td><td>88.42 %</td><td>6.1584</td><td>1.0000</td><td>1.0000</td><td>0.3149</td></tr>
<tr><td>3</td><td><code>11 × 3</code></td><td>72.81 %</td><td>14.4537</td><td>1.0000</td><td>1.0000</td><td>0.2625</td></tr>
<tr><td>2</td><td><code>11 × 2</code></td><td>56.50 %</td><td>23.1266</td><td>1.0000</td><td>1.0000</td><td>0.6282</td></tr>
</tbody></table></div>

<p>In this example compression strengthens the signal: <code>fish</code> and <code>bone</code> never occurred in the same window, the cosine of their rows was 0.8078, and after the decomposition it became 1.0000. Shared neighbors turned out to matter more than direct co-occurrence, and this is what the decomposition is for.</p>

### The final table of vectors

<p>Here is the same <code>11 × 3</code> table we used back in part 1. Now you can see where it came from.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th>word</th><th>index</th><th>d₁</th><th>d₂</th><th>d₃</th></tr></thead><tbody><tr><th>a</th><td>0</td><td>−1.4052</td><td>−0.9765</td><td>0.1186</td></tr><tr><th>ate</th><td>1</td><td>−1.8507</td><td>−0.3529</td><td>1.3248</td></tr><tr><th>bone</th><td>2</td><td>−1.2813</td><td>0.5276</td><td>0.9475</td></tr><tr><th>cat</th><td>3</td><td>−0.8711</td><td>0.5549</td><td>−0.0594</td></tr><tr><th>dog</th><td>4</td><td>−0.8711</td><td>0.5549</td><td>−0.0594</td></tr><tr><th>fish</th><td>5</td><td>−1.2813</td><td>0.5276</td><td>0.9475</td></tr><tr><th>mat</th><td>6</td><td>−1.0857</td><td>1.4859</td><td>−1.0508</td></tr><tr><th>on</th><td>7</td><td>−1.4410</td><td>−2.0457</td><td>−1.6177</td></tr><tr><th>sat</th><td>8</td><td>−0.9714</td><td>0.8235</td><td>−0.5114</td></tr><tr><th>sofa</th><td>9</td><td>−1.0857</td><td>1.4859</td><td>−1.0508</td></tr><tr><th>the</th><td>10</td><td>−1.4052</td><td>−0.9765</td><td>0.1186</td></tr></tbody></table></div>

<div class="callout-red"><strong>A caveat:</strong> with <code>d = 3</code>, <code>cat</code> and <code>dog</code> got identical rows, and the same happened to the pairs <code>fish/bone</code>, <code>mat/sofa</code>, <code>the/a</code>. The corpus is too symmetric: the only thing that set these words apart went into the dropped components. This does not happen on real text, but there, too, truncation decides which differences count as noise.</div>

---

## Part 6. LSA and tf-idf: when the context is a document

<p>LSA changes the definition of context: a column now stands for a whole document instead of a neighboring word. We get a <strong>term × document</strong> matrix. To keep frequent function words from dominating, the cells are filled with the <span class="term">tf-idf</span> value.</p>

<p><code>tf</code> answers the question “how often does the word occur inside this document?”, and <code>idf</code> the question “how rare is this word across the whole collection?”. A word that is frequent in just one document gets a large weight; a word that is almost everywhere is nearly zeroed out.</p>

<p>Then a truncated SVD compresses the document coordinates into a small latent space. LSA is a count-based method too; its context is just much wider than a window.</p>

<p>Let’s change the definition of context. Let a column be a whole sentence-document instead of a neighboring word: the matrix then has the shape <code>|V| × |D|</code>, in our case <code>11 × 12</code>. A cell records how many times the word occurred in the document, weighted by <code>idf</code>.</p>

<div class="matrix-wrap"><table class="shape-table matrix-table"><thead><tr><th></th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th><th>10</th><th>11</th><th>12</th><th>df</th><th>idf</th></tr></thead><tbody><tr><th>a</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td>6</td><td>0.6931</td></tr><tr><th>ate</th><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>6</td><td>0.6931</td></tr><tr><th>bone</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>1.3863</td></tr><tr><th>cat</th><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0.6931</td></tr><tr><th>dog</th><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>6</td><td>0.6931</td></tr><tr><th>fish</th><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>3</td><td>1.3863</td></tr><tr><th>mat</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td>3</td><td>1.3863</td></tr><tr><th>on</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0.6931</td></tr><tr><th>sat</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>6</td><td>0.6931</td></tr><tr><th>sofa</th><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>1</td><td>1</td><td style="color:#b9b5ae">0</td><td>1</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>3</td><td>1.3863</td></tr><tr><th>the</th><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>2</td><td>2</td><td style="color:#b9b5ae">0</td><td style="color:#b9b5ae">0</td><td>6</td><td>0.6931</td></tr></tbody></table></div>

<p>A word from six documents gets <code>idf = ln(12/6) = 0.6931</code>, a word from three gets <code>ln(12/3) = 1.3863</code>, exactly twice as much. If a word occurred in all twelve, its weight would be zero: <code>ln(12/12) = 0</code>.</p>

<div class="stage" id="stageC11" tabindex="0">
  <div class="stage-figure">
<svg id="lsaViz" data-part="" viewBox="0 90 960 441" role="img" aria-label="Step-by-step visualization: Latent Semantic Analysis and tf-idf"><style>
#lsaViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#lsaViz .title { font-size:24px; font-weight:800; fill:#111111; }
#lsaViz .subtitle { font-size:15px; fill:#5E5850; }
#lsaViz .lead { fill:#5E5850; font-size:16px; }
#lsaViz .body { fill:#111111; font-size:18px; }
#lsaViz .note { fill:#5E5850; font-size:15px; }
#lsaViz .head { fill:#111111; font-size:18px; }
#lsaViz .item { fill:#111111; font-size:17px; }
#lsaViz .formula { fill:#111111; font-size:18px; }
#lsaViz .w { fill:#5E8F1A; }
#lsaViz .c { fill:#8a857d; }
#lsaViz .grn { fill:#5E8F1A; }
#lsaViz .mat   { fill:#ededed; stroke:#cccccc; stroke-width:1; }
#lsaViz .band  { fill:#DCEFC0; }
#lsaViz .cross { fill:#9fd06a; }
#lsaViz .lblk  { fill:#8a857d; font-size:16px; text-anchor:middle; }
#lsaViz .vblock { fill:#EAF7D8; stroke:#73B222; stroke-width:1.4; }
#lsaViz .vstripe { stroke:#73B222; stroke-width:3; }
#lsaViz .ublock { fill:#dedede; stroke:#aaaaaa; stroke-width:1.2; }
#lsaViz .ustripe { stroke:#8a857d; stroke-width:3; }
#lsaViz .sigma { fill:#ffffff; stroke:#9a958d; stroke-width:1.2; }
#lsaViz .diag  { stroke:#73B222; stroke-width:2.4; }
#lsaViz .mlabel { font-style:italic; font-size:16px; text-anchor:middle; fill:#111; }
#lsaViz .approx { font-size:24px; fill:#111; text-anchor:middle; }
#lsaViz .lblg { fill:#5E8F1A; font-size:15px; text-anchor:middle; }
#lsaViz .hl-bar { fill:#73B222; }
#lsaViz .hl-bg  { fill:#F2F8E8; }
#lsaViz .uline  { stroke:#111111; stroke-width:1; }
#lsaViz .fbar   { stroke:#111111; stroke-width:1.2; }
#lsaViz .grnarrow { stroke:#73B222; stroke-width:1.5; fill:none; }
#lsaViz .gryarrow { stroke:#8a857d; stroke-width:1.3; fill:none; }
#lsaViz .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#lsaViz .btn-secondary { fill:#ffffff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#lsaViz .btn-text { font-size:18px; font-weight:800; fill:#ffffff;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#lsaViz .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26;
text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="lsaGray" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#8a857d"></path>
</marker>
<marker id="lsaGreen" markerHeight="7" markerUnits="strokeWidth" markerWidth="7" orient="auto-start-reverse" refX="6" refY="4" viewBox="0 0 8 8">
<path d="M0,1 L7,4 L0,7 Z" fill="#73B222"></path>
</marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="90" y="190" class="lead">Recall the idea of count-based methods:</text>
<rect x="100" y="210" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="210" width="700" height="44" class="hl-bg"></rect>
<text x="128" y="238" class="body">Write context information into vectors using corpus statistics.</text>
<text x="90" y="312" class="lead" font-size="17">Two things to choose: what counts as a context and how to score a cell.</text>
<rect x="100" y="340" width="6" height="44" class="hl-bar"></rect>
<rect x="106" y="340" width="700" height="44" class="hl-bg"></rect>
<text x="128" y="368" class="body">In LSA the context is a whole <tspan class="grn" font-weight="700">document</tspan>, and the score is <tspan class="grn" font-weight="700">tf-idf</tspan>.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">documents</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">words</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">each cell is the</text>
<text x="735" y="344" class="lblk">strength of the link</text>
<text x="735" y="364" class="lblk">between <tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">document</tspan></text>
<text x="60" y="200" class="head">Context</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">document <tspan class="c">d</tspan> from the collection <tspan class="c">D</tspan></text><text x="60" y="300" class="note">Instead of a small window, LSA</text>
<text x="60" y="323" class="note">treats every document <tspan class="c" font-weight="700">d</tspan> as one</text>
<text x="60" y="346" class="note">context from the collection <tspan class="c" font-weight="700">D</tspan>.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">documents</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">words</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">each cell is the</text>
<text x="735" y="344" class="lblk">strength of the link</text>
<text x="735" y="364" class="lblk">between <tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">document</tspan></text>
<text x="60" y="200" class="head">Context</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">document <tspan class="c">d</tspan> from the collection <tspan class="c">D</tspan></text><text x="60" y="300" class="note">One row per word, one column</text>
<text x="60" y="323" class="note">per document. A row shows the word’s</text>
<text x="60" y="346" class="note">profile over the whole collection.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">documents</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">words</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">each cell is the</text>
<text x="735" y="344" class="lblk">strength of the link</text>
<text x="735" y="364" class="lblk">between <tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">document</tspan></text>
<text x="60" y="200" class="head">Context</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">document <tspan class="c">d</tspan> from the collection <tspan class="c">D</tspan></text>
<text x="60" y="306" class="head">Matrix cell</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text><text x="86" y="430" class="note">The product of the <tspan class="w" font-weight="700">term frequency</tspan> in the document</text>
<text x="86" y="453" class="note">and the <tspan font-weight="700">inverse document frequency</tspan>.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">documents</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">words</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">each cell is the</text>
<text x="735" y="344" class="lblk">strength of the link</text>
<text x="735" y="364" class="lblk">between <tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">document</tspan></text>
<text x="60" y="200" class="head">Context</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">document <tspan class="c">d</tspan> from the collection <tspan class="c">D</tspan></text>
<text x="60" y="306" class="head">Matrix cell</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text>
<line x1="300" y1="366" x2="252" y2="402" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="252" y="424" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>)</text>
<text x="252" y="450" class="note" text-anchor="middle">term frequency</text><text x="60" y="492" class="note">The more often <tspan class="w" font-weight="700">w</tspan> occurs in <tspan class="c" font-weight="700">d</tspan>, the larger tf.</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene">
<rect x="660" y="150" width="150" height="150" class="mat"></rect>
<rect x="720" y="150" width="16" height="150" class="band"></rect>
<rect x="660" y="200" width="150" height="16" class="band"></rect>
<rect x="720" y="200" width="16" height="16" class="cross"></rect>
<text x="735" y="120" class="lblk">documents</text>
<line x1="735" y1="127" x2="735" y2="148" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="632" y="209" class="grn" font-size="16" text-anchor="end">words</text>
<line x1="638" y1="208" x2="658" y2="208" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="735" y="324" class="lblk">each cell is the</text>
<text x="735" y="344" class="lblk">strength of the link</text>
<text x="735" y="364" class="lblk">between <tspan class="grn" font-weight="700">word</tspan> and <tspan fill="#111" font-weight="700">document</tspan></text>
<text x="60" y="200" class="head">Context</text>
<line x1="60" y1="208" x2="136" y2="208" class="uline"></line>
<circle cx="72" cy="244" r="2.5" fill="#111"></circle>
<text x="86" y="249" class="item">document <tspan class="c">d</tspan> from the collection <tspan class="c">D</tspan></text>
<text x="60" y="306" class="head">Matrix cell</text>
<line x1="60" y1="314" x2="212" y2="314" class="uline"></line>
<circle cx="72" cy="350" r="2.5" fill="#111"></circle>
<text x="86" y="355" class="formula">tf-idf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>, <tspan class="c">D</tspan>) = tf(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>) · idf(<tspan class="w">w</tspan>, <tspan class="c">D</tspan>)</text>
<line x1="300" y1="366" x2="252" y2="402" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="252" y="424" class="formula" text-anchor="middle">N(<tspan class="w">w</tspan>, <tspan class="c">d</tspan>)</text>
<text x="252" y="450" class="note" text-anchor="middle">term frequency</text>
<line x1="452" y1="366" x2="492" y2="400" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="412" y="424" class="formula">log</text>
<text x="510" y="410" class="formula" text-anchor="middle">|<tspan class="c">D</tspan>|</text>
<line x1="446" y1="424" x2="578" y2="424" class="fbar"></line>
<text x="512" y="443" class="formula" text-anchor="middle">|{ <tspan class="c">d</tspan> ∈ <tspan class="c">D</tspan> : <tspan class="w">w</tspan> ∈ <tspan class="c">d</tspan> }|</text>
<text x="512" y="470" class="note" text-anchor="middle">inverse document frequency</text><text x="60" y="512" class="note">tf-idf is high when <tspan class="w" font-weight="700">w</tspan> is frequent in <tspan class="c" font-weight="700">d</tspan> but rare across the collection <tspan class="c" font-weight="700">D</tspan>.</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><rect x="120" y="240" width="110" height="110" class="mat"></rect>
<rect x="170" y="240" width="13" height="110" class="band"></rect>
<rect x="120" y="284" width="110" height="13" class="band"></rect>
<rect x="170" y="284" width="13" height="13" class="cross"></rect>
<text x="175" y="370" class="lblk" font-size="14">tf-idf matrix</text>
<text x="252" y="302" class="approx">≈</text>
<rect x="278" y="240" width="30" height="110" class="vblock"></rect>
<line x1="280" y1="262" x2="306" y2="262" class="vstripe"></line>
<line x1="280" y1="288" x2="306" y2="288" class="vstripe"></line>
<line x1="280" y1="320" x2="306" y2="320" class="vstripe"></line>
<text x="293" y="212" class="lblg">word</text>
<text x="293" y="229" class="lblg">vectors</text>
<line x1="293" y1="233" x2="293" y2="282" class="grnarrow" marker-end="url(#lsaGreen)"></line>
<text x="293" y="370" class="mlabel">V <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="324" y="302" class="approx" font-size="20">×</text>
<rect x="340" y="280" width="34" height="34" class="sigma"></rect>
<line x1="341" y1="281" x2="373" y2="313" class="diag"></line>
<text x="357" y="334" class="mlabel">Σ <tspan baseline-shift="sub" font-size="11">d</tspan></text>
<text x="390" y="302" class="approx" font-size="20">×</text>
<rect x="406" y="280" width="130" height="34" class="ublock"></rect>
<line x1="434" y1="282" x2="434" y2="312" class="ustripe"></line>
<line x1="462" y1="282" x2="462" y2="312" class="ustripe"></line>
<line x1="496" y1="282" x2="496" y2="312" class="ustripe"></line>
<text x="471" y="246" class="lblk">document vectors</text>
<line x1="471" y1="252" x2="471" y2="278" class="gryarrow" marker-end="url(#lsaGray)"></line>
<text x="471" y="334" class="mlabel">U <tspan baseline-shift="sub" font-size="11">d</tspan><tspan baseline-shift="super" font-size="11">T</tspan></text>
<text x="120" y="430" class="note">We keep only the <tspan font-weight="700">d</tspan> main dimensions. These <tspan class="grn" font-weight="700">hidden</tspan> axes give a compressed</text>
<text x="120" y="453" class="note">space of meaning, hence the name Latent Semantic Analysis.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>LSA is a count-based method</h4>
      <p>The scheme is the same, but LSA defines the context in its own way</p><p class="stage-context">The 11 × 12 table, idf weights and singular values are computed on the twelve sentences of the running corpus.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Context = a whole document</h4>
      <p>The context of a word: a document of the collection in which it occurs</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>The “word × document” matrix</h4>
      <p>Rows: words, columns: documents; a cell shows how they are linked</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Cell value = tf-idf</h4>
      <p>The score combines two ideas: how frequent the word is and how distinctive it is</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>tf: term frequency in the document</h4>
      <p>How many times the word occurs inside a given document</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>idf: how rare the word is in the collection</h4>
      <p>Words that occur almost everywhere get a smaller weight</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · diagram</div>
      <h4>Decomposition: where the “latent” in LSA comes from</h4>
      <p>A truncated SVD turns the tf-idf matrix into dense vectors of words and documents</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The term × document matrix and the word × context matrix are built the same way; only the definition of a column differs.</p>

<div class="stage" id="stageC12" tabindex="0">
  <div class="stage-figure">
<svg id="tfidfViz" data-part="" viewBox="0 122 960 424" role="img" aria-label="Step-by-step numeric example: tf-idf and the term by document matrix"><style>
#tfidfViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#tfidfViz .note { fill:#5E5850; font-size:15px; }
#tfidfViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#tfidfViz .caption-red { fill:#C30B0A; font-size:15px; }
#tfidfViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#tfidfViz .hdr { fill:#244f81; font-size:13px; font-weight:800; }
#tfidfViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#tfidfViz .val { font-family:'Courier New', Courier, monospace; font-size:13.5px; fill:#111111; text-anchor:middle; }
#tfidfViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#tfidfViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#tfidfViz .box-yel { fill:#FFFBEB; stroke:#C29E08; stroke-width:1.3; }
#tfidfViz .rowline { stroke:#ECE9E0; stroke-width:1; }
</style><g data-key="s0" data-only="1">
<g id="scene"><rect x="60" y="140" width="840" height="130" rx="12" class="box-grn"></rect>
<text x="88" y="188" class="lbl-b">Document 1: the cat ate the fish</text>
<text x="88" y="232" class="note">Five tokens, four distinct words: the occurs twice.</text>
<text x="60" y="330" class="note">In part 4 a matrix column was a neighboring word, and words with the same neighbors</text>
<text x="60" y="362" class="note">came out similar. Now a column is a document, and similar words will be those</text>
<text x="60" y="394" class="note">that occur in the same sentences.</text>
<text x="60" y="446" class="note-em">The technique is the same, only the definition of a column changes.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">WORD</text><text x="330" y="150" class="hdr">tf IN DOC. 1</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><text x="110" y="410" class="note">The other seven words of the vocabulary do not occur in this document, their tf = 0.</text>
<text x="110" y="442" class="note">A document column is a vector of length 11, and more than half of it is zeros.</text>
<text x="110" y="490" class="caption-red">The same problem as in part 3: by tf, the word the looks the most important.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">WORD</text><text x="330" y="150" class="hdr">tf IN DOC. 1</text><text x="470" y="150" class="hdr">df</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><text x="110" y="410" class="note">the occurs in 6 documents out of 12, fish in only 3.</text>
<text x="110" y="442" class="note">The more documents contain a word, the less it says about any particular one.</text>
<text x="110" y="490" class="note-em">A word that is in all 12 documents does not tell them apart at all.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">WORD</text><text x="330" y="150" class="hdr">tf IN DOC. 1</text><text x="470" y="150" class="hdr">df</text><text x="610" y="150" class="hdr">idf</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><text x="610" y="202" class="val" text-anchor="start">0.6931</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><text x="610" y="250" class="val" text-anchor="start">0.6931</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><text x="610" y="298" class="val" text-anchor="start">0.6931</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><text x="610" y="346" class="val" text-anchor="start">1.3863</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><rect x="110" y="400" width="380" height="130" rx="12" class="box"></rect>
<text x="136" y="442" class="mono">ln(12 / 6) = 0.6931</text>
<text x="136" y="478" class="mono">ln(12 / 3) = 1.3863</text>
<text x="136" y="514" class="mono">ln(12 / 12) = 0</text>
<rect x="520" y="400" width="380" height="130" rx="12" class="box-yel"></rect>
<text x="546" y="442" class="lbl-b">What the factor does</text>
<text x="546" y="480" class="note">A word that is everywhere</text>
<text x="546" y="512" class="note">gets zero weight automatically.</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="110" y="150" class="hdr">WORD</text><text x="330" y="150" class="hdr">tf IN DOC. 1</text><text x="470" y="150" class="hdr">df</text><text x="610" y="150" class="hdr">idf</text><text x="780" y="150" class="hdr">tf · idf</text><line x1="110" y1="162" x2="900" y2="162" class="rowline"></line><text x="110" y="202" class="val" text-anchor="start">the</text><text x="330" y="202" class="val" text-anchor="start">2</text><text x="470" y="202" class="val" text-anchor="start">6</text><text x="610" y="202" class="val" text-anchor="start">0.6931</text><text x="780" y="202" class="val" text-anchor="start" fill="#4d7a14">1.3863</text><line x1="110" y1="218" x2="900" y2="218" class="rowline"></line><text x="110" y="250" class="val" text-anchor="start">cat</text><text x="330" y="250" class="val" text-anchor="start">1</text><text x="470" y="250" class="val" text-anchor="start">6</text><text x="610" y="250" class="val" text-anchor="start">0.6931</text><text x="780" y="250" class="val" text-anchor="start" fill="#111">0.6931</text><line x1="110" y1="266" x2="900" y2="266" class="rowline"></line><text x="110" y="298" class="val" text-anchor="start">ate</text><text x="330" y="298" class="val" text-anchor="start">1</text><text x="470" y="298" class="val" text-anchor="start">6</text><text x="610" y="298" class="val" text-anchor="start">0.6931</text><text x="780" y="298" class="val" text-anchor="start" fill="#111">0.6931</text><line x1="110" y1="314" x2="900" y2="314" class="rowline"></line><text x="110" y="346" class="val" text-anchor="start">fish</text><text x="330" y="346" class="val" text-anchor="start">1</text><text x="470" y="346" class="val" text-anchor="start">3</text><text x="610" y="346" class="val" text-anchor="start">1.3863</text><text x="780" y="346" class="val" text-anchor="start" fill="#4d7a14">1.3863</text><line x1="110" y1="362" x2="900" y2="362" class="rowline"></line><rect x="110" y="400" width="380" height="130" rx="12" class="box"></rect>
<text x="136" y="442" class="lbl-b">the: 2 · 0.6931</text>
<text x="136" y="480" class="note">weight comes from repetition</text>
<text x="136" y="512" class="note">inside the document</text>
<rect x="520" y="400" width="380" height="130" rx="12" class="box-grn"></rect>
<text x="546" y="442" class="lbl-b">fish: 1 · 1.3863</text>
<text x="546" y="480" class="note">weight comes from rarity</text>
<text x="546" y="512" class="note">across the collection</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><text x="90" y="160" class="hdr">PAIR</text><text x="380" y="160" class="hdr">WINDOW ±2, PPMI</text><text x="650" y="160" class="hdr">DOCUMENT, LSA-2</text>
<line x1="90" y1="172" x2="900" y2="172" class="rowline"></line><text x="90" y="212" class="val" text-anchor="start">cat–dog</text>
<text x="380" y="212" class="val" text-anchor="start">0.9292</text>
<text x="650" y="212" class="val" text-anchor="start">1.0000</text>
<line x1="90" y1="228" x2="900" y2="228" class="rowline"></line><text x="90" y="258" class="val" text-anchor="start">ate–sat</text>
<text x="380" y="258" class="val" text-anchor="start">0.2760</text>
<text x="650" y="258" class="val" text-anchor="start">1.0000</text>
<line x1="90" y1="274" x2="900" y2="274" class="rowline"></line><text x="90" y="304" class="val" text-anchor="start">mat–sofa</text>
<text x="380" y="304" class="val" text-anchor="start">0.8078</text>
<text x="650" y="304" class="val" text-anchor="start" fill="#C30B0A">0.6012</text>
<line x1="90" y1="320" x2="900" y2="320" class="rowline"></line><text x="90" y="350" class="val" text-anchor="start">fish–bone</text>
<text x="380" y="350" class="val" text-anchor="start">0.8078</text>
<text x="650" y="350" class="val" text-anchor="start" fill="#C30B0A">0.4593</text>
<line x1="90" y1="366" x2="900" y2="366" class="rowline"></line><text x="90" y="396" class="val" text-anchor="start">the–a</text>
<text x="380" y="396" class="val" text-anchor="start">0.5078</text>
<text x="650" y="396" class="val" text-anchor="start" fill="#C30B0A">0.0236</text>
<line x1="90" y1="412" x2="900" y2="412" class="rowline"></line><text x="90" y="448" class="note">ate and sat stand in sentences built the same way, so the document context merged them,</text>
<text x="90" y="480" class="note">and the window context separated them: after sat comes on, after ate an article.</text>
<text x="90" y="516" class="caption-red">On five-word sentences document statistics are weaker than window ones: LSA needs length.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · numeric example</div>
      <h4>A document instead of a window</h4>
      <p>The context is now a whole sentence of the corpus</p><p class="stage-context">The numbers are computed on the twelve sentences of the running corpus; idf uses the natural logarithm.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · numeric example</div>
      <h4>tf: term frequency inside the document</h4>
      <p>A plain count: how many times the word occurred right here</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · numeric example</div>
      <h4>df: how many documents contain the word at all</h4>
      <p>This is a property of the whole collection, not of one document</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · numeric example</div>
      <h4>idf: the weight of rarity</h4>
      <p>idf = ln(12 / df): a rare word weighs twice as much</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · numeric example</div>
      <h4>Multiply and get the document column</h4>
      <p>the and fish got the same 1.3863, but for different reasons</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · numeric example</div>
      <h4>What the document context gives</h4>
      <p>An 11 × 12 matrix, a decomposition and a different notion of similarity</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The term × document matrix and the word × context matrix are built the same way; only the definition of a column differs.</p>

<p>Next comes the same truncated decomposition as in part 5, only now it is applied to an <code>11 × 12</code> matrix. The singular values are 4.9645, 3.5511, 3.1539, 2.5110, 2.1648, 1.5307, and the rest are zeros, so the rank of the matrix is 6. Keeping two directions preserves 61.54 % of the variance and gives an <code>11 × 2</code> table.</p>

<div class="callout-red"><strong>Where the method struggles on our corpus:</strong> documents of five words are too short. The cosine of <code>the</code> and <code>a</code> dropped to 0.0236 because every sentence contains either one article or the other. LSA is meant for long texts, where one document has room for hundreds of words on the same topic; on short sentences the window statistics from part 5 work noticeably better.</div>

---

## Part 7. The geometry of meaning: king − man + woman ≈ queen

<p>Once the vectors are computed, what matters is no longer the individual coordinates but <strong>the directions between words</strong>. If the relation “man → woman” shows up as a similar shift for different pairs, it can be carried over with arithmetic.</p>

<div class="notation-ledger"><div class="notation-card"><strong>The offset method</strong><div class="eq">y = x<sub>b</sub> − x<sub>a</sub> + x<sub>c</sub><br/>answer = argmax<sub>w</sub> cos(x<sub>w</sub>, y)</div><p>Shapes: all vectors are <code>1 × D</code>, the search runs over the <code>|V| × D</code> table, that is, <code>|V|</code> cosines.</p></div><div class="notation-card"><strong>What it means</strong><div class="eq">king − man + woman ≈ queen</div><p>Take the direction from <code>man</code> to <code>woman</code>, move it to <code>king</code> and look for the nearest vector. The model knows nothing about monarchy, it stores a regularity of the corpus.</p></div></div>

<p>This is tested on sets of analogies of the form “a is to b as c is to ?” rather than on single examples. In 2013 such a test was first run on a large set of 8000 syntactic questions, comparing vectors from a matrix decomposition with vectors from a neural language model.</p>

<div class="callout-yellow"><strong>A caveat:</strong> the colored “axes of meaning” in the interactive below are a teaching illustration, with numbers chosen so that the match is exact. In a real representation a single coordinate usually has no clear name, meaning is spread over many dimensions, and the answer is only the nearest one by cosine.</div>

<div class="stage" id="stageC13" tabindex="0">
  <div class="stage-figure">
<svg id="w2vKMWQ" data-part="" viewBox="0 101 960 499" role="img" aria-label="king minus man plus woman is approximately queen on readable axes"><style>
#w2vKMWQ { background:#fff; font-family:Helvetica, Arial, sans-serif; }
#w2vKMWQ .title { font-size:24px; font-weight:800; fill:#111; }
#w2vKMWQ .subtitle { font-size:15px; fill:#5E5850; }
#w2vKMWQ .body { font-size:16px; fill:#111; }
#w2vKMWQ .note { font-size:14px; fill:#5E5850; }
#w2vKMWQ .small { font-size:13px; fill:#5E5850; }
#w2vKMWQ .wtitle { font-size:17px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .dimlab { font-size:14px; font-weight:700; }
#w2vKMWQ .cellnum { font-size:13px; font-weight:700; fill:#3a352d; }
#w2vKMWQ .track { fill:#f1efe9; }
#w2vKMWQ .op { font-size:26px; font-weight:800; fill:#5E5850; text-anchor:middle; dominant-baseline:middle; }
#w2vKMWQ .eqdim { font-size:15px; font-weight:700; }
#w2vKMWQ .eqnum { font-size:16px; fill:#111; font-family:'Courier New',monospace; }
#w2vKMWQ .eqres { font-size:16px; font-weight:800; font-family:'Courier New',monospace; }
#w2vKMWQ .gloss { font-size:14px; fill:#5E5850; font-style:italic; }
#w2vKMWQ .hl-bar { fill:#73B222; }
#w2vKMWQ .hl-bg  { fill:#F2F8E8; }
#w2vKMWQ .good { fill:#5E8F1A; font-weight:800; }
#w2vKMWQ .foot { fill:#bdb9b2; font-size:12px; }
#w2vKMWQ .pword { font-size:16px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .glabel { font-size:13px; font-weight:700; }
#w2vKMWQ .axisln { stroke:#9a958d; stroke-width:1.3; }
#w2vKMWQ .tick { font-size:11px; fill:#9a958d; }
#w2vKMWQ .pcaArrow { stroke:#bdb9b2; stroke-width:1.2; stroke-dasharray:4,3; fill:none; }
#w2vKMWQ .pcaPt { fill:#C0504D; }
#w2vKMWQ .pcaCountry { font-size:12px; fill:#111; }
#w2vKMWQ .pcaCapital { font-size:12px; fill:#111; }
#w2vKMWQ .axdash { stroke:#d7d2c9; stroke-width:1.2; stroke-dasharray:5,4; }
#w2vKMWQ .vfaint { stroke:#cfccc6; stroke-width:1.5; }
#w2vKMWQ .vop { stroke:#6C3FC5; stroke-width:3.4; }
#w2vKMWQ .vghost { stroke:#6C3FC5; stroke-width:2.2; stroke-dasharray:5,4; opacity:0.4; }
#w2vKMWQ .vmove { stroke:#b9b3aa; stroke-width:1.2; stroke-dasharray:3,3; }
#w2vKMWQ .vadd { stroke:#4C8316; stroke-width:3.4; }
#w2vKMWQ .wdotlab { font-size:13px; font-weight:700; fill:#111; }
#w2vKMWQ .veclab { font-size:14px; font-weight:800; }
#w2vKMWQ .subbtn { fill:#fff; stroke:#1b1d26; stroke-width:1.3; rx:8; cursor:pointer; }
#w2vKMWQ .subbtn-d { fill:#f3f3f3; stroke:#cfccc6; stroke-width:1.3; rx:8; }
#w2vKMWQ .subbtn-t { font-size:14px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .subbtn-t.dim { fill:#cfccc6; }
#w2vKMWQ .subcap { font-size:14px; fill:#5E5850; text-anchor:middle; font-weight:700; }
#w2vKMWQ .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#w2vKMWQ .btn-secondary { fill:#fff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#w2vKMWQ .btn-text { font-size:18px; font-weight:800; fill:#fff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="kmGender" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#3576C0"></path></marker>
<marker id="kmRoyal" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#C0504D"></path></marker>
<marker id="kmPca" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#bdb9b2"></path></marker>
<marker id="kmOp" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#6C3FC5"></path></marker>
<marker id="kmAdd" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#4C8316"></path></marker>
<marker id="kmFaint" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#cfccc6"></path></marker>
<marker id="kmKing" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#2B5F9E"></path></marker>
<marker id="kmMan" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#C29E08"></path></marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><text x="60" y="165" class="dimlab" fill="#7E57C2">Royalty</text><text x="60" y="211" class="dimlab" fill="#3576C0">Masculinity</text><text x="60" y="257" class="dimlab" fill="#D81B7A">Femininity</text><text x="60" y="303" class="dimlab" fill="#8a857d">Age</text><text x="400" y="134" class="wtitle" fill="#4C8316">king</text><rect x="360" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="447" y="165" class="cellnum">0.99</text><rect x="360" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="191" width="79.2" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="447" y="211" class="cellnum">0.99</text><rect x="360" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="237" width="4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="447" y="257" class="cellnum">0.05</text><rect x="360" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="360" y="283" width="56" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="447" y="303" class="cellnum">0.7</text><text x="660" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="620" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="707" y="165" class="cellnum">0.99</text><rect x="620" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="707" y="211" class="cellnum">0.05</text><rect x="620" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="707" y="257" class="cellnum">0.93</text><rect x="620" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="620" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="707" y="303" class="cellnum">0.6</text><text x="60" y="380" class="body">“king” is high in royalty and masculinity, “queen” in royalty and femininity.</text>
<text x="60" y="408" class="note">Real dimensions have no labels, but this makes it easier to see what is inside.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><text x="50" y="165" class="dimlab" fill="#7E57C2">Royalty</text><text x="50" y="211" class="dimlab" fill="#3576C0">Masculinity</text><text x="50" y="257" class="dimlab" fill="#D81B7A">Femininity</text><text x="50" y="303" class="dimlab" fill="#8a857d">Age</text><text x="260" y="134" class="wtitle" fill="#111">man</text><rect x="220" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="145" width="1.6" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="307" y="165" class="cellnum">0.02</text><rect x="220" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="191" width="76" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="307" y="211" class="cellnum">0.95</text><rect x="220" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="237" width="8.8" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="307" y="257" class="cellnum">0.11</text><rect x="220" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="220" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="307" y="303" class="cellnum">0.6</text><text x="440" y="134" class="wtitle" fill="#111">woman</text><rect x="400" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="145" width="1.6" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="487" y="165" class="cellnum">0.02</text><rect x="400" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="191" width="0.8" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="487" y="211" class="cellnum">0.01</text><rect x="400" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="237" width="79.2" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="487" y="257" class="cellnum">0.99</text><rect x="400" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="400" y="283" width="40" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="487" y="303" class="cellnum">0.5</text><text x="620" y="134" class="wtitle" fill="#4C8316">king</text><rect x="580" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="667" y="165" class="cellnum">0.99</text><rect x="580" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="191" width="79.2" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="667" y="211" class="cellnum">0.99</text><rect x="580" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="237" width="4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="667" y="257" class="cellnum">0.05</text><rect x="580" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="580" y="283" width="56" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="667" y="303" class="cellnum">0.7</text><text x="800" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="760" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="847" y="165" class="cellnum">0.99</text><rect x="760" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="847" y="211" class="cellnum">0.05</text><rect x="760" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="847" y="257" class="cellnum">0.93</text><rect x="760" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="760" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="847" y="303" class="cellnum">0.6</text><text x="50" y="380" class="note">king and man are masculine; queen and woman are feminine; king and queen are royal.</text>
<text x="50" y="406" class="body">So “royalty” and “gender” lie on different axes and can be changed separately.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><text x="60" y="170" class="body">Take the vector <tspan font-weight="800" fill="#4C8316">king</tspan> and apply a shift to it:</text>
<rect x="60" y="200" width="6" height="120" class="hl-bar"></rect><rect x="66" y="200" width="800" height="120" class="hl-bg"></rect>
<text x="86" y="234" class="body">− <tspan font-weight="800">man</tspan> &nbsp;→&nbsp; remove the “masculine” part (the king’s royalty stays);</text>
<text x="86" y="268" class="body">+ <tspan font-weight="800">woman</tspan> &nbsp;→&nbsp; add the “feminine” part.</text>
<text x="86" y="302" class="note">Expectation: royalty stays, gender changes → we should get something like “queen”.</text>
<text x="60" y="372" class="body" font-weight="800">Let’s check this with numbers on each axis →</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><text x="60" y="170" class="eqdim" fill="#7E57C2">Royalty</text><text x="320" y="170" class="eqnum">0.99 − 0.02 + 0.02 =</text><text x="560" y="170" class="eqres" fill="#7E57C2">0.99</text><text x="630" y="170" class="gloss">royalty is kept</text><text x="60" y="228" class="eqdim" fill="#3576C0">Masculinity</text><text x="320" y="228" class="eqnum">0.99 − 0.95 + 0.01 =</text><text x="560" y="228" class="eqres" fill="#3576C0">0.05</text><text x="630" y="228" class="gloss">masculine removed</text><text x="60" y="286" class="eqdim" fill="#D81B7A">Femininity</text><text x="320" y="286" class="eqnum">0.05 − 0.11 + 0.99 =</text><text x="560" y="286" class="eqres" fill="#D81B7A">0.93</text><text x="630" y="286" class="gloss">feminine added</text><text x="60" y="344" class="eqdim" fill="#8a857d">Age</text><text x="320" y="344" class="eqnum">0.7 − 0.6 + 0.5 =</text><text x="560" y="344" class="eqres" fill="#8a857d">0.6</text><text x="630" y="344" class="gloss">age is almost the same</text><text x="60" y="408" class="note">The king and the queen have the same royalty: adding and subtracting does not change it.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><text x="70" y="165" class="dimlab" fill="#7E57C2">Royalty</text><text x="70" y="211" class="dimlab" fill="#3576C0">Masculinity</text><text x="70" y="257" class="dimlab" fill="#D81B7A">Femininity</text><text x="70" y="303" class="dimlab" fill="#8a857d">Age</text><text x="420" y="134" class="wtitle" fill="#B07A0B">king − man + woman</text><rect x="380" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="467" y="165" class="cellnum">0.99</text><rect x="380" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="467" y="211" class="cellnum">0.05</text><rect x="380" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="467" y="257" class="cellnum">0.93</text><rect x="380" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="380" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="467" y="303" class="cellnum">0.6</text><text x="680" y="134" class="wtitle" fill="#4C8316">queen</text><rect x="640" y="145" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="145" width="79.2" height="30" rx="4" fill="#7E57C2" opacity="0.82"></rect><text x="727" y="165" class="cellnum">0.99</text><rect x="640" y="191" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="191" width="4" height="30" rx="4" fill="#3576C0" opacity="0.82"></rect><text x="727" y="211" class="cellnum">0.05</text><rect x="640" y="237" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="237" width="74.4" height="30" rx="4" fill="#D81B7A" opacity="0.82"></rect><text x="727" y="257" class="cellnum">0.93</text><rect x="640" y="283" width="80" height="30" rx="4" class="track"></rect><rect x="640" y="283" width="48" height="30" rx="4" fill="#8a857d" opacity="0.82"></rect><text x="727" y="303" class="cellnum">0.6</text><text x="510" y="134" class="op">≈</text>
<text x="70" y="378" class="body">Every cell matches: 0.99 / 0.05 / 0.93 / 0.6. <tspan class="good">✓</tspan></text>
<text x="70" y="406" class="note">So the word closest in meaning to “king − man + woman” is “queen”.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>Suppose the axes have a meaning</h4>
      <p>As if each number of the vector stood for a clear trait: royalty, gender, age</p><p class="stage-context">The final interactive shows why linear operations on embeddings can express relations between words.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Four words on the same axes</h4>
      <p>Compare the rows: you can see how the words are alike and how they differ</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>The idea: remove “man”, add “woman”</h4>
      <p>king − man + woman: what should come out?</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Computing along each axis</h4>
      <p>The same operation done separately for royalty, gender and age</p><div class="worked-example"><div class="worked-label">Numeric example · arithmetic in the teaching coordinates of the interactive</div><div class="worked-grid"><div class="worked-cell"><span>Vectors</span><div class="eq">king = [0.99, 0.99, 0.05, 0.70]<br>man = [0.02, 0.95, 0.11, 0.60]<br>woman = [0.02, 0.01, 0.99, 0.50]</div></div><div class="worked-cell worked-result"><span>Operation</span><div class="eq">king − man + woman<br>= [0.99, 0.05, 0.93, 0.60]<br>= queen</div></div></div><p class="worked-reading">Here the match was made exact on purpose, for the explanation. In real models the result usually just lands close to the right word by cosine similarity.</p></div>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>The result ≈ queen</h4>
      <p>The resulting vector matches the real “queen” on every axis (cosine ≈ 1.00)</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  Now the same four words as arrows from the origin. Arithmetic along the axes turns into adding arrows “tail to head”.
</p>

<div class="stage" id="stageC13b" tabindex="0">
  <div class="stage-figure">
<svg id="w2vKMWQ" data-part="b" viewBox="0 96 960 504" role="img" aria-label="king minus man plus woman is approximately queen on readable axes"><style>
#w2vKMWQ { background:#fff; font-family:Helvetica, Arial, sans-serif; }
#w2vKMWQ .title { font-size:24px; font-weight:800; fill:#111; }
#w2vKMWQ .subtitle { font-size:15px; fill:#5E5850; }
#w2vKMWQ .body { font-size:16px; fill:#111; }
#w2vKMWQ .note { font-size:14px; fill:#5E5850; }
#w2vKMWQ .small { font-size:13px; fill:#5E5850; }
#w2vKMWQ .wtitle { font-size:17px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .dimlab { font-size:14px; font-weight:700; }
#w2vKMWQ .cellnum { font-size:13px; font-weight:700; fill:#3a352d; }
#w2vKMWQ .track { fill:#f1efe9; }
#w2vKMWQ .op { font-size:26px; font-weight:800; fill:#5E5850; text-anchor:middle; dominant-baseline:middle; }
#w2vKMWQ .eqdim { font-size:15px; font-weight:700; }
#w2vKMWQ .eqnum { font-size:16px; fill:#111; font-family:'Courier New',monospace; }
#w2vKMWQ .eqres { font-size:16px; font-weight:800; font-family:'Courier New',monospace; }
#w2vKMWQ .gloss { font-size:14px; fill:#5E5850; font-style:italic; }
#w2vKMWQ .hl-bar { fill:#73B222; }
#w2vKMWQ .hl-bg  { fill:#F2F8E8; }
#w2vKMWQ .good { fill:#5E8F1A; font-weight:800; }
#w2vKMWQ .foot { fill:#bdb9b2; font-size:12px; }
#w2vKMWQ .pword { font-size:16px; font-weight:800; text-anchor:middle; }
#w2vKMWQ .glabel { font-size:13px; font-weight:700; }
#w2vKMWQ .axisln { stroke:#9a958d; stroke-width:1.3; }
#w2vKMWQ .tick { font-size:11px; fill:#9a958d; }
#w2vKMWQ .pcaArrow { stroke:#bdb9b2; stroke-width:1.2; stroke-dasharray:4,3; fill:none; }
#w2vKMWQ .pcaPt { fill:#C0504D; }
#w2vKMWQ .pcaCountry { font-size:12px; fill:#111; }
#w2vKMWQ .pcaCapital { font-size:12px; fill:#111; }
#w2vKMWQ .axdash { stroke:#d7d2c9; stroke-width:1.2; stroke-dasharray:5,4; }
#w2vKMWQ .vfaint { stroke:#cfccc6; stroke-width:1.5; }
#w2vKMWQ .vop { stroke:#6C3FC5; stroke-width:3.4; }
#w2vKMWQ .vghost { stroke:#6C3FC5; stroke-width:2.2; stroke-dasharray:5,4; opacity:0.4; }
#w2vKMWQ .vmove { stroke:#b9b3aa; stroke-width:1.2; stroke-dasharray:3,3; }
#w2vKMWQ .vadd { stroke:#4C8316; stroke-width:3.4; }
#w2vKMWQ .wdotlab { font-size:13px; font-weight:700; fill:#111; }
#w2vKMWQ .veclab { font-size:14px; font-weight:800; }
#w2vKMWQ .subbtn { fill:#fff; stroke:#1b1d26; stroke-width:1.3; rx:8; cursor:pointer; }
#w2vKMWQ .subbtn-d { fill:#f3f3f3; stroke:#cfccc6; stroke-width:1.3; rx:8; }
#w2vKMWQ .subbtn-t { font-size:14px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .subbtn-t.dim { fill:#cfccc6; }
#w2vKMWQ .subcap { font-size:14px; fill:#5E5850; text-anchor:middle; font-weight:700; }
#w2vKMWQ .btn { fill:#1b1d26; rx:12; cursor:pointer; }
#w2vKMWQ .btn-secondary { fill:#fff; stroke:#1b1d26; stroke-width:1.2; rx:12; cursor:pointer; }
#w2vKMWQ .btn-text { font-size:18px; font-weight:800; fill:#fff; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
#w2vKMWQ .btn-text-secondary { font-size:22px; font-weight:800; fill:#1b1d26; text-anchor:middle; dominant-baseline:middle; pointer-events:none; }
</style><defs>
<marker id="kmGender" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#3576C0"></path></marker>
<marker id="kmRoyal" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#C0504D"></path></marker>
<marker id="kmPca" markerHeight="9" markerUnits="strokeWidth" markerWidth="9" orient="auto" refX="7" refY="4.5"><path d="M0,1 L8,4.5 L0,8 z" fill="#bdb9b2"></path></marker>
<marker id="kmOp" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#6C3FC5"></path></marker>
<marker id="kmAdd" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#4C8316"></path></marker>
<marker id="kmFaint" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#cfccc6"></path></marker>
<marker id="kmKing" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#2B5F9E"></path></marker>
<marker id="kmMan" markerHeight="8" markerUnits="strokeWidth" markerWidth="8" orient="auto" refX="6" refY="4"><path d="M0,1 L7,4 L0,7 z" fill="#C29E08"></path></marker>
</defs><g data-key="s0" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vop" marker-end="url(#kmOp)"></line><text x="452" y="296" class="veclab" fill="#6C3FC5">king − man</text><line x1="227.5" y1="390" x2="287.5" y2="240" class="vop" marker-end="url(#kmOp)"></line><text x="118" y="250" class="veclab" fill="#6C3FC5">queen − woman</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="287.5" cy="240" r="3.2" fill="#111"></circle><text x="279.5" y="236" class="wdotlab" text-anchor="end">queen</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Both differences are equal and parallel → one “direction of royalty”.</text><text x="60" y="538" class="body">king is to man as queen is to woman.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="3.2" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="3.2" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="3.2" marker-end="url(#kmAdd)"></line><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Three words as vectors: king (blue), man (orange), woman (green).</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vop" marker-end="url(#kmOp)"></line><text x="452" y="300" class="veclab" fill="#6C3FC5">king − man</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">The difference king − man: an arrow from man to king.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="362.5" y1="397.5" x2="422.5" y2="247.5" class="vghost" marker-end="url(#kmOp)"></line><line x1="362.5" y1="397.5" x2="340" y2="330" class="vmove"></line><line x1="422.5" y1="247.5" x2="400" y2="180" class="vmove"></line><text x="452" y="300" class="veclab" fill="#6C3FC5" opacity="0.45">king − man</text><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">Move the same vector to the origin (its length and direction do not change).</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><line x1="400" y1="180" x2="287.5" y2="240" class="vadd" marker-end="url(#kmAdd)"></line><text x="313.75" y="200" class="veclab" fill="#4C8316">+ woman</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">From its end, add woman (the green arrow).</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s5" data-only="1">
<g id="scene"><line x1="340" y1="146" x2="340" y2="476" class="axdash"></line><line x1="150" y1="330" x2="640" y2="330" class="axdash"></line><circle cx="340" cy="330" r="6" fill="#fff" stroke="#6C3FC5" stroke-width="3"></circle><line x1="340" y1="330" x2="422.5" y2="247.5" stroke="#2B5F9E" stroke-width="1.6" marker-end="url(#kmKing)"></line><line x1="340" y1="330" x2="362.5" y2="397.5" stroke="#C29E08" stroke-width="1.6" marker-end="url(#kmMan)"></line><line x1="340" y1="330" x2="227.5" y2="390" stroke="#4C8316" stroke-width="1.6" marker-end="url(#kmAdd)"></line><line x1="340" y1="330" x2="400" y2="180" class="vop" marker-end="url(#kmOp)"></line><text x="410" y="255" class="veclab" fill="#6C3FC5">king − man</text><line x1="400" y1="180" x2="287.5" y2="240" class="vadd" marker-end="url(#kmAdd)"></line><text x="313.75" y="200" class="veclab" fill="#4C8316">+ woman</text><circle cx="287.5" cy="240" r="9" fill="none" stroke="#6C3FC5" stroke-width="2.4"></circle><circle cx="287.5" cy="240" r="3.2" fill="#111"></circle><text x="275.5" y="234" class="veclab" fill="#5E8F1A">queen ✓</text><circle cx="422.5" cy="247.5" r="3.2" fill="#111"></circle><text x="430.5" y="243.5" class="wdotlab" text-anchor="start">king</text><circle cx="362.5" cy="397.5" r="3.2" fill="#111"></circle><text x="370.5" y="413.5" class="wdotlab" text-anchor="start">man</text><circle cx="227.5" cy="390" r="3.2" fill="#111"></circle><text x="219.5" y="394" class="wdotlab" text-anchor="end">woman</text><text x="60" y="512" class="note">The end of the chain lands exactly on queen → king − man + woman ≈ queen.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s6" data-only="1">
<g id="scene"><line x1="344" y1="430" x2="616" y2="430" stroke="#3576C0" stroke-width="3" marker-end="url(#kmGender)"></line><line x1="384" y1="200" x2="656" y2="200" stroke="#3576C0" stroke-width="3" marker-end="url(#kmGender)"></line><line x1="306" y1="408" x2="362" y2="222" stroke="#C0504D" stroke-width="3" marker-end="url(#kmRoyal)"></line><line x1="654" y1="408" x2="678" y2="222" stroke="#C0504D" stroke-width="3" marker-end="url(#kmRoyal)"></line><text x="300" y="436" class="pword" fill="#111">man</text><text x="660" y="436" class="pword" fill="#111">woman</text><text x="340" y="206" class="pword" fill="#4C8316">king</text><text x="700" y="206" class="pword" fill="#4C8316">queen</text><text x="480" y="455" class="glabel" fill="#3576C0" text-anchor="middle">− man + woman (gender change)</text><text x="230" y="315" class="glabel" fill="#C0504D" text-anchor="middle">royalty</text><text x="60" y="510" class="body">king + (woman − man) = queen: the same “gender” shift leads from king to queen.</text><text x="60" y="538" class="note">Other analogies work the same way: plurals (king→kings ∥ queen→queens), capitals, verb tenses.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g><g data-key="s7" data-only="1">
<g id="scene"><line x1="190" y1="118" x2="190" y2="440" class="axisln"></line><line x1="190" y1="440" x2="790" y2="440" class="axisln"></line><line x1="190" y1="440" x2="190" y2="445" class="axisln"></line><text x="190" y="458" class="tick" text-anchor="middle">-2</text><line x1="185" y1="440" x2="190" y2="440" class="axisln"></line><text x="181" y="444" class="tick" text-anchor="end">-2</text><line x1="340" y1="440" x2="340" y2="445" class="axisln"></line><text x="340" y="458" class="tick" text-anchor="middle">-1</text><line x1="185" y1="359.5" x2="190" y2="359.5" class="axisln"></line><text x="181" y="363.5" class="tick" text-anchor="end">-1</text><line x1="490" y1="440" x2="490" y2="445" class="axisln"></line><text x="490" y="458" class="tick" text-anchor="middle">0</text><line x1="185" y1="279" x2="190" y2="279" class="axisln"></line><text x="181" y="283" class="tick" text-anchor="end">0</text><line x1="640" y1="440" x2="640" y2="445" class="axisln"></line><text x="640" y="458" class="tick" text-anchor="middle">1</text><line x1="185" y1="198.5" x2="190" y2="198.5" class="axisln"></line><text x="181" y="202.5" class="tick" text-anchor="end">1</text><line x1="790" y1="440" x2="790" y2="445" class="axisln"></line><text x="790" y="458" class="tick" text-anchor="middle">2</text><line x1="185" y1="118" x2="190" y2="118" class="axisln"></line><text x="181" y="122" class="tick" text-anchor="end">2</text><path d="M374,134.1 L649,142.15" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="370" cy="134.1" r="2.6" class="pcaPt"></circle><circle cx="655" cy="142.15" r="2.6" class="pcaPt"></circle><text x="364" y="138.1" class="pcaCountry" text-anchor="end">China</text><text x="661" y="146.15" class="pcaCapital" text-anchor="start">Beijing</text><path d="M359,158.25 L664,190.45" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="355" cy="158.25" r="2.6" class="pcaPt"></circle><circle cx="670" cy="190.45" r="2.6" class="pcaPt"></circle><text x="349" y="162.25" class="pcaCountry" text-anchor="end">Russia</text><text x="676" y="194.45" class="pcaCapital" text-anchor="start">Moscow</text><path d="M299,279 L649,311.2" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="295" cy="279" r="2.6" class="pcaPt"></circle><circle cx="655" cy="311.2" r="2.6" class="pcaPt"></circle><text x="289" y="283" class="pcaCountry" text-anchor="end">Germany</text><text x="661" y="315.2" class="pcaCapital" text-anchor="start">Berlin</text><path d="M284,287.05 L649,319.25" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="280" cy="287.05" r="2.6" class="pcaPt"></circle><circle cx="655" cy="319.25" r="2.6" class="pcaPt"></circle><text x="274" y="291.05" class="pcaCountry" text-anchor="end">France</text><text x="661" y="323.25" class="pcaCapital" text-anchor="start">Paris</text><path d="M254,355.475 L634,391.7" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="250" cy="355.475" r="2.6" class="pcaPt"></circle><circle cx="640" cy="391.7" r="2.6" class="pcaPt"></circle><text x="244" y="359.475" class="pcaCountry" text-anchor="end">Spain</text><text x="646" y="395.7" class="pcaCapital" text-anchor="start">Madrid</text><path d="M239,391.7 L626.5,399.75" class="pcaArrow" marker-end="url(#kmPca)"></path><circle cx="235" cy="391.7" r="2.6" class="pcaPt"></circle><circle cx="632.5" cy="399.75" r="2.6" class="pcaPt"></circle><text x="229" y="395.7" class="pcaCountry" text-anchor="end">Portugal</text><text x="638.5" y="403.75" class="pcaCapital" text-anchor="start">Lisbon</text><text x="60" y="498" class="note">The country → capital arrows are almost parallel: the shift “capital of” is the same for all.</text><text x="60" y="526" class="body">Summary: word meaning is written as geometry; closeness and analogies show in the vectors.</text><text x="120" y="582" class="foot">the axes are an illustration (after “The Illustrated Word2Vec”); real dimensions have no names</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · diagram</div>
      <h4>The same words as arrows from the origin</h4>
      <p>The difference king − man equals queen − woman</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · diagram</div>
      <h4>Adding arrows: king − man + woman → queen (frame 1 of 5)</h4>
      <p>“Tail to head”</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · diagram</div>
      <h4>Adding arrows: king − man + woman → queen (frame 2 of 5)</h4>
      <p>“Tail to head”</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · diagram</div>
      <h4>Adding arrows: king − man + woman → queen (frame 3 of 5)</h4>
      <p>“Tail to head”</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · diagram</div>
      <h4>Adding arrows: king − man + woman → queen (frame 4 of 5)</h4>
      <p>“Tail to head”</p>
    </div>
    <div class="step-panel" data-on="s5" data-focus="s5">
      <div class="step-kicker">Step 6 · diagram</div>
      <h4>Adding arrows: king − man + woman → queen (frame 5 of 5)</h4>
      <p>“Tail to head”</p>
    </div>
    <div class="step-panel" data-on="s6" data-focus="s6">
      <div class="step-kicker">Step 7 · diagram</div>
      <h4>Why it works: parallel arrows</h4>
      <p>“− man + woman”: the same shift for any pair; an analogy = a parallelogram</p>
    </div>
    <div class="step-panel" data-on="s7" data-focus="s7">
      <div class="step-kicker">Step 8 · diagram</div>
      <h4>The same shift for a whole class of words</h4>
      <p>Country → capital: the same direction for all pairs (PCA projection)</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The diagram explains the idea of a shift on made-up axes; real vector dimensions have no names.</p>

<div class="stage" id="stageC14" tabindex="0">
  <div class="stage-figure">
<svg id="analogyNumViz" data-part="" viewBox="0 121 960 428" role="img" aria-label="Step-by-step numeric example: how analogies are tested"><style>
#analogyNumViz { background:#ffffff; font-family:Helvetica, Arial, sans-serif; }
#analogyNumViz .note { fill:#5E5850; font-size:15px; }
#analogyNumViz .note-em { fill:#4d7a14; font-size:15px; font-weight:700; }
#analogyNumViz .caption-red { fill:#C30B0A; font-size:15px; }
#analogyNumViz .lbl-b { fill:#111111; font-size:16px; font-weight:700; }
#analogyNumViz .mono { font-family:'Courier New', Courier, monospace; font-size:15px; fill:#111111; }
#analogyNumViz .tick { font-family:'Courier New', Courier, monospace; font-size:11.5px; fill:#5E5850; text-anchor:middle; }
#analogyNumViz .box { fill:#FAFAFA; stroke:#E2DFDA; stroke-width:1.2; }
#analogyNumViz .box-grn { fill:#F0FAF0; stroke:#73B222; stroke-width:1.4; }
#analogyNumViz .box-red { fill:#FFF4F4; stroke:#C30B0A; stroke-width:1.4; }
#analogyNumViz .bar { fill:#A9CDEE; stroke:#3576C0; stroke-width:1.2; }
#analogyNumViz .bar-keep { fill:#D6EEB4; stroke:#5A8C1C; stroke-width:1.4; }
</style><g data-key="s0" data-only="1">
<g id="scene"><rect x="60" y="140" width="840" height="180" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">Sample questions from the set</text>
<text x="88" y="228" class="mono">good : better = rough : ?</text>
<text x="88" y="264" class="mono">see : saw = return : ?</text>
<text x="88" y="300" class="mono">Switzerland : Swiss = Cambodia : ?</text>
<text x="60" y="376" class="note">The right answer is known in advance, so the metric is simple: the share of questions</text>
<text x="60" y="408" class="note">where the nearest word by cosine is exactly the right one.</text>
<text x="60" y="456" class="note-em">The model was given no grammar rules, only vectors from the corpus.</text></g>
</g><g data-key="s1" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="200" rx="12" class="box-grn"></rect>
<text x="88" y="186" class="lbl-b">y = x(b) − x(a) + x(c)</text>
<text x="88" y="230" class="note">shapes: all vectors are 1 × D</text>
<text x="88" y="266" class="note">subtraction gives a direction,</text>
<text x="88" y="302" class="note">addition moves it to c</text>
<rect x="500" y="140" width="400" height="200" rx="12" class="box"></rect>
<text x="528" y="186" class="lbl-b">answer = argmax cos(x(w), y)</text>
<text x="528" y="230" class="note">go through the whole |V| × D table</text>
<text x="528" y="266" class="note">and take the nearest word,</text>
<text x="528" y="302" class="note">excluding a, b and c</text>
<text x="60" y="400" class="note">With a vocabulary of 82 000 words that is 82 000 cosines per question, but it is instant:</text>
<text x="60" y="432" class="note">a single matrix-vector multiplication.</text>
<text x="60" y="480" class="note-em">Nothing is trained here: we test the geometry of ready-made vectors.</text></g>
</g><g data-key="s2" data-only="1">
<g id="scene"><line x1="90" y1="460" x2="900" y2="460" style="stroke:#5E5850;stroke-width:1.6"></line><rect x="110" y="370.4" width="80" height="89.60000000000001" rx="4" class="bar"></rect><text x="150" y="360.4" class="tick">12.8 %</text><text x="150" y="482" class="tick">LSA-80</text><rect x="220" y="344.5" width="80" height="115.5" rx="4" class="bar"></rect><text x="260" y="334.5" class="tick">16.5 %</text><text x="260" y="482" class="tick">LSA-320</text><rect x="330" y="380.9" width="80" height="79.10000000000001" rx="4" class="bar"></rect><text x="370" y="370.9" class="tick">11.3 %</text><text x="370" y="482" class="tick">LSA-640</text><text x="90" y="150" class="note">Three models trained on the same corpus; only the number of directions differs.</text>
<text x="90" y="182" class="caption-red">Going from 80 to 640 does not help: at 640 the result is even worse than at 80.</text>
<text x="90" y="530" class="note">Share of correct answers on the syntactic part of the set, 8000 questions.</text></g>
</g><g data-key="s3" data-only="1">
<g id="scene"><line x1="90" y1="460" x2="900" y2="460" style="stroke:#5E5850;stroke-width:1.6"></line><rect x="110" y="370.4" width="80" height="89.60000000000001" rx="4" class="bar"></rect><text x="150" y="360.4" class="tick">12.8 %</text><text x="150" y="482" class="tick">LSA-80</text><rect x="220" y="344.5" width="80" height="115.5" rx="4" class="bar"></rect><text x="260" y="334.5" class="tick">16.5 %</text><text x="260" y="482" class="tick">LSA-320</text><rect x="330" y="380.9" width="80" height="79.10000000000001" rx="4" class="bar"></rect><text x="370" y="370.9" class="tick">11.3 %</text><text x="370" y="482" class="tick">LSA-640</text><rect x="440" y="346.6" width="80" height="113.39999999999999" rx="4" class="bar-keep"></rect><text x="480" y="336.6" class="tick">16.2 %</text><text x="480" y="482" class="tick">RNN-80</text><rect x="550" y="260.5" width="80" height="199.5" rx="4" class="bar-keep"></rect><text x="590" y="250.5" class="tick">28.5 %</text><text x="590" y="482" class="tick">RNN-320</text><rect x="660" y="217.1" width="80" height="242.9" rx="4" class="bar-keep"></rect><text x="700" y="207.1" class="tick">34.7 %</text><text x="700" y="482" class="tick">RNN-640</text><rect x="770" y="182.8" width="80" height="277.2" rx="4" class="bar-keep"></rect><text x="810" y="172.8" class="tick">39.6 %</text><text x="810" y="482" class="tick">RNN-1600</text><text x="90" y="150" class="note">The same corpus, the same questions, the same cosine test.</text>
<text x="90" y="182" class="note-em">Only the way differs: counting statistics against training by prediction.</text>
<text x="90" y="530" class="note">Values from the paper by Mikolov, Yih and Zweig (2013).</text></g>
</g><g data-key="s4" data-only="1">
<g id="scene"><rect x="60" y="140" width="400" height="200" rx="12" class="box"></rect>
<text x="88" y="186" class="lbl-b">What works</text>
<text x="88" y="228" class="note">Relations expressed</text>
<text x="88" y="264" class="note">by the same shift:</text>
<text x="88" y="300" class="note">word forms, country and language.</text>
<rect x="500" y="140" width="400" height="200" rx="12" class="box-red"></rect>
<text x="528" y="186" class="lbl-b">What does not work</text>
<text x="528" y="228" class="note">Rare words, polysemy,</text>
<text x="528" y="264" class="note">relations expressed</text>
<text x="528" y="300" class="note">differently in the corpus.</text>
<rect x="60" y="380" width="840" height="140" rx="12" class="box-grn"></rect>
<text x="88" y="424" class="lbl-b">Where this article stops</text>
<text x="88" y="464" class="note">Everything we computed came from the co-occurrence matrix without a single training step.</text>
<text x="88" y="496" class="note">The right half of the chart is another line: there the numbers are trained by gradient.</text></g>
</g></svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="s0" data-focus="s0">
      <div class="step-kicker">Step 1 · numeric example</div>
      <h4>How analogies are tested</h4>
      <p>A set of 8000 questions of the form “a is to b as c is to ?”</p><p class="stage-context">The shares of correct answers are from the 2013 paper; training corpus of 320 million words, vocabulary of 82 thousand.</p>
    </div>
    <div class="step-panel" data-on="s1" data-focus="s1">
      <div class="step-kicker">Step 2 · numeric example</div>
      <h4>The calculation itself</h4>
      <p>Three vectors are added, then the whole vocabulary is searched</p>
    </div>
    <div class="step-panel" data-on="s2" data-focus="s2">
      <div class="step-kicker">Step 3 · numeric example</div>
      <h4>The result of matrix decomposition</h4>
      <p>LSA on 320 million words: 12.8 %, 16.5 %, 11.3 % at different dimensions</p>
    </div>
    <div class="step-panel" data-on="s3" data-focus="s3">
      <div class="step-kicker">Step 4 · numeric example</div>
      <h4>For comparison: trained vectors</h4>
      <p>For the language model’s vectors a higher dimension helps: 16.2 → 39.6 %</p>
    </div>
    <div class="step-panel" data-on="s4" data-focus="s4">
      <div class="step-kicker">Step 5 · numeric example</div>
      <h4>What follows from this</h4>
      <p>Analogies come from regularities of the corpus</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p class="stage-hint">The cosine test trains nothing: it measures the geometry of ready-made vectors.</p>

<p>Both groups of bars show vectors obtained from the same text; the way they are obtained differs. This is where our article stops: from here on, vectors are trained by gradient instead of being computed from statistics.</p>

<div class="callout"><strong>Takeaway of this part:</strong> an analogy corresponds to a parallelogram in the vector space. It works exactly as far as the relation is expressed in the corpus by the same shift; nowhere did we set the rule “king is to man as queen is to woman”.</div>

---

## Part 8. From diagrams to code

<p>
  The whole path of the article fits into a few lines of NumPy. The full version is in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">the Colab notebook</a>; the output below is real and matches the tables of parts 3–6. The first piece builds the word × context matrix with a ±2 window.
</p>

```python
X = np.zeros((len(V), len(V)), int)
for s in CORPUS:
    t = s.split()
    for i, w in enumerate(t):
        for j in range(max(0, i - 2), min(len(t), i + 3)):
            if j != i:
                X[ix[w], ix[t[j]]] += 1
print("sum", X.sum(), " zeros", (X == 0).sum(), "of", X.size)
print("cat:", X[ix["cat"]])

def cos(a, b):
    return a @ b / np.linalg.norm(a) / np.linalg.norm(b)
print("cos(cat, dog) =", round(cos(X[ix["cat"]], X[ix["dog"]]), 4), " cos(cat, mat) =", round(cos(X[ix["cat"]], X[ix["mat"]]), 4))

# output:
# sum 192  zeros 63 of 121
# cat: [4 3 0 0 0 0 0 3 3 0 5]
# cos(cat, dog) = 0.9853  cos(cat, mat) = 0.7454
```

<p>
  The second turns counts into PPMI (part 5).
</p>

```python
N = X.sum()
Nw = X.sum(axis=1)                                          # N(w) = N(c): the matrix is symmetric
with np.errstate(divide="ignore"):
    PMI = np.log2(X * N / np.outer(Nw, Nw))                 # log2(actual / expected)
PPMI = np.where(X > 0, np.maximum(PMI, 0), 0)
print("PPMI(mat, on) =", PPMI[ix["mat"], ix["on"]].round(4), " PPMI(cat, the) =", PPMI[ix["cat"], ix["the"]].round(4))
print("zeros after the cutoff:", (PPMI == 0).sum())

# output:
# PPMI(mat, on) = 2.0  PPMI(cat, the) = 0.8301
# zeros after the cutoff: 67
```

<p>
  The third decomposes PPMI and keeps three directions. The cosine of fish and bone grows from 0.8078 to 1.0000, as in the table of part 5.
</p>

```python
U, S, Vt = np.linalg.svd(PPMI)
print("singular values:", S.round(4))
d = 3
W = U[:, :d] * S[:d]                                        # word vector = a row of U_d · Σ_d
print("share (sum of squares) of the first three:", (S[:d] ** 2).sum() / (S ** 2).sum())
for a, b in [("cat", "dog"), ("fish", "bone"), ("ate", "sat")]:
    print(f"cos({a}, {b}): PPMI {cos(PPMI[ix[a]], PPMI[ix[b]]):.4f} -> d = 3: {cos(W[ix[a]], W[ix[b]]):.4f}")

# output:
# singular values: [4.1897 3.5331 2.945  2.8802 1.4504 1.4504 1.0249 0.8054 0.5019 0.     0.    ]
# share (sum of squares) of the first three: 0.7281231889295613
# cos(cat, dog): PPMI 0.9292 -> d = 3: 1.0000
# cos(fish, bone): PPMI 0.8078 -> d = 3: 1.0000
# cos(ate, sat): PPMI 0.2760 -> d = 3: 0.2625
```

<p>
  The fourth switches the context to a document and applies tf-idf weights: this is LSA from part 6.
</p>

```python
T = np.array([[s.split().count(w) for s in CORPUS] for w in V])   # 11 words × 12 documents
df = (T > 0).sum(axis=1)
idf = np.log(len(CORPUS) / df)
A = T * idf[:, None]
print("idf:", {w: round(float(x), 4) for w, x in zip(V, idf)})
Ua, Sa, _ = np.linalg.svd(A)
Wl = Ua[:, :3] * Sa[:3]
print("LSA singular values:", Sa.round(4))
print("cos(cat, dog) in LSA:", round(cos(Wl[ix["cat"]], Wl[ix["dog"]]), 4))

# output:
# idf: {'a': 0.6931, 'ate': 0.6931, 'bone': 1.3863, 'cat': 0.6931, 'dog': 0.6931, 'fish': 1.3863, 'mat': 1.3863, 'on': 0.6931, 'sat': 0.6931, 'sofa': 1.3863, 'the': 0.6931}
# LSA singular values: [4.9645 3.5511 3.1539 2.511  2.1648 1.5307 0.     0.     0.     0.     0.    ]
# cos(cat, dog) in LSA: 1.0
```

<div class="callout">
  <strong>Key point of this part:</strong> count-based word vectors are built without training: count the neighbors in a window, weight the cells with PPMI or tf-idf, and compress the matrix with <code>np.linalg.svd</code>, keeping the rows of <span class="math-inline" data-tex="U_d\Sigma_d"></span>.
</div>

---

## Part 9. What you should be able to reproduce from memory

<p>A word vector here comes out of counted statistics. We covered the whole path on one corpus of twelve sentences: from the <code>11 × 3</code> table and sparse one-hot to the <code>11 × 11</code> co-occurrence matrix, its weighting and its compression back to <code>11 × 3</code>.</p>

<ul class="end-list">
<li><strong>A lookup</strong> picks a row from a <code>V × D</code> table; it is the same as multiplying a one-hot <code>1 × V</code> by <code>V × D</code>, only without 30 multiplications by zero.</li>
<li><strong>One-hot</strong> stores an identifier: the dot product of any two different words is 0, the distance is always √2 = 1.4142.</li>
<li><strong>The distributional hypothesis</strong> turns neighbors into numbers: a <code>1 × 11</code> profile gives cos(cat, dog) = 0.9853 against cos(cat, mat) = 0.7454.</li>
<li><strong>The word × context matrix</strong> collects all profiles at once: 121 cells, 63 of them zeros, 192 pairs; with a vocabulary of 50 000 the same matrix would have 2.5 billion cells.</li>
<li><strong>PMI and PPMI</strong> separate the link from frequency: PMI(mat, on) = 2.0000 with three co-occurrences, while PMI(cat, the) = 0.8301 with five; the false similarity cat–the falls from 0.4750 to 0.2250.</li>
<li><strong>Truncated decomposition</strong> compresses <code>11 × 11</code> to <code>11 × 3</code>, keeping 72.81 % of the variance, and strengthens the signal: fish and bone were never neighbors, but they get a cosine of 1.0000 through shared neighbors.</li>
<li><strong>LSA and tf-idf</strong>: the same technique with a document instead of a window, an <code>11 × 12</code> matrix, idf = ln(12/df) and a different definition of similarity at the output.</li>
<li><strong>An analogy</strong> corresponds to a parallelogram in the resulting space: it works exactly as far as the relation is expressed in the corpus by the same shift.</li>
</ul>

<div class="callout">
  <strong>The next step:</strong> stop counting statistics and train the same numbers by gradient while solving the task of predicting the context. word2vec, CBOW, skip-gram, negative sampling and GloVe are explained in <a href="article.html?slug=word2vec-from-zero">the article about word2vec</a>, which also shows that training arrives at the same PMI matrix.
</div>

<p class="tiny">
  The corpus of twelve sentences was made up for the example; all the numbers in the article are computed on it and repeated in <a href="https://colab.research.google.com/github/teshebayev/teshebayev.github.io/blob/main/content/articles/llm/notebooks/word-vectors-count-based.ipynb">the notebook</a>. The example with colors and technical report titles is illustrative. LSA: S. Deerwester et al., 1990; PPMI and SVD: J. Bullinaria, J. Levy, 2007.
</p>
