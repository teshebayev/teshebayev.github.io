<style>
  .prose .stage-notes { min-height: 150px; }
  .stage-figure .katex svg { height: inherit; min-width: 0; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
</style>


<p class="lead">The full path through the classic encoder–decoder Transformer: how tokens turn into vectors, receive positions, pass through the encoder and several kinds of attention, and how the decoder then turns the final vectors into a distribution over the vocabulary.</p>

<p>From bottom to top, a <strong>sequence of vectors of the same width</strong> runs through the whole Transformer: as many rows as there are tokens, and exactly <code>d_model</code> numbers in each row. The blocks of the architecture mix these rows with each other and recompute the numbers inside them in different ways, while the shape of the stream stays the same.</p>

<p>Because the shape is constant, the model can be built from repeating layers: an encoder layer can be stacked six times in a row, since its output has the same shape as its input. So in every chapter it helps to ask the same three questions: <em>what came in</em>, <em>what was done to it</em>, and <em>what shape came out</em>.</p>

<p>One example runs through the whole article: <strong>You are welcome → De nada</strong>, a translation from English into Spanish. To keep things simple, we count words as separate tokens; &lt;START&gt; and &lt;END&gt; mark the beginning and the end, and PAD is used only in the examples with length padding. The dimensions are toy-sized on purpose: <code>d_model = 4</code> in most chapters and <code>d_model = 8</code> where the vector has to be split between attention heads. The formulas are the same as in a real model, but here all the numbers fit on the screen.</p>

<table class="shape-table">
  <tr><th>Notation</th><th>What it is</th><th>In this article’s examples</th></tr>
  <tr><td><code>B</code></td><td>batch size: how many sentences we process at once</td><td>1; in the chapter on dimensions, 5</td></tr>
  <tr><td><code>L</code>, <code>T</code></td><td>length of the input and target sequences in tokens</td><td>3 at the input (4 with PAD), 3 at the output with &lt;END&gt;</td></tr>
  <tr><td><code>d_model</code></td><td>width of the main stream, which is also the length of a token vector</td><td>4; in the multi-head chapter, 8</td></tr>
  <tr><td><code>|V|</code></td><td>vocabulary size</td><td>4 words in Chapter 10</td></tr>
  <tr><td><code>h</code>, <code>d_k</code></td><td>number of attention heads and the width of one head, <code>d_k = d_model / h</code></td><td>2 heads of 4 coordinates each</td></tr>
</table>

<div class="semantic-key">
  <span><i class="sk-blue"></i>vectors and the main stream</span> <span><i class="sk-yellow"></i>position and intermediate transformations</span> <span><i class="sk-red"></i>attention, connections and masks</span> <span><i class="sk-green"></i>result and output</span>
</div>

<div class="callout-blue"><strong>How to use the interactives:</strong> in the chapters, the first step of each scene shows the whole transformer and highlights the block we are talking about. From the second step on, the overview goes away and only the block itself stays on the screen, one idea per step. The ← → keys work when the scene is in focus.</div>

<h2 id="overview">Overview. The encoder, the decoder and the path of a translation</h2>

<p>From the outside, a translation transformer looks like a black box: “You are welcome” goes in, “De nada” comes out. Inside, it is split into two halves with different roles. We start with these roles, without formulas: each later chapter describes a piece of one of the halves.</p>

<h3>What the encoder does</h3>

<p><strong>The encoder reads.</strong> It receives the whole source sentence at once, with no left-to-right reading order, and outputs one vector per source token. The number of vectors does not change: three tokens in, three vectors out. The content changes: after the encoder, the vector of “welcome” knows that it is part of “You are welcome”, and it differs from the vector of the same word in “a warm welcome”. Information about the context is added to each token’s vector.</p>

<p>To do this, the encoder repeats N layers of the same design. In each layer, self-attention lets the tokens look at each other, and Feed Forward recomputes each vector separately. There are almost no limits on connections: any word can look at any other word, and only the service token PAD is hidden. The result is called the <strong>encoder memory</strong> <code>H<sup>N</sup></code>, a matrix of shape <code>[L, d]</code>. The encoder never outputs words: only the decoder uses its output. It runs once per sentence, no matter how many tokens have to be generated later.</p>

<h3>What the decoder does</h3>

<p><strong>The decoder writes.</strong> It has two inputs: the encoder memory and the part of the translation that is already written, starting with the service token <code>&lt;START&gt;</code>. Its output is a vector for each position, which Linear and softmax turn into a distribution over the vocabulary for the next token.</p>

<p>Each decoder layer asks three questions in a row. <em>What have I already said?</em> Masked self-attention looks at its own prefix but never ahead. <em>What was in the source?</em> Cross-attention builds queries from the decoder’s own state and takes keys and values from the encoder memory; this is the only place where the two languages meet. <em>How do I process this?</em> That is the job of Feed Forward, as in the encoder. At inference the decoder works in a loop: the chosen word is appended to its input, and it runs again until it outputs <code>&lt;END&gt;</code>. In training, the correct translation is fed in all at once, shifted to the right, and the causal mask keeps positions from peeking at the answer.</p>

<table class="shape-table">
  <tr><th></th><th>Encoder</th><th>Decoder</th></tr>
  <tr><td>what it receives</td><td>the whole source sentence</td><td>the encoder memory and the prefix written so far</td></tr>
  <tr><td>what it looks at</td><td>all source tokens</td><td>its own past tokens and the whole source</td></tr>
  <tr><td>sublayers per layer</td><td>2: self-attention, Feed Forward</td><td>3: masked self-attention, cross-attention, Feed Forward</td></tr>
  <tr><td>masks</td><td>PAD only</td><td>PAD and causal (the future)</td></tr>
  <tr><td>output</td><td>memory <code>H<sup>N</sup></code>, <code>[L, d]</code></td><td><code>[T, d]</code> → Linear → word probabilities</td></tr>
  <tr><td>how many times it runs</td><td>once per sentence</td><td>at inference, once per new token</td></tr>
</table>

<div class="callout-yellow"><strong>Not the only design:</strong> encoder–decoder is the classic form, described in the paper “Attention Is All You Need”. Models like BERT kept only the encoder stack (text understanding), and the GPT family kept only the decoder without cross-attention (generation). Once you know the full diagram, both halves need no new concepts.</div>

<p>Let’s see how these two halves fit together into one model.</p>

<div class="stage" id="stageOv" tabindex="0">
  <div class="stage-figure">
<svg id="ov" viewBox="0 0 960 560" role="img" aria-label="Overview: the transformer from the outside, then the encoder, the memory, the decoder, the output and generation">
  <style>
    #ov { font-family: Helvetica, Arial, sans-serif; }
    #ov text { fill: #111111; }
    #ov .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ov .offt { fill: #A29C92; font-size: 14px; }
    #ov .offs { fill: #A29C92; font-size: 12px; }
    #ov .is-focus .offt, #ov .is-focus .offs { font-weight: 400; }
    #ov .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ov .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ov .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ov .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ov .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ov .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ov .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ov .lbl { font-size: 15px; }
    #ov .lbl-b { font-size: 15px; font-weight: 700; }
    #ov .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ov .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ov .cap { font-size: 13px; fill: #5E5850; }
    #ov .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ov .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ov .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ov .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ov .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ov .band-y { fill: #FFF3C4; }
    #ov .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ov-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ov-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ov-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="ov-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ov-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ov-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="h_enc" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h_mem" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ov-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h_dec" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ov-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h_out" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ov-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>

  </g>
  <g data-key="bb" data-only="1"><rect x="80" y="230" width="220" height="60" rx="10" class="chip"/><text x="190" y="266" class="lbl-b" text-anchor="middle">You are welcome</text><text x="190" y="316" class="cap" text-anchor="middle">3 tokens in</text><path d="M306 260 H372" class="edge" marker-end="url(#ov-arw)"/><rect x="380" y="190" width="200" height="140" rx="16" fill="#F7F6F2" stroke="#5E5850" stroke-width="2"/><text x="480" y="266" class="lbl-b" text-anchor="middle" style="font-size:18px">Transformer</text><path d="M586 260 H652" class="edge" marker-end="url(#ov-arw)"/><rect x="660" y="230" width="220" height="60" rx="10" class="bg"/><text x="770" y="266" class="lbl-b" text-anchor="middle">De nada</text><text x="770" y="316" class="cap" text-anchor="middle">2 tokens + &lt;END&gt;: its own length</text><text x="480" y="420" class="cap" text-anchor="middle">from the outside it is an ordinary seq2seq model: a sequence in, a sequence out</text></g>
  <g data-key="loop" data-only="1"><text x="80" y="90" class="ttl">generation: the decoder runs again after every token</text><text x="80" y="130" class="cap">step</text><text x="180" y="130" class="cap">decoder input</text><text x="620" y="130" class="cap">predicted</text><text x="80" y="180" class="lbl-b">1</text><rect x="180" y="150" width="130" height="44" rx="8" class="chip"/><text x="245" y="178" class="lbl" text-anchor="middle">&lt;START&gt;</text><path d="M320 172 H612" class="edge" marker-end="url(#ov-arw)"/><rect x="620" y="150" width="200" height="44" rx="8" class="bg"/><text x="720" y="178" class="lbl-b" text-anchor="middle">De</text><path d="M720 198 C 720 216, 320 210, 385 228" class="edge-y" marker-end="url(#ov-arwy)"/><text x="80" y="260" class="lbl-b">2</text><rect x="180" y="230" width="130" height="44" rx="8" class="chip"/><text x="245" y="258" class="lbl" text-anchor="middle">&lt;START&gt;</text><rect x="320" y="230" width="130" height="44" rx="8" class="by"/><text x="385" y="258" class="lbl" text-anchor="middle">De</text><path d="M460 252 H612" class="edge" marker-end="url(#ov-arw)"/><rect x="620" y="230" width="200" height="44" rx="8" class="bg"/><text x="720" y="258" class="lbl-b" text-anchor="middle">nada</text><path d="M720 278 C 720 296, 460 290, 525 308" class="edge-y" marker-end="url(#ov-arwy)"/><text x="80" y="340" class="lbl-b">3</text><rect x="180" y="310" width="130" height="44" rx="8" class="chip"/><text x="245" y="338" class="lbl" text-anchor="middle">&lt;START&gt;</text><rect x="320" y="310" width="130" height="44" rx="8" class="chip"/><text x="385" y="338" class="lbl" text-anchor="middle">De</text><rect x="460" y="310" width="130" height="44" rx="8" class="by"/><text x="525" y="338" class="lbl" text-anchor="middle">nada</text><path d="M600 332 H612" class="edge" marker-end="url(#ov-arw)"/><rect x="620" y="310" width="200" height="44" rx="8" class="bg"/><text x="720" y="338" class="lbl-b" text-anchor="middle">&lt;END&gt;: stop</text><foreignObject x="80" y="400.82" width="622" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>the encoder runs only once: the memory <span data-tex="H^N"></span> is computed in advance and shared by all steps</span></div></foreignObject><text x="80" y="440" class="cap">in training all three rows are computed in one pass, thanks to the shift and the causal mask</text></g>
  <g data-key="same" data-only="1"><text x="80" y="90" class="ttl">same design, independent weights</text><rect x="120" y="440" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="445.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 1 · weights <span data-tex="\theta_1"></span></span></div></foreignObject><rect x="560" y="440" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="445.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 1 · weights <span data-tex="\varphi_1"></span></span></div></foreignObject><path d="M250 440 V426" class="edge" marker-end="url(#ov-arw)"/><path d="M690 440 V426" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="382" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="387.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 2 · weights <span data-tex="\theta_2"></span></span></div></foreignObject><rect x="560" y="382" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="387.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 2 · weights <span data-tex="\varphi_2"></span></span></div></foreignObject><path d="M250 382 V368" class="edge" marker-end="url(#ov-arw)"/><path d="M690 382 V368" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="324" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="329.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 3 · weights <span data-tex="\theta_3"></span></span></div></foreignObject><rect x="560" y="324" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="329.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 3 · weights <span data-tex="\varphi_3"></span></span></div></foreignObject><path d="M250 324 V310" class="edge" marker-end="url(#ov-arw)"/><path d="M690 324 V310" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="266" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="271.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 4 · weights <span data-tex="\theta_4"></span></span></div></foreignObject><rect x="560" y="266" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="271.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 4 · weights <span data-tex="\varphi_4"></span></span></div></foreignObject><path d="M250 266 V252" class="edge" marker-end="url(#ov-arw)"/><path d="M690 266 V252" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="208" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="213.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 5 · weights <span data-tex="\theta_5"></span></span></div></foreignObject><rect x="560" y="208" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="213.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 5 · weights <span data-tex="\varphi_5"></span></span></div></foreignObject><path d="M250 208 V194" class="edge" marker-end="url(#ov-arw)"/><path d="M690 208 V194" class="edge" marker-end="url(#ov-arw)"/><rect x="120" y="150" width="260" height="42" rx="8" class="bx"/><foreignObject x="152" y="155.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Encoder 6 · weights <span data-tex="\theta_6"></span></span></div></foreignObject><rect x="560" y="150" width="260" height="42" rx="8" class="bx"/><foreignObject x="592" y="155.1" width="196" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400"><span>Decoder 6 · weights <span data-tex="\varphi_6"></span></span></div></foreignObject><text x="420" y="300" class="cap">N = 6</text><text x="420" y="318" class="cap">in the original</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bb" data-focus="bb">
      <div class="step-kicker">Step 1 · the view from outside</div>
      <h4>A sequence in, a sequence out</h4>
      <p>An English sentence goes in, a Spanish one comes out. The output length is not known in advance and does not have to match the input length: the model decides when to stop by outputting <code>&lt;END&gt;</code>.</p>
    </div>
    <div class="step-panel" data-on="arch h_enc" data-focus="h_enc">
      <div class="step-kicker">Step 2 · the left half</div>
      <h4>The encoder reads the source sentence</h4>
      <p>Token IDs become vectors, the position is added to them, and then N encoder layers rewrite each vector taking the whole sentence into account. As many vectors come out as tokens went in.</p>
    </div>
    <div class="step-panel" data-on="arch h_mem" data-focus="h_mem">
      <div class="step-kicker">Step 3 · the bridge</div>
      <h4>The top encoder’s output serves as memory for the decoder</h4>
      <p>The encoder gives one vector per source token. The decoder knows nothing else about the source. The memory goes from the <em>top</em> encoder to <em>every</em> decoder layer, not “layer to layer”.</p>
    </div>
    <div class="step-panel" data-on="arch h_dec" data-focus="h_dec">
      <div class="step-kicker">Step 4 · the right half</div>
      <h4>The decoder writes the answer</h4>
      <p>The decoder has two inputs: the encoder memory and the part of the translation already written, starting with <code>&lt;START&gt;</code>. Each of its layers looks back at its own prefix and into the memory of the source.</p>
    </div>
    <div class="step-panel" data-on="arch h_out" data-focus="h_out">
      <div class="step-kicker">Step 5 · the output layer</div>
      <h4>From vectors to word probabilities</h4>
      <p>Linear stretches the vector of each position to the vocabulary size, and softmax turns the numbers into a distribution. The next word is picked from it.</p>
    </div>
    <div class="step-panel" data-on="loop" data-focus="loop">
      <div class="step-kicker">Step 6 · generation</div>
      <h4>The translation is written one token at a time</h4>
      <p>The chosen word is appended to the decoder input, and the decoder runs again until it outputs <code>&lt;END&gt;</code>. The encoder runs only once during all this.</p>
    </div>
    <div class="step-panel" data-on="same" data-focus="same">
      <div class="step-kicker">Step 7 · a caveat</div>
      <h4>Same design, different weights</h4>
      <p>Encoder 1 and Encoder 6 have the same design and the same tensor shapes, but each has its own weights. So the six layers compute six different functions instead of repeating one.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> the encoder turns the source into memory once, one vector per token, and the decoder writes the translation step by step, checking this memory and its own prefix.</div>

<hr>

<h2 id="layer-overview">Overview 2. Inside an encoder layer and a decoder layer</h2>

<p>Let’s open one layer of each half. An encoder layer has two sublayers: in self-attention the tokens exchange information, and Feed Forward processes each token on its own. Each sublayer is wrapped in Add &amp; Norm: the input is added to the output, and the sum is normalized. A decoder layer is built the same way but has three sublayers: cross-attention to the encoder memory is inserted between its own attention and Feed Forward, and the decoder’s own attention is restricted by a causal mask.</p>

<div class="stage" id="stageLy" tabindex="0">
  <div class="stage-figure">
<svg id="ly" viewBox="0 0 960 560" role="img" aria-label="Encoder layer and decoder layer: sublayers, residual connections and the memory">
  <style>
    #ly { font-family: Helvetica, Arial, sans-serif; }
    #ly text { fill: #111111; }
    #ly .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ly .offt { fill: #A29C92; font-size: 14px; }
    #ly .offs { fill: #A29C92; font-size: 12px; }
    #ly .is-focus .offt, #ly .is-focus .offs { font-weight: 400; }
    #ly .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ly .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ly .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ly .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ly .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ly .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ly .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ly .lbl { font-size: 15px; }
    #ly .lbl-b { font-size: 15px; font-weight: 700; }
    #ly .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ly .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ly .cap { font-size: 13px; fill: #5E5850; }
    #ly .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ly .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ly .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ly .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ly .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ly .band-y { fill: #FFF3C4; }
    #ly .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ly-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ly-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ly-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="ly-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ly-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ly-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ly-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="erow" data-only="1"><text x="40" y="96" class="lbl-b">Encoder layer × N</text><path d="M40 175 H640" stroke="#5E5850" stroke-width="2" fill="none"/><text x="40" y="205" class="cap">X · [L, d]</text><rect x="150" y="130" width="130" height="90" rx="8" class="br"/><text x="215.0" y="172" class="lbl-b" text-anchor="middle" style="font-size:14px">Multi-Head</text><text x="215.0" y="190" class="lbl-b" text-anchor="middle" style="font-size:14px">Attention</text><rect x="300" y="130" width="56" height="90" rx="8" class="bx"/><text x="328.0" y="172" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="328.0" y="190" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><rect x="380" y="130" width="130" height="90" rx="8" class="by"/><text x="445.0" y="180" class="lbl-b" text-anchor="middle" style="font-size:14px">Feed Forward</text><rect x="530" y="130" width="56" height="90" rx="8" class="bx"/><text x="558.0" y="172" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="558.0" y="190" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><path d="M130 175 C 120 90, 328 90, 328 126" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M365 175 C 355 90, 558 90, 558 126" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M640 175 H668" class="edge" marker-end="url(#ly-arw)"/><foreignObject x="676" y="150.1" width="130" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span><span data-tex="H^N"></span> · [L, d]</span></div></foreignObject><text x="676" y="192" class="cap">source memory</text></g>
  <g data-key="drow" data-only="1"><text x="40" y="346" class="lbl-b">Decoder layer × N</text><path d="M40 425 H860" stroke="#5E5850" stroke-width="2" fill="none"/><text x="40" y="455" class="cap">Y · [T, d]</text><rect x="120" y="380" width="110" height="90" rx="8" class="br"/><text x="175.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Masked</text><text x="175.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Attention</text><rect x="246" y="380" width="50" height="90" rx="8" class="bx"/><text x="271.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="271.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><rect x="312" y="380" width="110" height="90" rx="8" class="br"/><text x="367.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Cross-</text><text x="367.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Attention</text><rect x="438" y="380" width="50" height="90" rx="8" class="bx"/><text x="463.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="463.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><rect x="504" y="380" width="110" height="90" rx="8" class="by"/><text x="559.0" y="430" class="lbl-b" text-anchor="middle" style="font-size:14px">Feed Forward</text><rect x="630" y="380" width="50" height="90" rx="8" class="bx"/><text x="655.0" y="422" class="lbl-b" text-anchor="middle" style="font-size:14px">Add &amp;</text><text x="655.0" y="440" class="lbl-b" text-anchor="middle" style="font-size:14px">Norm</text><path d="M100 425 C 90 340, 270 340, 270 376" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M302 425 C 292 340, 462 340, 462 376" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M494 425 C 484 340, 654 340, 654 376" fill="none" stroke="#C29E08" stroke-width="2" marker-end="url(#ly-arwy)"/><path d="M860 425 H888" class="edge" marker-end="url(#ly-arw)"/><text x="892" y="420" class="cap">Linear</text><text x="892" y="436" class="cap">+ Softmax</text><path d="M720 200 V300 H367 V376" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#ly-arwr)"/><foreignObject x="560" y="272.82" width="95" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="K, V \leftarrow H^N"></div></foreignObject></g>
  <g data-key="r_in" data-only="1"><rect x="144" y="124" width="448" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_att" data-only="1"><rect x="144" y="124" width="142" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_ff" data-only="1"><rect x="374" y="124" width="142" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_an" data-only="1"><rect x="294" y="124" width="68" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/><rect x="524" y="124" width="68" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_mask" data-only="1"><rect x="114" y="374" width="122" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_cross" data-only="1"><rect x="306" y="374" width="122" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r_dff" data-only="1"><rect x="498" y="374" width="188" height="102" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Two stacks of identical layers</h4>
      <p>The encoder layer and the decoder layer are highlighted. Let’s open both and compare: the encoder has two sublayers, the decoder has three, and one of them connects the two halves of the model.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_in" data-focus="r_in">
      <div class="step-kicker">Step 2 · shape</div>
      <h4>A layer does not change shapes</h4>
      <p>The input of an encoder layer is a “tokens × d_model” matrix, and the output is a matrix of the same shape. That is why layers can be stacked to any depth. In our example the shape is <code>[3, 4]</code>.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_att" data-focus="r_att">
      <div class="step-kicker">Step 3 · self-attention</div>
      <h4>The only place where tokens communicate</h4>
      <p>The vector of each token is rebuilt as a weighted sum of the vectors of all tokens in the sentence, including itself. This is how “welcome” in “You are welcome” comes to differ from the noun “welcome”.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_ff" data-focus="r_ff">
      <div class="step-kicker">Step 4 · Feed Forward</div>
      <h4>Each token is processed separately</h4>
      <p>A two-layer network with ReLU: it expands the vector (usually four times) and compresses it back. The same network serves all positions but is applied to each one independently.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_an" data-focus="r_an">
      <div class="step-kicker">Step 5 · Add &amp; Norm</div>
      <h4>A shortcut and normalization</h4>
      <p>The yellow arcs show the residual: the sublayer adds a correction instead of replacing the vector. LayerNorm evens out the scale of each row. Details are in the Add &amp; Norm section of Chapter 5.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_mask" data-focus="r_mask">
      <div class="step-kicker">Step 6 · masked self-attention</div>
      <h4>The decoder looks only back</h4>
      <p>The first sublayer of the decoder computes the same attention but with a causal mask: position <code>i</code> sees itself and the positions before it. Otherwise the model would peek at the answer during training.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_cross" data-focus="r_cross">
      <div class="step-kicker">Step 7 · cross-attention</div>
      <h4>Its own queries, someone else’s keys</h4>
      <p>The queries come from the decoder, the keys and values from the encoder memory. Here the translation is checked against the source; the source has no future, so no causal mask is needed.</p>
    </div>
    <div class="step-panel" data-on="erow drow r_dff" data-focus="r_dff">
      <div class="step-kicker">Step 8 · output</div>
      <h4>Feed Forward and the next token</h4>
      <p>Then come the same Feed Forward and Add &amp; Norm. The output of the last decoder layer goes to Linear + Softmax, while the encoder output never turns into words and serves only as memory.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> an encoder layer has two sublayers, a decoder layer has three. Next we go through the diagram from bottom to top on the same translation, from token IDs to output word probabilities, one block per chapter.</div>

<hr>
<h2 id="embedding">Chapter 1. Embedding: how a token becomes a vector</h2>

<p>The encoder and the decoder start from numerical representations of words. First the tokens get IDs, then an ID selects a row from a trainable embedding table. The input and output sequences have separate tables.</p>

<p>There are two steps here, and it helps to keep them apart. The first step is <strong>tokenization</strong>: the text is cut into tokens, and each token is replaced by an integer from a fixed vocabulary. Nothing is trained at this step, it is an ordinary table lookup; the number <code>62</code> means nothing by itself and is neither greater nor less than the number <code>17</code>.</p>

<p>The second step is the <strong>embedding</strong> itself. There is a trainable matrix <code>E</code> of size <code>|V| × d_model</code>, with one row per vocabulary word. The ID works as a row number, and the token turns into a vector of <code>d_model</code> numbers. These numbers are what is trained: the gradient adjusts the rows of the table, so words that behave similarly in texts end up with close vectors.</p>

<div class="math-display" data-tex="x_j = E[\mathrm{id}_j] = \mathrm{onehot}(\mathrm{id}_j)\, E, \qquad E \in \mathbb{R}^{|V| \times d_{model}}"></div>

<div class="callout-blue"><strong>Why it is written as a multiplication:</strong> picking a row by index and multiplying a one-hot vector by the matrix give the same result. Implementations simply take the row by index because it is faster. The multiplication form explains why an embedding is trained like an ordinary linear layer: a training step changes exactly the row whose token appeared in the input.</div>

<p>The classic Transformer has two tables. <strong>Input Embedding</strong> serves the source language, <strong>Output Embedding</strong> the target language. The second table works not with the finished translation but with the translation <strong>shifted right</strong>: the service token <code>&lt;START&gt;</code> is put in the first position, and the last target token is dropped. So at each position the decoder sees only what has already been “said” and never the word it has to predict.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · the same data all the way</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Substitute</span>
      <div class="math-display worked-math" data-tex="\text{are} \rightarrow \mathrm{id} = 62 \rightarrow E[62]"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Result</span>
      <div class="math-display worked-math" data-tex="x_1 = (-0.3,\; 0.5,\; 0.2,\; 0.8)"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> individual coordinates have no separate meaning: there is no “politeness axis”. What matters is that the same ID always retrieves the same row, and the model itself tunes how close the rows are to each other.</p>
</div>

<p>Let’s follow the sentence through both tables step by step.</p>

<div class="stage" id="stageEm" tabindex="0">
  <div class="stage-figure">
<svg id="em" viewBox="0 0 960 560" role="img" aria-label="Embedding: the transformer diagram, then tokens, IDs and embedding tables">
  <style>
    #em { font-family: Helvetica, Arial, sans-serif; }
    #em text { fill: #111111; }
    #em .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #em .offt { fill: #A29C92; font-size: 14px; }
    #em .offs { fill: #A29C92; font-size: 12px; }
    #em .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #em .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #em .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #em .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #em .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #em .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #em .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #em .lbl { font-size: 15px; }
    #em .lbl-b { font-size: 15px; font-weight: 700; }
    #em .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #em .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #em .cap { font-size: 13px; fill: #5E5850; }
    #em .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #em .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #em .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #em .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #em .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #em .band-y { fill: #FFF3C4; }
    #em .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="em-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="em-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="em-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V160 H480 V240 H533" class="line" marker-end="url(#em-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#em-arwo)"/>
<path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text>
<text x="754" y="236" class="offs">× N</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text><circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text>
<rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text>
<text x="330" y="540" class="cap" text-anchor="middle">source sentence</text>
<text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330" y="447" class="lbl-b" text-anchor="middle">Input Embedding</text><rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630" y="447" class="lbl-b" text-anchor="middle">Output Embedding</text>
  </g>
  <g data-key="tok" data-only="1"><text x="40" y="95" class="ttl">tokens</text><rect x="200" y="70" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="95.0" class="lbl" text-anchor="middle">You</text><rect x="350" y="70" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="95.0" class="lbl" text-anchor="middle">are</text><rect x="500" y="70" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="95.0" class="lbl" text-anchor="middle">welcome</text><rect x="650" y="70" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="95.0" class="cap" text-anchor="middle">PAD</text></g>
  <g data-key="ids" data-only="1"><text x="40" y="185" class="ttl">vocabulary IDs</text><path d="M260 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M410 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M560 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M710 114 V152" class="edge" marker-end="url(#em-arw)"/><rect x="200" y="160" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="185.0" class="id" text-anchor="middle">57</text><rect x="350" y="160" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="185.0" class="id" text-anchor="middle">62</text><rect x="500" y="160" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="185.0" class="id" text-anchor="middle">17</text><rect x="650" y="160" width="120" height="40" rx="8" class="chip"/><text x="710.0" y="185.0" class="id" text-anchor="middle">1</text></g>
  <g data-key="tbl" data-only="1"><foreignObject x="400" y="239.46" width="220" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>table <span data-tex="E_{in}"></span> (fragment)</span></div></foreignObject><text x="442.0" y="282" class="cap" text-anchor="middle">x1</text><text x="532.0" y="282" class="cap" text-anchor="middle">x2</text><text x="622.0" y="282" class="cap" text-anchor="middle">x3</text><text x="712.0" y="282" class="cap" text-anchor="middle">x4</text><text x="388" y="312.0" class="lbl" text-anchor="end">57 · You</text><rect x="400" y="290" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="312.0" class="num" text-anchor="middle">0.2</text><rect x="490" y="290" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="312.0" class="num" text-anchor="middle">−0.4</text><rect x="580" y="290" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="312.0" class="num" text-anchor="middle">0.7</text><rect x="670" y="290" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="312.0" class="num" text-anchor="middle">0.1</text><text x="388" y="352.0" class="lbl" text-anchor="end">62 · are</text><rect x="400" y="330" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="352.0" class="num" text-anchor="middle">−0.3</text><rect x="490" y="330" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="352.0" class="num" text-anchor="middle">0.5</text><rect x="580" y="330" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="352.0" class="num" text-anchor="middle">0.2</text><rect x="670" y="330" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="352.0" class="num" text-anchor="middle">0.8</text><text x="388" y="392.0" class="lbl" text-anchor="end">17 · welcome</text><rect x="400" y="370" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="392.0" class="num" text-anchor="middle">0.9</text><rect x="490" y="370" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="392.0" class="num" text-anchor="middle">0.1</text><rect x="580" y="370" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="392.0" class="num" text-anchor="middle">−0.2</text><rect x="670" y="370" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="392.0" class="num" text-anchor="middle">0.4</text><text x="388" y="432.0" class="lbl" text-anchor="end">1 · PAD</text><rect x="400" y="410" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="432.0" class="num" text-anchor="middle">0.0</text><rect x="490" y="410" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="432.0" class="num" text-anchor="middle">0.0</text><rect x="580" y="410" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="432.0" class="num" text-anchor="middle">0.0</text><rect x="670" y="410" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="432.0" class="num" text-anchor="middle">0.0</text></g>
  <g data-key="sel" data-only="1"><rect x="347" y="67" width="126" height="46" rx="10" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="347" y="157" width="126" height="46" rx="10" fill="none" stroke="#C29E08" stroke-width="2.2"/><path d="M410 206 V238 H170 V347 H286" class="edge-y" marker-end="url(#em-arwy)"/><rect x="396" y="326" width="362" height="42" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><text x="400" y="500" class="cap" style="fill:#8C7106">ID 62 is just a row number: a lookup, not a computation</text></g>
  <g data-key="shape" data-only="1"><text x="790" y="355" class="shape">4 × 4</text><text x="790" y="378" class="cap">4 tokens × d = 4</text><text x="400" y="500" class="cap">the same token always retrieves the same row, there is no position here yet</text></g>
  <g data-key="shift" data-only="1"><text x="40" y="115" class="ttl">target</text><rect x="200" y="90" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="115.0" class="lbl" text-anchor="middle">De</text><rect x="350" y="90" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="115.0" class="lbl" text-anchor="middle">nada</text><rect x="500" y="90" width="120" height="40" rx="8" class="chip-sp"/><text x="560.0" y="115.0" class="cap" text-anchor="middle">&lt;END&gt;</text><rect x="650" y="90" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="115.0" class="cap" text-anchor="middle">PAD</text><text x="40" y="275" class="ttl">decoder input</text><rect x="200" y="250" width="120" height="40" rx="8" class="by"/><text x="260.0" y="275.0" class="cap" text-anchor="middle">&lt;START&gt;</text><rect x="350" y="250" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="275.0" class="lbl" text-anchor="middle">De</text><rect x="500" y="250" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="275.0" class="lbl" text-anchor="middle">nada</text><rect x="650" y="250" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="275.0" class="cap" text-anchor="middle">&lt;END&gt;</text><path d="M260 134 L410 244" class="edge" marker-end="url(#em-arw)"/><path d="M410 134 L560 244" class="edge" marker-end="url(#em-arw)"/><path d="M560 134 L710 244" class="edge" marker-end="url(#em-arw)"/><path d="M670 100 L750 120" stroke="#C30B0A" stroke-width="2"/><text x="710" y="160" class="cap" style="fill:#C30B0A" text-anchor="middle">dropped</text><text x="260" y="315" class="cap" style="fill:#8C7106" text-anchor="middle">added at the start</text><text x="260" y="80" class="cap" text-anchor="middle">position 1</text><text x="410" y="80" class="cap" text-anchor="middle">position 2</text><text x="560" y="80" class="cap" text-anchor="middle">position 3</text><text x="710" y="80" class="cap" text-anchor="middle">position 4</text><text x="200" y="380" class="cap">at each position the decoder sees only what is already “said” and never the word it must predict</text></g>
  <g data-key="dtok" data-only="1"><text x="40" y="95" class="ttl">decoder input</text><rect x="200" y="70" width="120" height="40" rx="8" class="chip-sp"/><text x="260.0" y="95.0" class="cap" text-anchor="middle">&lt;START&gt;</text><rect x="350" y="70" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="95.0" class="lbl" text-anchor="middle">De</text><rect x="500" y="70" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="95.0" class="lbl" text-anchor="middle">nada</text><rect x="650" y="70" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="95.0" class="cap" text-anchor="middle">&lt;END&gt;</text></g>
  <g data-key="dids" data-only="1"><text x="40" y="185" class="ttl">vocabulary IDs</text><path d="M260 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M410 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M560 114 V152" class="edge" marker-end="url(#em-arw)"/><path d="M710 114 V152" class="edge" marker-end="url(#em-arw)"/><rect x="200" y="160" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="185.0" class="id" text-anchor="middle">2</text><rect x="350" y="160" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="185.0" class="id" text-anchor="middle">81</text><rect x="500" y="160" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="185.0" class="id" text-anchor="middle">93</text><rect x="650" y="160" width="120" height="40" rx="8" class="chip"/><text x="710.0" y="185.0" class="id" text-anchor="middle">3</text></g>
  <g data-key="dtbl" data-only="1"><foreignObject x="400" y="239.46" width="258" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>table <span data-tex="E_{out}"></span> (a different one)</span></div></foreignObject><text x="442.0" y="282" class="cap" text-anchor="middle">x1</text><text x="532.0" y="282" class="cap" text-anchor="middle">x2</text><text x="622.0" y="282" class="cap" text-anchor="middle">x3</text><text x="712.0" y="282" class="cap" text-anchor="middle">x4</text><text x="388" y="312.0" class="lbl" text-anchor="end">2 · &lt;START&gt;</text><rect x="400" y="290" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="312.0" class="num" text-anchor="middle">0.1</text><rect x="490" y="290" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="312.0" class="num" text-anchor="middle">0.7</text><rect x="580" y="290" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="312.0" class="num" text-anchor="middle">−0.1</text><rect x="670" y="290" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="312.0" class="num" text-anchor="middle">0.4</text><text x="388" y="352.0" class="lbl" text-anchor="end">81 · De</text><rect x="400" y="330" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="352.0" class="num" text-anchor="middle">0.6</text><rect x="490" y="330" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="352.0" class="num" text-anchor="middle">−0.2</text><rect x="580" y="330" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="352.0" class="num" text-anchor="middle">0.3</text><rect x="670" y="330" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="352.0" class="num" text-anchor="middle">0.5</text><text x="388" y="392.0" class="lbl" text-anchor="end">93 · nada</text><rect x="400" y="370" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="392.0" class="num" text-anchor="middle">−0.4</text><rect x="490" y="370" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="392.0" class="num" text-anchor="middle">0.8</text><rect x="580" y="370" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="392.0" class="num" text-anchor="middle">0.2</text><rect x="670" y="370" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="392.0" class="num" text-anchor="middle">0.1</text><text x="388" y="432.0" class="lbl" text-anchor="end">3 · &lt;END&gt;</text><rect x="400" y="410" width="84" height="34" rx="4" class="cell"/><text x="442.0" y="432.0" class="num" text-anchor="middle">0.3</text><rect x="490" y="410" width="84" height="34" rx="4" class="cell"/><text x="532.0" y="432.0" class="num" text-anchor="middle">0.1</text><rect x="580" y="410" width="84" height="34" rx="4" class="cell"/><text x="622.0" y="432.0" class="num" text-anchor="middle">−0.5</text><rect x="670" y="410" width="84" height="34" rx="4" class="cell"/><text x="712.0" y="432.0" class="num" text-anchor="middle">0.6</text></g>
  <g data-key="fin" data-only="1"><text x="180" y="120" class="ttl">Input Embedding → encoder</text><text x="211.0" y="142" class="cap" text-anchor="middle">x1</text><text x="279.0" y="142" class="cap" text-anchor="middle">x2</text><text x="347.0" y="142" class="cap" text-anchor="middle">x3</text><text x="415.0" y="142" class="cap" text-anchor="middle">x4</text><text x="168" y="172.0" class="lbl" text-anchor="end">You</text><rect x="180" y="150" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="172.0" class="num" text-anchor="middle">0.2</text><rect x="248" y="150" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="172.0" class="num" text-anchor="middle">−0.4</text><rect x="316" y="150" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="384" y="150" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="172.0" class="num" text-anchor="middle">0.1</text><text x="168" y="212.0" class="lbl" text-anchor="end">are</text><rect x="180" y="190" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="212.0" class="num" text-anchor="middle">−0.3</text><rect x="248" y="190" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="212.0" class="num" text-anchor="middle">0.5</text><rect x="316" y="190" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="212.0" class="num" text-anchor="middle">0.2</text><rect x="384" y="190" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="212.0" class="num" text-anchor="middle">0.8</text><text x="168" y="252.0" class="lbl" text-anchor="end">welcome</text><rect x="180" y="230" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="252.0" class="num" text-anchor="middle">0.9</text><rect x="248" y="230" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="252.0" class="num" text-anchor="middle">0.1</text><rect x="316" y="230" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="252.0" class="num" text-anchor="middle">−0.2</text><rect x="384" y="230" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="252.0" class="num" text-anchor="middle">0.4</text><text x="168" y="292.0" class="lbl" text-anchor="end">PAD</text><rect x="180" y="270" width="62" height="34" rx="4" class="cell"/><text x="211.0" y="292.0" class="num" text-anchor="middle">0.0</text><rect x="248" y="270" width="62" height="34" rx="4" class="cell"/><text x="279.0" y="292.0" class="num" text-anchor="middle">0.0</text><rect x="316" y="270" width="62" height="34" rx="4" class="cell"/><text x="347.0" y="292.0" class="num" text-anchor="middle">0.0</text><rect x="384" y="270" width="62" height="34" rx="4" class="cell"/><text x="415.0" y="292.0" class="num" text-anchor="middle">0.0</text><text x="650" y="120" class="ttl">Output Embedding → decoder</text><text x="681.0" y="142" class="cap" text-anchor="middle">x1</text><text x="749.0" y="142" class="cap" text-anchor="middle">x2</text><text x="817.0" y="142" class="cap" text-anchor="middle">x3</text><text x="885.0" y="142" class="cap" text-anchor="middle">x4</text><text x="638" y="172.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="650" y="150" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="172.0" class="num" text-anchor="middle">0.1</text><rect x="718" y="150" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="786" y="150" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="172.0" class="num" text-anchor="middle">−0.1</text><rect x="854" y="150" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="172.0" class="num" text-anchor="middle">0.4</text><text x="638" y="212.0" class="lbl" text-anchor="end">De</text><rect x="650" y="190" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="212.0" class="num" text-anchor="middle">0.6</text><rect x="718" y="190" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="212.0" class="num" text-anchor="middle">−0.2</text><rect x="786" y="190" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="212.0" class="num" text-anchor="middle">0.3</text><rect x="854" y="190" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="212.0" class="num" text-anchor="middle">0.5</text><text x="638" y="252.0" class="lbl" text-anchor="end">nada</text><rect x="650" y="230" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="252.0" class="num" text-anchor="middle">−0.4</text><rect x="718" y="230" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="252.0" class="num" text-anchor="middle">0.8</text><rect x="786" y="230" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="252.0" class="num" text-anchor="middle">0.2</text><rect x="854" y="230" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="252.0" class="num" text-anchor="middle">0.1</text><text x="638" y="292.0" class="lbl" text-anchor="end">&lt;END&gt;</text><rect x="650" y="270" width="62" height="34" rx="4" class="cell"/><text x="681.0" y="292.0" class="num" text-anchor="middle">0.3</text><rect x="718" y="270" width="62" height="34" rx="4" class="cell"/><text x="749.0" y="292.0" class="num" text-anchor="middle">0.1</text><rect x="786" y="270" width="62" height="34" rx="4" class="cell"/><text x="817.0" y="292.0" class="num" text-anchor="middle">−0.5</text><rect x="854" y="270" width="62" height="34" rx="4" class="cell"/><text x="885.0" y="292.0" class="num" text-anchor="middle">0.6</text><text x="180" y="340" class="shape" style="fill:#245A98">[4, 4]</text><text x="650" y="340" class="shape" style="fill:#245A98">[4, 4]</text><path d="M430 420 H530" class="edge-y" marker-end="url(#em-arwy)"/><text x="480" y="405" class="cap" style="fill:#8C7106" text-anchor="middle">next</text><text x="545" y="425" class="lbl-b" style="fill:#8C7106">+ Position Encoding</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Two inputs, two Embedding blocks</h4>
      <p><strong>Input Embedding</strong> under the encoder and <strong>Output Embedding</strong> under the decoder are highlighted. On the left is the source sentence, on the right the part of the translation already known. Everything above them is not used in this chapter.</p>
    </div>
    <div class="step-panel" data-on="tok ids" data-focus="ids">
      <div class="step-kicker">Step 2 · tokenization</div>
      <h4>First the tokens get IDs</h4>
      <p>The vocabulary maps each token to an integer: You → 57, are → 62, welcome → 17, PAD → 1. Nothing is trained here, and the number itself means nothing: 62 is not “greater” than 17.</p>
    </div>
    <div class="step-panel" data-on="tok ids tbl sel" data-focus="sel">
      <div class="step-kicker">Step 3 · row lookup</div>
      <h4>The ID selects a table row</h4>
      <p>The ID works as a row number in the trainable table <span class="math-inline" data-tex="E_{in}"></span>. The token “are” with ID 62 retrieves the row <code>(−0.3, 0.5, 0.2, 0.8)</code>, and that is its vector.</p>
    </div>
    <div class="step-panel" data-on="tok ids tbl shape" data-focus="shape">
      <div class="step-kicker">Step 4 · result</div>
      <h4>Each token has become a vector</h4>
      <p>The input layer outputs a vector of the same length for each token: 4 tokens × 4 numbers. The rows follow the order of the tokens, but the vectors themselves do not encode the order.</p>
    </div>
    <div class="step-panel" data-on="shift" data-focus="shift">
      <div class="step-kicker">Step 5 · decoder input</div>
      <h4>The translation is shifted right</h4>
      <p>In training, <code>&lt;START&gt;</code> is put at the start of the target, and the last token is dropped. The decoder receives <code>&lt;START&gt; → De → nada → &lt;END&gt;</code>.</p>
    </div>
    <div class="step-panel" data-on="dtok dids dtbl" data-focus="dtbl">
      <div class="step-kicker">Step 6 · the decoder’s table</div>
      <h4>The decoder has its own table</h4>
      <p>The shifted sequence also turns into IDs, but the rows come from another trainable table, <span class="math-inline" data-tex="E_{out}"></span>: the target language has its own vocabulary.</p>
    </div>
    <div class="step-panel" data-on="fin" data-focus="fin">
      <div class="step-kicker">Step 7 · what comes next</div>
      <h4>Two 4 × 4 matrices before positions are added</h4>
      <p>Both branches have produced sequences of vectors of dimension 4. The next block will add position information to them; that is Chapter 2.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> after this step each token is represented by a vector of the same dimension. The word order is not added yet; it appears in the next chapter.</div>

<hr>

<h2 id="position">Chapter 2. Position Encoding: how to add order</h2>

<p>Self-attention processes positions in parallel, so a positional code is added to the embedding separately.</p>

<p>Without it, the word order is lost. Attention computes the connection of every token with every other through dot products, and this operation does not care in what order the rows lie. Rearrange the words at the input, and the output will be rearranged in exactly the same way, but its content will not change. The order has to be put into the numbers themselves.</p>

<p>The classic solution is called a <strong>sinusoidal encoding</strong>: for each position <code>pos</code> we compute in advance a vector of the same length <code>d_model</code>, where even coordinates use the sine, odd ones the cosine, and the frequency decreases geometrically with the coordinate index.</p>

<div class="math-display" data-tex="PE(pos,\,2i) = \sin\!\left(\frac{pos}{10000^{2i/d_{model}}}\right), \qquad PE(pos,\,2i{+}1) = \cos\!\left(\frac{pos}{10000^{2i/d_{model}}}\right)"></div>

<p>The different frequencies come from the denominator <code>10000^(2i/d)</code>. The first pairs of coordinates oscillate fast and separate neighboring positions well; the last ones change so slowly that they are almost constant over a sentence and give a rough “beginning, middle, end”. Together they form something like a binary notation of the position, only continuous.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · d = 4, position 1</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Computing the row PE(1) by the formula</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">i = 0</div>
      <div class="math-display worked-trace-math" data-tex="\sin(1) = 0.841,\quad \cos(1) = 0.540"></div>
      <div class="worked-trace-note">fast pair: changes noticeably between neighboring positions</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">i = 1</div>
      <div class="math-display worked-trace-math" data-tex="\sin(0.01) = 0.010,\quad \cos(0.01) = 1.000"></div>
      <div class="worked-trace-note">slow pair: hardly moves on short sentences</div>
    </div>
  </div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Add</span>
      <div class="math-display worked-math" data-tex="(-0.3,\,0.5,\,0.2,\,0.8) + (0.841,\,0.540,\,0.010,\,1.000)"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Result</span>
      <div class="math-display worked-math" data-tex="x_1 = (0.541,\; 1.040,\; 0.210,\; 1.800)"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> the same addition is spread unevenly over the coordinates: the first one shifted by 0.841, the third only by 0.010. The position information went into the “fast” coordinates, while the “slow” ones were left almost entirely to the token’s content.</p>
</div>

<div class="callout-blue"><strong>Why add instead of appending on the side:</strong> concatenation would increase the width of the stream, and the residual connections in every block have to preserve that width. Addition leaves the shape <code>[L, d]</code> unchanged, and if the network needs to separate the contribution of the position from that of the word, it can do so itself: the linear projections inside attention are capable of this.</div>

<div class="callout-yellow"><strong>Implementation detail:</strong> the sinusoidal encoding is not the only option. The original paper compared it with a trainable table of positions and got practically the same quality; modern models more often use trainable position vectors or RoPE, which rotates Q and K instead of adding to the input. The idea that the position is put into the numbers explicitly stays the same.</div>

<p>Let’s go step by step: the problem, the positional code, one row by the formula, and the addition in both branches.</p>

<div class="stage" id="stagePs" tabindex="0">
  <div class="stage-figure">
<svg id="ps" viewBox="0 0 960 560" role="img" aria-label="Position Encoding: the transformer diagram, then the positional code and its addition to the embedding">
  <style>
    #ps { font-family: Helvetica, Arial, sans-serif; }
    #ps text { fill: #111111; }
    #ps .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ps .offt { fill: #A29C92; font-size: 14px; }
    #ps .offs { fill: #A29C92; font-size: 12px; }
    #ps .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ps .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ps .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ps .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ps .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ps .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ps .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ps .lbl { font-size: 15px; }
    #ps .lbl-b { font-size: 15px; font-weight: 700; }
    #ps .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ps .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ps .cap { font-size: 13px; fill: #5E5850; }
    #ps .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ps .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ps .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ps .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ps .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ps .band-y { fill: #FFF3C4; }
    #ps .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ps-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ps-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ps-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V160 H480 V240 H533" class="line" marker-end="url(#ps-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ps-arwo)"/>
<path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text>
<text x="754" y="236" class="offs">× N</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330" y="447" class="offt" text-anchor="middle">Input Embedding</text><rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630" y="447" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text>
<rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text>
<text x="330" y="540" class="cap" text-anchor="middle">source sentence</text>
<text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text><circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
  </g>
  <g data-key="prob" data-only="1"><text x="40" y="115" class="ttl">order A</text><rect x="200" y="90" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="115.0" class="lbl" text-anchor="middle">You</text><rect x="350" y="90" width="120" height="40" rx="8" class="by"/><text x="410.0" y="115.0" class="lbl" text-anchor="middle">are</text><rect x="500" y="90" width="120" height="40" rx="8" class="chip"/><text x="560.0" y="115.0" class="lbl" text-anchor="middle">welcome</text><rect x="650" y="90" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="115.0" class="cap" text-anchor="middle">PAD</text><text x="40" y="215" class="ttl">order B</text><rect x="200" y="190" width="120" height="40" rx="8" class="chip"/><text x="260.0" y="215.0" class="lbl" text-anchor="middle">welcome</text><rect x="350" y="190" width="120" height="40" rx="8" class="chip"/><text x="410.0" y="215.0" class="lbl" text-anchor="middle">You</text><rect x="500" y="190" width="120" height="40" rx="8" class="by"/><text x="560.0" y="215.0" class="lbl" text-anchor="middle">are</text><rect x="650" y="190" width="120" height="40" rx="8" class="chip-sp"/><text x="710.0" y="215.0" class="cap" text-anchor="middle">PAD</text><text x="200" y="300" class="lbl">E(are) = (−0.3, 0.5, 0.2, 0.8) in both orders</text><rect x="196" y="330" width="560" height="44" rx="8" class="br"/><text x="214" y="358" class="lbl" style="fill:#a30908">attention compares all pairs and does not see who stands where</text></g>
  <g data-key="pem" data-only="1"><text x="190" y="120" class="ttl">PE: 4 positions × 4 coordinates</text><text x="229.0" y="142" class="cap" text-anchor="middle">x1</text><text x="313.0" y="142" class="cap" text-anchor="middle">x2</text><text x="397.0" y="142" class="cap" text-anchor="middle">x3</text><text x="481.0" y="142" class="cap" text-anchor="middle">x4</text><text x="178" y="172.0" class="lbl" text-anchor="end">pos 0</text><rect x="190" y="150" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="274" y="150" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="358" y="150" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="442" y="150" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="172.0" class="num" text-anchor="middle">1.000</text><text x="178" y="212.0" class="lbl" text-anchor="end">pos 1</text><rect x="190" y="190" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="212.0" class="num" text-anchor="middle">0.841</text><rect x="274" y="190" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="212.0" class="num" text-anchor="middle">0.540</text><rect x="358" y="190" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="212.0" class="num" text-anchor="middle">0.010</text><rect x="442" y="190" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="212.0" class="num" text-anchor="middle">1.000</text><text x="178" y="252.0" class="lbl" text-anchor="end">pos 2</text><rect x="190" y="230" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="252.0" class="num" text-anchor="middle">0.909</text><rect x="274" y="230" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="252.0" class="num" text-anchor="middle">−0.416</text><rect x="358" y="230" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="252.0" class="num" text-anchor="middle">0.020</text><rect x="442" y="230" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="252.0" class="num" text-anchor="middle">1.000</text><text x="178" y="292.0" class="lbl" text-anchor="end">pos 3</text><rect x="190" y="270" width="78" height="34" rx="4" class="cell"/><text x="229.0" y="292.0" class="num" text-anchor="middle">0.141</text><rect x="274" y="270" width="78" height="34" rx="4" class="cell"/><text x="313.0" y="292.0" class="num" text-anchor="middle">−0.990</text><rect x="358" y="270" width="78" height="34" rx="4" class="cell"/><text x="397.0" y="292.0" class="num" text-anchor="middle">0.030</text><rect x="442" y="270" width="78" height="34" rx="4" class="cell"/><text x="481.0" y="292.0" class="num" text-anchor="middle">1.000</text><text x="190" y="340" class="cap">the numbers depend only on the position, not on the word</text></g>
  <g data-key="curves" data-only="1"><rect x="80" y="160" width="360" height="170" fill="#fff" stroke="#E4E1D7"/><text x="80" y="148" class="ttl">coordinates 1–2 · fast</text><line x1="80" x2="440" y1="321.5" y2="321.5" stroke="#EEEBE3"/><text x="72" y="325.5" class="cap" text-anchor="end">-1</text><line x1="80" x2="440" y1="245.0" y2="245.0" stroke="#EEEBE3"/><text x="72" y="249.0" class="cap" text-anchor="end">0</text><line x1="80" x2="440" y1="168.5" y2="168.5" stroke="#EEEBE3"/><text x="72" y="172.5" class="cap" text-anchor="end">1</text><text x="80.0" y="348" class="cap" text-anchor="middle">0</text><text x="172.3" y="348" class="cap" text-anchor="middle">10</text><text x="264.6" y="348" class="cap" text-anchor="middle">20</text><text x="356.9" y="348" class="cap" text-anchor="middle">30</text><text x="440.0" y="348" class="cap" text-anchor="middle">39</text><polyline points="80.0,245.0 82.3,226.1 84.6,208.3 86.9,192.9 89.2,180.6 91.5,172.4 93.8,168.7 96.2,169.7 98.5,175.4 100.8,185.5 103.1,199.2 105.4,215.8 107.7,234.2 110.0,253.3 112.3,271.8 114.6,288.7 116.9,302.9 119.2,313.5 121.5,319.8 123.8,321.4 126.2,318.4 128.5,310.7 130.8,299.0 133.1,283.9 135.4,266.4 137.7,247.5 140.0,228.5 142.3,210.6 144.6,194.7 146.9,182.0 149.2,173.2 151.5,168.9 153.8,169.3 156.2,174.4 158.5,183.9 160.8,197.2 163.1,213.5 165.4,231.7 167.7,250.7 170.0,269.4 172.3,286.6 174.6,301.2 176.9,312.3 179.2,319.2 181.5,321.5 183.8,319.0 186.2,312.0 188.5,300.7 190.8,286.0 193.1,268.8 195.4,250.1 197.7,231.0 200.0,212.9 202.3,196.7 204.6,183.5 206.9,174.2 209.2,169.2 211.5,169.0 213.8,173.5 216.2,182.4 218.5,195.3 220.8,211.2 223.1,229.2 225.4,248.2 227.7,267.0 230.0,284.5 232.3,299.5 234.6,311.1 236.9,318.5 239.2,321.5 241.5,319.6 243.8,313.2 246.2,302.5 248.5,288.2 250.8,271.2 253.1,252.6 255.4,233.5 257.7,215.2 260.0,198.7 262.3,185.1 264.6,175.2 266.9,169.6 269.2,168.7 271.5,172.6 273.8,181.0 276.2,193.4 278.5,208.9 280.8,226.7 283.1,245.7 285.4,264.6 287.7,282.3 290.0,297.6 292.3,309.7 294.6,317.8 296.9,321.4 299.2,320.2 301.5,314.3 303.8,304.1 306.2,290.2 308.5,273.6 310.8,255.1 313.1,236.1 315.4,217.5 317.7,200.7 320.0,186.7 322.3,176.2 324.6,170.1 326.9,168.6 329.2,171.8 331.5,179.6 333.8,191.5 336.2,206.7 338.5,224.3 340.8,243.1 343.1,262.1 345.4,280.0 347.7,295.8 350.0,308.3 352.3,317.0 354.6,321.2 356.9,320.6 359.2,315.3 361.5,305.7 363.8,292.3 366.2,275.9 368.5,257.6 370.8,238.6 373.1,219.9 375.4,202.8 377.7,188.3 380.0,177.4 382.3,170.6 384.6,168.5 386.9,171.1 389.2,178.4 391.5,189.7 393.8,204.5 396.2,221.8 398.5,240.6 400.8,259.6 403.1,277.8 405.4,293.8 407.7,306.9 410.0,316.1 412.3,320.9 414.6,320.9 416.9,316.3 419.2,307.2 421.5,294.2 423.8,278.2 426.2,260.1 428.5,241.1 430.8,222.3 433.1,205.0 435.4,190.1 437.7,178.6 440.0,171.3" fill="none" stroke="#3576C0" stroke-width="2.4"/><polyline points="80.0,168.5 82.3,170.9 84.6,177.9 86.9,189.0 89.2,203.7 91.5,220.9 93.8,239.6 96.2,258.6 98.5,276.8 100.8,293.1 103.1,306.3 105.4,315.7 107.7,320.7 110.0,321.1 112.3,316.6 114.6,307.8 116.9,295.0 119.2,279.1 121.5,261.1 123.8,242.1 126.2,223.3 128.5,205.8 130.8,190.8 133.1,179.1 135.4,171.5 137.7,168.5 140.0,170.3 142.3,176.7 144.6,187.3 146.9,201.6 149.2,218.5 151.5,237.1 153.8,256.1 156.2,274.5 158.5,291.1 160.8,304.7 163.1,314.7 165.4,320.3 167.7,321.3 170.0,317.5 172.3,309.2 174.6,296.9 176.9,281.4 179.2,263.6 181.5,244.7 183.8,225.7 186.2,208.0 188.5,192.6 190.8,180.4 193.1,172.3 195.4,168.7 197.7,169.8 200.0,175.6 202.3,185.7 204.6,199.5 206.9,216.1 209.2,234.5 211.5,253.6 213.8,272.2 216.2,289.0 218.5,303.1 220.8,313.6 223.1,319.9 225.4,321.4 227.7,318.3 230.0,310.5 232.3,298.7 234.6,283.6 236.9,266.0 239.2,247.2 241.5,228.2 243.8,210.3 246.2,194.5 248.5,181.8 250.8,173.1 253.1,168.9 255.4,169.4 257.7,174.6 260.0,184.1 262.3,197.5 264.6,213.8 266.9,232.0 269.2,251.1 271.5,269.8 273.8,286.9 276.2,301.4 278.5,312.5 280.8,319.3 283.1,321.5 285.4,319.0 287.7,311.8 290.0,300.5 292.3,285.8 294.6,268.5 296.9,249.7 299.2,230.7 301.5,212.6 303.8,196.4 306.2,183.3 308.5,174.0 310.8,169.2 313.1,169.0 315.4,173.6 317.7,182.6 320.0,195.5 322.3,211.5 324.6,229.5 326.9,248.6 329.2,267.3 331.5,284.8 333.8,299.7 336.2,311.2 338.5,318.6 340.8,321.5 343.1,319.6 345.4,313.0 347.7,302.2 350.0,287.9 352.3,270.9 354.6,252.3 356.9,233.2 359.2,214.9 361.5,198.4 363.8,184.8 366.2,175.0 368.5,169.6 370.8,168.8 373.1,172.7 375.4,181.2 377.7,193.6 380.0,209.2 382.3,227.1 384.6,246.0 386.9,264.9 389.2,282.6 391.5,297.9 393.8,309.9 396.2,317.9 398.5,321.4 400.8,320.1 403.1,314.1 405.4,303.9 407.7,290.0 410.0,273.3 412.3,254.8 414.6,235.7 416.9,217.2 419.2,200.4 421.5,186.4 423.8,176.1 426.2,170.0 428.5,168.6 430.8,171.9 433.1,179.8 435.4,191.8 437.7,207.0 440.0,224.6" fill="none" stroke="#C29E08" stroke-width="2.4"/><rect x="540" y="160" width="360" height="170" fill="#fff" stroke="#E4E1D7"/><text x="540" y="148" class="ttl">coordinates 3–4 · slow</text><line x1="540" x2="900" y1="321.5" y2="321.5" stroke="#EEEBE3"/><text x="532" y="325.5" class="cap" text-anchor="end">-1</text><line x1="540" x2="900" y1="245.0" y2="245.0" stroke="#EEEBE3"/><text x="532" y="249.0" class="cap" text-anchor="end">0</text><line x1="540" x2="900" y1="168.5" y2="168.5" stroke="#EEEBE3"/><text x="532" y="172.5" class="cap" text-anchor="end">1</text><text x="540.0" y="348" class="cap" text-anchor="middle">0</text><text x="632.3" y="348" class="cap" text-anchor="middle">10</text><text x="724.6" y="348" class="cap" text-anchor="middle">20</text><text x="816.9" y="348" class="cap" text-anchor="middle">30</text><text x="900.0" y="348" class="cap" text-anchor="middle">39</text><polyline points="540.0,245.0 542.3,244.8 544.6,244.6 546.9,244.4 549.2,244.2 551.5,244.0 553.8,243.9 556.2,243.7 558.5,243.5 560.8,243.3 563.1,243.1 565.4,242.9 567.7,242.7 570.0,242.5 572.3,242.3 574.6,242.1 576.9,241.9 579.2,241.7 581.5,241.6 583.8,241.4 586.2,241.2 588.5,241.0 590.8,240.8 593.1,240.6 595.4,240.4 597.7,240.2 600.0,240.0 602.3,239.8 604.6,239.6 606.9,239.5 609.2,239.3 611.5,239.1 613.8,238.9 616.2,238.7 618.5,238.5 620.8,238.3 623.1,238.1 625.4,237.9 627.7,237.7 630.0,237.6 632.3,237.4 634.6,237.2 636.9,237.0 639.2,236.8 641.5,236.6 643.8,236.4 646.2,236.2 648.5,236.0 650.8,235.8 653.1,235.7 655.4,235.5 657.7,235.3 660.0,235.1 662.3,234.9 664.6,234.7 666.9,234.5 669.2,234.3 671.5,234.1 673.8,233.9 676.2,233.8 678.5,233.6 680.8,233.4 683.1,233.2 685.4,233.0 687.7,232.8 690.0,232.6 692.3,232.4 694.6,232.2 696.9,232.1 699.2,231.9 701.5,231.7 703.8,231.5 706.2,231.3 708.5,231.1 710.8,230.9 713.1,230.7 715.4,230.6 717.7,230.4 720.0,230.2 722.3,230.0 724.6,229.8 726.9,229.6 729.2,229.4 731.5,229.2 733.8,229.1 736.2,228.9 738.5,228.7 740.8,228.5 743.1,228.3 745.4,228.1 747.7,227.9 750.0,227.7 752.3,227.6 754.6,227.4 756.9,227.2 759.2,227.0 761.5,226.8 763.8,226.6 766.2,226.4 768.5,226.3 770.8,226.1 773.1,225.9 775.4,225.7 777.7,225.5 780.0,225.3 782.3,225.1 784.6,225.0 786.9,224.8 789.2,224.6 791.5,224.4 793.8,224.2 796.2,224.0 798.5,223.9 800.8,223.7 803.1,223.5 805.4,223.3 807.7,223.1 810.0,222.9 812.3,222.8 814.6,222.6 816.9,222.4 819.2,222.2 821.5,222.0 823.8,221.8 826.2,221.7 828.5,221.5 830.8,221.3 833.1,221.1 835.4,220.9 837.7,220.8 840.0,220.6 842.3,220.4 844.6,220.2 846.9,220.0 849.2,219.8 851.5,219.7 853.8,219.5 856.2,219.3 858.5,219.1 860.8,218.9 863.1,218.8 865.4,218.6 867.7,218.4 870.0,218.2 872.3,218.1 874.6,217.9 876.9,217.7 879.2,217.5 881.5,217.3 883.8,217.2 886.2,217.0 888.5,216.8 890.8,216.6 893.1,216.4 895.4,216.3 897.7,216.1 900.0,215.9" fill="none" stroke="#3576C0" stroke-width="2.4"/><polyline points="540.0,168.5 542.3,168.5 544.6,168.5 546.9,168.5 549.2,168.5 551.5,168.5 553.8,168.5 556.2,168.5 558.5,168.5 560.8,168.5 563.1,168.5 565.4,168.5 567.7,168.5 570.0,168.5 572.3,168.5 574.6,168.6 576.9,168.6 579.2,168.6 581.5,168.6 583.8,168.6 586.2,168.6 588.5,168.6 590.8,168.6 593.1,168.6 595.4,168.6 597.7,168.6 600.0,168.7 602.3,168.7 604.6,168.7 606.9,168.7 609.2,168.7 611.5,168.7 613.8,168.7 616.2,168.8 618.5,168.8 620.8,168.8 623.1,168.8 625.4,168.8 627.7,168.8 630.0,168.9 632.3,168.9 634.6,168.9 636.9,168.9 639.2,168.9 641.5,169.0 643.8,169.0 646.2,169.0 648.5,169.0 650.8,169.1 653.1,169.1 655.4,169.1 657.7,169.1 660.0,169.1 662.3,169.2 664.6,169.2 666.9,169.2 669.2,169.2 671.5,169.3 673.8,169.3 676.2,169.3 678.5,169.4 680.8,169.4 683.1,169.4 685.4,169.4 687.7,169.5 690.0,169.5 692.3,169.5 694.6,169.6 696.9,169.6 699.2,169.6 701.5,169.7 703.8,169.7 706.2,169.7 708.5,169.8 710.8,169.8 713.1,169.8 715.4,169.9 717.7,169.9 720.0,169.9 722.3,170.0 724.6,170.0 726.9,170.1 729.2,170.1 731.5,170.1 733.8,170.2 736.2,170.2 738.5,170.3 740.8,170.3 743.1,170.3 745.4,170.4 747.7,170.4 750.0,170.5 752.3,170.5 754.6,170.6 756.9,170.6 759.2,170.6 761.5,170.7 763.8,170.7 766.2,170.8 768.5,170.8 770.8,170.9 773.1,170.9 775.4,171.0 777.7,171.0 780.0,171.1 782.3,171.1 784.6,171.2 786.9,171.2 789.2,171.3 791.5,171.3 793.8,171.4 796.2,171.4 798.5,171.5 800.8,171.5 803.1,171.6 805.4,171.6 807.7,171.7 810.0,171.7 812.3,171.8 814.6,171.9 816.9,171.9 819.2,172.0 821.5,172.0 823.8,172.1 826.2,172.1 828.5,172.2 830.8,172.3 833.1,172.3 835.4,172.4 837.7,172.4 840.0,172.5 842.3,172.6 844.6,172.6 846.9,172.7 849.2,172.8 851.5,172.8 853.8,172.9 856.2,172.9 858.5,173.0 860.8,173.1 863.1,173.1 865.4,173.2 867.7,173.3 870.0,173.3 872.3,173.4 874.6,173.5 876.9,173.5 879.2,173.6 881.5,173.7 883.8,173.7 886.2,173.8 888.5,173.9 890.8,174.0 893.1,174.0 895.4,174.1 897.7,174.2 900.0,174.2" fill="none" stroke="#C29E08" stroke-width="2.4"/><text x="480" y="385" class="cap" text-anchor="middle">horizontal axis: position 0…39 · blue: sin (even index), yellow: cos (odd index)</text><foreignObject x="80" y="40" width="820" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-lg svg-math-center" data-tex="PE(pos,2i)=\sin\frac{pos}{10000^{2i/d}},\qquad PE(pos,2i{+}1)=\cos\frac{pos}{10000^{2i/d}}"></div></foreignObject></g>
  <g data-key="row" data-only="1"><rect x="186" y="186" width="338" height="42" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><path d="M530 207 H600" class="edge-y" marker-end="url(#ps-arwy)"/></g>
  <g data-key="calc" data-only="1"><text x="620" y="120" class="ttl">row pos = 1</text><text x="620" y="172" class="lbl">sin(1)</text><text x="780" y="172" class="num" style="font-weight:700">= 0.841</text><text x="620" y="212" class="lbl">cos(1)</text><text x="780" y="212" class="num" style="font-weight:700">= 0.540</text><text x="620" y="252" class="lbl">sin(1/100)</text><text x="780" y="252" class="num" style="font-weight:700">= 0.010</text><text x="620" y="292" class="lbl">cos(1/100)</text><text x="780" y="292" class="num" style="font-weight:700">= 1.000</text><text x="620" y="340" class="cap">the first pair changes fast,</text><text x="620" y="358" class="cap">the second hardly moves</text></g>
  <g data-key="enc" data-only="1"><text x="170" y="120" class="ttl">Embedding</text><text x="197.0" y="142" class="cap" text-anchor="middle">x1</text><text x="256.0" y="142" class="cap" text-anchor="middle">x2</text><text x="315.0" y="142" class="cap" text-anchor="middle">x3</text><text x="374.0" y="142" class="cap" text-anchor="middle">x4</text><text x="158" y="172.0" class="lbl" text-anchor="end">You</text><rect x="170" y="150" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="172.0" class="num" text-anchor="middle">0.2</text><rect x="229" y="150" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="172.0" class="num" text-anchor="middle">−0.4</text><rect x="288" y="150" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="347" y="150" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="172.0" class="num" text-anchor="middle">0.1</text><rect x="166" y="185" width="239" height="42" rx="6" class="band-y"/><text x="158" y="211.0" class="lbl" text-anchor="end">are</text><rect x="170" y="189" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="211.0" class="num" text-anchor="middle">−0.3</text><rect x="229" y="189" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="211.0" class="num" text-anchor="middle">0.5</text><rect x="288" y="189" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="211.0" class="num" text-anchor="middle">0.2</text><rect x="347" y="189" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="211.0" class="num" text-anchor="middle">0.8</text><text x="158" y="250.0" class="lbl" text-anchor="end">welcome</text><rect x="170" y="228" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="250.0" class="num" text-anchor="middle">0.9</text><rect x="229" y="228" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="250.0" class="num" text-anchor="middle">0.1</text><rect x="288" y="228" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="250.0" class="num" text-anchor="middle">−0.2</text><rect x="347" y="228" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="250.0" class="num" text-anchor="middle">0.4</text><text x="158" y="289.0" class="lbl" text-anchor="end">PAD</text><rect x="170" y="267" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="289.0" class="num" text-anchor="middle">0.0</text><rect x="229" y="267" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="289.0" class="num" text-anchor="middle">0.0</text><rect x="288" y="267" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="289.0" class="num" text-anchor="middle">0.0</text><rect x="347" y="267" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="289.0" class="num" text-anchor="middle">0.0</text><text x="420" y="245" class="shape" text-anchor="middle">+</text><text x="450" y="120" class="ttl">PE</text><text x="477.0" y="142" class="cap" text-anchor="middle">x1</text><text x="536.0" y="142" class="cap" text-anchor="middle">x2</text><text x="595.0" y="142" class="cap" text-anchor="middle">x3</text><text x="654.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="450" y="150" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="509" y="150" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="568" y="150" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="627" y="150" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="446" y="185" width="239" height="42" rx="6" class="band-y"/><rect x="450" y="189" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="211.0" class="num" text-anchor="middle">0.841</text><rect x="509" y="189" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="211.0" class="num" text-anchor="middle">0.540</text><rect x="568" y="189" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="211.0" class="num" text-anchor="middle">0.010</text><rect x="627" y="189" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="211.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="228" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="250.0" class="num" text-anchor="middle">0.909</text><rect x="509" y="228" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="250.0" class="num" text-anchor="middle">−0.416</text><rect x="568" y="228" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="250.0" class="num" text-anchor="middle">0.020</text><rect x="627" y="228" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="250.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="267" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="289.0" class="num" text-anchor="middle">0.141</text><rect x="509" y="267" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="289.0" class="num" text-anchor="middle">−0.990</text><rect x="568" y="267" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="289.0" class="num" text-anchor="middle">0.030</text><rect x="627" y="267" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="289.0" class="num" text-anchor="middle">1.000</text><text x="700" y="245" class="shape" text-anchor="middle">=</text><text x="725" y="120" class="ttl">next block’s input</text><text x="752.0" y="142" class="cap" text-anchor="middle">x1</text><text x="811.0" y="142" class="cap" text-anchor="middle">x2</text><text x="870.0" y="142" class="cap" text-anchor="middle">x3</text><text x="929.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="725" y="150" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="172.0" class="num" text-anchor="middle">0.200</text><rect x="784" y="150" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="172.0" class="num" text-anchor="middle">0.600</text><rect x="843" y="150" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="172.0" class="num" text-anchor="middle">0.700</text><rect x="902" y="150" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="172.0" class="num" text-anchor="middle">1.100</text><rect x="721" y="185" width="239" height="42" rx="6" class="band-g"/><rect x="725" y="189" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="211.0" class="num" text-anchor="middle">0.541</text><rect x="784" y="189" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="211.0" class="num" text-anchor="middle">1.040</text><rect x="843" y="189" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="211.0" class="num" text-anchor="middle">0.210</text><rect x="902" y="189" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="211.0" class="num" text-anchor="middle">1.800</text><rect x="725" y="228" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="250.0" class="num" text-anchor="middle">1.809</text><rect x="784" y="228" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="250.0" class="num" text-anchor="middle">−0.316</text><rect x="843" y="228" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="250.0" class="num" text-anchor="middle">−0.180</text><rect x="902" y="228" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="250.0" class="num" text-anchor="middle">1.400</text><rect x="725" y="267" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="289.0" class="num" text-anchor="middle">0.141</text><rect x="784" y="267" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="289.0" class="num" text-anchor="middle">−0.990</text><rect x="843" y="267" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="289.0" class="num" text-anchor="middle">0.030</text><rect x="902" y="267" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="289.0" class="num" text-anchor="middle">1.000</text><text x="170" y="350" class="cap">are at position 1: (−0.3, 0.5, 0.2, 0.8) + (0.841, 0.540, 0.010, 1.000) = (0.541, 1.040, 0.210, 1.800)</text><text x="170" y="372" class="cap">the shape does not change: [4, 4] + [4, 4] = [4, 4]</text></g>
  <g data-key="dec" data-only="1"><text x="170" y="120" class="ttl">Embedding</text><text x="197.0" y="142" class="cap" text-anchor="middle">x1</text><text x="256.0" y="142" class="cap" text-anchor="middle">x2</text><text x="315.0" y="142" class="cap" text-anchor="middle">x3</text><text x="374.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="166" y="146" width="239" height="42" rx="6" class="band-y"/><text x="158" y="172.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="170" y="150" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="172.0" class="num" text-anchor="middle">0.1</text><rect x="229" y="150" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="172.0" class="num" text-anchor="middle">0.7</text><rect x="288" y="150" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="172.0" class="num" text-anchor="middle">−0.1</text><rect x="347" y="150" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="172.0" class="num" text-anchor="middle">0.4</text><text x="158" y="211.0" class="lbl" text-anchor="end">De</text><rect x="170" y="189" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="211.0" class="num" text-anchor="middle">0.6</text><rect x="229" y="189" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="211.0" class="num" text-anchor="middle">−0.2</text><rect x="288" y="189" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="211.0" class="num" text-anchor="middle">0.3</text><rect x="347" y="189" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="211.0" class="num" text-anchor="middle">0.5</text><text x="158" y="250.0" class="lbl" text-anchor="end">nada</text><rect x="170" y="228" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="250.0" class="num" text-anchor="middle">−0.4</text><rect x="229" y="228" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="250.0" class="num" text-anchor="middle">0.8</text><rect x="288" y="228" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="250.0" class="num" text-anchor="middle">0.2</text><rect x="347" y="228" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="250.0" class="num" text-anchor="middle">0.1</text><text x="158" y="289.0" class="lbl" text-anchor="end">&lt;END&gt;</text><rect x="170" y="267" width="54" height="34" rx="4" class="cell"/><text x="197.0" y="289.0" class="num" text-anchor="middle">0.3</text><rect x="229" y="267" width="54" height="34" rx="4" class="cell"/><text x="256.0" y="289.0" class="num" text-anchor="middle">0.1</text><rect x="288" y="267" width="54" height="34" rx="4" class="cell"/><text x="315.0" y="289.0" class="num" text-anchor="middle">−0.5</text><rect x="347" y="267" width="54" height="34" rx="4" class="cell"/><text x="374.0" y="289.0" class="num" text-anchor="middle">0.6</text><text x="420" y="245" class="shape" text-anchor="middle">+</text><text x="450" y="120" class="ttl">PE</text><text x="477.0" y="142" class="cap" text-anchor="middle">x1</text><text x="536.0" y="142" class="cap" text-anchor="middle">x2</text><text x="595.0" y="142" class="cap" text-anchor="middle">x3</text><text x="654.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="446" y="146" width="239" height="42" rx="6" class="band-y"/><rect x="450" y="150" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="509" y="150" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="568" y="150" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="172.0" class="num" text-anchor="middle">0.000</text><rect x="627" y="150" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="172.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="189" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="211.0" class="num" text-anchor="middle">0.841</text><rect x="509" y="189" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="211.0" class="num" text-anchor="middle">0.540</text><rect x="568" y="189" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="211.0" class="num" text-anchor="middle">0.010</text><rect x="627" y="189" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="211.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="228" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="250.0" class="num" text-anchor="middle">0.909</text><rect x="509" y="228" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="250.0" class="num" text-anchor="middle">−0.416</text><rect x="568" y="228" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="250.0" class="num" text-anchor="middle">0.020</text><rect x="627" y="228" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="250.0" class="num" text-anchor="middle">1.000</text><rect x="450" y="267" width="54" height="34" rx="4" class="cell"/><text x="477.0" y="289.0" class="num" text-anchor="middle">0.141</text><rect x="509" y="267" width="54" height="34" rx="4" class="cell"/><text x="536.0" y="289.0" class="num" text-anchor="middle">−0.990</text><rect x="568" y="267" width="54" height="34" rx="4" class="cell"/><text x="595.0" y="289.0" class="num" text-anchor="middle">0.030</text><rect x="627" y="267" width="54" height="34" rx="4" class="cell"/><text x="654.0" y="289.0" class="num" text-anchor="middle">1.000</text><text x="700" y="245" class="shape" text-anchor="middle">=</text><text x="725" y="120" class="ttl">next block’s input</text><text x="752.0" y="142" class="cap" text-anchor="middle">x1</text><text x="811.0" y="142" class="cap" text-anchor="middle">x2</text><text x="870.0" y="142" class="cap" text-anchor="middle">x3</text><text x="929.0" y="142" class="cap" text-anchor="middle">x4</text><rect x="721" y="146" width="239" height="42" rx="6" class="band-g"/><rect x="725" y="150" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="172.0" class="num" text-anchor="middle">0.100</text><rect x="784" y="150" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="172.0" class="num" text-anchor="middle">1.700</text><rect x="843" y="150" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="172.0" class="num" text-anchor="middle">−0.100</text><rect x="902" y="150" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="172.0" class="num" text-anchor="middle">1.400</text><rect x="725" y="189" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="211.0" class="num" text-anchor="middle">1.441</text><rect x="784" y="189" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="211.0" class="num" text-anchor="middle">0.340</text><rect x="843" y="189" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="211.0" class="num" text-anchor="middle">0.310</text><rect x="902" y="189" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="211.0" class="num" text-anchor="middle">1.500</text><rect x="725" y="228" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="250.0" class="num" text-anchor="middle">0.509</text><rect x="784" y="228" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="250.0" class="num" text-anchor="middle">0.384</text><rect x="843" y="228" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="250.0" class="num" text-anchor="middle">0.220</text><rect x="902" y="228" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="250.0" class="num" text-anchor="middle">1.100</text><rect x="725" y="267" width="54" height="34" rx="4" class="cell"/><text x="752.0" y="289.0" class="num" text-anchor="middle">0.441</text><rect x="784" y="267" width="54" height="34" rx="4" class="cell"/><text x="811.0" y="289.0" class="num" text-anchor="middle">−0.890</text><rect x="843" y="267" width="54" height="34" rx="4" class="cell"/><text x="870.0" y="289.0" class="num" text-anchor="middle">−0.470</text><rect x="902" y="267" width="54" height="34" rx="4" class="cell"/><text x="929.0" y="289.0" class="num" text-anchor="middle">1.600</text><text x="170" y="350" class="cap">&lt;START&gt; gets the same PE(0) as You in the encoder: position numbering starts over</text><text x="170" y="372" class="cap">the shape does not change: [4, 4] + [4, 4] = [4, 4]</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>The “+” node above each Embedding</h4>
      <p>Both <strong>Position Encoding</strong> nodes are highlighted: a positional code is added to the outputs of Input Embedding and Output Embedding. Then the vectors go to the attention blocks.</p>
    </div>
    <div class="step-panel" data-on="prob" data-focus="prob">
      <div class="step-kicker">Step 2 · the problem</div>
      <h4>Embeddings alone are not enough</h4>
      <p>The token “are” gets the same table row wherever it stands. Attention processes positions in parallel, and rearranging the words only rearranges the output rows. The order has to be put into the numbers themselves.</p>
    </div>
    <div class="step-panel" data-on="pem" data-focus="pem">
      <div class="step-kicker">Step 3 · the positional code</div>
      <h4>Each position has its own vector</h4>
      <p>For each position we compute in advance a vector of the same length d = 4. The code for pos 0 is the same for any token that comes first.</p>
    </div>
    <div class="step-panel" data-on="curves" data-focus="curves">
      <div class="step-kicker">Step 4 · sin and cos</div>
      <h4>Alternating sine and cosine with different frequencies</h4>
      <p>Even coordinates use sin, odd ones cos. The denominator <code>10000^(2i/d)</code> slows down each next pair: the first pair separates neighbors, the last gives a rough “beginning, middle, end”.</p>
    </div>
    <div class="step-panel" data-on="pem row calc" data-focus="calc">
      <div class="step-kicker">Step 5 · one row</div>
      <h4>Computing PE(1) by the formula</h4>
      <p>With d = 4 the first two coordinates are <code>sin(pos)</code> and <code>cos(pos)</code>, the next two are <code>sin(pos/100)</code> and <code>cos(pos/100)</code>. For pos = 1 this gives (0.841, 0.540, 0.010, 1.000).</p>
    </div>
    <div class="step-panel" data-on="enc" data-focus="enc">
      <div class="step-kicker">Step 6 · encoder</div>
      <h4>Adding to the embedding coordinate by coordinate</h4>
      <p>The PE row with the same position number is added to the vector of each token. The sum carries both the token’s content and its place, and the shape stays the same.</p>
    </div>
    <div class="step-panel" data-on="dec" data-focus="dec">
      <div class="step-kicker">Step 7 · decoder</div>
      <h4>The same operation in the decoder branch</h4>
      <p>The decoder has its own embeddings, but the formula of the code is the same, and positions are again counted from zero. In both branches, the vectors that reach attention are Embedding + PE.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> the positional code does not replace the embedding. Their sum goes into the next block: the token’s content plus information about its place in the sequence.</div>

<hr>

<h2 id="dimensions">Chapter 3. Dimensions of matrices and batches</h2>

<p>Now let’s look at the same path for a batch instead of a single word: the ID matrix, the embedding tensor, the positional code and the two-dimensional slice of one sentence.</p>

<p>In practice the model never processes a single sentence: sentences are collected into a <strong>batch</strong> of <code>B</code> examples. To fit the data into a rectangular tensor, all sequences are brought to the same length <code>L</code>: short ones are padded with the service token <code>PAD</code>. This gives the first shape of the pipeline: <code>[B, L]</code>, a matrix of integer IDs.</p>

<p>Embedding adds a coordinate axis to this matrix: each integer becomes a vector of length <code>d_model</code>. From there the shape <code>[B, L, d]</code> stays the same all the way to the output layer; neither attention nor Feed Forward changes it.</p>

<table class="shape-table">
  <tr><th>Object</th><th>Shape</th><th>In the example</th></tr>
  <tr><td>ID matrix</td><td><code>[B, L]</code></td><td><code>[5, 4]</code>, 20 numbers</td></tr>
  <tr><td>Embedding output</td><td><code>[B, L, d]</code></td><td><code>[5, 4, 4]</code>, 80 numbers</td></tr>
  <tr><td>positional code</td><td><code>[L, d]</code></td><td><code>[4, 4]</code>, 16 numbers for the whole batch</td></tr>
  <tr><td>input of the first block</td><td><code>[B, L, d]</code></td><td><code>[5, 4, 4]</code></td></tr>
  <tr><td>slice of one example</td><td><code>[L, d]</code></td><td><code>[4, 4]</code></td></tr>
</table>

<p>The positional code does not depend on the example number: position 2 is position 2 in any sentence of the batch. So it is stored as a matrix <code>[L, d]</code> and <strong>replicated along the batch</strong> during addition. This is ordinary broadcasting: 16 numbers are applied to all five examples.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · shape arithmetic</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Add</span>
      <div class="math-display worked-math" data-tex="[5,\,4,\,4] \;+\; [4,\,4] \;\rightarrow\; \text{broadcast along axis } B"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Result</span>
      <div class="math-display worked-math" data-tex="[5,\,4,\,4]"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> 80 embedding numbers and only 16 numbers of the positional code. The addition does not create a new axis and does not spend memory on five copies: the output shape is exactly the input shape.</p>
</div>

<div class="callout-blue"><strong>Why shapes are treated so strictly:</strong> inside the blocks there are residual connections of the form <code>x + f(x)</code>. Two tensors can be added only if their shapes match, so <code>d_model</code> sets the common width of the whole main path, not of a single layer. Feed Forward expands to <code>d_ff</code> inside but must return to <code>d_model</code> before its output.</div>

<p>From here on we mentally fix the batch: we take one index <code>b</code> and work with the slice <code>[L, d]</code>. This makes attention matrices easier to look at, but in a real run <code>B</code> such slices exist at the same time.</p>

<div class="stage" id="stageDm" tabindex="0">
  <div class="stage-figure">
<svg id="dm" viewBox="0 0 960 560" role="img" aria-label="Dimensions: the transformer diagram, then the path from [B, L] to [B, L, d]">
  <style>
    #dm { font-family: Helvetica, Arial, sans-serif; }
    #dm text { fill: #111111; }
    #dm .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #dm .offt { fill: #A29C92; font-size: 14px; }
    #dm .offs { fill: #A29C92; font-size: 12px; }
    #dm .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #dm .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #dm .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #dm .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #dm .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #dm .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #dm .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #dm .lbl { font-size: 15px; }
    #dm .lbl-b { font-size: 15px; font-weight: 700; }
    #dm .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #dm .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #dm .cap { font-size: 13px; fill: #5E5850; }
    #dm .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #dm .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #dm .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #dm .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #dm .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #dm .band-y { fill: #FFF3C4; }
    #dm .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="dm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="dm-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="dm-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V160 H480 V240 H533" class="line" marker-end="url(#dm-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#dm-arwo)"/>
<path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text>
<text x="754" y="236" class="offs">× N</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text>
<rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/>
<text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text>
<text x="330" y="540" class="cap" text-anchor="middle">source sentence</text>
<text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text><circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330" y="447" class="lbl-b" text-anchor="middle">Input Embedding</text><rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630" y="447" class="lbl-b" text-anchor="middle">Output Embedding</text>
<text x="342" y="482" class="cap" style="fill:#245A98;font-weight:700">[B, L]</text>
<text x="342" y="416" class="cap" style="fill:#245A98;font-weight:700">[B, L, d]</text>
<text x="342" y="364" class="cap" style="fill:#245A98;font-weight:700">[B, L, d]</text>
<text x="312" y="407" class="cap" style="fill:#8C7106;font-weight:700" text-anchor="end">[L, d]</text>
  </g>
  <g data-key="tokg" data-only="1"><text x="60" y="100" class="ttl">tokens · B = 5 sentences</text><text x="50" y="140" class="cap" text-anchor="end">1</text><rect x="60" y="120" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="120" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="120" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="120" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="140" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="174" class="cap" text-anchor="end">2</text><rect x="60" y="154" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="154" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="154" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="154" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="174" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="208" class="cap" text-anchor="end">3</text><rect x="60" y="188" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="188" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="188" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="188" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="208" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="242" class="cap" text-anchor="end">4</text><rect x="60" y="222" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="222" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="222" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="222" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="242" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="50" y="276" class="cap" text-anchor="end">5</text><rect x="60" y="256" width="64" height="30" rx="4" class="cell"/><text x="92.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">You</text><rect x="128" y="256" width="64" height="30" rx="4" class="cell"/><text x="160.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">are</text><rect x="196" y="256" width="64" height="30" rx="4" class="cell"/><text x="228.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">welcome</text><rect x="264" y="256" width="64" height="30" rx="4" class="chip-sp"/><text x="296.0" y="276" class="lbl" text-anchor="middle" style="font-size:13px">PAD</text><text x="60" y="310" class="shape">[5, 4]</text></g>
  <g data-key="idg" data-only="1"><path d="M338 205 H370" class="edge" marker-end="url(#dm-arw)"/><text x="400" y="100" class="ttl">IDs · integers</text><text x="390" y="140" class="cap" text-anchor="end">1</text><rect x="400" y="120" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="140" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="120" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="140" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="120" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="140" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="120" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="140" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="174" class="cap" text-anchor="end">2</text><rect x="400" y="154" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="174" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="154" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="174" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="154" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="174" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="154" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="174" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="208" class="cap" text-anchor="end">3</text><rect x="400" y="188" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="208" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="188" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="208" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="188" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="208" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="188" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="208" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="242" class="cap" text-anchor="end">4</text><rect x="400" y="222" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="242" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="222" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="242" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="222" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="242" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="222" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="242" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="390" y="276" class="cap" text-anchor="end">5</text><rect x="400" y="256" width="64" height="30" rx="4" class="cell"/><text x="432.0" y="276" class="id" text-anchor="middle" style="font-size:13px">57</text><rect x="468" y="256" width="64" height="30" rx="4" class="cell"/><text x="500.0" y="276" class="id" text-anchor="middle" style="font-size:13px">62</text><rect x="536" y="256" width="64" height="30" rx="4" class="cell"/><text x="568.0" y="276" class="id" text-anchor="middle" style="font-size:13px">17</text><rect x="604" y="256" width="64" height="30" rx="4" class="cell"/><text x="636.0" y="276" class="id" text-anchor="middle" style="font-size:13px">1</text><text x="400" y="310" class="shape" style="fill:#245A98">[B, L] = [5, 4]</text></g>
  <g data-key="emb" data-only="1"><path d="M678 205 H706" class="edge" marker-end="url(#dm-arw)"/><text x="716" y="100" class="ttl">Embedding · + axis d</text><rect x="768" y="118" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="755" y="131" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="742" y="144" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="729" y="157" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="716" y="170" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="728" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><text x="791.0" y="308" class="cap" text-anchor="middle">example 1 in front, 5 at the back</text><text x="716" y="340" class="shape" style="fill:#245A98">[B, L, d] = [5, 4, 4]</text></g>
  <g data-key="pe" data-only="1"><text x="610" y="380" class="ttl">PE: [L, d] = [4, 4]</text><text x="598" y="432.0" class="lbl" text-anchor="end">pos 0</text><rect x="610" y="410" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="432.0" class="num" text-anchor="middle">0.000</text><rect x="676" y="410" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="432.0" class="num" text-anchor="middle">1.000</text><rect x="742" y="410" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="432.0" class="num" text-anchor="middle">0.000</text><rect x="808" y="410" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="432.0" class="num" text-anchor="middle">1.000</text><text x="598" y="470.0" class="lbl" text-anchor="end">pos 1</text><rect x="610" y="448" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="470.0" class="num" text-anchor="middle">0.841</text><rect x="676" y="448" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="470.0" class="num" text-anchor="middle">0.540</text><rect x="742" y="448" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="470.0" class="num" text-anchor="middle">0.010</text><rect x="808" y="448" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="470.0" class="num" text-anchor="middle">1.000</text><text x="598" y="508.0" class="lbl" text-anchor="end">pos 2</text><rect x="610" y="486" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="508.0" class="num" text-anchor="middle">0.909</text><rect x="676" y="486" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="508.0" class="num" text-anchor="middle">−0.416</text><rect x="742" y="486" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="508.0" class="num" text-anchor="middle">0.020</text><rect x="808" y="486" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="508.0" class="num" text-anchor="middle">1.000</text><text x="598" y="546.0" class="lbl" text-anchor="end">pos 3</text><rect x="610" y="524" width="62" height="34" rx="4" class="cell"/><text x="641.0" y="546.0" class="num" text-anchor="middle">0.141</text><rect x="676" y="524" width="62" height="34" rx="4" class="cell"/><text x="707.0" y="546.0" class="num" text-anchor="middle">−0.990</text><rect x="742" y="524" width="62" height="34" rx="4" class="cell"/><text x="773.0" y="546.0" class="num" text-anchor="middle">0.030</text><rect x="808" y="524" width="62" height="34" rx="4" class="cell"/><text x="839.0" y="546.0" class="num" text-anchor="middle">1.000</text><path d="M940 400 V300" class="edge-y" marker-end="url(#dm-arwy)"/><text x="932" y="380" class="cap" style="fill:#8C7106" text-anchor="end">× 5</text></g>
  <g data-key="peq" data-only="1"><text x="60" y="440" class="shape">[5, 4, 4] + [4, 4] → [5, 4, 4]</text><text x="60" y="466" class="cap">the same PE matrix is added to every example (broadcast);</text><text x="60" y="484" class="cap">16 numbers per batch, no new axis and no five copies</text></g>
  <g data-key="slice" data-only="1"><rect x="768" y="118" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="755" y="131" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="742" y="144" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="729" y="157" width="150" height="118" rx="6" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.3"/><rect x="716" y="170" width="150" height="118" rx="6" fill="#F0FAF0" stroke="#73B222" stroke-width="2.4"/><rect x="728" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="182" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="207" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="232" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="728" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="760" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="792" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><rect x="824" y="257" width="28" height="20" rx="3" fill="#fff" stroke="#CAD7E5"/><text x="791.0" y="308" class="cap" text-anchor="middle">example 1 in front, 5 at the back</text><text x="150" y="380" class="ttl">slice of example b = 1: [L, d] = [4, 4]</text><text x="138" y="432.0" class="lbl" text-anchor="end">You</text><rect x="150" y="410" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="432.0" class="num" text-anchor="middle">0.200</text><rect x="216" y="410" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="432.0" class="num" text-anchor="middle">0.600</text><rect x="282" y="410" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="432.0" class="num" text-anchor="middle">0.700</text><rect x="348" y="410" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="432.0" class="num" text-anchor="middle">1.100</text><text x="138" y="470.0" class="lbl" text-anchor="end">are</text><rect x="150" y="448" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="470.0" class="num" text-anchor="middle">0.541</text><rect x="216" y="448" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="470.0" class="num" text-anchor="middle">1.040</text><rect x="282" y="448" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="470.0" class="num" text-anchor="middle">0.210</text><rect x="348" y="448" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="470.0" class="num" text-anchor="middle">1.800</text><text x="138" y="508.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="486" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="508.0" class="num" text-anchor="middle">1.809</text><rect x="216" y="486" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="508.0" class="num" text-anchor="middle">−0.316</text><rect x="282" y="486" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="508.0" class="num" text-anchor="middle">−0.180</text><rect x="348" y="486" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="508.0" class="num" text-anchor="middle">1.400</text><text x="138" y="546.0" class="lbl" text-anchor="end">PAD</text><rect x="150" y="524" width="62" height="34" rx="4" class="cell"/><text x="181.0" y="546.0" class="num" text-anchor="middle">0.141</text><rect x="216" y="524" width="62" height="34" rx="4" class="cell"/><text x="247.0" y="546.0" class="num" text-anchor="middle">−0.990</text><rect x="282" y="524" width="62" height="34" rx="4" class="cell"/><text x="313.0" y="546.0" class="num" text-anchor="middle">0.030</text><rect x="348" y="524" width="62" height="34" rx="4" class="cell"/><text x="379.0" y="546.0" class="num" text-anchor="middle">1.000</text></g>
  <g data-key="flow" data-only="1"><text x="90" y="200" class="shape" text-anchor="middle">[5, 4, 4]</text><text x="90" y="222" class="cap" text-anchor="middle">B, L, d</text><path d="M150 194 H226" class="edge" marker-end="url(#dm-arw)"/><rect x="230" y="170" width="200" height="48" rx="8" class="bx"/><text x="330" y="200" class="lbl-b" text-anchor="middle">Encoder × N</text><path d="M430 194 H506" class="edge" marker-end="url(#dm-arw)"/><text x="570" y="200" class="shape" text-anchor="middle">[5, 4, 4]</text><text x="570" y="222" class="cap" text-anchor="middle">encoder memory</text><path d="M570 234 V282 H330 V322" class="edge" marker-end="url(#dm-arw)"/><text x="590" y="274" class="cap">keys and values for cross-attention</text><text x="90" y="360" class="shape" text-anchor="middle">[5, 3, 4]</text><text x="90" y="382" class="cap" text-anchor="middle">B, T, d</text><path d="M150 354 H226" class="edge" marker-end="url(#dm-arw)"/><rect x="230" y="330" width="200" height="48" rx="8" class="bx"/><text x="330" y="360" class="lbl-b" text-anchor="middle">Decoder × N</text><path d="M430 354 H506" class="edge" marker-end="url(#dm-arw)"/><text x="570" y="360" class="shape" text-anchor="middle">[5, 3, 4]</text><path d="M632 354 H686" class="edge" marker-end="url(#dm-arw)"/><rect x="690" y="330" width="100" height="48" rx="8" class="bg"/><text x="740" y="360" class="lbl-b" text-anchor="middle">Linear</text><path d="M790 354 H822" class="edge" marker-end="url(#dm-arw)"/><text x="880" y="360" class="shape" text-anchor="middle" style="fill:#4d7a14">[5, 3, |V|]</text><text x="880" y="382" class="cap" text-anchor="middle">vocabulary logits</text><foreignObject x="90" y="450.82" width="621" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>shapes change temporarily inside blocks (<span data-tex="Q, K, V, d_{ff}"></span>), but before the residual sum</span></div></foreignObject><text x="90" y="490" class="cap">they return to d, otherwise x + f(x) cannot be added</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>The same input, now with shapes</h4>
      <p>Embedding and Position Encoding, the blocks of the last two chapters, are highlighted. Now we track the shape instead of the numbers: <code>[B, L]</code> comes in from below, <code>[B, L, d]</code> goes up.</p>
    </div>
    <div class="step-panel" data-on="tokg" data-focus="tokg">
      <div class="step-kicker">Step 2 · batch</div>
      <h4>A batch consists of B sentences of the same length</h4>
      <p>For clarity we repeat one sentence five times. All sequences are brought to length L = 4, and short ones are padded with the token PAD.</p>
    </div>
    <div class="step-panel" data-on="tokg idg" data-focus="idg">
      <div class="step-kicker">Step 3 · ID matrix</div>
      <h4>The tokens turn into a [B, L] matrix</h4>
      <p>The vocabulary changes the contents of the cells but not the number of rows and positions. Embedding receives a matrix of integer IDs of shape <code>[5, 4]</code>, 20 numbers in total.</p>
    </div>
    <div class="step-panel" data-on="tokg idg emb" data-focus="emb">
      <div class="step-kicker">Step 4 · Embedding</div>
      <h4>Embedding adds a coordinate axis</h4>
      <p>Each ID is replaced by a vector of d = 4 numbers. Each row of IDs becomes a 4 × 4 matrix, and five such matrices form a tensor <code>[5, 4, 4]</code>, 80 numbers.</p>
    </div>
    <div class="step-panel" data-on="tokg idg emb pe peq" data-focus="pe">
      <div class="step-kicker">Step 5 · positions</div>
      <h4>The positional code is replicated along the batch</h4>
      <p>Position 2 is position 2 in any sentence, so the code is stored as <code>[L, d]</code> and added to all five examples. The shape does not change after the addition.</p>
    </div>
    <div class="step-panel" data-on="tokg idg slice pe" data-focus="slice">
      <div class="step-kicker">Step 6 · slice</div>
      <h4>One example is a two-dimensional matrix [L, d]</h4>
      <p>To study the transformer on one sentence, we fix the index b. What remains is a <code>[4, 4]</code> matrix: a row is a position, a column is a coordinate. The other four examples are still there, we just do not draw them.</p>
    </div>
    <div class="step-panel" data-on="flow" data-focus="flow">
      <div class="step-kicker">Step 7 · the main stream</div>
      <h4>The width d holds until the very output</h4>
      <p>The encoder returns <code>[5, 4, 4]</code>, the decoder with three tokens returns <code>[5, 3, 4]</code>: the length T may differ from L. Only the final Linear changes d to the vocabulary size.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> the width of the main stream is <code>d_model</code>. Sublayers may change their inner width temporarily, but before the residual sum they return to a compatible shape.</div>

<hr>

<h2 id="input-summary">Chapter 4. The full input: Embedding + Position</h2>

<p>Let’s put the previous steps into one chain for the sentence “You are welcome”: from a word ID to the finished vector at its position.</p>

<p>The input of any Transformer block is described by one line: for the token at position <code>j</code>, take its row from the embedding table and add the positional code.</p>

<div class="math-display" data-tex="X[j] = E[\mathrm{token}_j] + PE(j)"></div>

<p>Let’s follow the word <code>are</code> at position 1. The vocabulary gives ID 62, the table gives a vector of four numbers, and the positional code is added to it coordinate by coordinate.</p>

<div class="worked-example"><div class="worked-label">Numerical example · are at position 1</div><div class="worked-trace"><div class="worked-trace-title">The word’s content + its place</div>
<div class="worked-trace-row"><div class="worked-trace-name">Embedding</div><div class="math-display worked-trace-math" data-tex="E[62] = (-0.3,\;0.5,\;0.2,\;0.8)"></div><div class="worked-trace-note">row of the token are</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">PE(1)</div><div class="math-display worked-trace-math" data-tex="PE(1) = (0.841,\;0.540,\;0.010,\;1.000)"></div><div class="worked-trace-note">code of the second position, counting from 0</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">X[1]</div><div class="math-display worked-trace-math" data-tex="X[1] = (0.541,\;1.040,\;0.210,\;1.800)"></div><div class="worked-trace-note">coordinate-wise sum, the width does not change</div></div>
</div><p class="worked-reading"><strong>How to read this:</strong> the same operation is done for You and welcome, but with their own rows of E and positions 0 and 2. Together the three vectors form a <code>[3, 4]</code> matrix.</p></div>

<div class="callout-blue"><strong>What has not happened yet:</strong> the vector of are does not use the neighboring words You and welcome. Their influence appears in the self-attention of the next block.</div>

<p>Let’s go through the whole chain step by step, from the text to the finished encoder input.</p>

<div class="stage" id="stageFi" tabindex="0">
  <div class="stage-figure">
<svg id="fi" viewBox="0 0 960 560" role="img" aria-label="The full input: the transformer diagram, then tokens, embeddings, positions and their sum">
  <style>
    #fi { font-family: Helvetica, Arial, sans-serif; }
    #fi text { fill: #111111; }
    #fi .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #fi .offt { fill: #A29C92; font-size: 14px; }
    #fi .offs { fill: #A29C92; font-size: 12px; }
    #fi .is-focus .offt, #fi .is-focus .offs { font-weight: 400; }
    #fi .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #fi .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #fi .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #fi .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #fi .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #fi .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #fi .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #fi .lbl { font-size: 15px; }
    #fi .lbl-b { font-size: 15px; font-weight: 700; }
    #fi .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #fi .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #fi .cap { font-size: 13px; fill: #5E5850; }
    #fi .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #fi .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #fi .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #fi .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #fi .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #fi .band-y { fill: #FFF3C4; }
    #fi .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="fi-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="fi-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="fi-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="fi-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#fi-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#fi-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>

  </g>
  <g data-key="tok" data-only="1"><text x="305" y="70" class="cap" text-anchor="middle">pos 0</text><text x="475" y="70" class="cap" text-anchor="middle">pos 1</text><text x="645" y="70" class="cap" text-anchor="middle">pos 2</text><text x="40" y="105" class="ttl">tokens</text><rect x="240" y="80" width="130" height="40" rx="8" class="chip"/><text x="305.0" y="105.0" class="lbl" text-anchor="middle">You</text><rect x="410" y="80" width="130" height="40" rx="8" class="chip"/><text x="475.0" y="105.0" class="lbl" text-anchor="middle">are</text><rect x="580" y="80" width="130" height="40" rx="8" class="chip"/><text x="645.0" y="105.0" class="lbl" text-anchor="middle">welcome</text></g>
  <g data-key="ids" data-only="1"><text x="40" y="195" class="ttl">vocabulary IDs</text><path d="M305 124 V162" class="edge" marker-end="url(#fi-arw)"/><path d="M475 124 V162" class="edge" marker-end="url(#fi-arw)"/><path d="M645 124 V162" class="edge" marker-end="url(#fi-arw)"/><rect x="240" y="170" width="130" height="40" rx="8" class="chip"/><text x="305.0" y="195.0" class="id" text-anchor="middle">57</text><rect x="410" y="170" width="130" height="40" rx="8" class="chip"/><text x="475.0" y="195.0" class="id" text-anchor="middle">62</text><rect x="580" y="170" width="130" height="40" rx="8" class="chip"/><text x="645.0" y="195.0" class="id" text-anchor="middle">17</text></g>
  <g data-key="emb" data-only="1"><text x="150" y="270" class="ttl">E[token] · word</text><text x="177.0" y="292" class="cap" text-anchor="middle">x1</text><text x="236.0" y="292" class="cap" text-anchor="middle">x2</text><text x="295.0" y="292" class="cap" text-anchor="middle">x3</text><text x="354.0" y="292" class="cap" text-anchor="middle">x4</text><text x="138" y="322.0" class="lbl" text-anchor="end">You</text><rect x="150" y="300" width="54" height="34" rx="4" class="cell" /><text x="177.0" y="322.0" class="num" text-anchor="middle">0.2</text><rect x="209" y="300" width="54" height="34" rx="4" class="cell" /><text x="236.0" y="322.0" class="num" text-anchor="middle">−0.4</text><rect x="268" y="300" width="54" height="34" rx="4" class="cell" /><text x="295.0" y="322.0" class="num" text-anchor="middle">0.7</text><rect x="327" y="300" width="54" height="34" rx="4" class="cell" /><text x="354.0" y="322.0" class="num" text-anchor="middle">0.1</text><rect x="146" y="335" width="239" height="42" rx="6" class="band-y"/><text x="138" y="361.0" class="lbl" text-anchor="end">are</text><rect x="150" y="339" width="54" height="34" rx="4" class="cell" /><text x="177.0" y="361.0" class="num" text-anchor="middle">−0.3</text><rect x="209" y="339" width="54" height="34" rx="4" class="cell" /><text x="236.0" y="361.0" class="num" text-anchor="middle">0.5</text><rect x="268" y="339" width="54" height="34" rx="4" class="cell" /><text x="295.0" y="361.0" class="num" text-anchor="middle">0.2</text><rect x="327" y="339" width="54" height="34" rx="4" class="cell" /><text x="354.0" y="361.0" class="num" text-anchor="middle">0.8</text><text x="138" y="400.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="378" width="54" height="34" rx="4" class="cell" /><text x="177.0" y="400.0" class="num" text-anchor="middle">0.9</text><rect x="209" y="378" width="54" height="34" rx="4" class="cell" /><text x="236.0" y="400.0" class="num" text-anchor="middle">0.1</text><rect x="268" y="378" width="54" height="34" rx="4" class="cell" /><text x="295.0" y="400.0" class="num" text-anchor="middle">−0.2</text><rect x="327" y="378" width="54" height="34" rx="4" class="cell" /><text x="354.0" y="400.0" class="num" text-anchor="middle">0.4</text></g>
  <g data-key="pe" data-only="1"><text x="405" y="362" class="shape" text-anchor="middle">+</text><text x="430" y="270" class="ttl">PE(pos) · place</text><text x="457.0" y="292" class="cap" text-anchor="middle">x1</text><text x="516.0" y="292" class="cap" text-anchor="middle">x2</text><text x="575.0" y="292" class="cap" text-anchor="middle">x3</text><text x="634.0" y="292" class="cap" text-anchor="middle">x4</text><rect x="430" y="300" width="54" height="34" rx="4" class="cell" /><text x="457.0" y="322.0" class="num" text-anchor="middle">0.000</text><rect x="489" y="300" width="54" height="34" rx="4" class="cell" /><text x="516.0" y="322.0" class="num" text-anchor="middle">1.000</text><rect x="548" y="300" width="54" height="34" rx="4" class="cell" /><text x="575.0" y="322.0" class="num" text-anchor="middle">0.000</text><rect x="607" y="300" width="54" height="34" rx="4" class="cell" /><text x="634.0" y="322.0" class="num" text-anchor="middle">1.000</text><rect x="426" y="335" width="239" height="42" rx="6" class="band-y"/><rect x="430" y="339" width="54" height="34" rx="4" class="cell" /><text x="457.0" y="361.0" class="num" text-anchor="middle">0.841</text><rect x="489" y="339" width="54" height="34" rx="4" class="cell" /><text x="516.0" y="361.0" class="num" text-anchor="middle">0.540</text><rect x="548" y="339" width="54" height="34" rx="4" class="cell" /><text x="575.0" y="361.0" class="num" text-anchor="middle">0.010</text><rect x="607" y="339" width="54" height="34" rx="4" class="cell" /><text x="634.0" y="361.0" class="num" text-anchor="middle">1.000</text><rect x="430" y="378" width="54" height="34" rx="4" class="cell" /><text x="457.0" y="400.0" class="num" text-anchor="middle">0.909</text><rect x="489" y="378" width="54" height="34" rx="4" class="cell" /><text x="516.0" y="400.0" class="num" text-anchor="middle">−0.416</text><rect x="548" y="378" width="54" height="34" rx="4" class="cell" /><text x="575.0" y="400.0" class="num" text-anchor="middle">0.020</text><rect x="607" y="378" width="54" height="34" rx="4" class="cell" /><text x="634.0" y="400.0" class="num" text-anchor="middle">1.000</text></g>
  <g data-key="sum" data-only="1"><text x="685" y="362" class="shape" text-anchor="middle">=</text><text x="710" y="270" class="ttl">X · encoder input</text><text x="737.0" y="292" class="cap" text-anchor="middle">x1</text><text x="796.0" y="292" class="cap" text-anchor="middle">x2</text><text x="855.0" y="292" class="cap" text-anchor="middle">x3</text><text x="914.0" y="292" class="cap" text-anchor="middle">x4</text><rect x="710" y="300" width="54" height="34" rx="4" class="cell" /><text x="737.0" y="322.0" class="num" text-anchor="middle">0.200</text><rect x="769" y="300" width="54" height="34" rx="4" class="cell" /><text x="796.0" y="322.0" class="num" text-anchor="middle">0.600</text><rect x="828" y="300" width="54" height="34" rx="4" class="cell" /><text x="855.0" y="322.0" class="num" text-anchor="middle">0.700</text><rect x="887" y="300" width="54" height="34" rx="4" class="cell" /><text x="914.0" y="322.0" class="num" text-anchor="middle">1.100</text><rect x="706" y="335" width="239" height="42" rx="6" class="band-g"/><rect x="710" y="339" width="54" height="34" rx="4" class="cell" /><text x="737.0" y="361.0" class="num" text-anchor="middle">0.541</text><rect x="769" y="339" width="54" height="34" rx="4" class="cell" /><text x="796.0" y="361.0" class="num" text-anchor="middle">1.040</text><rect x="828" y="339" width="54" height="34" rx="4" class="cell" /><text x="855.0" y="361.0" class="num" text-anchor="middle">0.210</text><rect x="887" y="339" width="54" height="34" rx="4" class="cell" /><text x="914.0" y="361.0" class="num" text-anchor="middle">1.800</text><rect x="710" y="378" width="54" height="34" rx="4" class="cell" /><text x="737.0" y="400.0" class="num" text-anchor="middle">1.809</text><rect x="769" y="378" width="54" height="34" rx="4" class="cell" /><text x="796.0" y="400.0" class="num" text-anchor="middle">−0.316</text><rect x="828" y="378" width="54" height="34" rx="4" class="cell" /><text x="855.0" y="400.0" class="num" text-anchor="middle">−0.180</text><rect x="887" y="378" width="54" height="34" rx="4" class="cell" /><text x="914.0" y="400.0" class="num" text-anchor="middle">1.400</text><text x="150" y="470" class="cap">are at position 1: (−0.3, 0.5, 0.2, 0.8) + (0.841, 0.540, 0.010, 1.000) = (0.541, 1.040, 0.210, 1.800)</text><text x="150" y="494" class="shape" style="fill:#4d7a14">X: [L, d] = [3, 4]</text></g>
  <g data-key="cmp" data-only="1"><line x1="180" x2="800" y1="330" y2="330" stroke="#9A948A"/><text x="170" y="334" class="cap" text-anchor="end">0</text><rect x="224" y="330.0" width="40" height="33.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="244" y="381.0" class="cap" text-anchor="middle">−0.3</text><rect x="276" y="270.4" width="40" height="59.6" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="296" y="262.4" class="cap" text-anchor="middle">0.541</text><text x="270" y="400" class="cap" text-anchor="middle">x1</text><rect x="369" y="275.0" width="40" height="55.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="389" y="267.0" class="cap" text-anchor="middle">0.5</text><rect x="421" y="215.6" width="40" height="114.4" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="441" y="207.6" class="cap" text-anchor="middle">1.040</text><text x="415" y="400" class="cap" text-anchor="middle">x2</text><rect x="514" y="308.0" width="40" height="22.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="534" y="300.0" class="cap" text-anchor="middle">0.2</text><rect x="566" y="306.9" width="40" height="23.1" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="586" y="298.9" class="cap" text-anchor="middle">0.210</text><text x="560" y="400" class="cap" text-anchor="middle">x3</text><rect x="659" y="242.0" width="40" height="88.0" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.6"/><text x="679" y="234.0" class="cap" text-anchor="middle">0.8</text><rect x="711" y="132.0" width="40" height="198.0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/><text x="731" y="124.0" class="cap" text-anchor="middle">1.800</text><text x="705" y="400" class="cap" text-anchor="middle">x4</text><rect x="180" y="430" width="14" height="14" fill="#EAF2FA" stroke="#3576C0"/><text x="202" y="442" class="cap">E[are]: the word only</text><rect x="420" y="430" width="14" height="14" fill="#F0FAF0" stroke="#73B222"/><text x="442" y="442" class="cap">X[1] = E[are] + PE(1): the word and its place</text><rect x="176" y="470" width="610" height="40" rx="8" class="br"/><text x="192" y="495" class="lbl" style="fill:#a30908">the neighbors You and welcome are not in X[1] yet, self-attention will add them</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Encoder input: Embedding + Position Encoding</h4>
      <p>Input Embedding and the “+” node above it are highlighted. This chapter joins both previous operations into one chain and brings the sentence “You are welcome” to the finished encoder input.</p>
    </div>
    <div class="step-panel" data-on="tok ids" data-focus="ids">
      <div class="step-kicker">Step 2 · text</div>
      <h4>Three tokens, three positions, three IDs</h4>
      <p>You, are and welcome stand at positions 0, 1, 2. The vocabulary gives them IDs 57, 62, 17. An ID points to a table row and knows nothing about the position.</p>
    </div>
    <div class="step-panel" data-on="tok ids emb" data-focus="emb">
      <div class="step-kicker">Step 3 · Embedding</div>
      <h4>The ID selects a row of table E</h4>
      <p>Each ID retrieves a vector of length 4. Three tokens give a <code>[3, 4]</code> matrix, where the row “are” is the same in any sentence.</p>
    </div>
    <div class="step-panel" data-on="tok ids emb pe" data-focus="pe">
      <div class="step-kicker">Step 4 · Position Encoding</div>
      <h4>Each position has its own code</h4>
      <p>For positions 0, 1, 2 we take rows of the sinusoidal encoding. They depend only on the place number, not on the word, and also form a <code>[3, 4]</code> matrix.</p>
    </div>
    <div class="step-panel" data-on="tok ids emb pe sum" data-focus="sum">
      <div class="step-kicker">Step 5 · sum</div>
      <h4><span class="math-inline" data-tex="X[j] = E[\text{token}_j] + PE(j)"></span></h4>
      <p>We add coordinate by coordinate, row to row. The width stays 4, and a matrix <code>X</code> of shape <code>[3, 4]</code> goes to the encoder input.</p>
    </div>
    <div class="step-panel" data-on="cmp" data-focus="cmp">
      <div class="step-kicker">Step 6 · before and after</div>
      <h4>What the position added to “are”</h4>
      <p>The “fast” coordinates x1 and x2 shifted the most, while x3 hardly changed. But the vector still describes only the token itself and its place: it has no sentence context yet.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> the encoder and the decoder receive not a “pure” embedding but a token vector with the position added, still without the sentence context.</div>

<hr>

<h2 id="encoder">Chapter 5. Encoder: how the input sentence is processed</h2>

<p>One encoder layer applies self-attention, a residual connection with LayerNorm, Feed Forward, and a second residual connection with LayerNorm, in this order. Such layers then form a stack.</p>

<p>An encoder layer consists of just two sublayers, and each is wrapped in the same construction: add the input back and normalize. In the classic (Post-LN) form it looks like this:</p>

<div class="math-display" data-tex="y = \mathrm{LayerNorm}\big(x + \mathrm{SelfAttention}(x)\big), \qquad z = \mathrm{LayerNorm}\big(y + \mathrm{FFN}(y)\big)"></div>

<p>The two sublayers have different roles. <strong>Self-attention mixes positions</strong>: an output row is a weighted sum of rows from the whole sentence, so this is the only place where tokens learn about each other at all. <strong>Feed Forward, on the contrary, mixes nothing</strong>: the same two-layer network is applied to each row separately.</p>

<div class="math-display" data-tex="\mathrm{FFN}(y) = \max(0,\; y W_1 + b_1)\, W_2 + b_2"></div>

<p>Inside Feed Forward the vector expands temporarily: from 4 to 8 coordinates in our example, from 512 to 2048 in the original model. The expansion with ReLU in the middle provides the nonlinearity without which the stack of layers would collapse into one linear transformation. At the output the width always returns to <code>d_model</code>.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · the token are at position 1</div>
  <div class="worked-trace">
    <div class="worked-trace-title">One pass through the first sublayer</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">weights</div>
      <div class="math-display worked-trace-math" data-tex="\alpha = (0.132,\;0.736,\;0.132)"></div>
      <div class="worked-trace-note">the token gave itself more than half of the weight</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">A[1]</div>
      <div class="math-display worked-trace-math" data-tex="\textstyle\sum_k \alpha_k X[k] = (0.664,\;0.803,\;0.223,\;1.655)"></div>
      <div class="worked-trace-note">a mix of three rows: You, are, welcome</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">residual</div>
      <div class="math-display worked-trace-math" data-tex="X[1] + A[1] = (1.205,\;1.844,\;0.433,\;3.455)"></div>
      <div class="worked-trace-note">the scale has grown: a sum of two vectors</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">LayerNorm</div>
      <div class="math-display worked-trace-math" data-tex="y = (-0.476,\;0.098,\;-1.170,\;1.547)"></div>
      <div class="worked-trace-note">mean 0, standard deviation 1</div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> the residual adds the attention correction to the original vector. In this teaching LayerNorm γ = 1 and β = 0: normalization gives a mean near zero and a variance near one and keeps the four coordinates.</p>
</div>

<p>Let’s go through one whole layer step by step, and then see how layers form a stack and what goes from it to the decoder.</p>

<div class="stage" id="stageEn" tabindex="0">
  <div class="stage-figure">
<svg id="en" viewBox="0 0 960 560" role="img" aria-label="Encoder: the transformer diagram, then one layer step by step and the stack">
  <style>
    #en { font-family: Helvetica, Arial, sans-serif; }
    #en text { fill: #111111; }
    #en .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #en .offt { fill: #A29C92; font-size: 14px; }
    #en .offs { fill: #A29C92; font-size: 12px; }
    #en .is-focus .offt, #en .is-focus .offs { font-weight: 400; }
    #en .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #en .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #en .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #en .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #en .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #en .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #en .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #en .lbl { font-size: 15px; }
    #en .lbl-b { font-size: 15px; font-weight: 700; }
    #en .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #en .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #en .cap { font-size: 13px; fill: #5E5850; }
    #en .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #en .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #en .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #en .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #en .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #en .band-y { fill: #FFF3C4; }
    #en .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="en-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="en-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="en-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="en-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#en-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#en-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="x" data-only="1"><text x="300" y="120" class="ttl">X = Embedding + PE</text><text x="342.0" y="142" class="cap" text-anchor="middle">x1</text><text x="432.0" y="142" class="cap" text-anchor="middle">x2</text><text x="522.0" y="142" class="cap" text-anchor="middle">x3</text><text x="612.0" y="142" class="cap" text-anchor="middle">x4</text><text x="288" y="172.0" class="lbl" text-anchor="end">You</text><rect x="300" y="150" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="172.0" class="num" text-anchor="middle">0.200</text><rect x="390" y="150" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="172.0" class="num" text-anchor="middle">0.600</text><rect x="480" y="150" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="172.0" class="num" text-anchor="middle">0.700</text><rect x="570" y="150" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="172.0" class="num" text-anchor="middle">1.100</text><rect x="296" y="186" width="362" height="42" rx="6" class="band-y"/><text x="288" y="212.0" class="lbl" text-anchor="end">are</text><rect x="300" y="190" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="212.0" class="num" text-anchor="middle">0.541</text><rect x="390" y="190" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="212.0" class="num" text-anchor="middle">1.040</text><rect x="480" y="190" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="212.0" class="num" text-anchor="middle">0.210</text><rect x="570" y="190" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="212.0" class="num" text-anchor="middle">1.800</text><text x="288" y="252.0" class="lbl" text-anchor="end">welcome</text><rect x="300" y="230" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="252.0" class="num" text-anchor="middle">1.809</text><rect x="390" y="230" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="252.0" class="num" text-anchor="middle">−0.316</text><rect x="480" y="230" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="252.0" class="num" text-anchor="middle">−0.180</text><rect x="570" y="230" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="252.0" class="num" text-anchor="middle">1.400</text><text x="300" y="320" class="shape" style="fill:#245A98">[L, d] = [3, 4]</text><text x="300" y="344" class="cap">in a batch [B, 3, 4]; the encoder gets all rows at once</text></g>
  <g data-key="att" data-only="1"><text x="260" y="100" class="ttl">attention weights for the query “are”</text><text x="246" y="142" class="lbl" text-anchor="end">You</text><rect x="260" y="120" width="500" height="32" rx="4" fill="#F4F3EF"/><rect x="260" y="120" width="65.9" height="32" rx="4" class="br"/><text x="335.9" y="142" class="lbl-b">13.2%</text><text x="246" y="192" class="lbl" text-anchor="end">are</text><rect x="260" y="170" width="500" height="32" rx="4" fill="#F4F3EF"/><rect x="260" y="170" width="368.2" height="32" rx="4" class="br"/><text x="638.2" y="192" class="lbl-b">73.6%</text><text x="246" y="242" class="lbl" text-anchor="end">welcome</text><rect x="260" y="220" width="500" height="32" rx="4" fill="#F4F3EF"/><rect x="260" y="220" width="65.9" height="32" rx="4" class="br"/><text x="335.9" y="242" class="lbl-b">13.2%</text><foreignObject x="110" y="330.1" width="176" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="A[1] = \sum_k \alpha_k X[k]"></div></foreignObject><rect x="300" y="330" width="84" height="34" rx="4" class="br"/><text x="342.0" y="352" class="num" text-anchor="middle">0.664</text><rect x="390" y="330" width="84" height="34" rx="4" class="br"/><text x="432.0" y="352" class="num" text-anchor="middle">0.803</text><rect x="480" y="330" width="84" height="34" rx="4" class="br"/><text x="522.0" y="352" class="num" text-anchor="middle">0.223</text><rect x="570" y="330" width="84" height="34" rx="4" class="br"/><text x="612.0" y="352" class="num" text-anchor="middle">1.655</text><text x="300" y="400" class="cap">one teaching head, V = X: the output is a mix of all three rows</text></g>
  <g data-key="an1" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">X[1] · input</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.541</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">1.040</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">0.210</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.800</text><text x="346" y="202" class="lbl" text-anchor="end">+ A[1] · attention</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">0.664</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">0.803</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">0.223</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.655</text><text x="346" y="272" class="lbl" text-anchor="end">= sum</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">1.205</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">1.844</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.433</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">3.455</text><path d="M540 290 V330" class="edge" marker-end="url(#en-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><text x="346" y="362" class="lbl-b" text-anchor="end">Y[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">−0.476</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">0.098</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.170</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.547</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#en-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">shortcut</text><foreignObject x="360" y="400.82" width="489" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>LayerNorm: mean ≈ 0, standard deviation ≈ 1 (<span data-tex="\gamma = 1"></span>, <span data-tex="\beta = 0"></span>)</span></div></foreignObject></g>
  <g data-key="ffn" data-only="1"><text x="289" y="112" class="lbl" text-anchor="end">Y[1] · d = 4</text><rect x="303" y="90" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="112" class="num" text-anchor="middle">−0.476</text><rect x="393" y="90" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="112" class="num" text-anchor="middle">0.098</text><rect x="483" y="90" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="112" class="num" text-anchor="middle">−1.170</text><rect x="573" y="90" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="112" class="num" text-anchor="middle">1.547</text><path d="M480 130 V180" class="edge" marker-end="url(#en-arw)"/><foreignObject x="492" y="140.82" width="93" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_1"></span>, ReLU</span></div></foreignObject><text x="189" y="212" class="lbl" text-anchor="end">hidden · 8</text><rect x="203" y="190" width="64" height="34" rx="4" class="by"/><text x="235.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="273" y="190" width="64" height="34" rx="4" class="by"/><text x="305.0" y="212" class="num" text-anchor="middle">0.230</text><rect x="343" y="190" width="64" height="34" rx="4" class="by"/><text x="375.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="413" y="190" width="64" height="34" rx="4" class="by"/><text x="445.0" y="212" class="num" text-anchor="middle">0.904</text><rect x="483" y="190" width="64" height="34" rx="4" class="by"/><text x="515.0" y="212" class="num" text-anchor="middle">0.470</text><rect x="553" y="190" width="64" height="34" rx="4" class="by"/><text x="585.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="623" y="190" width="64" height="34" rx="4" class="by"/><text x="655.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="693" y="190" width="64" height="34" rx="4" class="by"/><text x="725.0" y="212" class="num" text-anchor="middle">0.288</text><path d="M480 230 V280" class="edge" marker-end="url(#en-arw)"/><foreignObject x="492" y="240.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_2"></div></foreignObject><text x="289" y="312" class="lbl" text-anchor="end">F[1] · d = 4</text><rect x="303" y="290" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="312" class="num" text-anchor="middle">0.072</text><rect x="393" y="290" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="312" class="num" text-anchor="middle">0.116</text><rect x="483" y="290" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="312" class="num" text-anchor="middle">0.028</text><rect x="573" y="290" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="312" class="num" text-anchor="middle">0.168</text><foreignObject x="203" y="350.82" width="528" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>expand to <span data-tex="d_{ff} = 8"></span>, ReLU zeroes half of them, return to <span data-tex="d = 4"></span></span></div></foreignObject><text x="203" y="392" class="cap">the same network at every position, neighbors take no part here</text></g>
  <g data-key="an2" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">Y[1] · before FFN</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">−0.476</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">0.098</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.170</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.547</text><text x="346" y="202" class="lbl" text-anchor="end">+ F[1] · Feed Forward</text><rect x="360" y="180" width="84" height="34" rx="4" class="by"/><text x="402.0" y="202" class="num" text-anchor="middle">0.072</text><rect x="450" y="180" width="84" height="34" rx="4" class="by"/><text x="492.0" y="202" class="num" text-anchor="middle">0.116</text><rect x="540" y="180" width="84" height="34" rx="4" class="by"/><text x="582.0" y="202" class="num" text-anchor="middle">0.028</text><rect x="630" y="180" width="84" height="34" rx="4" class="by"/><text x="672.0" y="202" class="num" text-anchor="middle">0.168</text><text x="346" y="272" class="lbl" text-anchor="end">= sum</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">−0.404</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">0.214</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">−1.142</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">1.715</text><path d="M540 290 V330" class="edge" marker-end="url(#en-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><foreignObject x="267" y="340.1" width="79" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700;justify-content:flex-end" data-tex="H^1[1]"></div></foreignObject><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">−0.476</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">0.113</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.178</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.541</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#en-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">shortcut</text><foreignObject x="360" y="400.82" width="489" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>LayerNorm: mean ≈ 0, standard deviation ≈ 1 (<span data-tex="\gamma = 1"></span>, <span data-tex="\beta = 0"></span>)</span></div></foreignObject></g>
  <g data-key="stack" data-only="1"><text x="320" y="540" class="lbl" text-anchor="middle">X · [3, 4]</text><path d="M320 522 V494" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="450" width="240" height="40" rx="8" class="bx"/><text x="320" y="476" class="lbl" text-anchor="middle">Encoder 1</text><path d="M320 450 V432" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="390" width="240" height="40" rx="8" class="bx"/><text x="320" y="416" class="lbl" text-anchor="middle">Encoder 2</text><path d="M320 390 V372" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="330" width="240" height="40" rx="8" class="bx"/><text x="320" y="356" class="lbl" text-anchor="middle">Encoder 3</text><path d="M320 330 V312" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="270" width="240" height="40" rx="8" class="bx"/><text x="320" y="296" class="lbl" text-anchor="middle">Encoder 4</text><path d="M320 270 V252" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="210" width="240" height="40" rx="8" class="bx"/><text x="320" y="236" class="lbl" text-anchor="middle">Encoder 5</text><path d="M320 210 V192" class="edge" marker-end="url(#en-arw)"/><rect x="200" y="150" width="240" height="40" rx="8" class="bx"/><text x="320" y="176" class="lbl" text-anchor="middle">Encoder 6</text><path d="M320 150 V124" class="edge" marker-end="url(#en-arw)"/><foreignObject x="255" y="90.1" width="130" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700"><span><span data-tex="H^N"></span> · [3, 4]</span></div></foreignObject><text x="40" y="300" class="cap">N = 6 in the original;</text><text x="40" y="318" class="cap">each layer has</text><text x="40" y="336" class="cap">its own weights</text></g>
  <g data-key="mem" data-only="1"><path d="M392 106 H540 V470" fill="none" stroke="#C30B0A" stroke-width="2"/><path d="M540 470 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="450" width="240" height="40" rx="8" class="off"/><text x="740" y="476" class="lbl" text-anchor="middle">Decoder 1 · cross-attn</text><path d="M540 410 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="390" width="240" height="40" rx="8" class="off"/><text x="740" y="416" class="lbl" text-anchor="middle">Decoder 2 · cross-attn</text><path d="M540 350 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="330" width="240" height="40" rx="8" class="off"/><text x="740" y="356" class="lbl" text-anchor="middle">Decoder 3 · cross-attn</text><path d="M540 290 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="270" width="240" height="40" rx="8" class="off"/><text x="740" y="296" class="lbl" text-anchor="middle">Decoder 4 · cross-attn</text><path d="M540 230 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="210" width="240" height="40" rx="8" class="off"/><text x="740" y="236" class="lbl" text-anchor="middle">Decoder 5 · cross-attn</text><path d="M540 170 H616" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#en-arwr)"/><rect x="620" y="150" width="240" height="40" rx="8" class="off"/><text x="740" y="176" class="lbl" text-anchor="middle">Decoder 6 · cross-attn</text><foreignObject x="552" y="76.82" width="281" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="K, V \leftarrow H^N"></span> for every decoder layer</span></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>One encoder layer: four blocks</h4>
      <p>The encoder layer is highlighted: Multi-Head Attention, Add &amp; Norm, Feed Forward and Add &amp; Norm again. The “× N” frame is a reminder that there are several such layers.</p>
    </div>
    <div class="step-panel" data-on="x" data-focus="x">
      <div class="step-kicker">Step 2 · input</div>
      <h4>The layer receives the whole matrix X</h4>
      <p>The input of the first layer is <code>X = Embedding + PE</code> of shape <code>[3, 4]</code>. From here we follow the row “are”.</p>
    </div>
    <div class="step-panel" data-on="att" data-focus="att">
      <div class="step-kicker">Step 3 · self-attention</div>
      <h4>Attention mixes positions</h4>
      <p>The query “are” distributes its weight over all three positions and keeps more than half for itself. The output <code>A[1]</code> is a weighted sum of rows. Only here do tokens learn about each other.</p>
    </div>
    <div class="step-panel" data-on="an1" data-focus="an1">
      <div class="step-kicker">Step 4 · Add &amp; Norm</div>
      <h4>Add the input back and normalize</h4>
      <p>The original <code>X[1]</code> goes around attention and is added to <code>A[1]</code>. The scale of the sum has grown, and LayerNorm brings it back to mean 0 and spread 1. Details are in a separate interactive below.</p>
    </div>
    <div class="step-panel" data-on="ffn" data-focus="ffn">
      <div class="step-kicker">Step 5 · Feed Forward</div>
      <h4>One small network for every position</h4>
      <p><span class="math-inline" data-tex="\mathrm{FFN}(y) = \max(0,\ yW_1 + b_1)\,W_2 + b_2"></span>: the vector expands to 8 coordinates, passes through ReLU and is compressed back to 4. Positions are not mixed here.</p>
    </div>
    <div class="step-panel" data-on="an2" data-focus="an2">
      <div class="step-kicker">Step 6 · the second Add &amp; Norm</div>
      <h4>The same technique around Feed Forward</h4>
      <p><code>Y[1]</code> goes around Feed Forward, is added to its output and normalized again. We get <span class="math-inline" data-tex="H^1[1]"></span>, a row of the first layer’s output with the same width 4.</p>
    </div>
    <div class="step-panel" data-on="stack" data-focus="stack">
      <div class="step-kicker">Step 7 · the stack</div>
      <h4>The layers repeat N times</h4>
      <p>The output of Encoder 1 becomes the input of Encoder 2, and so on. The design is the same, each layer has its own parameters, and the shape <code>[3, 4]</code> is kept all the way.</p>
    </div>
    <div class="step-panel" data-on="stack mem" data-focus="mem">
      <div class="step-kicker">Step 8 · memory</div>
      <h4>The last output goes to all decoders</h4>
      <p>The output of the last encoder, <span class="math-inline" data-tex="H^N"></span>, holds the memory of the source sentence. Each decoder layer builds keys and values for cross-attention from it; the queries come from the decoder itself.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<h3 id="add-norm">Add &amp; Norm in detail</h3>

<p>In the layer diagram, Add &amp; Norm is a thin strip between large blocks, but without it a stack of six layers would not train. It contains two independent ideas. <strong>Add</strong> is the residual connection: the sublayer’s input is added to its output, so the signal gets a shortcut around the sublayer. <strong>Norm</strong> is LayerNorm: each row is brought to zero mean and unit spread and then rescaled by trainable γ and β.</p>

<div class="math-display" data-tex="y = \mathrm{LayerNorm}\big(x + \mathrm{Sublayer}(x)\big), \qquad \mathrm{LayerNorm}(s) = \gamma \odot \frac{s - \mu}{\sqrt{\sigma^2 + \varepsilon}} + \beta"></div>

<p>The residual solves the problem of depth. A sublayer does not have to reproduce the vector from scratch, it only has to learn a correction to it, and the gradient reaches the lower layers along the shortcut without fading in every block. LayerNorm solves the problem of scale: the numbers grow after every addition, and without normalization softmax and ReLU would work in unfavorable ranges after a few layers. The statistics <span class="math-inline" data-tex="\mu"></span> and <span class="math-inline" data-tex="\sigma"></span> are computed over the coordinates of one token, so they do not depend on how many tokens are in the sentence or how many sentences are in the batch.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · the first Add &amp; Norm for “are”</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Adding and normalizing one row</div>
    <div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="s = (1.205,\;1.844,\;0.433,\;3.455)"></div><div class="worked-trace-note">X[1] + A[1]</div></div>
    <div class="worked-trace-row"><div class="worked-trace-name">μ, σ</div><div class="math-display worked-trace-math" data-tex="\mu = 1.734,\quad \sigma = 1.112"></div><div class="worked-trace-note">over the four coordinates of the row</div></div>
    <div class="worked-trace-row"><div class="worked-trace-name">LN</div><div class="math-display worked-trace-math" data-tex="(s-\mu)/\sigma = (-0.476,\;0.098,\;-1.170,\;1.547)"></div><div class="worked-trace-note">γ = 1, β = 0</div></div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> the order of the coordinates is kept (the largest stayed the largest), but the scale is back to one. The next sublayer will receive numbers of the same size as the first one did, no matter how many layers are below it.</p>
</div>

<div class="callout-blue"><strong>An order that was changed later:</strong> in the original paper normalization comes <em>after</em> the addition. This is Post-LN, and all the interactives show it. Almost all modern implementations use Pre-LN: <code>x + f(LayerNorm(x))</code>. The reason is practical: Post-LN needs a careful learning rate warmup, otherwise a deep stack converges poorly. The set of blocks is the same.</div>

<p>Let’s go step by step: where the block sits, what the addition does, along which axis normalization is computed, and how the numbers change at each step.</p>

<div class="stage" id="stageAn" tabindex="0">
  <div class="stage-figure">
<svg id="an" viewBox="0 0 960 560" role="img" aria-label="Add and Norm: the transformer diagram, then the residual, LayerNorm step by step, and Pre-LN">
  <style>
    #an { font-family: Helvetica, Arial, sans-serif; }
    #an text { fill: #111111; }
    #an .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #an .offt { fill: #A29C92; font-size: 14px; }
    #an .offs { fill: #A29C92; font-size: 12px; }
    #an .is-focus .offt, #an .is-focus .offs { font-weight: 400; }
    #an .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #an .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #an .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #an .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #an .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #an .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #an .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #an .lbl { font-size: 15px; }
    #an .lbl-b { font-size: 15px; font-weight: 700; }
    #an .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #an .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #an .cap { font-size: 13px; fill: #5E5850; }
    #an .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #an .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #an .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #an .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #an .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #an .band-y { fill: #FFF3C4; }
    #an .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="an-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="an-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="an-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="an-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#an-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#an-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="layer" data-only="1"><text x="550" y="100" class="lbl-b" text-anchor="middle">N × Encoder Layer</text><rect x="210" y="150" width="680" height="250" rx="12" fill="#F7F6F2" stroke="#D9D5CC" stroke-width="1.4"/><path d="M40 300 H930" stroke="#5E5850" stroke-width="2.4" fill="none"/><path d="M930 300 H945" class="edge" marker-end="url(#an-arw)"/><rect x="70" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="96" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="122" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="148" y="262" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="70" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="96" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="122" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="148" y="288" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="70" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="96" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="122" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><rect x="148" y="314" width="24" height="24" fill="#EAF2FA" stroke="#CAD7E5"/><text x="122" y="360" class="cap" text-anchor="middle">X · [L, d]</text><rect x="260" y="230" width="130" height="140" rx="8" class="br"/><text x="325" y="296" class="lbl-b" text-anchor="middle">Multi-Head</text><text x="325" y="316" class="lbl-b" text-anchor="middle">Attention</text><rect x="415" y="230" width="70" height="140" rx="8" class="bx" style="stroke-width:2.6"/><text x="450" y="296" class="lbl-b" text-anchor="middle">Add &amp;</text><text x="450" y="316" class="lbl-b" text-anchor="middle">Norm</text><rect x="530" y="230" width="130" height="140" rx="8" class="by"/><text x="595" y="306" class="lbl-b" text-anchor="middle">Feed Forward</text><rect x="685" y="230" width="70" height="140" rx="8" class="bx" style="stroke-width:2.6"/><text x="720" y="296" class="lbl-b" text-anchor="middle">Add &amp;</text><text x="720" y="316" class="lbl-b" text-anchor="middle">Norm</text><path d="M232 300 C 200 140, 420 140, 446 226" fill="none" stroke="#C29E08" stroke-width="2.4" marker-end="url(#an-arwy)"/><path d="M505 300 C 480 140, 690 140, 716 226" fill="none" stroke="#C29E08" stroke-width="2.4" marker-end="url(#an-arwy)"/><text x="560" y="136" class="cap" style="fill:#8C7106" text-anchor="middle">yellow arcs: the shortcut, x going around the sublayer</text><text x="780" y="340" class="cap">to the next layer</text><text x="780" y="358" class="cap">[L, d]</text><text x="210" y="440" class="cap">each sublayer has its own wrapper: y = LayerNorm(x + Sublayer(x)); two in the encoder, three in the decoder</text></g>
  <g data-key="add" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">x = X[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.541</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">1.040</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">0.210</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.800</text><text x="346" y="202" class="lbl" text-anchor="end">+ Sublayer(x) = A[1]</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">0.664</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">0.803</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">0.223</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.655</text><text x="346" y="272" class="lbl" text-anchor="end">= x + A[1]</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">1.205</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">1.844</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.433</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">3.455</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#an-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">x unchanged</text><text x="200" y="350" class="lbl">the sublayer learns only a correction to x, not the whole vector;</text><text x="200" y="376" class="lbl">the gradient takes the shortcut to lower layers without fading</text></g>
  <g data-key="shape" data-only="1"><text x="120" y="110" class="ttl">addition needs equal shapes</text><rect x="120" y="140" width="24" height="24" class="bx"/><rect x="146" y="140" width="24" height="24" class="bx"/><rect x="172" y="140" width="24" height="24" class="bx"/><rect x="198" y="140" width="24" height="24" class="bx"/><rect x="120" y="166" width="24" height="24" class="bx"/><rect x="146" y="166" width="24" height="24" class="bx"/><rect x="172" y="166" width="24" height="24" class="bx"/><rect x="198" y="166" width="24" height="24" class="bx"/><rect x="120" y="192" width="24" height="24" class="bx"/><rect x="146" y="192" width="24" height="24" class="bx"/><rect x="172" y="192" width="24" height="24" class="bx"/><rect x="198" y="192" width="24" height="24" class="bx"/><text x="252" y="182" class="shape">+</text><rect x="280" y="140" width="24" height="24" class="br"/><rect x="306" y="140" width="24" height="24" class="br"/><rect x="332" y="140" width="24" height="24" class="br"/><rect x="358" y="140" width="24" height="24" class="br"/><rect x="280" y="166" width="24" height="24" class="br"/><rect x="306" y="166" width="24" height="24" class="br"/><rect x="332" y="166" width="24" height="24" class="br"/><rect x="358" y="166" width="24" height="24" class="br"/><rect x="280" y="192" width="24" height="24" class="br"/><rect x="306" y="192" width="24" height="24" class="br"/><rect x="332" y="192" width="24" height="24" class="br"/><rect x="358" y="192" width="24" height="24" class="br"/><text x="412" y="182" class="shape">=</text><rect x="440" y="140" width="24" height="24" class="by"/><rect x="466" y="140" width="24" height="24" class="by"/><rect x="492" y="140" width="24" height="24" class="by"/><rect x="518" y="140" width="24" height="24" class="by"/><rect x="440" y="166" width="24" height="24" class="by"/><rect x="466" y="166" width="24" height="24" class="by"/><rect x="492" y="166" width="24" height="24" class="by"/><rect x="518" y="166" width="24" height="24" class="by"/><rect x="440" y="192" width="24" height="24" class="by"/><rect x="466" y="192" width="24" height="24" class="by"/><rect x="492" y="192" width="24" height="24" class="by"/><rect x="518" y="192" width="24" height="24" class="by"/><text x="560" y="182" class="lbl-b" style="fill:#4d7a14">✓ [3, 4] + [3, 4]</text><rect x="120" y="280" width="24" height="24" class="bx"/><rect x="146" y="280" width="24" height="24" class="bx"/><rect x="172" y="280" width="24" height="24" class="bx"/><rect x="198" y="280" width="24" height="24" class="bx"/><rect x="120" y="306" width="24" height="24" class="bx"/><rect x="146" y="306" width="24" height="24" class="bx"/><rect x="172" y="306" width="24" height="24" class="bx"/><rect x="198" y="306" width="24" height="24" class="bx"/><rect x="120" y="332" width="24" height="24" class="bx"/><rect x="146" y="332" width="24" height="24" class="bx"/><rect x="172" y="332" width="24" height="24" class="bx"/><rect x="198" y="332" width="24" height="24" class="bx"/><text x="252" y="322" class="shape">+</text><rect x="280" y="280" width="24" height="24" class="br"/><rect x="306" y="280" width="24" height="24" class="br"/><rect x="332" y="280" width="24" height="24" class="br"/><rect x="358" y="280" width="24" height="24" class="br"/><rect x="384" y="280" width="24" height="24" class="br"/><rect x="410" y="280" width="24" height="24" class="br"/><rect x="436" y="280" width="24" height="24" class="br"/><rect x="462" y="280" width="24" height="24" class="br"/><rect x="280" y="306" width="24" height="24" class="br"/><rect x="306" y="306" width="24" height="24" class="br"/><rect x="332" y="306" width="24" height="24" class="br"/><rect x="358" y="306" width="24" height="24" class="br"/><rect x="384" y="306" width="24" height="24" class="br"/><rect x="410" y="306" width="24" height="24" class="br"/><rect x="436" y="306" width="24" height="24" class="br"/><rect x="462" y="306" width="24" height="24" class="br"/><rect x="280" y="332" width="24" height="24" class="br"/><rect x="306" y="332" width="24" height="24" class="br"/><rect x="332" y="332" width="24" height="24" class="br"/><rect x="358" y="332" width="24" height="24" class="br"/><rect x="384" y="332" width="24" height="24" class="br"/><rect x="410" y="332" width="24" height="24" class="br"/><rect x="436" y="332" width="24" height="24" class="br"/><rect x="462" y="332" width="24" height="24" class="br"/><text x="500" y="322" class="lbl-b" style="fill:#C30B0A">× [3, 4] + [3, 8]: cannot be added</text><foreignObject x="120" y="400.82" width="750" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>so each sublayer must return the width <span data-tex="d_{model}"></span>: FFN expands to <span data-tex="d_{ff}"></span> and compresses back,</span></div></foreignObject><foreignObject x="120" y="420.82" width="652" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>attention heads are concatenated and pass through <span data-tex="W^O"></span>; <span data-tex="d_{model}"></span> is the common width of the main path</span></div></foreignObject></g>
  <g data-key="axis" data-only="1"><text x="300" y="120" class="ttl">x + Sublayer(x) for all tokens · [3, 4]</text><text x="342.0" y="142" class="cap" text-anchor="middle">x1</text><text x="432.0" y="142" class="cap" text-anchor="middle">x2</text><text x="522.0" y="142" class="cap" text-anchor="middle">x3</text><text x="612.0" y="142" class="cap" text-anchor="middle">x4</text><text x="288" y="172.0" class="lbl" text-anchor="end">You</text><rect x="300" y="150" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="172.0" class="num" text-anchor="middle">0.637</text><rect x="390" y="150" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="172.0" class="num" text-anchor="middle">1.150</text><rect x="480" y="150" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="172.0" class="num" text-anchor="middle">1.230</text><rect x="570" y="150" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="172.0" class="num" text-anchor="middle">2.329</text><rect x="296" y="186" width="362" height="42" rx="6" class="band-y"/><text x="288" y="212.0" class="lbl" text-anchor="end">are</text><rect x="300" y="190" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="212.0" class="num" text-anchor="middle">1.205</text><rect x="390" y="190" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="212.0" class="num" text-anchor="middle">1.844</text><rect x="480" y="190" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="212.0" class="num" text-anchor="middle">0.433</text><rect x="570" y="190" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="212.0" class="num" text-anchor="middle">3.455</text><text x="288" y="252.0" class="lbl" text-anchor="end">welcome</text><rect x="300" y="230" width="84" height="34" rx="4" class="cell" /><text x="342.0" y="252.0" class="num" text-anchor="middle">3.258</text><rect x="390" y="230" width="84" height="34" rx="4" class="cell" /><text x="432.0" y="252.0" class="num" text-anchor="middle">−0.342</text><rect x="480" y="230" width="84" height="34" rx="4" class="cell" /><text x="522.0" y="252.0" class="num" text-anchor="middle">−0.203</text><rect x="570" y="230" width="84" height="34" rx="4" class="cell" /><text x="612.0" y="252.0" class="num" text-anchor="middle">2.818</text><rect x="296" y="146" width="87" height="120" rx="6" fill="none" stroke="#9A948A" stroke-width="1.6" stroke-dasharray="5 4"/><path d="M660 207 H700" class="edge-y" marker-end="url(#an-arwy)"/><text x="710" y="202" class="lbl-b" style="fill:#8C7106">LayerNorm</text><text x="710" y="222" class="cap">along the row: 4 coordinates</text><text x="710" y="240" class="cap">of one token</text><text x="300" y="300" class="cap">dashed: BatchNorm would go down a column, across tokens and the batch; the transformer does not:</text><text x="300" y="320" class="cap">the statistics do not depend on sentence length, neighboring examples or PAD</text></g>
  <g data-key="mean" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">x + A[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="by"/><text x="402.0" y="132" class="num" text-anchor="middle">1.205</text><rect x="450" y="110" width="84" height="34" rx="4" class="by"/><text x="492.0" y="132" class="num" text-anchor="middle">1.844</text><rect x="540" y="110" width="84" height="34" rx="4" class="by"/><text x="582.0" y="132" class="num" text-anchor="middle">0.433</text><rect x="630" y="110" width="84" height="34" rx="4" class="by"/><text x="672.0" y="132" class="num" text-anchor="middle">3.455</text><foreignObject x="360" y="174.1" width="371" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mu = (1.205 + 1.844 + 0.433 + 3.455)/4 = 1.734"></div></foreignObject><foreignObject x="275" y="230.1" width="71" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="x - \mu"></div></foreignObject><rect x="360" y="230" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="252" class="num" text-anchor="middle">−0.529</text><rect x="450" y="230" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="252" class="num" text-anchor="middle">0.110</text><rect x="540" y="230" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="252" class="num" text-anchor="middle">−1.301</text><rect x="630" y="230" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="252" class="num" text-anchor="middle">1.721</text><text x="360" y="310" class="cap">after subtracting the mean, the row’s mean is zero; the spread is the same as before</text></g>
  <g data-key="std" data-only="1"><foreignObject x="275" y="110.1" width="71" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="x - \mu"></div></foreignObject><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">−0.529</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">0.110</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.301</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.721</text><foreignObject x="360" y="174.1" width="371" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="\sigma = \sqrt{\mathrm{mean}((x - \mu)^2) + \varepsilon} = \sqrt{1.236} = 1.112"></div></foreignObject><foreignObject x="245" y="230.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700;justify-content:flex-end" data-tex="(x - \mu)/\sigma"></div></foreignObject><rect x="360" y="230" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="252" class="num" text-anchor="middle">−0.476</text><rect x="450" y="230" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="252" class="num" text-anchor="middle">0.098</text><rect x="540" y="230" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="252" class="num" text-anchor="middle">−1.170</text><rect x="630" y="230" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="252" class="num" text-anchor="middle">1.547</text><text x="360" y="304" class="cap">now mean 0 and deviation 1:</text><text x="360" y="322" class="cap">coordinate 3.455 became 1.547</text><line x1="360" x2="900" y1="470" y2="470" stroke="#9A948A"/><rect x="386" y="424.2" width="30" height="45.8" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="424" y="470.0" width="30" height="18.1" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="516" y="399.9" width="30" height="70.1" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="554" y="466.3" width="30" height="3.7" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="646" y="453.5" width="30" height="16.5" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="684" y="470.0" width="30" height="44.5" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="776" y="338.7" width="30" height="131.3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"/><rect x="814" y="411.2" width="30" height="58.8" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><text x="200" y="440" class="cap">yellow: before,</text><text x="200" y="458" class="cap">green: after</text></g>
  <g data-key="gb" data-only="1"><foreignObject x="290" y="110.1" width="56" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="\hat y"></div></foreignObject><rect x="360" y="110" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="132" class="num" text-anchor="middle">−0.476</text><rect x="450" y="110" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="132" class="num" text-anchor="middle">0.098</text><rect x="540" y="110" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.170</text><rect x="630" y="110" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="132" class="num" text-anchor="middle">1.547</text><foreignObject x="282" y="180.1" width="64" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="\times\,\gamma"></div></foreignObject><rect x="360" y="180" width="84" height="34" rx="4" class="by"/><text x="402.0" y="202" class="num" text-anchor="middle">1.0</text><rect x="450" y="180" width="84" height="34" rx="4" class="by"/><text x="492.0" y="202" class="num" text-anchor="middle">1.0</text><rect x="540" y="180" width="84" height="34" rx="4" class="by"/><text x="582.0" y="202" class="num" text-anchor="middle">1.0</text><rect x="630" y="180" width="84" height="34" rx="4" class="by"/><text x="672.0" y="202" class="num" text-anchor="middle">1.0</text><foreignObject x="282" y="250.1" width="64" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="+\,\beta"></div></foreignObject><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">0.0</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">0.0</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.0</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">0.0</text><text x="346" y="362" class="lbl-b" text-anchor="end">Y[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">−0.476</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">0.098</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.170</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.547</text><foreignObject x="360" y="400.82" width="542" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="\gamma"></span> and <span data-tex="\beta"></span>: trainable vectors of length <span data-tex="d"></span>; here <span data-tex="\gamma = 1"></span>, <span data-tex="\beta = 0"></span>, and <span data-tex="\hat y"></span> does not change.</span></div></foreignObject><text x="360" y="440" class="cap">A trained network can restore the scale and shift a coordinate needs.</text></g>
  <g data-key="pre" data-only="1"><text x="60" y="90" class="lbl-b">Post-LN · original paper: LN(x + Sublayer(x))</text><path d="M60 170 H880" stroke="#5E5850" stroke-width="2" fill="none"/><path d="M880 170 H900" class="edge" marker-end="url(#an-arw)"/><foreignObject x="70" y="176.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="x"></div></foreignObject><rect x="250" y="146" width="170" height="48" rx="8" class="br"/><text x="335.0" y="175" class="lbl-b" text-anchor="middle">Sublayer</text><circle cx="520" cy="170" r="16" fill="#fff" stroke="#C29E08" stroke-width="2"/><text x="520" y="176" class="lbl-b" text-anchor="middle">+</text><rect x="600" y="146" width="150" height="48" rx="8" class="bx"/><text x="675.0" y="175" class="lbl-b" text-anchor="middle">LayerNorm</text><path d="M150 170 C 150 110, 520 110, 520 152" fill="none" stroke="#C29E08" stroke-width="2.2" marker-end="url(#an-arwy)"/><text x="60" y="280" class="lbl-b">Pre-LN · modern models: x + Sublayer(LN(x))</text><path d="M60 360 H880" stroke="#5E5850" stroke-width="2" fill="none"/><path d="M880 360 H900" class="edge" marker-end="url(#an-arw)"/><foreignObject x="70" y="366.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="x"></div></foreignObject><rect x="220" y="336" width="150" height="48" rx="8" class="bx"/><text x="295.0" y="365" class="lbl-b" text-anchor="middle">LayerNorm</text><rect x="420" y="336" width="170" height="48" rx="8" class="br"/><text x="505.0" y="365" class="lbl-b" text-anchor="middle">Sublayer</text><circle cx="680" cy="360" r="16" fill="#fff" stroke="#C29E08" stroke-width="2"/><text x="680" y="366" class="lbl-b" text-anchor="middle">+</text><path d="M150 360 C 150 300, 680 300, 680 342" fill="none" stroke="#C29E08" stroke-width="2.2" marker-end="url(#an-arwy)"/><text x="60" y="450" class="cap">in Pre-LN the shortcut does not go through normalization at all: the gradient flows along a clean sum,</text><text x="60" y="470" class="cap">and a deep stack converges without a long learning rate warmup; the blocks are the same</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Add &amp; Norm follows every sublayer</h4>
      <p>All the Add &amp; Norm blocks are highlighted: two in the encoder layer and three in the decoder layer. It is the same construction, wrapped around attention and Feed Forward.</p>
    </div>
    <div class="step-panel" data-on="layer" data-focus="layer">
      <div class="step-kicker">Step 2 · the whole layer</div>
      <h4>A shortcut around every sublayer</h4>
      <p>The sublayer’s input takes two routes: through the sublayer itself and along the arc around it. They meet in the Add &amp; Norm block: first they are added, then normalized. The shape <code>[L, d]</code> is kept.</p>
    </div>
    <div class="step-panel" data-on="add" data-focus="add">
      <div class="step-kicker">Step 3 · Add</div>
      <h4>Residual: x + Sublayer(x)</h4>
      <p>The sublayer does not have to build the whole vector again, it only has to learn a correction. If no correction is needed, it is easier for the sublayer to output almost zero than to reproduce x.</p>
    </div>
    <div class="step-panel" data-on="shape" data-focus="shape">
      <div class="step-kicker">Step 4 · the condition</div>
      <h4>Only equal shapes can be added</h4>
      <p>The residual adds vectors coordinate by coordinate. Hence the requirement for all sublayers: the output has the same width <code>d_model</code> as the input.</p>
    </div>
    <div class="step-panel" data-on="axis" data-focus="axis">
      <div class="step-kicker">Step 5 · Norm: along which axis</div>
      <h4>LayerNorm normalizes each token separately</h4>
      <p>The mean and the spread are computed over the four coordinates of one row. Tokens and batch examples do not affect each other.</p>
    </div>
    <div class="step-panel" data-on="mean" data-focus="mean">
      <div class="step-kicker">Step 6 · centering</div>
      <h4>Subtract the row mean</h4>
      <p>The mean of the four coordinates of the sum is 1.734. After subtraction the coordinates are spread around zero.</p>
    </div>
    <div class="step-panel" data-on="std" data-focus="std">
      <div class="step-kicker">Step 7 · scale</div>
      <h4>Divide by the standard deviation</h4>
      <p>σ = 1.112, and after the division the row has unit spread. The scale that grew after the addition is back to normal, and the next sublayer receives numbers of the usual size.</p>
    </div>
    <div class="step-panel" data-on="gb" data-focus="gb">
      <div class="step-kicker">Step 8 · γ and β</div>
      <h4>Trainable scale and shift</h4>
      <p>The last step is <span class="math-inline" data-tex="\hat y \odot \gamma + \beta"></span>. Normalization is not forced on the network: if needed, it learns γ and β and gives the coordinates back the range they need.</p>
    </div>
    <div class="step-panel" data-on="pre" data-focus="pre">
      <div class="step-kicker">Step 9 · Post-LN and Pre-LN</div>
      <h4>Where normalization goes</h4>
      <p>In the original paper LayerNorm comes after the sum, and this is what all the interactives show. Modern models normalize the sublayer’s input and leave the sum clean.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<h3 id="ffn">Feed Forward in detail</h3>

<p>Tokens exchange information in self-attention and nowhere else in the layer. Feed Forward does the second half of the work: when each token has collected what it needs from its neighbors, its vector has to be <strong>processed</strong>, that is, features have to be recognized in it and a correction written. This is the job of the second sublayer of the encoder (and the third sublayer of the decoder).</p>

<p>The main property of the FFN is that it is <strong>position-wise</strong>. Its input is a matrix <code>Y</code> of shape <code>[L, d_model]</code>, but the rows are not mixed with each other: the same small network with the same weights is applied to each row separately. You can imagine a copy of the network above each token (three copies for “You are welcome”), and all the copies are identical.</p>

<p>The network itself consists of two linear layers with ReLU between them. The first expands the vector from <code>d_model</code> to <code>d_ff</code> coordinates (here from 4 to 8, in the original model from 512 to 2048), ReLU zeroes the negative ones, and the second compresses it back to <code>d_model</code>:</p>

<div class="math-display" data-tex="\mathrm{FFN}(y) = \max(0,\; y W_1 + b_1)\, W_2 + b_2, \qquad W_1 \in \mathbb{R}^{d_{\text{model}} \times d_{\text{ff}}},\;\; W_2 \in \mathbb{R}^{d_{\text{ff}} \times d_{\text{model}}}"></div>

<p>The matrix form hides what happens inside. Let’s read it neuron by neuron. Each of the <code>d_ff</code> hidden neurons has its own column <span class="math-inline" data-tex="W_1[:, j]"></span>. This is a pattern that the neuron compares with the input through a dot product. If the response after the bias is positive, the neuron switches on and adds its row <span class="math-inline" data-tex="W_2[j, :]"></span>, multiplied by the strength of the response, to the output. If it is negative, ReLU turns it into zero and the neuron stays silent. The FFN output is the sum of the rows of the neurons that switched on:</p>

<div class="math-display" data-tex="\mathrm{FFN}(y) = \sum_{j=1}^{d_{\text{ff}}} \underbrace{\max\big(0,\; y \cdot W_1[:, j] + b_{1,j}\big)}_{h_j \text{: response of neuron } j}\; W_2[j, :] \;+\; b_2"></div>

<p>This explains the expansion: <code>d_ff</code> sets the number of patterns the layer can recognize and the number of corrections it can write. That is why interpretability papers describe the FFN as a key-value memory: the columns of <span class="math-inline" data-tex="W_1"></span> act as keys, the rows of <span class="math-inline" data-tex="W_2"></span> as values. It is also the heaviest sublayer: in the original model the FFN has 2.10 million weights per layer against 1.05 million in multi-head attention.</p>

<div class="callout-blue"><strong>Position-wise does not mean “without context”:</strong> the FFN does not see neighboring tokens, but by the time a row reaches it, the row has passed through self-attention and carries a mix of the whole sentence. Attention moves information between positions, Feed Forward processes it within a position. That is why the layers alternate: exchange, processing, exchange again.</div>

<div class="callout-red"><strong>Without ReLU the expansion would give nothing:</strong> two linear layers in a row equal one linear layer. Without the nonlinearity, <span class="math-inline" data-tex="(yW_1 + b_1)W_2 + b_2 = y(W_1W_2) + (b_1W_2 + b_2)"></span>, where <span class="math-inline" data-tex="W_1W_2"></span> is an ordinary 4 × 4 matrix, and the eight hidden coordinates would turn into wasted computation. ReLU switches off some of the neurons, and which ones stay on depends on <em>which</em> input arrived.</div>

<div class="worked-example">
  <div class="worked-label">Numerical example · FFN for the token are</div>
  <div class="worked-trace">
    <div class="worked-trace-title">One pass through the second sublayer</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">input y</div>
      <div class="math-display worked-trace-math" data-tex="y = (-0.476,\;0.098,\;-1.170,\;1.547)"></div>
      <div class="worked-trace-note">the row “are” after the first Add &amp; Norm</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="yW_1"></span> + <span class="math-inline" data-tex="b_1"></span></div>
      <div class="math-display worked-trace-math" data-tex="z = (-1.031,\;0.230,\;-1.049,\;0.904,\;0.470,\;-1.295,\;-1.038,\;0.288)"></div>
      <div class="worked-trace-note">eight responses, half of them negative</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">ReLU</div>
      <div class="math-display worked-trace-math" data-tex="h = (0,\;0.230,\;0,\;0.904,\;0.470,\;0,\;0,\;0.288)"></div>
      <div class="worked-trace-note">neurons 2, 4, 5 and 8 switched on</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="hW_2"></span> + <span class="math-inline" data-tex="b_2"></span></div>
      <div class="math-display worked-trace-math" data-tex="F = (0.072,\;0.116,\;0.028,\;0.168)"></div>
      <div class="worked-trace-note">4 coordinates again, can be added to y</div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> the vector “are” was compared with eight patterns, and four responded. The output is the sum of their four rows of <span class="math-inline" data-tex="W_2"></span> with weights 0.230, 0.904, 0.470 and 0.288, plus <span class="math-inline" data-tex="b_2"></span>. The contributions largely cancel each other, and the length of <code>F</code> is 0.22 against 2.00 for <code>y</code>, almost ten times less: the FFN adds a correction instead of rewriting the vector. After adding <code>y</code> and applying LayerNorm, this correction gives <span class="math-inline" data-tex="H^1[1] = (-0.476,\ 0.113,\ -1.178,\ 1.541)"></span>.</p>
</div>

<p>Let’s go step by step: where the block sits, how it is copied over the tokens, what happens inside one neuron, how ReLU selects the neurons that switch on, and how the output is assembled from them.</p>

<div class="stage" id="stageFf" tabindex="0">
  <div class="stage-figure">
<svg id="ff" viewBox="0 0 960 580" role="img" aria-label="Feed Forward: its place in the transformer, a separate copy of the network for each token, neurons, ReLU, assembling the output, and sizes">
  <style>
    #ff { font-family: Helvetica, Arial, sans-serif; }
    #ff text { fill: #111111; }
    #ff .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ff .offt { fill: #A29C92; font-size: 14px; }
    #ff .offs { fill: #A29C92; font-size: 12px; }
    #ff .is-focus .offt, #ff .is-focus .offs { font-weight: 400; }
    #ff .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ff .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ff .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ff .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ff .lbl { font-size: 15px; }
    #ff .lbl-b { font-size: 15px; font-weight: 700; }
    #ff .nums { font-size: 12px; font-family: "Courier New", Courier, monospace; }
    #ff .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ff .idx { font-size: 12px; fill: #5E5850; }
    #ff .cap { font-size: 13px; fill: #5E5850; }
    #ff .capy { font-size: 13px; fill: #8C7106; }
    #ff .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ff .muted { fill: #A29C92; }
    #ff .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ff .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ff .wire { stroke: #E4E1D7; stroke-width: 1; fill: none; }
    #ff .wire-y { stroke: #C29E08; stroke-width: 2; fill: none; }
    #ff .mix { stroke: #C30B0A; stroke-width: 1.1; fill: none; opacity: .55; }
    #ff .zoom { stroke: #9A948A; stroke-width: 1.4; fill: none; stroke-dasharray: 6 4; }
    #ff .nin { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.6; }
    #ff .nh { fill: #FFFFFF; stroke: #C29E08; stroke-width: 1.4; }
    #ff .non { fill: #FFF3C4; stroke: #C29E08; stroke-width: 2.4; }
    #ff .nof { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 3 2; }
    #ff .nout { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.6; }
    #ff .nout-on { fill: #E5F4D6; stroke: #73B222; stroke-width: 2.4; }
    #ff .pad { fill: #FFFFFF; }
    #ff .card.is-focus text { font-weight: 400; }
    #ff .card.is-focus .lbl-b { font-weight: 700; }
  </style>
  <defs>
    <marker id="ff-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ff-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
  </defs>
  <g data-key="net" class="card">
<rect x="30" y="40" width="520" height="500" rx="12" fill="#FFFFFF" stroke="#D9D5CC" stroke-width="1.4"/>
<text x="46" y="64" class="ttl">FFN of the token “are” up close</text>
<path d="M160 446 L120.0 304" class="wire"/>
<path d="M160 446 L174.3 304" class="wire"/>
<path d="M160 446 L228.6 304" class="wire"/>
<path d="M160 446 L282.9 304" class="wire"/>
<path d="M160 446 L337.1 304" class="wire"/>
<path d="M160 446 L391.4 304" class="wire"/>
<path d="M160 446 L445.7 304" class="wire"/>
<path d="M160 446 L500.0 304" class="wire"/>
<path d="M260 446 L120.0 304" class="wire"/>
<path d="M260 446 L174.3 304" class="wire"/>
<path d="M260 446 L228.6 304" class="wire"/>
<path d="M260 446 L282.9 304" class="wire"/>
<path d="M260 446 L337.1 304" class="wire"/>
<path d="M260 446 L391.4 304" class="wire"/>
<path d="M260 446 L445.7 304" class="wire"/>
<path d="M260 446 L500.0 304" class="wire"/>
<path d="M360 446 L120.0 304" class="wire"/>
<path d="M360 446 L174.3 304" class="wire"/>
<path d="M360 446 L228.6 304" class="wire"/>
<path d="M360 446 L282.9 304" class="wire"/>
<path d="M360 446 L337.1 304" class="wire"/>
<path d="M360 446 L391.4 304" class="wire"/>
<path d="M360 446 L445.7 304" class="wire"/>
<path d="M360 446 L500.0 304" class="wire"/>
<path d="M460 446 L120.0 304" class="wire"/>
<path d="M460 446 L174.3 304" class="wire"/>
<path d="M460 446 L228.6 304" class="wire"/>
<path d="M460 446 L282.9 304" class="wire"/>
<path d="M460 446 L337.1 304" class="wire"/>
<path d="M460 446 L391.4 304" class="wire"/>
<path d="M460 446 L445.7 304" class="wire"/>
<path d="M460 446 L500.0 304" class="wire"/>
<path d="M120.0 276 L160 134" class="wire"/>
<path d="M120.0 276 L260 134" class="wire"/>
<path d="M120.0 276 L360 134" class="wire"/>
<path d="M120.0 276 L460 134" class="wire"/>
<path d="M174.3 276 L160 134" class="wire"/>
<path d="M174.3 276 L260 134" class="wire"/>
<path d="M174.3 276 L360 134" class="wire"/>
<path d="M174.3 276 L460 134" class="wire"/>
<path d="M228.6 276 L160 134" class="wire"/>
<path d="M228.6 276 L260 134" class="wire"/>
<path d="M228.6 276 L360 134" class="wire"/>
<path d="M228.6 276 L460 134" class="wire"/>
<path d="M282.9 276 L160 134" class="wire"/>
<path d="M282.9 276 L260 134" class="wire"/>
<path d="M282.9 276 L360 134" class="wire"/>
<path d="M282.9 276 L460 134" class="wire"/>
<path d="M337.1 276 L160 134" class="wire"/>
<path d="M337.1 276 L260 134" class="wire"/>
<path d="M337.1 276 L360 134" class="wire"/>
<path d="M337.1 276 L460 134" class="wire"/>
<path d="M391.4 276 L160 134" class="wire"/>
<path d="M391.4 276 L260 134" class="wire"/>
<path d="M391.4 276 L360 134" class="wire"/>
<path d="M391.4 276 L460 134" class="wire"/>
<path d="M445.7 276 L160 134" class="wire"/>
<path d="M445.7 276 L260 134" class="wire"/>
<path d="M445.7 276 L360 134" class="wire"/>
<path d="M445.7 276 L460 134" class="wire"/>
<path d="M500.0 276 L160 134" class="wire"/>
<path d="M500.0 276 L260 134" class="wire"/>
<path d="M500.0 276 L360 134" class="wire"/>
<path d="M500.0 276 L460 134" class="wire"/>
<circle cx="160" cy="460" r="14" class="nin"/>
<circle cx="260" cy="460" r="14" class="nin"/>
<circle cx="360" cy="460" r="14" class="nin"/>
<circle cx="460" cy="460" r="14" class="nin"/>
<circle cx="120.0" cy="290" r="14" class="nh"/><text x="120" y="294" class="idx" text-anchor="middle">1</text>
<circle cx="174.3" cy="290" r="14" class="nh"/><text x="174.3" y="294" class="idx" text-anchor="middle">2</text>
<circle cx="228.6" cy="290" r="14" class="nh"/><text x="228.6" y="294" class="idx" text-anchor="middle">3</text>
<circle cx="282.9" cy="290" r="14" class="nh"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<circle cx="337.1" cy="290" r="14" class="nh"/><text x="337.1" y="294" class="idx" text-anchor="middle">5</text>
<circle cx="391.4" cy="290" r="14" class="nh"/><text x="391.4" y="294" class="idx" text-anchor="middle">6</text>
<circle cx="445.7" cy="290" r="14" class="nh"/><text x="445.7" y="294" class="idx" text-anchor="middle">7</text>
<circle cx="500.0" cy="290" r="14" class="nh"/><text x="500" y="294" class="idx" text-anchor="middle">8</text>
<circle cx="160" cy="120" r="14" class="nout"/>
<circle cx="260" cy="120" r="14" class="nout"/>
<circle cx="360" cy="120" r="14" class="nout"/>
<circle cx="460" cy="120" r="14" class="nout"/>
<foreignObject x="44" y="445.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="y"></div></foreignObject><foreignObject x="44" y="275.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="h"></div></foreignObject><foreignObject x="44" y="105.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="F"></div></foreignObject>
<foreignObject x="490" y="445.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\mathbb{R}^4"></div></foreignObject><foreignObject x="522" y="275.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\mathbb{R}^8"></div></foreignObject><foreignObject x="490" y="105.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\mathbb{R}^4"></div></foreignObject>
<foreignObject x="40" y="362.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ b_1"></div></foreignObject><foreignObject x="40" y="192.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_2,\ b_2"></div></foreignObject>
<text x="290" y="566" class="cap" text-anchor="middle">in the original, the same three layers of width 512 → 2048 → 512</text>
  </g>
  <g data-key="arch" data-only="1">
<rect x="0" y="0" width="960" height="580" fill="#FFFFFF"/>
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ff-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ff-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#C29E08" stroke-width="2"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#C29E08" stroke-width="2"/>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330" y="319" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330" y="284" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330" y="212" class="offs" text-anchor="middle">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330" y="248" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630" y="172" class="lbl-b" text-anchor="middle">Feed Forward</text>
  </g>
  <g data-key="layer" data-only="1" class="card">
<text x="606" y="40" class="ttl">one encoder layer, three tokens</text>
<text x="670" y="74" class="lbl" text-anchor="middle">F[0]</text>
<path d="M670 140 V84" class="edge" marker-end="url(#ff-arw)"/>
<text x="765" y="74" class="lbl" text-anchor="middle">F[1]</text>
<path d="M765 140 V84" class="edge" marker-end="url(#ff-arw)"/>
<text x="860" y="74" class="lbl" text-anchor="middle">F[2]</text>
<path d="M860 140 V84" class="edge" marker-end="url(#ff-arw)"/>
<rect x="606" y="124" width="318" height="152" rx="14" fill="#F7F6F2" stroke="#D9D5CC" stroke-width="1.4"/>
<rect x="628" y="142" width="84" height="48" rx="6" class="by"/>
<text x="670" y="164" class="lbl-b" text-anchor="middle">FFN</text>
<foreignObject x="625.5" y="161.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ W_2"></div></foreignObject>
<path d="M670 240 V194" class="edge" marker-end="url(#ff-arw)"/>
<rect x="723" y="142" width="84" height="48" rx="6" class="by"/>
<text x="765" y="164" class="lbl-b" text-anchor="middle">FFN</text>
<foreignObject x="720.5" y="161.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ W_2"></div></foreignObject>
<path d="M765 240 V194" class="edge" marker-end="url(#ff-arw)"/>
<rect x="818" y="142" width="84" height="48" rx="6" class="by"/>
<text x="860" y="164" class="lbl-b" text-anchor="middle">FFN</text>
<foreignObject x="815.5" y="161.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1,\ W_2"></div></foreignObject>
<path d="M860 240 V194" class="edge" marker-end="url(#ff-arw)"/>
<rect x="622" y="240" width="286" height="26" rx="5" class="br"/>
<text x="765" y="258" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<path d="M670 302 L765 270" class="mix"/>
<path d="M670 302 L860 270" class="mix"/>
<path d="M670 302 V272" class="edge" marker-end="url(#ff-arw)"/>
<text x="670" y="320" class="lbl" text-anchor="middle">You</text>
<path d="M765 302 L670 270" class="mix"/>
<path d="M765 302 L860 270" class="mix"/>
<path d="M765 302 V272" class="edge" marker-end="url(#ff-arw)"/>
<text x="765" y="320" class="lbl" text-anchor="middle">are</text>
<path d="M860 302 L670 270" class="mix"/>
<path d="M860 302 L765 270" class="mix"/>
<path d="M860 302 V272" class="edge" marker-end="url(#ff-arw)"/>
<text x="860" y="320" class="lbl" text-anchor="middle">welcome</text>
<text x="765" y="344" class="cap" text-anchor="middle">attention mixes columns, FFN does not</text>
<foreignObject x="574.5" y="342.82" width="381" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span>all three FFN copies share the same <span data-tex="W_1,\ b_1,\ W_2,\ b_2"></span></span></div></foreignObject>
  </g>
  <g data-key="zoom" data-only="1">
<path d="M550 40 L723 142" class="zoom"/><path d="M550 256 L723 190" class="zoom"/>
<rect x="720" y="139" width="90" height="54" rx="8" fill="none" stroke="#C29E08" stroke-width="3"/>
  </g>
  <g data-key="vin" data-only="1">
<text x="160" y="496" class="num" text-anchor="middle">−0.476</text>
<text x="260" y="496" class="num" text-anchor="middle">0.098</text>
<text x="360" y="496" class="num" text-anchor="middle">−1.170</text>
<text x="460" y="496" class="num" text-anchor="middle">1.547</text>
<text x="290" y="522" class="cap" text-anchor="middle">the row “are” after the first Add &amp; Norm</text>
  </g>
  <g data-key="n4" data-only="1">
<path d="M160 446 L282.9 304" class="wire-y"/>
<path d="M260 446 L282.9 304" class="wire-y"/>
<path d="M360 446 L282.9 304" class="wire-y"/>
<path d="M460 446 L282.9 304" class="wire-y"/>
<circle cx="282.9" cy="290" r="14" class="non"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<rect x="177.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="196.9" y="404.4" class="capy" text-anchor="middle">0.5</text>
<rect x="247.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="266.9" y="404.4" class="capy" text-anchor="middle">−0.5</text>
<rect x="317.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="336.9" y="404.4" class="capy" text-anchor="middle">−0.1</text>
<rect x="387.9" y="390.4" width="38" height="18" rx="3" class="pad"/><text x="406.9" y="404.4" class="capy" text-anchor="middle">1.0</text>
<rect x="259.9" y="317" width="46" height="17" class="pad"/><text x="282.9" y="330" class="nums" text-anchor="middle" style="font-weight:700">0.904</text>
  </g>
  <g data-key="relu" data-only="1" class="card">
<circle cx="120.0" cy="290" r="14" class="nof"/><text x="120" y="294" class="idx" text-anchor="middle">1</text>
<circle cx="174.3" cy="290" r="14" class="non"/><text x="174.3" y="294" class="idx" text-anchor="middle">2</text>
<circle cx="228.6" cy="290" r="14" class="nof"/><text x="228.6" y="294" class="idx" text-anchor="middle">3</text>
<circle cx="282.9" cy="290" r="14" class="non"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<circle cx="337.1" cy="290" r="14" class="non"/><text x="337.1" y="294" class="idx" text-anchor="middle">5</text>
<circle cx="391.4" cy="290" r="14" class="nof"/><text x="391.4" y="294" class="idx" text-anchor="middle">6</text>
<circle cx="445.7" cy="290" r="14" class="nof"/><text x="445.7" y="294" class="idx" text-anchor="middle">7</text>
<circle cx="500.0" cy="290" r="14" class="non"/><text x="500" y="294" class="idx" text-anchor="middle">8</text>
<foreignObject x="44" y="243.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="z"></div></foreignObject>
<rect x="97" y="245" width="46" height="17" class="pad"/><text x="120" y="258" class="nums muted" text-anchor="middle">−1.031</text>
<rect x="151.3" y="245" width="46" height="17" class="pad"/><text x="174.3" y="258" class="nums" text-anchor="middle">0.230</text>
<rect x="205.6" y="245" width="46" height="17" class="pad"/><text x="228.6" y="258" class="nums muted" text-anchor="middle">−1.049</text>
<rect x="259.9" y="245" width="46" height="17" class="pad"/><text x="282.9" y="258" class="nums" text-anchor="middle">0.904</text>
<rect x="314.1" y="245" width="46" height="17" class="pad"/><text x="337.1" y="258" class="nums" text-anchor="middle">0.470</text>
<rect x="368.4" y="245" width="46" height="17" class="pad"/><text x="391.4" y="258" class="nums muted" text-anchor="middle">−1.295</text>
<rect x="422.7" y="245" width="46" height="17" class="pad"/><text x="445.7" y="258" class="nums muted" text-anchor="middle">−1.038</text>
<rect x="477" y="245" width="46" height="17" class="pad"/><text x="500" y="258" class="nums" text-anchor="middle">0.288</text>
  </g>
  <g data-key="hv" data-only="1" class="card">
<rect x="97" y="317" width="46" height="17" class="pad"/><text x="120" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="151.3" y="317" width="46" height="17" class="pad"/><text x="174.3" y="330" class="nums" text-anchor="middle">0.230</text>
<rect x="205.6" y="317" width="46" height="17" class="pad"/><text x="228.6" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="259.9" y="317" width="46" height="17" class="pad"/><text x="282.9" y="330" class="nums" text-anchor="middle">0.904</text>
<rect x="314.1" y="317" width="46" height="17" class="pad"/><text x="337.1" y="330" class="nums" text-anchor="middle">0.470</text>
<rect x="368.4" y="317" width="46" height="17" class="pad"/><text x="391.4" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="422.7" y="317" width="46" height="17" class="pad"/><text x="445.7" y="330" class="nums muted" text-anchor="middle">0.000</text>
<rect x="477" y="317" width="46" height="17" class="pad"/><text x="500" y="330" class="nums" text-anchor="middle">0.288</text>
  </g>
  <g data-key="w2" data-only="1">
<path d="M174.3 276 L160 134" class="wire-y"/>
<path d="M174.3 276 L260 134" class="wire-y"/>
<path d="M174.3 276 L360 134" class="wire-y"/>
<path d="M174.3 276 L460 134" class="wire-y"/>
<path d="M282.9 276 L160 134" class="wire-y"/>
<path d="M282.9 276 L260 134" class="wire-y"/>
<path d="M282.9 276 L360 134" class="wire-y"/>
<path d="M282.9 276 L460 134" class="wire-y"/>
<path d="M337.1 276 L160 134" class="wire-y"/>
<path d="M337.1 276 L260 134" class="wire-y"/>
<path d="M337.1 276 L360 134" class="wire-y"/>
<path d="M337.1 276 L460 134" class="wire-y"/>
<path d="M500.0 276 L160 134" class="wire-y"/>
<path d="M500.0 276 L260 134" class="wire-y"/>
<path d="M500.0 276 L360 134" class="wire-y"/>
<path d="M500.0 276 L460 134" class="wire-y"/>
<circle cx="120.0" cy="290" r="14" class="nof"/><text x="120" y="294" class="idx" text-anchor="middle">1</text>
<circle cx="174.3" cy="290" r="14" class="non"/><text x="174.3" y="294" class="idx" text-anchor="middle">2</text>
<circle cx="228.6" cy="290" r="14" class="nof"/><text x="228.6" y="294" class="idx" text-anchor="middle">3</text>
<circle cx="282.9" cy="290" r="14" class="non"/><text x="282.9" y="294" class="idx" text-anchor="middle">4</text>
<circle cx="337.1" cy="290" r="14" class="non"/><text x="337.1" y="294" class="idx" text-anchor="middle">5</text>
<circle cx="391.4" cy="290" r="14" class="nof"/><text x="391.4" y="294" class="idx" text-anchor="middle">6</text>
<circle cx="445.7" cy="290" r="14" class="nof"/><text x="445.7" y="294" class="idx" text-anchor="middle">7</text>
<circle cx="500.0" cy="290" r="14" class="non"/><text x="500" y="294" class="idx" text-anchor="middle">8</text>
<circle cx="160" cy="120" r="14" class="nout-on"/>
<circle cx="260" cy="120" r="14" class="nout-on"/>
<circle cx="360" cy="120" r="14" class="nout-on"/>
<circle cx="460" cy="120" r="14" class="nout-on"/>
  </g>
  <g data-key="vout" data-only="1">
<text x="160" y="94" class="num" text-anchor="middle" style="font-weight:700">0.072</text>
<text x="260" y="94" class="num" text-anchor="middle" style="font-weight:700">0.116</text>
<text x="360" y="94" class="num" text-anchor="middle" style="font-weight:700">0.028</text>
<text x="460" y="94" class="num" text-anchor="middle" style="font-weight:700">0.168</text>
  </g>
  <g data-key="c1" data-only="1" class="card">
<text x="600" y="78" class="ttl">neuron 4, token “are”</text>
<foreignObject x="600" y="88.82" width="206" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="z_4 = y\cdot W_1[:, 4] + b_1[4]"></div></foreignObject>
<foreignObject x="593.5" y="126.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="i"></div></foreignObject><foreignObject x="655" y="126.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="y_i"></div></foreignObject><foreignObject x="725.5" y="126.82" width="89" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_1[i, 4]"></div></foreignObject><foreignObject x="814.5" y="126.82" width="121" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="y_i\cdot W_1[i, 4]"></div></foreignObject>
<text x="612" y="176" class="cap" text-anchor="middle">1</text><text x="680" y="176" class="num" text-anchor="middle">−0.476</text><text x="770" y="176" class="num" text-anchor="middle">0.5</text><text x="875" y="176" class="num" text-anchor="middle">−0.238</text>
<text x="612" y="204" class="cap" text-anchor="middle">2</text><text x="680" y="204" class="num" text-anchor="middle">0.098</text><text x="770" y="204" class="num" text-anchor="middle">−0.5</text><text x="875" y="204" class="num" text-anchor="middle">−0.049</text>
<text x="612" y="232" class="cap" text-anchor="middle">3</text><text x="680" y="232" class="num" text-anchor="middle">−1.170</text><text x="770" y="232" class="num" text-anchor="middle">−0.1</text><text x="875" y="232" class="num" text-anchor="middle">0.117</text>
<text x="612" y="260" class="cap" text-anchor="middle">4</text><text x="680" y="260" class="num" text-anchor="middle">1.547</text><text x="770" y="260" class="num" text-anchor="middle">1.0</text><text x="875" y="260" class="num" text-anchor="middle">1.547</text>
<path d="M600 276 H930" class="line"/>
<text x="600" y="302" class="lbl">sum</text><text x="875" y="302" class="num" text-anchor="middle">1.377</text>
<foreignObject x="600" y="308.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="+\,b_1[4]"></div></foreignObject><text x="875" y="330" class="num" text-anchor="middle">−0.473</text>
<foreignObject x="600" y="342.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="z_4"></div></foreignObject><text x="875" y="362" class="num" text-anchor="middle" style="font-weight:700">0.904</text>
<foreignObject x="600" y="372.82" width="128" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="h_4 = \mathrm{ReLU}(z_4)"></div></foreignObject><text x="875" y="392" class="num" text-anchor="middle" style="font-weight:700">0.904</text>
<foreignObject x="600" y="412.82" width="325" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>column <span data-tex="W_1[:, 4]"></span>, the neuron’s pattern: the response</span></div></foreignObject>
<text x="600" y="450" class="cap">is large when the input resembles it</text>
<foreignObject x="600" y="456.82" width="264" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="y_4"></span> contributes most: 1.547 × 1.0</span></div></foreignObject>
  </g>
  <g data-key="c2" data-only="1" class="card">
<foreignObject x="600" y="57.46" width="130" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\mathrm{ReLU} = \max(0, z)"></div></foreignObject>
<path d="M612 210 H800" class="edge" marker-end="url(#ff-arw)"/><path d="M705 222 V112" class="edge" marker-end="url(#ff-arw)"/>
<path d="M616 210 H705 L786 129" fill="none" stroke="#C29E08" stroke-width="2.6"/>
<foreignObject x="808" y="194.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="714" y="96.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="h"></div></foreignObject><text x="705" y="236" class="cap" text-anchor="middle">0</text>
<foreignObject x="820" y="136.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="z &lt; 0 \to 0"></div></foreignObject><foreignObject x="820" y="162.1" width="101" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400" data-tex="z &gt; 0 \to z"></div></foreignObject>
<text x="600" y="276" class="lbl-b">4 of 8 switched on: # 2, 4, 5, 8</text>
<foreignObject x="600" y="284.1" width="281" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span>neuron 1: <span data-tex="z_1 = -1.031 \to h_1 = 0"></span></span></div></foreignObject>
<text x="600" y="342" class="cap">a switched-off neuron writes nothing to the output</text>
<text x="600" y="360" class="cap">and gets no gradient on this token</text>
<text x="600" y="392" class="cap">another token switches on other neurons</text>
  </g>
  <g data-key="c3" data-only="1" class="card">
<foreignObject x="600" y="57.46" width="207" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>output = sum of rows of <span data-tex="W_2"></span></span></div></foreignObject>
<foreignObject x="600" y="86.82" width="212" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="F = \textstyle\sum_j h_j\,W_2[j,:] + b_2"></div></foreignObject>
<foreignObject x="695" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_1"></div></foreignObject>
<foreignObject x="755" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_2"></div></foreignObject>
<foreignObject x="815" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_3"></div></foreignObject>
<foreignObject x="875" y="120.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="F_4"></div></foreignObject>
<foreignObject x="600" y="148.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.230\cdot W_2[2]"></div></foreignObject><text x="720" y="168" class="num" text-anchor="middle">−0.207</text><text x="780" y="168" class="num" text-anchor="middle">−0.138</text><text x="840" y="168" class="num" text-anchor="middle">−0.046</text><text x="900" y="168" class="num" text-anchor="middle">0.069</text>
<foreignObject x="600" y="174.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.904\cdot W_2[4]"></div></foreignObject><text x="720" y="194" class="num" text-anchor="middle">0.904</text><text x="780" y="194" class="num" text-anchor="middle">0.452</text><text x="840" y="194" class="num" text-anchor="middle">0.000</text><text x="900" y="194" class="num" text-anchor="middle">−0.452</text>
<foreignObject x="600" y="200.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.470\cdot W_2[5]"></div></foreignObject><text x="720" y="220" class="num" text-anchor="middle">−0.141</text><text x="780" y="220" class="num" text-anchor="middle">−0.235</text><text x="840" y="220" class="num" text-anchor="middle">0.188</text><text x="900" y="220" class="num" text-anchor="middle">0.235</text>
<foreignObject x="600" y="226.82" width="115" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="0.288\cdot W_2[8]"></div></foreignObject><text x="720" y="246" class="num" text-anchor="middle">−0.288</text><text x="780" y="246" class="num" text-anchor="middle">−0.144</text><text x="840" y="246" class="num" text-anchor="middle">−0.288</text><text x="900" y="246" class="num" text-anchor="middle">0.288</text>
<foreignObject x="600" y="252.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="b_2"></div></foreignObject><text x="720" y="272" class="num" text-anchor="middle">−0.196</text><text x="780" y="272" class="num" text-anchor="middle">0.181</text><text x="840" y="272" class="num" text-anchor="middle">0.174</text><text x="900" y="272" class="num" text-anchor="middle">0.028</text>
<path d="M600 284 H930" class="line"/>
<foreignObject x="600" y="290.82" width="37" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="F"></div></foreignObject><text x="720" y="310" class="num" text-anchor="middle" style="font-weight:700">0.072</text><text x="780" y="310" class="num" text-anchor="middle" style="font-weight:700">0.116</text><text x="840" y="310" class="num" text-anchor="middle" style="font-weight:700">0.028</text><text x="900" y="310" class="num" text-anchor="middle" style="font-weight:700">0.168</text>
<foreignObject x="600" y="326.82" width="357" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>four active neurons give four rows of <span data-tex="W_2"></span>;</span></div></foreignObject>
<text x="600" y="364" class="cap">rows 1, 3, 6, 7 take no part this time</text>
<text x="600" y="398" class="cap">the contributions partly cancel: F is a small</text>
<text x="600" y="416" class="cap">correction to y, the residual keeps the base</text>
  </g>
  <g data-key="c4" data-only="1" class="card">
<text x="600" y="404" class="ttl">which hidden neurons switched on</text>
<text x="700" y="428" class="idx" text-anchor="middle">1</text>
<text x="722" y="428" class="idx" text-anchor="middle">2</text>
<text x="744" y="428" class="idx" text-anchor="middle">3</text>
<text x="766" y="428" class="idx" text-anchor="middle">4</text>
<text x="788" y="428" class="idx" text-anchor="middle">5</text>
<text x="810" y="428" class="idx" text-anchor="middle">6</text>
<text x="832" y="428" class="idx" text-anchor="middle">7</text>
<text x="854" y="428" class="idx" text-anchor="middle">8</text>
<text x="600" y="454" class="lbl">You</text>
<rect x="692" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="714" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="736" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="758" y="440" width="16" height="16" rx="2" class="non"/>
<rect x="780" y="440" width="16" height="16" rx="2" class="non"/>
<rect x="802" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="824" y="440" width="16" height="16" rx="2" class="off"/>
<rect x="846" y="440" width="16" height="16" rx="2" class="off"/>
<text x="872" y="454" class="cap">2 of 8</text>
<text x="600" y="480" class="lbl-b">are</text>
<rect x="692" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="714" y="466" width="16" height="16" rx="2" class="non"/>
<rect x="736" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="758" y="466" width="16" height="16" rx="2" class="non"/>
<rect x="780" y="466" width="16" height="16" rx="2" class="non"/>
<rect x="802" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="824" y="466" width="16" height="16" rx="2" class="off"/>
<rect x="846" y="466" width="16" height="16" rx="2" class="non"/>
<text x="872" y="480" class="cap">4 of 8</text>
<text x="600" y="506" class="lbl">welcome</text>
<rect x="692" y="492" width="16" height="16" rx="2" class="off"/>
<rect x="714" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="736" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="758" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="780" y="492" width="16" height="16" rx="2" class="off"/>
<rect x="802" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="824" y="492" width="16" height="16" rx="2" class="non"/>
<rect x="846" y="492" width="16" height="16" rx="2" class="off"/>
<text x="872" y="506" class="cap">5 of 8</text>
<text x="600" y="536" class="cap">neuron 4 is on for all, neuron 1 for none;</text>
<text x="600" y="554" class="cap">8 only for are; 3, 6, 7 only for welcome</text>
  </g>
  <g data-key="c5" data-only="1" class="card">
<text x="600" y="404" class="ttl">sizes in the original model</text>
<foreignObject x="600" y="412.82" width="271" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#111111;font-weight:700" data-tex="d_{model} = 512 \to d_{ff} = 2048 \to 512"></div></foreignObject>
<text x="600" y="468" class="cap">attention</text><rect x="690" y="455" width="85" height="18" rx="3" class="br"/><text x="783" y="469" class="num">1.05 M</text>
<text x="600" y="498" class="cap">FFN</text><rect x="690" y="485" width="170" height="18" rx="3" class="by"/><text x="868" y="499" class="num">2.10 M</text>
<text x="600" y="532" class="cap">FFN: about 2/3 of the encoder layer’s weights</text>
<text x="600" y="550" class="cap">our toy 4 → 8 → 4 has just 76 numbers</text>
  </g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Every layer has a Feed Forward</h4>
      <p>Both blocks are highlighted: the second sublayer of the encoder and the third sublayer of the decoder. Their design is the same, and the weights are different in every layer. The input is the matrix after Add &amp; Norm, and the output has the same shape.</p>
    </div>
    <div class="step-panel" data-on="layer" data-focus="layer">
      <div class="step-kicker">Step 2 · by position</div>
      <h4>A copy of the network above each token</h4>
      <p>Attention connects all positions: the red lines cross. Above it are three FFN copies, one per token, and each sees only its own column. The copies are identical: they share the weights <span class="math-inline" data-tex="W_1,\ b_1,\ W_2,\ b_2"></span>.</p>
    </div>
    <div class="step-panel" data-on="layer zoom net vin" data-focus="net">
      <div class="step-kicker">Step 3 · looking inside</div>
      <h4>4 → 8 → 4: expansion and compression</h4>
      <p>Let’s open the copy above “are”. The four input coordinates are connected to all eight hidden neurons, and those to all four outputs. These are ordinary fully connected layers, 512 → 2048 → 512 in the original.</p>
    </div>
    <div class="step-panel" data-on="net vin n4 c1" data-focus="n4 c1">
      <div class="step-kicker">Step 4 · one neuron</div>
      <h4>A neuron compares the input with its pattern</h4>
      <p>Neuron 4 takes the dot product of <code>y</code> with the column <span class="math-inline" data-tex="W_1[:, 4] = (0.5,\ -0.5,\ -0.1,\ 1.0)"></span> and adds the bias: 1.377 − 0.473 = 0.904. It reacts most strongly to the fourth input coordinate.</p>
    </div>
    <div class="step-panel" data-on="net vin relu hv c2" data-focus="relu c2">
      <div class="step-kicker">Step 5 · ReLU</div>
      <h4>Negative responses are set to zero</h4>
      <p>All eight neurons compute their response <code>z</code>, but only the positive ones pass on. For “are” four neurons out of eight switched on, and the contribution of the others to the output is exactly zero.</p>
    </div>
    <div class="step-panel" data-on="net vin hv w2 vout c3" data-focus="w2 c3">
      <div class="step-kicker">Step 6 · <span class="math-inline" data-tex="W_2"></span></div>
      <h4>The output is the sum of the active neurons’ rows</h4>
      <p>Each active neuron adds its row of <span class="math-inline" data-tex="W_2"></span>, multiplied by the strength of the response, to the output. Four rows plus <span class="math-inline" data-tex="b_2"></span> give <code>F[1] = (0.072, 0.116, 0.028, 0.168)</code>, four numbers again.</p>
    </div>
    <div class="step-panel" data-on="layer c4" data-focus="c4">
      <div class="step-kicker">Step 7 · other tokens</div>
      <h4>One network, different active neurons</h4>
      <p>For “You” and “welcome” the same weights switch on other sets of neurons. Neuron 4 is on for all three: its pattern relies on the fourth coordinate, which is positive in every row. This is how one network treats different tokens differently.</p>
    </div>
    <div class="step-panel" data-on="net layer c5" data-focus="c5">
      <div class="step-kicker">Step 8 · scale</div>
      <h4>The heaviest block of the layer</h4>
      <p>In the original <code>d_ff = 2048</code>, four times wider than <code>d_model</code>. Two 512 × 2048 matrices give 2.10 million weights per layer, twice as many as multi-head attention. In an encoder layer this is about two thirds of all weights.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout-blue"><strong>What changed in modern models:</strong> the scheme “expand, apply a nonlinearity, compress” is still there, but the function in the middle varies. BERT and GPT use GELU, a smooth version of ReLU. LLaMA and many other models use SwiGLU: the first layer is split into two projections, and one of them controls the other elementwise, like a gate. The role of the block stays the same.</div>

<div class="callout"><strong>Key point:</strong> in each layer attention exchanges information between positions, Feed Forward processes it within each position, and Add &amp; Norm after each sublayer keeps the stream at one width and one scale. The output of the last layer becomes the memory of the source sequence.</div>

<hr>

<h2 id="three-attentions">Chapter 6. Three places of Attention and the sources of Q, K, V</h2>

<p>In the classic encoder–decoder Transformer, attention is used in three places: the encoder’s self-attention, the decoder’s masked self-attention, and cross-attention. The formula is the same; the sources of query, key and value differ.</p>

<p>It is convenient to describe the mechanism as a search. Each position sends out a <strong>query</strong> <code>Q</code>: “what information do I need”. Each position puts up a <strong>key</strong> <code>K</code>: “what information do I offer”, and a <strong>value</strong> <code>V</code>: the content that will be taken. The dot product of a query and a key gives a match score, softmax turns the scores into weights, and the weights gather the values into one vector.</p>

<div class="math-display" data-tex="\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right) V"></div>

<p>Q, K and V are obtained by three linear projections of the input, each with its own trainable matrix. So the same row can look different in the role of a query and in the role of a key.</p>

<div class="callout-blue"><strong>Where <span class="math-inline" data-tex="\sqrt{d_k}"></span> comes from:</strong> the dot product of two random vectors of length <code>d_k</code> has a spread of order <code>d_k</code>. The wider the vector, the larger the scores in absolute value, and softmax degenerates on large numbers: one weight is almost 1, the rest are almost 0, and the gradient practically vanishes. Dividing by <span class="math-inline" data-tex="\sqrt{d_k}"></span> brings the scores back to a reasonable range whatever the width of the head.</div>

<h3 id="sdpa">Scaled Dot-Product Attention step by step</h3>

<p>Before comparing the three blocks, let’s work through the computation itself: it is the same for every head of every block. The formula reads as a chain of five operations: <strong>MatMul</strong> <span class="math-inline" data-tex="QK^\top"></span> → <strong>Scale</strong> by <span class="math-inline" data-tex="1/\sqrt{d_k}"></span> → <strong>Mask</strong> (optional) → <strong>SoftMax</strong> over rows → <strong>MatMul</strong> with <code>V</code>. The easiest thing to follow is the tensor shape <code>(B, h, L, d_k)</code>: in the example it is <code>(2, 2, 3, 4)</code>, that is, two sentences, two heads, three tokens, four coordinates per head. The first two axes are simply carried along, and all the work happens on the last two.</p>

<div class="callout-blue"><strong>More on the mechanism itself:</strong> where the idea of queries, keys and values comes from and how self-attention works outside a transformer is explained in a separate article, <a href="article.html?slug=self-attention">Self-attention</a>. Here we give only what is needed to read the diagram.</div>

<div class="stage" id="stageSd" tabindex="0">
  <div class="stage-figure">
<svg id="sd" viewBox="0 0 960 570" role="img" aria-label="Scaled Dot-Product Attention: the transformer diagram, then the operations MatMul, Scale, Mask, SoftMax, MatMul with shapes">
  <style>
    #sd { font-family: Helvetica, Arial, sans-serif; }
    #sd text { fill: #111111; }
    #sd .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #sd .offt { fill: #A29C92; font-size: 14px; }
    #sd .offs { fill: #A29C92; font-size: 12px; }
    #sd .is-focus .offt, #sd .is-focus .offs { font-weight: 400; }
    #sd .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #sd .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #sd .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #sd .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #sd .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #sd .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #sd .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #sd .lbl { font-size: 15px; }
    #sd .lbl-b { font-size: 15px; font-weight: 700; }
    #sd .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #sd .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #sd .cap { font-size: 13px; fill: #5E5850; }
    #sd .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #sd .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #sd .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #sd .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #sd .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #sd .band-y { fill: #FFF3C4; }
    #sd .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="sd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="sd-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="sd-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="sd-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#sd-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#sd-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="qkv" data-only="1"><foreignObject x="74.5" y="513.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><foreignObject x="154.5" y="513.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><foreignObject x="264.5" y="513.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><path d="M95 512 V484" class="edge" marker-end="url(#sd-arw)"/><path d="M175 512 V484" class="edge" marker-end="url(#sd-arw)"/><path d="M285 512 V196" stroke="#111" stroke-width="2" fill="none" marker-end="url(#sd-arw)"/><text x="40" y="556" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text><text x="142" y="556" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text><text x="252" y="556" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text></g>
  <g data-key="mm1" data-only="1"><rect x="50" y="440" width="170" height="42" rx="8" fill="#D6D0EA" stroke="#111" stroke-width="2"/><text x="135.0" y="467.0" class="lbl-b" text-anchor="middle" style="font-size:17px">MatMul</text><text x="158" y="426" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a1" data-only="1"><path d="M135 440 V410" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="sc" data-only="1"><rect x="70" y="370" width="130" height="38" rx="8" fill="#FFF3B0" stroke="#111" stroke-width="2"/><text x="135.0" y="395.0" class="lbl-b" text-anchor="middle" style="font-size:17px">Scale</text><text x="158" y="356" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a2" data-only="1"><path d="M135 370 V342" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="mk" data-only="1"><rect x="50" y="300" width="170" height="40" rx="8" fill="#F8C9DD" stroke="#111" stroke-width="2"/><text x="135.0" y="326.0" class="lbl-b" text-anchor="middle" style="font-size:17px">Mask (opt.)</text><text x="158" y="286" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a3" data-only="1"><path d="M135 300 V270" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="sm" data-only="1"><rect x="60" y="228" width="150" height="40" rx="8" fill="#CDE8D0" stroke="#111" stroke-width="2"/><text x="135.0" y="254.0" class="lbl-b" text-anchor="middle" style="font-size:17px">SoftMax</text><text x="158" y="214" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,3)</text></g>
  <g data-key="a4" data-only="1"><path d="M135 228 V200" class="edge" marker-end="url(#sd-arw)"/></g>
  <g data-key="mm2" data-only="1"><rect x="50" y="150" width="270" height="44" rx="8" fill="#D6D0EA" stroke="#111" stroke-width="2"/><text x="185.0" y="178.0" class="lbl-b" text-anchor="middle" style="font-size:17px">MatMul</text><text x="158" y="0" class="cap" style="fill:#245A98;font-weight:700"></text></g>
  <g data-key="a5" data-only="1"><path d="M185 150 V110" class="edge" marker-end="url(#sd-arw)"/><text x="196" y="126" class="cap" style="fill:#245A98;font-weight:700">(2,2,3,4)</text></g>
  <g data-key="r0" data-only="1"><rect x="24" y="506" width="302" height="62" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r1" data-only="1"><rect x="44" y="434" width="182" height="54" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r2" data-only="1"><rect x="64" y="364" width="142" height="50" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r3" data-only="1"><rect x="44" y="294" width="182" height="52" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r4" data-only="1"><rect x="54" y="222" width="162" height="52" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="r5" data-only="1"><rect x="44" y="144" width="282" height="56" rx="11" fill="none" stroke="#C29E08" stroke-width="3"/></g>
  <g data-key="n0" data-only="1"><foreignObject x="400" y="48.1" width="251" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="(B, h, L, d_k) = (2, 2, 3, 4)"></div></foreignObject><text x="400" y="92" class="cap">2 sentences · 2 heads · 3 tokens · 4 coordinates per head</text><text x="400" y="110" class="cap">below is one slice: sentence 0, head 0</text><foreignObject x="420" y="178.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><text x="498" y="160.0" class="cap" text-anchor="end">You</text><rect x="510" y="140" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="160.0" class="num" text-anchor="middle">0.236</text><rect x="580" y="140" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="160.0" class="num" text-anchor="middle">0.551</text><rect x="650" y="140" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="160.0" class="num" text-anchor="middle">0.576</text><rect x="720" y="140" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="160.0" class="num" text-anchor="middle">0.682</text><text x="498" y="196.0" class="cap" text-anchor="end">are</text><rect x="510" y="176" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="196.0" class="num" text-anchor="middle">0.637</text><rect x="580" y="176" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="196.0" class="num" text-anchor="middle">0.756</text><rect x="650" y="176" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="196.0" class="num" text-anchor="middle">0.237</text><rect x="720" y="176" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="196.0" class="num" text-anchor="middle">1.238</text><text x="498" y="232.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="212" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="232.0" class="num" text-anchor="middle">1.473</text><rect x="580" y="212" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="232.0" class="num" text-anchor="middle">−0.350</text><rect x="650" y="212" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="232.0" class="num" text-anchor="middle">0.094</text><rect x="720" y="212" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="232.0" class="num" text-anchor="middle">1.118</text><foreignObject x="420" y="300.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><text x="498" y="282.0" class="cap" text-anchor="end">You</text><rect x="510" y="262" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="282.0" class="num" text-anchor="middle">0.262</text><rect x="580" y="262" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="282.0" class="num" text-anchor="middle">0.472</text><rect x="650" y="262" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="282.0" class="num" text-anchor="middle">0.572</text><rect x="720" y="262" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="282.0" class="num" text-anchor="middle">0.861</text><text x="498" y="318.0" class="cap" text-anchor="end">are</text><rect x="510" y="298" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="318.0" class="num" text-anchor="middle">0.454</text><rect x="580" y="298" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="318.0" class="num" text-anchor="middle">0.910</text><rect x="650" y="298" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="318.0" class="num" text-anchor="middle">0.241</text><rect x="720" y="298" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="318.0" class="num" text-anchor="middle">1.376</text><text x="498" y="354.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="334" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="354.0" class="num" text-anchor="middle">1.248</text><rect x="580" y="334" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="354.0" class="num" text-anchor="middle">0.086</text><rect x="650" y="334" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="354.0" class="num" text-anchor="middle">−0.316</text><rect x="720" y="334" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="354.0" class="num" text-anchor="middle">0.959</text><foreignObject x="420" y="422.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><text x="498" y="404.0" class="cap" text-anchor="end">You</text><rect x="510" y="384" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="404.0" class="num" text-anchor="middle">0.299</text><rect x="580" y="384" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="404.0" class="num" text-anchor="middle">0.508</text><rect x="650" y="384" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="404.0" class="num" text-anchor="middle">0.508</text><rect x="720" y="384" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="404.0" class="num" text-anchor="middle">0.766</text><text x="498" y="440.0" class="cap" text-anchor="end">are</text><rect x="510" y="420" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="440.0" class="num" text-anchor="middle">0.643</text><rect x="580" y="420" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="440.0" class="num" text-anchor="middle">0.730</text><rect x="650" y="420" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="440.0" class="num" text-anchor="middle">0.304</text><rect x="720" y="420" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="440.0" class="num" text-anchor="middle">1.247</text><text x="498" y="476.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="456" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="476.0" class="num" text-anchor="middle">1.127</text><rect x="580" y="456" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="476.0" class="num" text-anchor="middle">−0.219</text><rect x="650" y="456" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="476.0" class="num" text-anchor="middle">0.193</text><rect x="720" y="456" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="476.0" class="num" text-anchor="middle">1.021</text></g>
  <g data-key="n1" data-only="1"><foreignObject x="400" y="58.1" width="94" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="S = QK^\top"></div></foreignObject><text x="400" y="104" class="cap">(2,2,3,4) × (2,2,4,3) → (2,2,3,3): every “query → key” pair</text><text x="550.0" y="162" class="cap" text-anchor="middle">You</text><text x="636.0" y="162" class="cap" text-anchor="middle">are</text><text x="722.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="190.0" class="num" text-anchor="middle">1.239</text><rect x="596" y="170" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="190.0" class="num" text-anchor="middle">1.685</text><rect x="682" y="170" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="190.0" class="num" text-anchor="middle">0.814</text><rect x="506" y="202" width="260" height="38" rx="6" class="band-y"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="226.0" class="num" text-anchor="middle">1.725</text><rect x="596" y="206" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="226.0" class="num" text-anchor="middle">2.736</text><rect x="682" y="206" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="226.0" class="num" text-anchor="middle">1.972</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="262.0" class="num" text-anchor="middle">1.237</text><rect x="596" y="242" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="262.0" class="num" text-anchor="middle">1.911</text><rect x="682" y="242" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="262.0" class="num" text-anchor="middle">2.851</text><foreignObject x="400" y="310.82" width="506" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="S[\text{are}, \text{are}] = q_{\text{are}}\cdot k_{\text{are}} = 2.736"></span>: the highest score in the row</span></div></foreignObject></g>
  <g data-key="n2" data-only="1"><foreignObject x="400" y="58.1" width="191" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700" data-tex="S/\sqrt{d_k} = S/\sqrt4 = S/2"></div></foreignObject><foreignObject x="400" y="84.82" width="407" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>same shape; undivided, the scores would grow with <span data-tex="d_k"></span>,</span></div></foreignObject><text x="400" y="122" class="cap">and softmax would degenerate into one-hot</text><text x="550.0" y="162" class="cap" text-anchor="middle">You</text><text x="636.0" y="162" class="cap" text-anchor="middle">are</text><text x="722.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="190.0" class="num" text-anchor="middle">0.619</text><rect x="596" y="170" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="190.0" class="num" text-anchor="middle">0.843</text><rect x="682" y="170" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="190.0" class="num" text-anchor="middle">0.407</text><rect x="506" y="202" width="260" height="38" rx="6" class="band-y"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="226.0" class="num" text-anchor="middle">0.862</text><rect x="596" y="206" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="226.0" class="num" text-anchor="middle">1.368</text><rect x="682" y="206" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="226.0" class="num" text-anchor="middle">0.986</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="80" height="30" rx="4" class="cell" /><text x="550.0" y="262.0" class="num" text-anchor="middle">0.619</text><rect x="596" y="242" width="80" height="30" rx="4" class="cell" /><text x="636.0" y="262.0" class="num" text-anchor="middle">0.956</text><rect x="682" y="242" width="80" height="30" rx="4" class="cell" /><text x="722.0" y="262.0" class="num" text-anchor="middle">1.425</text></g>
  <g data-key="n3" data-only="1"><text x="400" y="80" class="lbl-b">+ M: 0 or −∞</text><text x="490" y="140" class="ttl">encoder: M = 0</text><text x="518.0" y="162" class="cap" text-anchor="middle">You</text><text x="580.0" y="162" class="cap" text-anchor="middle">are</text><text x="642.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="478" y="190.0" class="cap" text-anchor="end">You</text><rect x="490" y="170" width="56" height="30" rx="4" class="cell" /><text x="518.0" y="190.0" class="num" text-anchor="middle">0</text><rect x="552" y="170" width="56" height="30" rx="4" class="cell" /><text x="580.0" y="190.0" class="num" text-anchor="middle">0</text><rect x="614" y="170" width="56" height="30" rx="4" class="cell" /><text x="642.0" y="190.0" class="num" text-anchor="middle">0</text><text x="478" y="226.0" class="cap" text-anchor="end">are</text><rect x="490" y="206" width="56" height="30" rx="4" class="cell" /><text x="518.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="552" y="206" width="56" height="30" rx="4" class="cell" /><text x="580.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="614" y="206" width="56" height="30" rx="4" class="cell" /><text x="642.0" y="226.0" class="num" text-anchor="middle">0</text><text x="478" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="490" y="242" width="56" height="30" rx="4" class="cell" /><text x="518.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="552" y="242" width="56" height="30" rx="4" class="cell" /><text x="580.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="614" y="242" width="56" height="30" rx="4" class="cell" /><text x="642.0" y="262.0" class="num" text-anchor="middle">0</text><text x="720" y="140" class="ttl">decoder: causal</text><text x="748.0" y="162" class="cap" text-anchor="middle">1</text><text x="810.0" y="162" class="cap" text-anchor="middle">2</text><text x="872.0" y="162" class="cap" text-anchor="middle">3</text><rect x="720" y="170" width="56" height="30" rx="4" class="cell" /><text x="748.0" y="190.0" class="num" text-anchor="middle">0</text><rect x="782" y="170" width="56" height="30" rx="4" class="cell" style="fill:#FDECEC"/><text x="810.0" y="190.0" class="num" text-anchor="middle">−∞</text><rect x="844" y="170" width="56" height="30" rx="4" class="cell" style="fill:#FDECEC"/><text x="872.0" y="190.0" class="num" text-anchor="middle">−∞</text><rect x="720" y="206" width="56" height="30" rx="4" class="cell" /><text x="748.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="782" y="206" width="56" height="30" rx="4" class="cell" /><text x="810.0" y="226.0" class="num" text-anchor="middle">0</text><rect x="844" y="206" width="56" height="30" rx="4" class="cell" style="fill:#FDECEC"/><text x="872.0" y="226.0" class="num" text-anchor="middle">−∞</text><rect x="720" y="242" width="56" height="30" rx="4" class="cell" /><text x="748.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="782" y="242" width="56" height="30" rx="4" class="cell" /><text x="810.0" y="262.0" class="num" text-anchor="middle">0</text><rect x="844" y="242" width="56" height="30" rx="4" class="cell" /><text x="872.0" y="262.0" class="num" text-anchor="middle">0</text><text x="400" y="330" class="cap">the mask is optional: our sentence has no PAD, so the encoder has nothing to hide;</text><text x="400" y="348" class="cap">in the decoder −∞ stands above the diagonal, see Chapter 8</text></g>
  <g data-key="n4" data-only="1"><foreignObject x="400" y="58.1" width="312" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span><span data-tex="A = \mathrm{softmax}(S/\sqrt{d_k} + M)"></span> over rows</span></div></foreignObject><text x="550.0" y="162" class="cap" text-anchor="middle">You</text><text x="636.0" y="162" class="cap" text-anchor="middle">are</text><text x="722.0" y="162" class="cap" text-anchor="middle">welcome</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.34"/><text x="550.0" y="190.0" class="num" text-anchor="middle">32.7%</text><rect x="596" y="170" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.41"/><text x="636.0" y="190.0" class="num" text-anchor="middle">40.9%</text><rect x="682" y="170" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.29"/><text x="722.0" y="190.0" class="num" text-anchor="middle">26.4%</text><rect x="506" y="202" width="260" height="38" rx="6" class="band-y"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.29"/><text x="550.0" y="226.0" class="num" text-anchor="middle">26.4%</text><rect x="596" y="206" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.43"/><text x="636.0" y="226.0" class="num" text-anchor="middle">43.8%</text><rect x="682" y="206" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.32"/><text x="722.0" y="226.0" class="num" text-anchor="middle">29.9%</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.25"/><text x="550.0" y="262.0" class="num" text-anchor="middle">21.5%</text><rect x="596" y="242" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.32"/><text x="636.0" y="262.0" class="num" text-anchor="middle">30.2%</text><rect x="682" y="242" width="80" height="30" rx="4" class="cell" style="fill:#C30B0A;fill-opacity:0.47"/><text x="722.0" y="262.0" class="num" text-anchor="middle">48.3%</text><text x="400" y="330" class="cap">each row is a distribution: nonnegative weights that sum to 1</text></g>
  <g data-key="n5" data-only="1"><text x="400" y="80" class="lbl-b">Output = A · V</text><text x="400" y="104" class="cap">(2,2,3,3) × (2,2,3,4) → (2,2,3,4): the shape is again that of Q</text><text x="542.0" y="162" class="cap" text-anchor="middle">x1</text><text x="612.0" y="162" class="cap" text-anchor="middle">x2</text><text x="682.0" y="162" class="cap" text-anchor="middle">x3</text><text x="752.0" y="162" class="cap" text-anchor="middle">x4</text><text x="498" y="190.0" class="cap" text-anchor="end">You</text><rect x="510" y="170" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="190.0" class="num" text-anchor="middle">0.659</text><rect x="580" y="170" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="190.0" class="num" text-anchor="middle">0.406</text><rect x="650" y="170" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="190.0" class="num" text-anchor="middle">0.341</text><rect x="720" y="170" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="190.0" class="num" text-anchor="middle">1.030</text><rect x="506" y="202" width="282" height="38" rx="6" class="band-g"/><text x="498" y="226.0" class="cap" text-anchor="end">are</text><rect x="510" y="206" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="226.0" class="num" text-anchor="middle">0.697</text><rect x="580" y="206" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="226.0" class="num" text-anchor="middle">0.388</text><rect x="650" y="206" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="226.0" class="num" text-anchor="middle">0.324</text><rect x="720" y="206" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="226.0" class="num" text-anchor="middle">1.053</text><text x="498" y="262.0" class="cap" text-anchor="end">welcome</text><rect x="510" y="242" width="64" height="30" rx="4" class="cell" /><text x="542.0" y="262.0" class="num" text-anchor="middle">0.803</text><rect x="580" y="242" width="64" height="30" rx="4" class="cell" /><text x="612.0" y="262.0" class="num" text-anchor="middle">0.224</text><rect x="650" y="242" width="64" height="30" rx="4" class="cell" /><text x="682.0" y="262.0" class="num" text-anchor="middle">0.294</text><rect x="720" y="242" width="64" height="30" rx="4" class="cell" /><text x="752.0" y="262.0" class="num" text-anchor="middle">1.034</text><text x="400" y="310" class="cap">are = 26.4% · V[You] + 43.8% · V[are] + 29.9% · V[welcome]</text><foreignObject x="400" y="310.82" width="414" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>then the heads are joined through <span data-tex="W^O"></span>, see Chapter 7</span></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>This computation sits inside every red block</h4>
      <p>All three attention blocks and each of their heads compute the same thing: scaled dot-product attention. Let’s take it operation by operation, following the tensor shape.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r0 n0" data-focus="n0">
      <div class="step-kicker">Step 2 · inputs</div>
      <h4>Q, K and V have the same shape</h4>
      <p>Four axes: batch B, heads h, length L and head width <span class="math-inline" data-tex="d_k"></span>. All the operations below act on the last two axes, separately for each sentence and each head.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r1 n1" data-focus="n1">
      <div class="step-kicker">Step 3 · MatMul</div>
      <h4>Each query is compared with each key</h4>
      <p>The product <span class="math-inline" data-tex="QK^\top"></span> gives an L × L matrix: a row is a query, a column is a key. The dot product “uses up” the last axis <span class="math-inline" data-tex="d_k"></span>.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r2 n2" data-focus="n2">
      <div class="step-kicker">Step 4 · Scale</div>
      <h4>Divide by <span class="math-inline" data-tex="\sqrt{d_k}"></span></h4>
      <p>The spread of a dot product grows with the width of the vector. Dividing by <span class="math-inline" data-tex="\sqrt{d_k}"></span> keeps the scores in a range where softmax still tells the options apart and gives a gradient.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r3 n3" data-focus="n3">
      <div class="step-kicker">Step 5 · Mask (opt.)</div>
      <h4>Minus infinity for forbidden pairs</h4>
      <p>The mask is added before softmax. In the encoder it hides only PAD, in the decoder also the future positions.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r4 n4" data-focus="n4">
      <div class="step-kicker">Step 6 · SoftMax</div>
      <h4>Scores turn into weights</h4>
      <p>Softmax over each row: “are” gives 43.8% to itself and the rest to its neighbors. The shape (2,2,3,3) does not change.</p>
    </div>
    <div class="step-panel" data-on="qkv mm1 a1 sc a2 mk a3 sm a4 mm2 a5 r5 n5" data-focus="n5">
      <div class="step-kicker">Step 7 · MatMul with V</div>
      <h4>The weights gather the values</h4>
      <p>Each row of the result is a weighted sum of rows of V. The key axis L collapses and <span class="math-inline" data-tex="d_k"></span> comes back: the output is (2,2,3,4).</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<p>From here on, the whole difference between the three blocks comes down to two questions: where <code>Q</code> came from and where <code>K</code> and <code>V</code> came from.</p>

<table class="shape-table">
  <tr><th>Block</th><th>Q comes from</th><th>K and V come from</th><th>What is forbidden</th></tr>
  <tr><td>Encoder self-attention</td><td>the input sequence</td><td>the same input sequence</td><td>only <code>PAD</code></td></tr>
  <tr><td>Decoder masked self-attention</td><td>the decoder state</td><td>the same decoder state</td><td><code>PAD</code> and all future positions</td></tr>
  <tr><td>Cross-attention</td><td>the decoder state</td><td>the encoder memory <code>H<sup>N</sup></code></td><td><code>PAD</code> of the source</td></tr>
</table>

<p>The cross-attention matrix is asymmetric: its rows are numbered by translation positions and its columns by source positions. It is rectangular, <code>T × L</code>, and comes closest to the intuitive “alignment” of words between languages.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · masked self-attention, position “De”</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Scores before and after the mask</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="QK^\top/\sqrt{d}"></span></div>
      <div class="math-display worked-trace-math" data-tex="(0.860,\;1.338,\;-\infty)"></div>
      <div class="worked-trace-note">the future key “nada” is masked before softmax</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">softmax</div>
      <div class="math-display worked-trace-math" data-tex="(0.383,\;0.617,\;0.000)"></div>
      <div class="worked-trace-note">the future weight is exactly zero, the other two sum to 1</div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> without the mask the future key would get a score of 0.782 and a noticeable weight of 26.1%. It was removed not because the connection is weak but because the rule forbids looking ahead. The mask works before softmax and by position, not by value.</p>
</div>

<p>Let’s go through all three blocks step by step: where the inputs come from and which keys a query can see.</p>

<div class="stage" id="stageAt" tabindex="0">
  <div class="stage-figure">
<svg id="at" viewBox="0 0 960 560" role="img" aria-label="Three places of attention: the transformer diagram, then the sources of Q, K, V and the weights">
  <style>
    #at { font-family: Helvetica, Arial, sans-serif; }
    #at text { fill: #111111; }
    #at .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #at .offt { fill: #A29C92; font-size: 14px; }
    #at .offs { fill: #A29C92; font-size: 12px; }
    #at .is-focus .offt, #at .is-focus .offs { font-weight: 400; }
    #at .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #at .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #at .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #at .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #at .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #at .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #at .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #at .lbl { font-size: 15px; }
    #at .lbl-b { font-size: 15px; font-weight: 700; }
    #at .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #at .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #at .cap { font-size: 13px; fill: #5E5850; }
    #at .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #at .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #at .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #at .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #at .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #at .band-y { fill: #FFF3C4; }
    #at .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="at-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="at-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="at-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="at-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#at-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#at-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#at-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="fx" data-only="1"><foreignObject x="274.5" y="35.38" width="411" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="\mathrm{Attention}(Q, K, V) = \mathrm{softmax}(QK^\top/\sqrt{d_k})\,V"></div></foreignObject></g>
  <g data-key="enc" data-only="1"><rect x="300" y="150" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="156.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><rect x="300" y="230" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="236.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><rect x="300" y="310" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="316.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><rect x="40" y="150" width="190" height="204" rx="8" class="bx"/><text x="135" y="250.0" class="lbl-b" text-anchor="middle">Xₑ</text><text x="135" y="270.0" class="cap" text-anchor="middle">encoder input</text><path d="M230 172 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="166" class="cap" text-anchor="middle">WQ</text><path d="M230 252 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="246" class="cap" text-anchor="middle">WK</text><path d="M230 332 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="326" class="cap" text-anchor="middle">WV</text><text x="600" y="112" class="ttl">weights: row = query, column = key</text><text x="643.0" y="140" class="cap" text-anchor="middle">You</text><text x="735.0" y="140" class="cap" text-anchor="middle">are</text><text x="827.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="586" y="181" class="lbl" text-anchor="end">You</text><rect x="600" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.34" stroke="#E4E1D7"/><text x="643.0" y="182" class="num" text-anchor="middle" style="fill:#111">32.7%</text><rect x="692" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.41" stroke="#E4E1D7"/><text x="735.0" y="182" class="num" text-anchor="middle" style="fill:#111">40.9%</text><rect x="784" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.29" stroke="#E4E1D7"/><text x="827.0" y="182" class="num" text-anchor="middle" style="fill:#111">26.4%</text><rect x="596" y="204" width="278" height="60" rx="6" class="band-y"/><text x="586" y="239" class="lbl" text-anchor="end">are</text><rect x="600" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.29" stroke="#E4E1D7"/><text x="643.0" y="240" class="num" text-anchor="middle" style="fill:#111">26.4%</text><rect x="692" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.43" stroke="#E4E1D7"/><text x="735.0" y="240" class="num" text-anchor="middle" style="fill:#111">43.8%</text><rect x="784" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="827.0" y="240" class="num" text-anchor="middle" style="fill:#111">29.9%</text><text x="586" y="297" class="lbl" text-anchor="end">welcome</text><rect x="600" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.25" stroke="#E4E1D7"/><text x="643.0" y="298" class="num" text-anchor="middle" style="fill:#111">21.5%</text><rect x="692" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="735.0" y="298" class="num" text-anchor="middle" style="fill:#111">30.2%</text><rect x="784" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.47" stroke="#E4E1D7"/><text x="827.0" y="298" class="num" text-anchor="middle" style="fill:#111">48.3%</text><text x="40" y="410" class="lbl">output for “are”: (0.697, 0.388, 0.324, 1.053)</text></g>
  <g data-key="dec" data-only="1"><rect x="300" y="150" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="156.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><rect x="300" y="230" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="236.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><rect x="300" y="310" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="316.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><rect x="40" y="150" width="190" height="204" rx="8" class="bx"/><text x="135" y="250.0" class="lbl-b" text-anchor="middle">Xᵈ</text><text x="135" y="270.0" class="cap" text-anchor="middle">decoder input</text><path d="M230 172 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="166" class="cap" text-anchor="middle">WQ</text><path d="M230 252 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="246" class="cap" text-anchor="middle">WK</text><path d="M230 332 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="326" class="cap" text-anchor="middle">WV</text><text x="600" y="112" class="ttl">weights: row = query, column = key</text><text x="643.0" y="140" class="cap" text-anchor="middle">&lt;START&gt;</text><text x="735.0" y="140" class="cap" text-anchor="middle">De</text><text x="827.0" y="140" class="cap" text-anchor="middle">nada</text><text x="586" y="181" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="600" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.88" stroke="#E4E1D7"/><text x="643.0" y="182" class="num" text-anchor="middle" style="fill:#fff">100.0%</text><rect x="692" y="150" width="86" height="52" rx="4" class="chip-sp"/><text x="735.0" y="182" class="lbl" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="784" y="150" width="86" height="52" rx="4" class="chip-sp"/><text x="827.0" y="182" class="lbl" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="596" y="204" width="278" height="60" rx="6" class="band-y"/><text x="586" y="239" class="lbl" text-anchor="end">De</text><rect x="600" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.39" stroke="#E4E1D7"/><text x="643.0" y="240" class="num" text-anchor="middle" style="fill:#111">38.3%</text><rect x="692" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.57" stroke="#E4E1D7"/><text x="735.0" y="240" class="num" text-anchor="middle" style="fill:#fff">61.7%</text><rect x="784" y="208" width="86" height="52" rx="4" class="chip-sp"/><text x="827.0" y="240" class="lbl" style="fill:#C30B0A" text-anchor="middle">×</text><text x="586" y="297" class="lbl" text-anchor="end">nada</text><rect x="600" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.35" stroke="#E4E1D7"/><text x="643.0" y="298" class="num" text-anchor="middle" style="fill:#111">33.9%</text><rect x="692" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.38" stroke="#E4E1D7"/><text x="735.0" y="298" class="num" text-anchor="middle" style="fill:#111">37.7%</text><rect x="784" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="827.0" y="298" class="num" text-anchor="middle" style="fill:#111">28.5%</text><text x="40" y="410" class="lbl">“De”: 0.860 and 1.338 → 38.3% and 61.7%; future = −∞ → 0</text></g>
  <g data-key="cross" data-only="1"><rect x="300" y="150" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="156.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="Q"></div></foreignObject><rect x="300" y="230" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="236.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K"></div></foreignObject><rect x="300" y="310" width="90" height="44" rx="8" class="br"/><foreignObject x="324.5" y="316.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="V"></div></foreignObject><rect x="40" y="140" width="190" height="54" rx="8" class="by"/><foreignObject x="114.5" y="143.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="U"></div></foreignObject><text x="135" y="185.0" class="cap" text-anchor="middle">decoder state</text><path d="M230 172 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="166" class="cap" text-anchor="middle">WQ</text><rect x="40" y="222" width="190" height="132" rx="8" class="bx"/><foreignObject x="107" y="264.1" width="56" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="H^N"></div></foreignObject><text x="135" y="306.0" class="cap" text-anchor="middle">encoder memory</text><path d="M230 252 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="246" class="cap" text-anchor="middle">WK</text><path d="M230 332 H296" class="edge" marker-end="url(#at-arw)"/><text x="263" y="326" class="cap" text-anchor="middle">WV</text><text x="600" y="112" class="ttl">weights: row = query, column = key</text><text x="643.0" y="140" class="cap" text-anchor="middle">You</text><text x="735.0" y="140" class="cap" text-anchor="middle">are</text><text x="827.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="586" y="181" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="600" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="643.0" y="182" class="num" text-anchor="middle" style="fill:#111">29.3%</text><rect x="692" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.42" stroke="#E4E1D7"/><text x="735.0" y="182" class="num" text-anchor="middle" style="fill:#111">42.5%</text><rect x="784" y="150" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="827.0" y="182" class="num" text-anchor="middle" style="fill:#111">28.2%</text><rect x="596" y="204" width="278" height="60" rx="6" class="band-y"/><text x="586" y="239" class="lbl" text-anchor="end">De</text><rect x="600" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.29" stroke="#E4E1D7"/><text x="643.0" y="240" class="num" text-anchor="middle" style="fill:#111">26.8%</text><rect x="692" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="735.0" y="240" class="num" text-anchor="middle" style="fill:#111">29.6%</text><rect x="784" y="208" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.43" stroke="#E4E1D7"/><text x="827.0" y="240" class="num" text-anchor="middle" style="fill:#111">43.6%</text><text x="586" y="297" class="lbl" text-anchor="end">nada</text><rect x="600" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.32" stroke="#E4E1D7"/><text x="643.0" y="298" class="num" text-anchor="middle" style="fill:#111">30.3%</text><rect x="692" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.36" stroke="#E4E1D7"/><text x="735.0" y="298" class="num" text-anchor="middle" style="fill:#111">34.5%</text><rect x="784" y="266" width="86" height="52" rx="4" fill="#C30B0A" fill-opacity="0.36" stroke="#E4E1D7"/><text x="827.0" y="298" class="num" text-anchor="middle" style="fill:#111">35.2%</text><text x="40" y="410" class="lbl">rows: translation, columns: source; matrix T × L</text></g>
  <g data-key="tbl" data-only="1"><text x="60" y="130" class="ttl">Block</text><text x="340" y="130" class="ttl">Q from</text><text x="560" y="130" class="ttl">K and V from</text><text x="760" y="130" class="ttl">hidden</text><line x1="60" x2="920" y1="160" y2="160" stroke="#E4E1D7"/><text x="60" y="194" class="lbl-b">Encoder self-attention</text><text x="340" y="194" class="lbl">encoder input</text><text x="560" y="194" class="lbl">same input</text><text x="760" y="194" class="lbl">PAD only</text><line x1="60" x2="920" y1="224" y2="224" stroke="#E4E1D7"/><text x="60" y="258" class="lbl-b">Masked self-attention</text><text x="340" y="258" class="lbl">decoder input</text><text x="560" y="258" class="lbl">same input</text><text x="760" y="258" class="lbl">PAD and future</text><line x1="60" x2="920" y1="288" y2="288" stroke="#E4E1D7"/><text x="60" y="322" class="lbl-b">Cross-attention</text><text x="340" y="322" class="lbl">decoder (U)</text><foreignObject x="560" y="300.1" width="114" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject><text x="760" y="322" class="lbl">source PAD</text><rect x="328" y="298" width="340" height="36" rx="6" fill="none" stroke="#C29E08" stroke-width="2"/><text x="60" y="400" class="cap">the computation is the same; only the sources of Q, K, V and the mask change</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Attention is used in three places</h4>
      <p>Three blocks are highlighted: the encoder’s self-attention, the decoder’s masked self-attention, and cross-attention, which receives the encoder memory. The formula is the same for all, the inputs differ.</p>
    </div>
    <div class="step-panel" data-on="fx enc" data-focus="enc">
      <div class="step-kicker">Step 2 · encoder self-attention</div>
      <h4>Q, K and V from one sequence</h4>
      <p>The encoder input goes through three different projections. Each query sees all positions of the sentence; the weights in a row sum to 100%.</p>
    </div>
    <div class="step-panel" data-on="fx dec" data-focus="dec">
      <div class="step-kicker">Step 3 · masked self-attention</div>
      <h4>The future is hidden from the decoder</h4>
      <p>Q, K, V again come from one sequence, the decoder input. The causal mask sets −∞ for future keys before softmax: each position can see itself and the previous ones.</p>
    </div>
    <div class="step-panel" data-on="fx cross" data-focus="cross">
      <div class="step-kicker">Step 4 · cross-attention</div>
      <h4>The translation consults the source</h4>
      <p>The queries come from the decoder, the keys and values from the encoder memory <span class="math-inline" data-tex="H^N"></span>. The weight matrix is rectangular: rows are translation positions, columns are source positions.</p>
    </div>
    <div class="step-panel" data-on="tbl" data-focus="tbl">
      <div class="step-kicker">Step 5 · summary</div>
      <h4>Three questions for any attention block</h4>
      <p>Where did Q come from, where did K and V come from, and which keys is the query allowed to see? The answers fully distinguish the three blocks.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> an attention block is fully defined by three questions: where Q came from, where K and V came from, and which keys the current query is allowed to see.</div>

<hr>

<h2 id="multihead">Chapter 7. Multi-Head Attention: several views at once</h2>

<p>Instead of one projection, attention uses several heads. Each head gets its own Q, K and V and computes its weights and result independently; then the results are joined and projected back to <code>d_model</code>.</p>

<p>The reason lies in how softmax works. One head outputs <em>one</em> distribution of weights per row, so it has to choose which connection is the main one. But a word in a sentence usually has several connections at once: with its modifier, with the verb, with the end of the sentence. To keep them from competing for the same weight, attention is computed several times in parallel.</p>

<div class="math-display" data-tex="\mathrm{head}_i = \mathrm{Attention}(XW_i^Q,\; XW_i^K,\; XW_i^V), \qquad \mathrm{MHA}(X) = \mathrm{Concat}(\mathrm{head}_1,\ldots,\mathrm{head}_h)\,W^O"></div>

<p>Heads do not add computation, they divide what is there. The width of one head is <code>d_k = d_model / h</code>, and after concatenation the width returns exactly to <code>d_model</code>. Eight heads of 64 coordinates and one head of 512 cost about the same; the difference is that the first option gives eight independent attention distributions instead of one.</p>

<table class="shape-table">
  <tr><th>Step</th><th>Shape</th><th>In the example (d_model = 8, h = 2)</th></tr>
  <tr><td>block input</td><td><code>[L, d_model]</code></td><td><code>[4, 8]</code></td></tr>
  <tr><td>Q, K, V of one head</td><td><code>[L, d_k]</code></td><td><code>[4, 4]</code></td></tr>
  <tr><td>attention weights of one head</td><td><code>[L, L]</code></td><td><code>[4, 4]</code></td></tr>
  <tr><td>output of one head</td><td><code>[L, d_k]</code></td><td><code>[4, 4]</code></td></tr>
  <tr><td>after Concat</td><td><code>[L, h · d_k]</code></td><td><code>[4, 8]</code></td></tr>
  <tr><td>after <code>W<sup>O</sup></code></td><td><code>[L, d_model]</code></td><td><code>[4, 8]</code></td></tr>
</table>

<div class="worked-example">
  <div class="worked-label">Numerical example · dividing the width between heads</div>
  <div class="worked-grid">
    <div class="worked-cell">
      <span>Split</span>
      <div class="math-display worked-math" data-tex="d_k = \frac{d_{model}}{h} = \frac{8}{2} = 4"></div>
    </div>
    <div class="worked-cell worked-result">
      <span>Join back</span>
      <div class="math-display worked-math" data-tex="2 \times 4 = 8 = d_{model}"></div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> no head sees the whole projection, each works with its own four coordinates. The parts are joined by the final projection <code>W<sup>O</sup></code>: it mixes the concatenated pieces, so the next block again receives one coherent vector of width <code>d_model</code> instead of two glued fragments.</p>
</div>

<div class="callout-yellow"><strong>Be careful with interpretation:</strong> it is tempting to say “this head handles syntax and that one coreference”. Trained models do sometimes have heads with understandable behavior, but no mechanism guarantees it: the roles emerge on their own, many heads duplicate each other, and some can be removed with almost no loss of quality. Multi-head makes different views <em>possible</em> but does not assign them to heads.</div>

<p>Let’s go step by step: the design of the block, projections, scores, the mask, mixing the values and assembling the result.</p>

<div class="stage" id="stageMh" tabindex="0">
  <div class="stage-figure">
<svg id="mh" viewBox="0 0 960 560" role="img" aria-label="Multi-Head Attention: the transformer diagram, then the design of the block and the computation of heads">
  <style>
    #mh { font-family: Helvetica, Arial, sans-serif; }
    #mh text { fill: #111111; }
    #mh .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #mh .offt { fill: #A29C92; font-size: 14px; }
    #mh .offs { fill: #A29C92; font-size: 12px; }
    #mh .is-focus .offt, #mh .is-focus .offs { font-weight: 400; }
    #mh .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #mh .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #mh .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #mh .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #mh .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #mh .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #mh .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #mh .lbl { font-size: 15px; }
    #mh .lbl-b { font-size: 15px; font-weight: 700; }
    #mh .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #mh .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #mh .cap { font-size: 13px; fill: #5E5850; }
    #mh .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #mh .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #mh .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #mh .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #mh .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #mh .band-y { fill: #FFF3C4; }
    #mh .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="mh-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="mh-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="mh-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="mh-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#mh-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#mh-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="blk" data-only="1"><rect x="180" y="30" width="600" height="500" rx="40" fill="#FFF8F8" stroke="#C30B0A" stroke-width="1.4"/><text x="216" y="64" class="ttl" style="fill:#a30908">MULTI-HEAD ATTENTION · h = 2</text><rect x="230" y="470" width="100" height="36" rx="6" class="chip"/><text x="280" y="493" class="lbl" text-anchor="middle">Query</text><path d="M280 470 V432" class="edge" marker-end="url(#mh-arw)"/><rect x="245" y="380" width="90" height="38" rx="6" class="by"/><rect x="235" y="390" width="90" height="38" rx="6" class="by"/><text x="280" y="414" class="lbl-b" text-anchor="middle">WQ</text><path d="M280 380 L420 322" class="edge" marker-end="url(#mh-arw)"/><rect x="430" y="470" width="100" height="36" rx="6" class="chip"/><text x="480" y="493" class="lbl" text-anchor="middle">Key</text><path d="M480 470 V432" class="edge" marker-end="url(#mh-arw)"/><rect x="445" y="380" width="90" height="38" rx="6" class="by"/><rect x="435" y="390" width="90" height="38" rx="6" class="by"/><text x="480" y="414" class="lbl-b" text-anchor="middle">WK</text><path d="M480 380 L480 322" class="edge" marker-end="url(#mh-arw)"/><rect x="630" y="470" width="100" height="36" rx="6" class="chip"/><text x="680" y="493" class="lbl" text-anchor="middle">Value</text><path d="M680 470 V432" class="edge" marker-end="url(#mh-arw)"/><rect x="645" y="380" width="90" height="38" rx="6" class="by"/><rect x="635" y="390" width="90" height="38" rx="6" class="by"/><text x="680" y="414" class="lbl-b" text-anchor="middle">WV</text><path d="M680 380 L540 322" class="edge" marker-end="url(#mh-arw)"/><rect x="344" y="236" width="300" height="70" rx="10" class="br"/><rect x="330" y="250" width="300" height="70" rx="10" class="br"/><text x="480" y="280" class="lbl-b" text-anchor="middle">Scaled Dot-Product Attention</text><foreignObject x="348" y="282.82" width="264" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="QK^\top/\sqrt{d_k}"></span> → mask → softmax → <span data-tex="\cdot V"></span></span></div></foreignObject><text x="660" y="250" class="cap">× h heads,</text><text x="660" y="268" class="cap">each its own W</text><path d="M480 236 V202" class="edge" marker-end="url(#mh-arw)"/><rect x="380" y="160" width="200" height="40" rx="8" class="bx"/><text x="480" y="186" class="lbl-b" text-anchor="middle">Concat</text><path d="M480 160 V132" class="edge" marker-end="url(#mh-arw)"/><rect x="380" y="90" width="200" height="40" rx="8" class="bg"/><foreignObject x="423" y="94.1" width="114" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700"><span>Linear <span data-tex="W^O"></span></span></div></foreignObject><path d="M480 90 V40" class="edge" marker-end="url(#mh-arw)"/></g>
  <g data-key="proj" data-only="1"><foreignObject x="300" y="69.46" width="223" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>X · [4, 8] · <span data-tex="d_{model} = 8"></span></span></div></foreignObject><text x="288" y="140.0" class="cap" text-anchor="end">You</text><rect x="300" y="120" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="140.0" class="num" text-anchor="middle">0.20</text><rect x="350" y="120" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="140.0" class="num" text-anchor="middle">0.70</text><rect x="400" y="120" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="140.0" class="num" text-anchor="middle">0.40</text><rect x="450" y="120" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="140.0" class="num" text-anchor="middle">1.10</text><rect x="500" y="120" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="140.0" class="num" text-anchor="middle">0.20</text><rect x="550" y="120" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="140.0" class="num" text-anchor="middle">0.90</text><rect x="600" y="120" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="140.0" class="num" text-anchor="middle">0.30</text><rect x="650" y="120" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="140.0" class="num" text-anchor="middle">1.20</text><rect x="296" y="150" width="404" height="38" rx="6" class="band-y"/><text x="288" y="174.0" class="cap" text-anchor="end">are</text><rect x="300" y="154" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="174.0" class="num" text-anchor="middle">1.24</text><rect x="350" y="154" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="174.0" class="num" text-anchor="middle">0.64</text><rect x="400" y="154" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="174.0" class="num" text-anchor="middle">−0.10</text><rect x="450" y="154" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="174.0" class="num" text-anchor="middle">1.30</text><rect x="500" y="154" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="174.0" class="num" text-anchor="middle">0.21</text><rect x="550" y="154" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="174.0" class="num" text-anchor="middle">1.10</text><rect x="600" y="154" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="174.0" class="num" text-anchor="middle">−0.20</text><rect x="650" y="154" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="174.0" class="num" text-anchor="middle">1.30</text><text x="288" y="208.0" class="cap" text-anchor="end">welcome</text><rect x="300" y="188" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="208.0" class="num" text-anchor="middle">0.81</text><rect x="350" y="188" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="208.0" class="num" text-anchor="middle">−0.12</text><rect x="400" y="188" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="208.0" class="num" text-anchor="middle">0.50</text><rect x="450" y="188" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="208.0" class="num" text-anchor="middle">1.18</text><rect x="500" y="188" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="208.0" class="num" text-anchor="middle">−0.18</text><rect x="550" y="188" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="208.0" class="num" text-anchor="middle">1.40</text><rect x="600" y="188" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="208.0" class="num" text-anchor="middle">0.10</text><rect x="650" y="188" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="208.0" class="num" text-anchor="middle">0.90</text><text x="288" y="242.0" class="cap" text-anchor="end">PAD</text><rect x="300" y="222" width="46" height="30" rx="4" class="cell" /><text x="323.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="350" y="222" width="46" height="30" rx="4" class="cell" /><text x="373.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="400" y="222" width="46" height="30" rx="4" class="cell" /><text x="423.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="450" y="222" width="46" height="30" rx="4" class="cell" /><text x="473.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="500" y="222" width="46" height="30" rx="4" class="cell" /><text x="523.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="550" y="222" width="46" height="30" rx="4" class="cell" /><text x="573.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="600" y="222" width="46" height="30" rx="4" class="cell" /><text x="623.0" y="242.0" class="num" text-anchor="middle">0.00</text><rect x="650" y="222" width="46" height="30" rx="4" class="cell" /><text x="673.0" y="242.0" class="num" text-anchor="middle">0.00</text><path d="M440 262 L205 340" class="edge-y" marker-end="url(#mh-arwy)"/><foreignObject x="185" y="290.82" width="63" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W^Q_1"></div></foreignObject><foreignObject x="110" y="319.46" width="122" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="Q_1"></span> · [4, 4]</span></div></foreignObject><text x="98" y="390.0" class="cap" text-anchor="end">You</text><rect x="110" y="370" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="390.0" class="num" text-anchor="middle">−0.28</text><rect x="160" y="370" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="390.0" class="num" text-anchor="middle">−0.17</text><rect x="210" y="370" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="390.0" class="num" text-anchor="middle">−0.10</text><rect x="260" y="370" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="390.0" class="num" text-anchor="middle">0.49</text><rect x="106" y="400" width="204" height="38" rx="6" class="band-y"/><text x="98" y="424.0" class="cap" text-anchor="end">are</text><rect x="110" y="404" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="424.0" class="num" text-anchor="middle">0.45</text><rect x="160" y="404" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="424.0" class="num" text-anchor="middle">−0.06</text><rect x="210" y="404" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="424.0" class="num" text-anchor="middle">−0.44</text><rect x="260" y="404" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="424.0" class="num" text-anchor="middle">0.21</text><text x="98" y="458.0" class="cap" text-anchor="end">welcome</text><rect x="110" y="438" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="458.0" class="num" text-anchor="middle">0.32</text><rect x="160" y="438" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="458.0" class="num" text-anchor="middle">−0.19</text><rect x="210" y="438" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="458.0" class="num" text-anchor="middle">−0.03</text><rect x="260" y="438" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="458.0" class="num" text-anchor="middle">0.28</text><text x="98" y="492.0" class="cap" text-anchor="end">PAD</text><rect x="110" y="472" width="46" height="30" rx="4" class="cell" /><text x="133.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="160" y="472" width="46" height="30" rx="4" class="cell" /><text x="183.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="210" y="472" width="46" height="30" rx="4" class="cell" /><text x="233.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="260" y="472" width="46" height="30" rx="4" class="cell" /><text x="283.0" y="492.0" class="num" text-anchor="middle">0.00</text><path d="M500 262 L505 340" class="edge-y" marker-end="url(#mh-arwy)"/><foreignObject x="505" y="290.82" width="63" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W^K_1"></div></foreignObject><foreignObject x="410" y="319.46" width="122" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="K_1"></span> · [4, 4]</span></div></foreignObject><rect x="410" y="370" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="390.0" class="num" text-anchor="middle">−0.24</text><rect x="460" y="370" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="390.0" class="num" text-anchor="middle">0.26</text><rect x="510" y="370" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="390.0" class="num" text-anchor="middle">0.46</text><rect x="560" y="370" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="390.0" class="num" text-anchor="middle">0.84</text><rect x="410" y="404" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="424.0" class="num" text-anchor="middle">0.06</text><rect x="460" y="404" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="424.0" class="num" text-anchor="middle">−0.09</text><rect x="510" y="404" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="424.0" class="num" text-anchor="middle">−0.08</text><rect x="560" y="404" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="424.0" class="num" text-anchor="middle">0.74</text><rect x="410" y="438" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="458.0" class="num" text-anchor="middle">0.09</text><rect x="460" y="438" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="458.0" class="num" text-anchor="middle">−0.23</text><rect x="510" y="438" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="458.0" class="num" text-anchor="middle">0.14</text><rect x="560" y="438" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="458.0" class="num" text-anchor="middle">0.55</text><rect x="410" y="472" width="46" height="30" rx="4" class="cell" /><text x="433.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="460" y="472" width="46" height="30" rx="4" class="cell" /><text x="483.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="510" y="472" width="46" height="30" rx="4" class="cell" /><text x="533.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="560" y="472" width="46" height="30" rx="4" class="cell" /><text x="583.0" y="492.0" class="num" text-anchor="middle">0.00</text><path d="M560 262 L805 340" class="edge-y" marker-end="url(#mh-arwy)"/><foreignObject x="825" y="290.82" width="63" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W^V_1"></div></foreignObject><foreignObject x="710" y="319.46" width="122" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="V_1"></span> · [4, 4]</span></div></foreignObject><rect x="710" y="370" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="390.0" class="num" text-anchor="middle">0.35</text><rect x="760" y="370" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="390.0" class="num" text-anchor="middle">0.70</text><rect x="810" y="370" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="390.0" class="num" text-anchor="middle">0.48</text><rect x="860" y="370" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="390.0" class="num" text-anchor="middle">0.43</text><rect x="710" y="404" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="424.0" class="num" text-anchor="middle">0.37</text><rect x="760" y="404" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="424.0" class="num" text-anchor="middle">0.46</text><rect x="810" y="404" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="424.0" class="num" text-anchor="middle">0.36</text><rect x="860" y="404" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="424.0" class="num" text-anchor="middle">0.81</text><rect x="710" y="438" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="458.0" class="num" text-anchor="middle">0.23</text><rect x="760" y="438" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="458.0" class="num" text-anchor="middle">0.06</text><rect x="810" y="438" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="458.0" class="num" text-anchor="middle">0.39</text><rect x="860" y="438" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="458.0" class="num" text-anchor="middle">0.63</text><rect x="710" y="472" width="46" height="30" rx="4" class="cell" /><text x="733.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="760" y="472" width="46" height="30" rx="4" class="cell" /><text x="783.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="810" y="472" width="46" height="30" rx="4" class="cell" /><text x="833.0" y="492.0" class="num" text-anchor="middle">0.00</text><rect x="860" y="472" width="46" height="30" rx="4" class="cell" /><text x="883.0" y="492.0" class="num" text-anchor="middle">0.00</text><foreignObject x="110" y="525.82" width="596" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>head 1 projects 8 coordinates to <span data-tex="d_k = 4"></span>; head 2 has its own <span data-tex="W"></span> and its own <span data-tex="Q_2, K_2, V_2"></span></span></div></foreignObject></g>
  <g data-key="score" data-only="1"><foreignObject x="170" y="109.46" width="206" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="S = Q_1K_1^\top/\sqrt4"></span> · [4, 4]</span></div></foreignObject><text x="202.0" y="152" class="cap" text-anchor="middle">You</text><text x="272.0" y="152" class="cap" text-anchor="middle">are</text><text x="342.0" y="152" class="cap" text-anchor="middle">welcome</text><text x="412.0" y="152" class="cap" text-anchor="middle">PAD</text><text x="158" y="185.0" class="lbl" text-anchor="end">You</text><rect x="170" y="160" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="185.0" class="num" text-anchor="middle">0.20</text><rect x="240" y="160" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="185.0" class="num" text-anchor="middle">0.19</text><rect x="310" y="160" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="185.0" class="num" text-anchor="middle">0.14</text><rect x="380" y="160" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="185.0" class="num" text-anchor="middle">0.00</text><rect x="166" y="202" width="282" height="48" rx="6" class="band-y"/><text x="158" y="231.0" class="lbl" text-anchor="end">are</text><rect x="170" y="206" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="231.0" class="num" text-anchor="middle">−0.07</text><rect x="240" y="206" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="231.0" class="num" text-anchor="middle">0.11</text><rect x="310" y="206" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="231.0" class="num" text-anchor="middle">0.06</text><rect x="380" y="206" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="231.0" class="num" text-anchor="middle">0.00</text><text x="158" y="277.0" class="lbl" text-anchor="end">welcome</text><rect x="170" y="252" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="277.0" class="num" text-anchor="middle">0.05</text><rect x="240" y="252" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="277.0" class="num" text-anchor="middle">0.12</text><rect x="310" y="252" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="277.0" class="num" text-anchor="middle">0.11</text><rect x="380" y="252" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="277.0" class="num" text-anchor="middle">0.00</text><text x="158" y="323.0" class="lbl" text-anchor="end">PAD</text><rect x="170" y="298" width="64" height="40" rx="4" class="cell" /><text x="202.0" y="323.0" class="num" text-anchor="middle">0.00</text><rect x="240" y="298" width="64" height="40" rx="4" class="cell" /><text x="272.0" y="323.0" class="num" text-anchor="middle">0.00</text><rect x="310" y="298" width="64" height="40" rx="4" class="cell" /><text x="342.0" y="323.0" class="num" text-anchor="middle">0.00</text><rect x="380" y="298" width="64" height="40" rx="4" class="cell" /><text x="412.0" y="323.0" class="num" text-anchor="middle">0.00</text><text x="170" y="380" class="cap">row = query, column = key</text></g>
  <g data-key="mask" data-only="1"><rect x="380" y="160" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="185" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="380" y="206" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="231" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="380" y="252" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="277" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="380" y="298" width="64" height="40" rx="4" fill="#FDECEC" stroke="#C30B0A"/><text x="412" y="323" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><path d="M470 240 H560" class="edge" marker-end="url(#mh-arw)"/><text x="515" y="228" class="cap" text-anchor="middle">softmax</text><foreignObject x="620" y="109.46" width="107" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="A_1"></span> · weights</span></div></foreignObject><text x="652.0" y="152" class="cap" text-anchor="middle">You</text><text x="722.0" y="152" class="cap" text-anchor="middle">are</text><text x="792.0" y="152" class="cap" text-anchor="middle">welcome</text><text x="862.0" y="152" class="cap" text-anchor="middle">PAD</text><text x="608" y="185.0" class="lbl" text-anchor="end">You</text><rect x="620" y="160" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="185.0" class="num" text-anchor="middle">34.1%</text><rect x="690" y="160" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="185.0" class="num" text-anchor="middle">33.8%</text><rect x="760" y="160" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="185.0" class="num" text-anchor="middle">32.1%</text><rect x="830" y="160" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="185.0" class="num" text-anchor="middle">0</text><rect x="616" y="202" width="282" height="48" rx="6" class="band-g"/><text x="608" y="231.0" class="lbl" text-anchor="end">are</text><rect x="620" y="206" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="231.0" class="num" text-anchor="middle">29.9%</text><rect x="690" y="206" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="231.0" class="num" text-anchor="middle">36.0%</text><rect x="760" y="206" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="231.0" class="num" text-anchor="middle">34.1%</text><rect x="830" y="206" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="231.0" class="num" text-anchor="middle">0</text><text x="608" y="277.0" class="lbl" text-anchor="end">welcome</text><rect x="620" y="252" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="277.0" class="num" text-anchor="middle">31.8%</text><rect x="690" y="252" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="277.0" class="num" text-anchor="middle">34.3%</text><rect x="760" y="252" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="277.0" class="num" text-anchor="middle">33.9%</text><rect x="830" y="252" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="277.0" class="num" text-anchor="middle">0</text><text x="608" y="323.0" class="lbl" text-anchor="end">PAD</text><rect x="620" y="298" width="64" height="40" rx="4" class="cell" /><text x="652.0" y="323.0" class="num" text-anchor="middle">33.3%</text><rect x="690" y="298" width="64" height="40" rx="4" class="cell" /><text x="722.0" y="323.0" class="num" text-anchor="middle">33.3%</text><rect x="760" y="298" width="64" height="40" rx="4" class="cell" /><text x="792.0" y="323.0" class="num" text-anchor="middle">33.3%</text><rect x="830" y="298" width="64" height="40" rx="4" class="cell" style="fill:#F4F3EF"/><text x="862.0" y="323.0" class="num" text-anchor="middle">0</text><text x="170" y="400" class="cap" style="fill:#a30908">PAD is hidden as a key: −∞ before softmax, weight exactly 0 in every row</text></g>
  <g data-key="mix" data-only="1"><foreignObject x="260" y="89.46" width="215" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="V_1"></span> and weights of query “are”</span></div></foreignObject><text x="292.0" y="132" class="cap" text-anchor="middle">v1</text><text x="362.0" y="132" class="cap" text-anchor="middle">v2</text><text x="432.0" y="132" class="cap" text-anchor="middle">v3</text><text x="502.0" y="132" class="cap" text-anchor="middle">v4</text><text x="248" y="165.0" class="lbl" text-anchor="end">You · 29.9%</text><rect x="260" y="140" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="165.0" class="num" text-anchor="middle">0.35</text><rect x="330" y="140" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="165.0" class="num" text-anchor="middle">0.70</text><rect x="400" y="140" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="165.0" class="num" text-anchor="middle">0.48</text><rect x="470" y="140" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="165.0" class="num" text-anchor="middle">0.43</text><text x="248" y="211.0" class="lbl" text-anchor="end">are · 36.0%</text><rect x="260" y="186" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="211.0" class="num" text-anchor="middle">0.37</text><rect x="330" y="186" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="211.0" class="num" text-anchor="middle">0.46</text><rect x="400" y="186" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="211.0" class="num" text-anchor="middle">0.36</text><rect x="470" y="186" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="211.0" class="num" text-anchor="middle">0.81</text><text x="248" y="257.0" class="lbl" text-anchor="end">welcome · 34.1%</text><rect x="260" y="232" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="257.0" class="num" text-anchor="middle">0.23</text><rect x="330" y="232" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="257.0" class="num" text-anchor="middle">0.06</text><rect x="400" y="232" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="257.0" class="num" text-anchor="middle">0.39</text><rect x="470" y="232" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="257.0" class="num" text-anchor="middle">0.63</text><text x="248" y="303.0" class="lbl" text-anchor="end">PAD · 0%</text><rect x="260" y="278" width="64" height="40" rx="4" class="cell" /><text x="292.0" y="303.0" class="num" text-anchor="middle">0.00</text><rect x="330" y="278" width="64" height="40" rx="4" class="cell" /><text x="362.0" y="303.0" class="num" text-anchor="middle">0.00</text><rect x="400" y="278" width="64" height="40" rx="4" class="cell" /><text x="432.0" y="303.0" class="num" text-anchor="middle">0.00</text><rect x="470" y="278" width="64" height="40" rx="4" class="cell" /><text x="502.0" y="303.0" class="num" text-anchor="middle">0.00</text><path d="M560 240 H620" class="edge" marker-end="url(#mh-arw)"/><foreignObject x="549" y="208.82" width="82" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\textstyle\sum \alpha\, V"></div></foreignObject><text x="626" y="172" class="lbl" text-anchor="end"></text><rect x="640" y="150" width="64" height="34" rx="4" class="bg"/><text x="672.0" y="172" class="num" text-anchor="middle">0.32</text><rect x="710" y="150" width="64" height="34" rx="4" class="bg"/><text x="742.0" y="172" class="num" text-anchor="middle">0.39</text><rect x="780" y="150" width="64" height="34" rx="4" class="bg"/><text x="812.0" y="172" class="num" text-anchor="middle">0.41</text><rect x="850" y="150" width="64" height="34" rx="4" class="bg"/><text x="882.0" y="172" class="num" text-anchor="middle">0.63</text><foreignObject x="640" y="119.46" width="138" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="z_1"></span> · head 1</span></div></foreignObject><text x="626" y="312" class="lbl" text-anchor="end"></text><rect x="640" y="290" width="64" height="34" rx="4" class="by"/><text x="672.0" y="312" class="num" text-anchor="middle">0.49</text><rect x="710" y="290" width="64" height="34" rx="4" class="by"/><text x="742.0" y="312" class="num" text-anchor="middle">0.46</text><rect x="780" y="290" width="64" height="34" rx="4" class="by"/><text x="812.0" y="312" class="num" text-anchor="middle">0.33</text><rect x="850" y="290" width="64" height="34" rx="4" class="by"/><text x="882.0" y="312" class="num" text-anchor="middle">0.45</text><foreignObject x="640" y="259.46" width="199" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="z_2"></span> · head 2, its own <span data-tex="W"></span></span></div></foreignObject><foreignObject x="260" y="380.82" width="411" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>the head output is a weighted sum of rows of <span data-tex="V"></span>, length <span data-tex="d_k = 4"></span></span></div></foreignObject></g>
  <g data-key="cat" data-only="1"><foreignObject x="120" y="99.46" width="175" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span><span data-tex="\mathrm{Concat}(z_1, z_2)"></span> · 8</span></div></foreignObject><rect x="120" y="130" width="82" height="36" rx="4" class="bg"/><text x="161" y="153" class="num" text-anchor="middle">0.32</text><rect x="208" y="130" width="82" height="36" rx="4" class="bg"/><text x="249" y="153" class="num" text-anchor="middle">0.39</text><rect x="296" y="130" width="82" height="36" rx="4" class="bg"/><text x="337" y="153" class="num" text-anchor="middle">0.41</text><rect x="384" y="130" width="82" height="36" rx="4" class="bg"/><text x="425" y="153" class="num" text-anchor="middle">0.63</text><rect x="472" y="130" width="82" height="36" rx="4" class="by"/><text x="513" y="153" class="num" text-anchor="middle">0.49</text><rect x="560" y="130" width="82" height="36" rx="4" class="by"/><text x="601" y="153" class="num" text-anchor="middle">0.46</text><rect x="648" y="130" width="82" height="36" rx="4" class="by"/><text x="689" y="153" class="num" text-anchor="middle">0.33</text><rect x="736" y="130" width="82" height="36" rx="4" class="by"/><text x="777" y="153" class="num" text-anchor="middle">0.45</text><path d="M470 172 V222" class="edge" marker-end="url(#mh-arw)"/><rect x="380" y="226" width="180" height="44" rx="8" class="bg"/><foreignObject x="400.5" y="232.1" width="139" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700"><span><span data-tex="W^O"></span> · [8 × 8]</span></div></foreignObject><path d="M470 274 V314" class="edge" marker-end="url(#mh-arw)"/><foreignObject x="120" y="289.46" width="292" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>MHA output for “are” · <span data-tex="d_{model} = 8"></span></span></div></foreignObject><rect x="120" y="320" width="82" height="36" rx="4" class="bx"/><text x="161" y="343" class="num" text-anchor="middle">0.25</text><rect x="208" y="320" width="82" height="36" rx="4" class="bx"/><text x="249" y="343" class="num" text-anchor="middle">0.32</text><rect x="296" y="320" width="82" height="36" rx="4" class="bx"/><text x="337" y="343" class="num" text-anchor="middle">0.31</text><rect x="384" y="320" width="82" height="36" rx="4" class="bx"/><text x="425" y="343" class="num" text-anchor="middle">0.50</text><rect x="472" y="320" width="82" height="36" rx="4" class="bx"/><text x="513" y="343" class="num" text-anchor="middle">0.42</text><rect x="560" y="320" width="82" height="36" rx="4" class="bx"/><text x="601" y="343" class="num" text-anchor="middle">0.37</text><rect x="648" y="320" width="82" height="36" rx="4" class="bx"/><text x="689" y="343" class="num" text-anchor="middle">0.27</text><rect x="736" y="320" width="82" height="36" rx="4" class="bx"/><text x="777" y="343" class="num" text-anchor="middle">0.36</text><foreignObject x="120" y="390.82" width="610" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="2 \times 4 = 8"></span>: the width is back to <span data-tex="d_{model}"></span>, <span data-tex="W^O"></span> mixes the heads’ pieces into one vector</span></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Inside every red block</h4>
      <p>All three attention blocks from the last chapter are built the same way, as Multi-Head Attention. Now we open one such block; the example is the encoder’s self-attention.</p>
    </div>
    <div class="step-panel" data-on="blk" data-focus="blk">
      <div class="step-kicker">Step 2 · design</div>
      <h4>Several heads compute attention in parallel</h4>
      <p>Each head has its own projections W<sub>Q</sub>, W<sub>K</sub>, W<sub>V</sub> and its own attention computation. The head outputs are joined (Concat) and pass through a common projection <span class="math-inline" data-tex="W^O"></span>.</p>
    </div>
    <div class="step-panel" data-on="proj" data-focus="proj">
      <div class="step-kicker">Step 3 · projections</div>
      <h4>Each head gets its own Q, K, V</h4>
      <p>The input <code>[4, 8]</code> is multiplied by the head’s matrices and gives <span class="math-inline" data-tex="Q_1"></span>, <span class="math-inline" data-tex="K_1"></span>, <span class="math-inline" data-tex="V_1"></span> of shape <code>[4, 4]</code>: the width is divided between the heads, <span class="math-inline" data-tex="d_k = 8/2 = 4"></span>.</p>
    </div>
    <div class="step-panel" data-on="score" data-focus="score">
      <div class="step-kicker">Step 4 · scores</div>
      <h4>Each Q is compared with each K</h4>
      <p><span class="math-inline" data-tex="S = QK^\top/\sqrt{d_k}"></span> is a <code>[4, 4]</code> matrix: a row per query, a column per key. Dividing by √4 keeps the scores in a reasonable range.</p>
    </div>
    <div class="step-panel" data-on="score mask" data-focus="mask">
      <div class="step-kicker">Step 5 · mask and softmax</div>
      <h4>The mask comes before softmax</h4>
      <p>−∞ is added to forbidden pairs, and softmax gives them exactly 0. In the encoder the key PAD is hidden; in the decoder, future positions would be hidden too.</p>
    </div>
    <div class="step-panel" data-on="mix" data-focus="mix">
      <div class="step-kicker">Step 6 · mixing</div>
      <h4>The weights gather the values V</h4>
      <p>For “are” the weights multiply the rows of <span class="math-inline" data-tex="V_1"></span>, and the sum gives <span class="math-inline" data-tex="z_1"></span>, the head output. Head 2 does the same with its own projections and gets a different <span class="math-inline" data-tex="z_2"></span>.</p>
    </div>
    <div class="step-panel" data-on="cat" data-focus="cat">
      <div class="step-kicker">Step 7 · assembly</div>
      <h4>Concat and <span class="math-inline" data-tex="W^O"></span> restore the width <span class="math-inline" data-tex="d_{model}"></span></h4>
      <p>Two pieces of 4 are joined into 8, and <span class="math-inline" data-tex="W^O"></span> mixes them into one coherent vector. The next block receives the same width as at the input.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> Multi-Head Attention does not change the principle of attention. What changes is the number of parallel representations through which the model looks for different types of connections, while the width of the stream stays the same.</div>

<hr>

<h2 id="masks">Chapter 8. Attention Masks: which connections are forbidden</h2>

<p>A mask changes the allowed “query → key” pairs, not the tokens themselves. In the encoder and in cross-attention it hides padding, and in the decoder’s self-attention it also forbids looking into the future.</p>

<p>Technically a mask is a matrix of terms added to the scores right before softmax: zero for an allowed pair and minus infinity for a forbidden one. After the exponential, a forbidden weight becomes exactly zero, not approximately.</p>

<div class="math-display" data-tex="\mathrm{score}'_{jk} = \frac{q_j k_k^{\top}}{\sqrt{d_k}} + M_{jk}, \qquad M_{jk} \in \{0,\; -\infty\}"></div>

<p>There are two reasons to forbid a pair. The <strong>padding mask</strong> removes the artificial tokens used to even out lengths in a batch: <code>PAD</code> carries no content, and if it is allowed to take part in the weights, it takes some of the attention away from real words. The <strong>causal mask</strong> is used only in the decoder’s self-attention and forbids a position to look at later ones.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · row of the query “welcome”, keys [You, are, welcome, PAD]</div>
  <div class="worked-trace">
    <div class="worked-trace-title">What the mask does to the distribution</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">without the mask</div>
      <div class="math-display worked-trace-math" data-tex="(0.269,\; 0.081,\; 0.541,\; 0.109)"></div>
      <div class="worked-trace-note">almost 11% of attention goes to an empty token</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">with the mask</div>
      <div class="math-display worked-trace-math" data-tex="(0.302,\; 0.091,\; 0.607,\; 0)"></div>
      <div class="worked-trace-note">the freed weight is spread over the three remaining keys</div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> the mask did more than zero the fourth column, it changed <em>all</em> the weights of the row. Softmax normalizes by the sum, so the share of a removed option is redistributed among the rest. The practical consequence: a forgotten padding mask spoils the whole attention matrix, not just the <code>PAD</code> column.</p>
</div>

<p>The causal mask makes it possible to train the decoder in parallel. Training uses <strong>teacher forcing</strong>: the whole correct translation is fed to the decoder input, shifted right. All positions are computed in one pass, and without the ban position 2 would simply read in its input the very token it has to predict.</p>

<div class="callout-red"><strong>What breaks without the causal mask:</strong> in training the loss falls suspiciously fast and the model looks excellent, although it has learned to copy the answer from its own input instead of translating. At inference the future tokens do not exist, there is nothing to copy, and the quality collapses. The input shift and the triangular mask are needed together: the shift sets what a position predicts, and the mask guarantees that it has not seen it yet.</div>

<p>Let’s look at both masks step by step on score and weight matrices.</p>

<div class="stage" id="stageMk" tabindex="0">
  <div class="stage-figure">
<svg id="mk" viewBox="0 0 960 560" role="img" aria-label="Masks: the transformer diagram, then padding, the causal mask and teacher forcing">
  <style>
    #mk { font-family: Helvetica, Arial, sans-serif; }
    #mk text { fill: #111111; }
    #mk .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #mk .offt { fill: #A29C92; font-size: 14px; }
    #mk .offs { fill: #A29C92; font-size: 12px; }
    #mk .is-focus .offt, #mk .is-focus .offs { font-weight: 400; }
    #mk .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #mk .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #mk .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #mk .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #mk .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #mk .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #mk .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #mk .lbl { font-size: 15px; }
    #mk .lbl-b { font-size: 15px; font-weight: 700; }
    #mk .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #mk .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #mk .cap { font-size: 13px; fill: #5E5850; }
    #mk .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #mk .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #mk .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #mk .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #mk .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #mk .band-y { fill: #FFF3C4; }
    #mk .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="mk-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="mk-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="mk-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="mk-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#mk-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#mk-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#mk-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>

  </g>
  <g data-key="sc" data-only="1"><foreignObject x="150" y="95.46" width="268" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>scores <span data-tex="S = QK^\top/\sqrt{d_k}"></span> · encoder</span></div></foreignObject><text x="189.0" y="140" class="cap" text-anchor="middle">You</text><text x="273.0" y="140" class="cap" text-anchor="middle">are</text><text x="357.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="441.0" y="140" class="cap" text-anchor="middle">PAD</text><text x="138" y="178.0" class="lbl" text-anchor="end">You</text><rect x="150" y="150" width="78" height="46" rx="4" class="cell"/><text x="189.0" y="178.0" class="num" text-anchor="middle">2.10</text><rect x="234" y="150" width="78" height="46" rx="4" class="cell"/><text x="273.0" y="178.0" class="num" text-anchor="middle">0.60</text><rect x="318" y="150" width="78" height="46" rx="4" class="cell"/><text x="357.0" y="178.0" class="num" text-anchor="middle">1.20</text><rect x="402" y="150" width="78" height="46" rx="4" class="cell"/><text x="441.0" y="178.0" class="num" text-anchor="middle">0.20</text><text x="138" y="230.0" class="lbl" text-anchor="end">are</text><rect x="150" y="202" width="78" height="46" rx="4" class="cell"/><text x="189.0" y="230.0" class="num" text-anchor="middle">0.40</text><rect x="234" y="202" width="78" height="46" rx="4" class="cell"/><text x="273.0" y="230.0" class="num" text-anchor="middle">2.00</text><rect x="318" y="202" width="78" height="46" rx="4" class="cell"/><text x="357.0" y="230.0" class="num" text-anchor="middle">0.60</text><rect x="402" y="202" width="78" height="46" rx="4" class="cell"/><text x="441.0" y="230.0" class="num" text-anchor="middle">1.10</text><text x="138" y="282.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="254" width="78" height="46" rx="4" class="cell"/><text x="189.0" y="282.0" class="num" text-anchor="middle">1.40</text><rect x="234" y="254" width="78" height="46" rx="4" class="cell"/><text x="273.0" y="282.0" class="num" text-anchor="middle">0.20</text><rect x="318" y="254" width="78" height="46" rx="4" class="cell"/><text x="357.0" y="282.0" class="num" text-anchor="middle">2.10</text><rect x="402" y="254" width="78" height="46" rx="4" class="cell"/><text x="441.0" y="282.0" class="num" text-anchor="middle">0.50</text></g>
  <g data-key="m" data-only="1"><text x="590" y="116" class="ttl">mask M: 0 or −∞</text><text x="629.0" y="140" class="cap" text-anchor="middle">You</text><text x="713.0" y="140" class="cap" text-anchor="middle">are</text><text x="797.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="881.0" y="140" class="cap" text-anchor="middle">PAD</text><rect x="590" y="150" width="78" height="46" rx="4" class="cell"/><text x="629.0" y="178.0" class="num" text-anchor="middle">0</text><rect x="674" y="150" width="78" height="46" rx="4" class="cell"/><text x="713.0" y="178.0" class="num" text-anchor="middle">0</text><rect x="758" y="150" width="78" height="46" rx="4" class="cell"/><text x="797.0" y="178.0" class="num" text-anchor="middle">0</text><rect x="842" y="150" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="590" y="202" width="78" height="46" rx="4" class="cell"/><text x="629.0" y="230.0" class="num" text-anchor="middle">0</text><rect x="674" y="202" width="78" height="46" rx="4" class="cell"/><text x="713.0" y="230.0" class="num" text-anchor="middle">0</text><rect x="758" y="202" width="78" height="46" rx="4" class="cell"/><text x="797.0" y="230.0" class="num" text-anchor="middle">0</text><rect x="842" y="202" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><rect x="590" y="254" width="78" height="46" rx="4" class="cell"/><text x="629.0" y="282.0" class="num" text-anchor="middle">0</text><rect x="674" y="254" width="78" height="46" rx="4" class="cell"/><text x="713.0" y="282.0" class="num" text-anchor="middle">0</text><rect x="758" y="254" width="78" height="46" rx="4" class="cell"/><text x="797.0" y="282.0" class="num" text-anchor="middle">0</text><rect x="842" y="254" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="282.0" class="num" style="fill:#C30B0A" text-anchor="middle">−∞</text><text x="548" y="232" class="shape" text-anchor="middle">+</text><text x="150" y="360" class="cap">M is added to the scores right before softmax: the PAD column is hidden for every query</text><text x="150" y="382" class="cap">the PAD query row is not used in the result and is not shown here</text></g>
  <g data-key="wb" data-only="1"><text x="150" y="116" class="ttl">weights without the mask</text><text x="189.0" y="140" class="cap" text-anchor="middle">You</text><text x="273.0" y="140" class="cap" text-anchor="middle">are</text><text x="357.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="441.0" y="140" class="cap" text-anchor="middle">PAD</text><text x="138" y="178.0" class="lbl" text-anchor="end">You</text><rect x="150" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.51" stroke="#E4E1D7"/><text x="189.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">56.2%</text><rect x="234" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.16" stroke="#E4E1D7"/><text x="273.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">12.5%</text><rect x="318" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="357.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">22.9%</text><rect x="402" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.13" stroke="#E4E1D7"/><text x="441.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">8.4%</text><text x="138" y="230.0" class="lbl" text-anchor="end">are</text><rect x="150" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.15" stroke="#E4E1D7"/><text x="189.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">10.9%</text><rect x="234" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.49" stroke="#E4E1D7"/><text x="273.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">53.9%</text><rect x="318" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.17" stroke="#E4E1D7"/><text x="357.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">13.3%</text><rect x="402" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="441.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">21.9%</text><rect x="146" y="250" width="338" height="54" rx="6" class="band-y"/><text x="138" y="282.0" class="lbl" text-anchor="end">welcome</text><rect x="150" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.27" stroke="#E4E1D7"/><text x="189.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">26.9%</text><rect x="234" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.12" stroke="#E4E1D7"/><text x="273.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">8.1%</text><rect x="318" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.49" stroke="#E4E1D7"/><text x="357.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">54.1%</text><rect x="402" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.15" stroke="#E4E1D7"/><text x="441.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">10.9%</text></g>
  <g data-key="wa" data-only="1"><text x="590" y="116" class="ttl" style="font-size:79%">weights with the mask</text><text x="629.0" y="140" class="cap" text-anchor="middle">You</text><text x="713.0" y="140" class="cap" text-anchor="middle">are</text><text x="797.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="881.0" y="140" class="cap" text-anchor="middle">PAD</text><rect x="590" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.55" stroke="#E4E1D7"/><text x="629.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">61.4%</text><rect x="674" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.17" stroke="#E4E1D7"/><text x="713.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">13.7%</text><rect x="758" y="150" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.26" stroke="#E4E1D7"/><text x="797.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">24.9%</text><rect x="842" y="150" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="590" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.17" stroke="#E4E1D7"/><text x="629.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">13.9%</text><rect x="674" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.61" stroke="#E4E1D7"/><text x="713.0" y="230.0" class="num" text-anchor="middle" style="fill:#fff">69.0%</text><rect x="758" y="202" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.20" stroke="#E4E1D7"/><text x="797.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">17.0%</text><rect x="842" y="202" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="586" y="250" width="338" height="54" rx="6" class="band-y"/><rect x="590" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.30" stroke="#E4E1D7"/><text x="629.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">30.2%</text><rect x="674" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.13" stroke="#E4E1D7"/><text x="713.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">9.1%</text><rect x="758" y="254" width="78" height="46" rx="4" fill="#C30B0A" fill-opacity="0.55" stroke="#E4E1D7"/><text x="797.0" y="282.0" class="num" text-anchor="middle" style="fill:#fff">60.7%</text><rect x="842" y="254" width="78" height="46" rx="4" class="chip-sp"/><text x="881.0" y="282.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><path d="M516 228 H574" class="edge" marker-end="url(#mk-arw)"/><text x="150" y="360" class="lbl">welcome: 10.9% went to PAD → 0 after the mask,</text><text x="150" y="384" class="lbl">and 26.9 / 8.1 / 54.1 became 30.2 / 9.1 / 60.7: the whole row changed</text></g>
  <g data-key="cr" data-only="1"><text x="300" y="116" class="ttl">cross-attention: rows = translation, columns = source</text><text x="343.0" y="140" class="cap" text-anchor="middle">You</text><text x="435.0" y="140" class="cap" text-anchor="middle">are</text><text x="527.0" y="140" class="cap" text-anchor="middle">welcome</text><text x="619.0" y="140" class="cap" text-anchor="middle">PAD</text><text x="288" y="178.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="300" y="150" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.28" stroke="#E4E1D7"/><text x="343.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">27.5%</text><rect x="392" y="150" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.46" stroke="#E4E1D7"/><text x="435.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">50.0%</text><rect x="484" y="150" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="527.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">22.5%</text><rect x="576" y="150" width="86" height="46" rx="4" class="chip-sp"/><text x="619.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="288" y="230.0" class="lbl" text-anchor="end">De</text><rect x="300" y="202" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.43" stroke="#E4E1D7"/><text x="343.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">46.1%</text><rect x="392" y="202" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.24" stroke="#E4E1D7"/><text x="435.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">22.9%</text><rect x="484" y="202" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.31" stroke="#E4E1D7"/><text x="527.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">30.9%</text><rect x="576" y="202" width="86" height="46" rx="4" class="chip-sp"/><text x="619.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="288" y="282.0" class="lbl" text-anchor="end">nada</text><rect x="300" y="254" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.27" stroke="#E4E1D7"/><text x="343.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">26.5%</text><rect x="392" y="254" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.18" stroke="#E4E1D7"/><text x="435.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">14.5%</text><rect x="484" y="254" width="86" height="46" rx="4" fill="#C30B0A" fill-opacity="0.53" stroke="#E4E1D7"/><text x="527.0" y="282.0" class="num" text-anchor="middle" style="fill:#fff">59.0%</text><rect x="576" y="254" width="86" height="46" rx="4" class="chip-sp"/><text x="619.0" y="282.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="300" y="360" class="cap">queries from the decoder, keys from the encoder: the source PAD is hidden, there is no future here</text></g>
  <g data-key="cz" data-only="1"><text x="300" y="116" class="ttl">decoder masked self-attention</text><text x="355.0" y="140" class="cap" text-anchor="middle">&lt;START&gt;</text><text x="471.0" y="140" class="cap" text-anchor="middle">De</text><text x="587.0" y="140" class="cap" text-anchor="middle">nada</text><text x="288" y="178.0" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="300" y="150" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.86" stroke="#E4E1D7"/><text x="355.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">100.0%</text><rect x="416" y="150" width="110" height="46" rx="4" class="chip-sp"/><text x="471.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="532" y="150" width="110" height="46" rx="4" class="chip-sp"/><text x="587.0" y="178.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><rect x="296" y="198" width="350" height="54" rx="6" class="band-y"/><text x="288" y="230.0" class="lbl" text-anchor="end">De</text><rect x="300" y="202" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.19" stroke="#E4E1D7"/><text x="355.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">16.8%</text><rect x="416" y="202" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.73" stroke="#E4E1D7"/><text x="471.0" y="230.0" class="num" text-anchor="middle" style="fill:#fff">83.2%</text><rect x="532" y="202" width="110" height="46" rx="4" class="chip-sp"/><text x="587.0" y="230.0" class="num" style="fill:#C30B0A" text-anchor="middle">×</text><text x="288" y="282.0" class="lbl" text-anchor="end">nada</text><rect x="300" y="254" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.30" stroke="#E4E1D7"/><text x="355.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">30.2%</text><rect x="416" y="254" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.13" stroke="#E4E1D7"/><text x="471.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">9.1%</text><rect x="532" y="254" width="110" height="46" rx="4" fill="#C30B0A" fill-opacity="0.55" stroke="#E4E1D7"/><text x="587.0" y="282.0" class="num" text-anchor="middle" style="fill:#fff">60.7%</text><text x="300" y="360" class="cap">each next row opens exactly one new key: a lower triangle</text></g>
  <g data-key="tf" data-only="1"><text x="40" y="95" class="ttl">target</text><text x="40" y="405" class="ttl">input</text><rect x="200" y="70" width="140" height="40" rx="8" class="chip"/><text x="270" y="95" class="lbl" text-anchor="middle">De</text><rect x="420" y="70" width="140" height="40" rx="8" class="bg"/><text x="490" y="95" class="lbl" text-anchor="middle">nada</text><rect x="640" y="70" width="140" height="40" rx="8" class="chip"/><text x="710" y="95" class="lbl" text-anchor="middle">&lt;END&gt;</text><rect x="200" y="380" width="140" height="40" rx="8" class="chip"/><text x="270" y="405" class="lbl" text-anchor="middle">&lt;START&gt;</text><path d="M270 378 Q 380.0 240 490 114" fill="none" stroke="#73B222" stroke-width="2.2" marker-end="url(#mk-arw)"/><rect x="420" y="380" width="140" height="40" rx="8" class="chip"/><text x="490" y="405" class="lbl" text-anchor="middle">De</text><path d="M490 378 Q 490.0 240 490 114" fill="none" stroke="#73B222" stroke-width="2.2" marker-end="url(#mk-arw)"/><rect x="640" y="380" width="140" height="40" rx="8" class="chip"/><text x="710" y="405" class="lbl" text-anchor="middle">nada</text><path d="M710 378 Q 600.0 240 500 114" fill="none" stroke="#C30B0A" stroke-width="2" stroke-dasharray="6 5"/><text x="730" y="250" class="lbl-b" style="fill:#C30B0A">× mask</text><rect x="200" y="460" width="580" height="42" rx="8" class="br"/><text x="216" y="486" class="lbl" style="fill:#a30908">without the mask the position would read “nada” right from its input</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>The mask is used in all three attention blocks</h4>
      <p>The three attention blocks are highlighted. The mask does not change the tokens, it forbids individual “query → key” pairs. All three need the padding mask, and only the decoder’s masked self-attention needs the causal one.</p>
    </div>
    <div class="step-panel" data-on="sc m" data-focus="m">
      <div class="step-kicker">Step 2 · how a mask works</div>
      <h4>The mask is added to the scores</h4>
      <p>M is added to the score matrix: 0 for an allowed pair and −∞ for a forbidden one. After the exponential, a forbidden weight becomes exactly zero, not approximately.</p>
    </div>
    <div class="step-panel" data-on="wb wa" data-focus="wa">
      <div class="step-kicker">Step 3 · padding in the encoder</div>
      <h4>Without PAD the whole row is redistributed</h4>
      <p>Without the mask the empty token took almost 11% of the attention of “welcome”. Softmax normalizes by the sum, so the freed weight is spread over the three real keys.</p>
    </div>
    <div class="step-panel" data-on="cr" data-focus="cr">
      <div class="step-kicker">Step 4 · cross-attention</div>
      <h4>The source PAD is hidden here too</h4>
      <p>Rows are translation queries, columns are source keys. The same PAD of the source sentence is hidden; cross-attention never looks at the future of the translation.</p>
    </div>
    <div class="step-panel" data-on="cz" data-focus="cz">
      <div class="step-kicker">Step 5 · the causal mask</div>
      <h4>The decoder does not look ahead</h4>
      <p>A position can see itself and all previous ones. The triangular mask puts −∞ to the right of the diagonal, and those weights are strictly zero.</p>
    </div>
    <div class="step-panel" data-on="tf" data-focus="tf">
      <div class="step-kicker">Step 6 · teacher forcing</div>
      <h4>The shift and the mask work together</h4>
      <p>In training the whole shifted translation is fed in at once. To predict “nada”, the position can see &lt;START&gt; and “De”; the mask hides everything to the right, otherwise the model would learn to copy the answer.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> forbidden scores are excluded before softmax, so their final weight is zero. The causal mask and the shifted input together prevent the future answer from leaking.</div>

<hr>

<h2 id="decoder">Chapter 9. Decoder: how the translation is formed</h2>

<p>The decoder starts from the shifted target sequence. In each layer masked self-attention works first, then cross-attention to the encoder memory, then Feed Forward; residual connections and normalization stand between the sublayers.</p>

<p>A decoder layer differs from an encoder layer by one added sublayer. Instead of two blocks with residual connections there are three, and the middle one is the only place in the whole architecture where two sequences meet.</p>

<div class="math-display" data-tex="u = \mathrm{LN}\big(x + \mathrm{MaskedSelfAttn}(x)\big), \quad v = \mathrm{LN}\big(u + \mathrm{CrossAttn}(u,\, H^{N})\big), \quad z = \mathrm{LN}\big(v + \mathrm{FFN}(v)\big)"></div>

<p>Masked self-attention answers the question “what have I already said” and works only within the translation. Cross-attention answers the question “what was in the source” and looks into the encoder memory <code>H<sup>N</sup></code>, the output of the <em>last</em> encoder layer. This memory is computed once and reused in all decoder layers.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · position “De” in the first decoder layer</div>
  <div class="worked-trace">
    <div class="worked-trace-title">The first sublayer: look at what is already said</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">weights</div>
      <div class="math-display worked-trace-math" data-tex="(0.294,\;\; 0.706,\;\; 0)"></div>
      <div class="worked-trace-note">&lt;START&gt; and the position itself are visible</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">output</div>
      <div class="math-display worked-trace-math" data-tex="(1.047,\;0.741,\;0.189,\;1.471)"></div>
      <div class="worked-trace-note">a mix of the two allowed rows</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">Add &amp; Norm</div>
      <div class="math-display worked-trace-math" data-tex="u = (0.724,\;-0.675,\;-1.253,\;1.204)"></div>
      <div class="worked-trace-note">this vector becomes the query for cross-attention</div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> nothing in these numbers came from the English sentence: the first sublayer works only with the translation. The source enters the computation at the next step, when <code>u</code> turns into a query <code>Q</code> and the keys and values are built from the encoder memory.</p>
</div>

<div class="callout-blue"><strong>Training and generation work differently:</strong> the interactive shows the training mode: the whole shifted translation is fed in at once, and all positions are computed in one pass. At inference there is no future: the decoder runs again after every token, adding it to its input, until <code>&lt;END&gt;</code>. To avoid recomputing the same things, implementations cache the keys and values of the positions already computed; this is called the KV cache.</div>

<p>Let’s go through one decoder layer step by step: three sublayers, three residual connections and the move to the stack.</p>

<div class="stage" id="stageDc" tabindex="0">
  <div class="stage-figure">
<svg id="dc" viewBox="0 0 960 560" role="img" aria-label="Decoder: the transformer diagram, then the three sublayers and the stack">
  <style>
    #dc { font-family: Helvetica, Arial, sans-serif; }
    #dc text { fill: #111111; }
    #dc .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #dc .offt { fill: #A29C92; font-size: 14px; }
    #dc .offs { fill: #A29C92; font-size: 12px; }
    #dc .is-focus .offt, #dc .is-focus .offs { font-weight: 400; }
    #dc .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #dc .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #dc .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #dc .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #dc .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #dc .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #dc .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #dc .lbl { font-size: 15px; }
    #dc .lbl-b { font-size: 15px; font-weight: 700; }
    #dc .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #dc .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #dc .cap { font-size: 13px; fill: #5E5850; }
    #dc .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #dc .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #dc .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #dc .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #dc .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #dc .band-y { fill: #FFF3C4; }
    #dc .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="dc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="dc-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="dc-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="dc-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#dc-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#dc-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#dc-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="sh" data-only="1"><text x="40" y="115" class="ttl">predict</text><text x="40" y="275" class="ttl">decoder input</text><rect x="240" y="90" width="150" height="40" rx="8" class="chip"/><text x="315" y="115" class="lbl" text-anchor="middle">De</text><rect x="240" y="250" width="150" height="40" rx="8" class="chip"/><text x="315" y="275" class="lbl" text-anchor="middle">&lt;START&gt;</text><path d="M315 246 V136" class="edge" marker-end="url(#dc-arw)"/><text x="315" y="310" class="cap" text-anchor="middle">pos 0</text><rect x="440" y="90" width="150" height="40" rx="8" class="bg"/><text x="515" y="115" class="lbl" text-anchor="middle">nada</text><rect x="440" y="250" width="150" height="40" rx="8" class="by"/><text x="515" y="275" class="lbl" text-anchor="middle">De</text><path d="M515 246 V136" class="edge" marker-end="url(#dc-arw)"/><text x="515" y="310" class="cap" text-anchor="middle">pos 1</text><rect x="640" y="90" width="150" height="40" rx="8" class="chip"/><text x="715" y="115" class="lbl" text-anchor="middle">&lt;END&gt;</text><rect x="640" y="250" width="150" height="40" rx="8" class="chip"/><text x="715" y="275" class="lbl" text-anchor="middle">nada</text><path d="M715 246 V136" class="edge" marker-end="url(#dc-arw)"/><text x="715" y="310" class="cap" text-anchor="middle">pos 2</text><foreignObject x="171" y="360.1" width="175" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end"><span><span data-tex="X_{dec}[1]"></span> · De</span></div></foreignObject><rect x="360" y="360" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="382" class="num" text-anchor="middle">1.441</text><rect x="450" y="360" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="382" class="num" text-anchor="middle">0.340</text><rect x="540" y="360" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="382" class="num" text-anchor="middle">0.310</text><rect x="630" y="360" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="382" class="num" text-anchor="middle">1.500</text><text x="360" y="424" class="cap">Output Embedding + PE; from here we follow position 1</text></g>
  <g data-key="ms" data-only="1"><text x="300" y="94" class="ttl">masked self-attention · query “De”</text><text x="286" y="131" class="lbl" text-anchor="end">&lt;START&gt;</text><rect x="300" y="110" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="300" y="110" width="129.5" height="30" rx="4" class="br"/><text x="439.5" y="131" class="lbl-b">29.4%</text><text x="286" y="177" class="lbl" text-anchor="end">De</text><rect x="300" y="156" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="300" y="156" width="310.5" height="30" rx="4" class="br"/><text x="620.5" y="177" class="lbl-b">70.6%</text><text x="286" y="223" class="lbl" text-anchor="end">nada</text><rect x="300" y="202" width="440" height="30" rx="4" fill="#F4F3EF"/><text x="310" y="223" class="lbl-b" style="fill:#C30B0A">× hidden by the mask · 0%</text><text x="286" y="312" class="lbl" text-anchor="end">output</text><rect x="300" y="290" width="84" height="34" rx="4" class="br"/><text x="342.0" y="312" class="num" text-anchor="middle">1.047</text><rect x="390" y="290" width="84" height="34" rx="4" class="br"/><text x="432.0" y="312" class="num" text-anchor="middle">0.741</text><rect x="480" y="290" width="84" height="34" rx="4" class="br"/><text x="522.0" y="312" class="num" text-anchor="middle">0.189</text><rect x="570" y="290" width="84" height="34" rx="4" class="br"/><text x="612.0" y="312" class="num" text-anchor="middle">1.471</text><text x="300" y="360" class="cap">a mix of two allowed rows; the English sentence takes no part yet</text></g>
  <g data-key="n1" data-only="1"><foreignObject x="237" y="110.1" width="109" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end" data-tex="X_{dec}[1]"></div></foreignObject><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">1.441</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">0.340</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">0.310</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.500</text><text x="346" y="202" class="lbl" text-anchor="end">+ masked attn</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">1.047</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">0.741</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">0.189</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.471</text><text x="346" y="272" class="lbl" text-anchor="end">= sum</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">2.488</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">1.081</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">0.499</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">2.970</text><path d="M540 290 V330" class="edge" marker-end="url(#dc-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><text x="346" y="362" class="lbl-b" text-anchor="end">U[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">0.724</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">−0.675</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.253</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.204</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#dc-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">shortcut</text></g>
  <g data-key="cr" data-only="1"><rect x="40" y="90" width="200" height="50" rx="8" class="by"/><text x="140" y="112" class="lbl-b" text-anchor="middle">Q ← U[1]</text><text x="140" y="130" class="cap" text-anchor="middle">decoder state</text><rect x="40" y="170" width="200" height="50" rx="8" class="bx"/><foreignObject x="85.5" y="170.1" width="109" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="K, V \leftarrow H^1"></div></foreignObject><text x="140" y="210" class="cap" text-anchor="middle">encoder memory</text><text x="420" y="94" class="ttl">weights over source words</text><text x="406" y="131" class="lbl" text-anchor="end">You</text><rect x="420" y="110" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="420" y="110" width="71.1" height="30" rx="4" class="br"/><text x="501.1" y="131" class="lbl-b">16.2%</text><text x="406" y="177" class="lbl" text-anchor="end">are</text><rect x="420" y="156" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="420" y="156" width="145.6" height="30" rx="4" class="br"/><text x="575.6" y="177" class="lbl-b">33.1%</text><text x="406" y="223" class="lbl" text-anchor="end">welcome</text><rect x="420" y="202" width="440" height="30" rx="4" fill="#F4F3EF"/><rect x="420" y="202" width="223.3" height="30" rx="4" class="br"/><text x="653.3" y="223" class="lbl-b">50.7%</text><text x="406" y="312" class="lbl" text-anchor="end">output</text><rect x="420" y="290" width="84" height="34" rx="4" class="br"/><text x="462.0" y="312" class="num" text-anchor="middle">0.223</text><rect x="510" y="290" width="84" height="34" rx="4" class="br"/><text x="552.0" y="312" class="num" text-anchor="middle">−0.533</text><rect x="600" y="290" width="84" height="34" rx="4" class="br"/><text x="642.0" y="312" class="num" text-anchor="middle">−0.903</text><rect x="690" y="290" width="84" height="34" rx="4" class="br"/><text x="732.0" y="312" class="num" text-anchor="middle">1.213</text><text x="420" y="360" class="cap">all source positions are visible, there is no future mask here</text></g>
  <g data-key="n2" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">U[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.724</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">−0.675</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.253</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.204</text><text x="346" y="202" class="lbl" text-anchor="end">+ cross-attn</text><rect x="360" y="180" width="84" height="34" rx="4" class="br"/><text x="402.0" y="202" class="num" text-anchor="middle">0.223</text><rect x="450" y="180" width="84" height="34" rx="4" class="br"/><text x="492.0" y="202" class="num" text-anchor="middle">−0.533</text><rect x="540" y="180" width="84" height="34" rx="4" class="br"/><text x="582.0" y="202" class="num" text-anchor="middle">−0.903</text><rect x="630" y="180" width="84" height="34" rx="4" class="br"/><text x="672.0" y="202" class="num" text-anchor="middle">1.213</text><text x="346" y="272" class="lbl" text-anchor="end">= sum</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">0.947</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">−1.208</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">−2.156</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">2.417</text><path d="M540 290 V330" class="edge" marker-end="url(#dc-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><text x="346" y="362" class="lbl-b" text-anchor="end">V[1]</text><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">0.528</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">−0.674</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.203</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.349</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#dc-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">shortcut</text></g>
  <g data-key="ff" data-only="1"><text x="289" y="112" class="lbl" text-anchor="end">V[1] · d = 4</text><rect x="303" y="90" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="112" class="num" text-anchor="middle">0.528</text><rect x="393" y="90" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="112" class="num" text-anchor="middle">−0.674</text><rect x="483" y="90" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="112" class="num" text-anchor="middle">−1.203</text><rect x="573" y="90" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="112" class="num" text-anchor="middle">1.349</text><path d="M480 130 V180" class="edge" marker-end="url(#dc-arw)"/><foreignObject x="492" y="140.82" width="93" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_1"></span>, ReLU</span></div></foreignObject><text x="189" y="212" class="lbl" text-anchor="end">hidden · 8</text><rect x="203" y="190" width="64" height="34" rx="4" class="by"/><text x="235.0" y="212" class="num" text-anchor="middle">0.684</text><rect x="273" y="190" width="64" height="34" rx="4" class="by"/><text x="305.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="343" y="190" width="64" height="34" rx="4" class="by"/><text x="375.0" y="212" class="num" text-anchor="middle">0.443</text><rect x="413" y="190" width="64" height="34" rx="4" class="by"/><text x="445.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="483" y="190" width="64" height="34" rx="4" class="by"/><text x="515.0" y="212" class="num" text-anchor="middle">0.000</text><rect x="553" y="190" width="64" height="34" rx="4" class="by"/><text x="585.0" y="212" class="num" text-anchor="middle">0.419</text><rect x="623" y="190" width="64" height="34" rx="4" class="by"/><text x="655.0" y="212" class="num" text-anchor="middle">0.534</text><rect x="693" y="190" width="64" height="34" rx="4" class="by"/><text x="725.0" y="212" class="num" text-anchor="middle">0.232</text><path d="M480 230 V280" class="edge" marker-end="url(#dc-arw)"/><foreignObject x="492" y="240.82" width="50" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_2"></div></foreignObject><text x="289" y="312" class="lbl" text-anchor="end">F[1] · d = 4</text><rect x="303" y="290" width="84" height="34" rx="4" class="bg"/><text x="345.0" y="312" class="num" text-anchor="middle">0.161</text><rect x="393" y="290" width="84" height="34" rx="4" class="bg"/><text x="435.0" y="312" class="num" text-anchor="middle">0.092</text><rect x="483" y="290" width="84" height="34" rx="4" class="bg"/><text x="525.0" y="312" class="num" text-anchor="middle">0.054</text><rect x="573" y="290" width="84" height="34" rx="4" class="bg"/><text x="615.0" y="312" class="num" text-anchor="middle">0.149</text><foreignObject x="203" y="350.82" width="379" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>the same <span data-tex="d \to d_{ff} \to d"></span>, but the decoder has its own weights</span></div></foreignObject></g>
  <g data-key="n3" data-only="1"><text x="346" y="132" class="lbl" text-anchor="end">V[1]</text><rect x="360" y="110" width="84" height="34" rx="4" class="cell"/><text x="402.0" y="132" class="num" text-anchor="middle">0.528</text><rect x="450" y="110" width="84" height="34" rx="4" class="cell"/><text x="492.0" y="132" class="num" text-anchor="middle">−0.674</text><rect x="540" y="110" width="84" height="34" rx="4" class="cell"/><text x="582.0" y="132" class="num" text-anchor="middle">−1.203</text><rect x="630" y="110" width="84" height="34" rx="4" class="cell"/><text x="672.0" y="132" class="num" text-anchor="middle">1.349</text><text x="346" y="202" class="lbl" text-anchor="end">+ Feed Forward</text><rect x="360" y="180" width="84" height="34" rx="4" class="by"/><text x="402.0" y="202" class="num" text-anchor="middle">0.161</text><rect x="450" y="180" width="84" height="34" rx="4" class="by"/><text x="492.0" y="202" class="num" text-anchor="middle">0.092</text><rect x="540" y="180" width="84" height="34" rx="4" class="by"/><text x="582.0" y="202" class="num" text-anchor="middle">0.054</text><rect x="630" y="180" width="84" height="34" rx="4" class="by"/><text x="672.0" y="202" class="num" text-anchor="middle">0.149</text><text x="346" y="272" class="lbl" text-anchor="end">= sum</text><rect x="360" y="250" width="84" height="34" rx="4" class="by"/><text x="402.0" y="272" class="num" text-anchor="middle">0.690</text><rect x="450" y="250" width="84" height="34" rx="4" class="by"/><text x="492.0" y="272" class="num" text-anchor="middle">−0.582</text><rect x="540" y="250" width="84" height="34" rx="4" class="by"/><text x="582.0" y="272" class="num" text-anchor="middle">−1.149</text><rect x="630" y="250" width="84" height="34" rx="4" class="by"/><text x="672.0" y="272" class="num" text-anchor="middle">1.498</text><path d="M540 290 V330" class="edge" marker-end="url(#dc-arw)"/><text x="552" y="316" class="cap">LayerNorm</text><foreignObject x="267" y="340.1" width="79" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700;justify-content:flex-end" data-tex="D^1[1]"></div></foreignObject><rect x="360" y="340" width="84" height="34" rx="4" class="bg"/><text x="402.0" y="362" class="num" text-anchor="middle">0.553</text><rect x="450" y="340" width="84" height="34" rx="4" class="bg"/><text x="492.0" y="362" class="num" text-anchor="middle">−0.669</text><rect x="540" y="340" width="84" height="34" rx="4" class="bg"/><text x="582.0" y="362" class="num" text-anchor="middle">−1.215</text><rect x="630" y="340" width="84" height="34" rx="4" class="bg"/><text x="672.0" y="362" class="num" text-anchor="middle">1.331</text><path d="M718 127 C 790 127, 790 267, 728 267" class="edge-y" marker-end="url(#dc-arwy)"/><text x="796" y="202" class="cap" style="fill:#8C7106">shortcut</text></g>
  <g data-key="st" data-only="1"><text x="330" y="540" class="lbl" text-anchor="middle">shifted translation · [3, 4]</text><path d="M330 522 V494" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="450" width="240" height="40" rx="8" class="bx"/><text x="330" y="476" class="lbl" text-anchor="middle">Decoder 1</text><path d="M620 470 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 450 V432" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="390" width="240" height="40" rx="8" class="bx"/><text x="330" y="416" class="lbl" text-anchor="middle">Decoder 2</text><path d="M620 410 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 390 V372" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="330" width="240" height="40" rx="8" class="bx"/><text x="330" y="356" class="lbl" text-anchor="middle">Decoder 3</text><path d="M620 350 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 330 V312" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="270" width="240" height="40" rx="8" class="bx"/><text x="330" y="296" class="lbl" text-anchor="middle">Decoder 4</text><path d="M620 290 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 270 V252" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="210" width="240" height="40" rx="8" class="bx"/><text x="330" y="236" class="lbl" text-anchor="middle">Decoder 5</text><path d="M620 230 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M330 210 V192" class="edge" marker-end="url(#dc-arw)"/><rect x="210" y="150" width="240" height="40" rx="8" class="bx"/><text x="330" y="176" class="lbl" text-anchor="middle">Decoder 6</text><path d="M620 170 H458" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#dc-arwr)"/><path d="M620 470 V170" stroke="#C30B0A" stroke-width="2" fill="none"/><foreignObject x="632" y="308.1" width="130" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>encoder <span data-tex="H^N"></span></span></div></foreignObject><text x="632" y="350" class="cap">the same memory</text><text x="632" y="368" class="cap">for every layer</text><path d="M330 150 V124" class="edge" marker-end="url(#dc-arw)"/><rect x="250" y="80" width="160" height="40" rx="8" class="bg"/><text x="330" y="106" class="lbl-b" text-anchor="middle">Linear + Softmax</text><text x="430" y="106" class="cap">→ next token</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>Decoder layer: three sublayers</h4>
      <p>Masked self-attention, cross-attention and Feed Forward are highlighted, each with its own Add &amp; Norm. The red line shows the encoder memory entering cross-attention.</p>
    </div>
    <div class="step-panel" data-on="sh" data-focus="sh">
      <div class="step-kicker">Step 2 · input</div>
      <h4>The decoder receives the shifted translation</h4>
      <p>To predict the j-th target word at position j, the input at that position is what stands one place to the left. The first layer receives Output Embedding + PE.</p>
    </div>
    <div class="step-panel" data-on="ms" data-focus="ms">
      <div class="step-kicker">Step 3 · masked self-attention</div>
      <h4>“What have I already said”</h4>
      <p>The position “De” looks at &lt;START&gt; and at itself, and the future is hidden by the mask. The first sublayer works only with the translation.</p>
    </div>
    <div class="step-panel" data-on="n1" data-focus="n1">
      <div class="step-kicker">Step 4 · Add &amp; Norm</div>
      <h4>The first shortcut</h4>
      <p>The input goes around attention, is added to its output and normalized. We get <code>U[1]</code>, which becomes the query for cross-attention.</p>
    </div>
    <div class="step-panel" data-on="cr" data-focus="cr">
      <div class="step-kicker">Step 5 · cross-attention</div>
      <h4>“What was in the source”</h4>
      <p>The query is built from <code>U[1]</code>, the keys and values from the encoder memory. This is the only place in the model where two sequences meet.</p>
    </div>
    <div class="step-panel" data-on="n2" data-focus="n2">
      <div class="step-kicker">Step 6 · Add &amp; Norm</div>
      <h4>The second shortcut</h4>
      <p>The cross-attention output is added to its input. The residual keeps what the decoder knew about its own translation, and the source is added on top.</p>
    </div>
    <div class="step-panel" data-on="ff" data-focus="ff">
      <div class="step-kicker">Step 7 · Feed Forward</div>
      <h4>The decoder’s position-wise network</h4>
      <p>Each position independently goes through d = 4 → 8 → 4. The neighbors have already been taken into account by the two attention blocks.</p>
    </div>
    <div class="step-panel" data-on="n3" data-focus="n3">
      <div class="step-kicker">Step 8 · Add &amp; Norm</div>
      <h4>The third shortcut and the layer output</h4>
      <p>After the third addition and LayerNorm we get <span class="math-inline" data-tex="D^1[1]"></span>. For three positions the layer output is again <code>[3, 4]</code>, and the next decoder receives it.</p>
    </div>
    <div class="step-panel" data-on="st" data-focus="st">
      <div class="step-kicker">Step 9 · the stack</div>
      <h4>N layers, one memory</h4>
      <p>Each next decoder takes the output of the previous one and the same memory <span class="math-inline" data-tex="H^N"></span>. The output of the last one is projected onto the vocabulary; that is Chapter 10.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> masked self-attention handles the part of the output already known, and cross-attention connects the current generation with the encoder’s source sequence.</div>

<hr>

<h2 id="output">Chapter 10. Generate Output: Linear, Softmax and Cross-Entropy</h2>

<p>The last decoder outputs one vector per position. Linear turns each such vector into vocabulary scores, softmax turns the scores into a probability distribution, and in training cross-entropy compares it with the target token.</p>

<p>Up to this point the whole path was in a space of dimension <code>d_model</code>. The last step takes it back to the space of words: the matrix <code>W_out</code> of shape <code>[d_model, |V|]</code> gives one number for each vocabulary word. These numbers are called <strong>logits</strong>: they are real numbers, can be negative and are not probabilities yet.</p>

<div class="math-display" data-tex="\ell_j = z_j W_{out} + b, \qquad p_j = \mathrm{softmax}(\ell_j), \qquad \mathcal{L} = -\frac{1}{T}\sum_{j=1}^{T} \ln p_j[y_j]"></div>

<p>Softmax turns the logits into a distribution: all values are nonnegative and sum to one. From here training and generation go separate ways. At inference a token is chosen from the distribution: argmax, sampling or beam search. In training the distribution is compared with the known correct answer, and the measure of mismatch is <strong>cross-entropy</strong>: for a one-hot target it reduces to minus the logarithm of the probability assigned to the correct word.</p>

<div class="worked-example">
  <div class="worked-label">Numerical example · a vocabulary of 4 words, target “De nada END”</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Three positions: the probability of the correct token and its contribution to the loss</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">pos. 0</div>
      <div class="math-display worked-trace-math" data-tex="p(\text{De}) = 0.579 \;\Rightarrow\; -\ln p = 0.546"></div>
      <div class="worked-trace-note">argmax is already correct, but the confidence is about 58%</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">pos. 1</div>
      <div class="math-display worked-trace-math" data-tex="p(\text{nada}) = 0.470 \;\Rightarrow\; -\ln p = 0.755"></div>
      <div class="worked-trace-note">the correct token has the highest probability</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">pos. 2</div>
      <div class="math-display worked-trace-math" data-tex="p(\text{END}) = 0.377 \;\Rightarrow\; -\ln p = 0.976"></div>
      <div class="worked-trace-note">the weakest of the three positions</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">total</div>
      <div class="math-display worked-trace-math" data-tex="\mathcal{L} = \tfrac{1}{3}(0.546 + 0.755 + 0.976) \approx 0.759"></div>
      <div class="worked-trace-note">mean over the three positions</div>
    </div>
  </div>
  <p class="worked-reading"><strong>How to read this:</strong> the model already guesses all three words, argmax matches the target everywhere. But the loss is far from zero, because cross-entropy measures <em>confidence</em>, not whether the choice is right: a probability of 0.579 for the correct token still gives a noticeable penalty and a noticeable gradient. By the “right or wrong” metric there is nothing left to improve here, yet training goes on.</p>
</div>

<div class="callout-blue"><strong>Why argmax alone cannot be used in training:</strong> choosing the maximum is a step function, its derivative is zero almost everywhere, and there is nowhere for a gradient to come from. Softmax with cross-entropy gives a smooth replacement: the gradient with respect to the logits equals <code>p − y</code>, that is, simply “predicted distribution minus the correct one”. This difference travels back through the decoder, cross-attention and the encoder all the way to the embedding tables.</div>

<div class="callout-yellow"><strong>Implementation detail:</strong> the matrix <code>W_out</code> is often tied to the output embedding table: they are the same weights, only transposed (weight tying). Both describe the correspondence between vocabulary words and vectors. The technique saves a noticeable share of the model’s parameters and usually improves quality slightly.</div>

<p>Let’s go through the last section step by step: logits, softmax, choosing a token, the loss and gradient steps.</p>

<div class="stage" id="stageOu" tabindex="0">
  <div class="stage-figure">
<svg id="ou" viewBox="0 0 960 560" role="img" aria-label="Output: the transformer diagram, then logits, softmax, choosing a token and the loss">
  <style>
    #ou { font-family: Helvetica, Arial, sans-serif; }
    #ou text { fill: #111111; }
    #ou .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #ou .offt { fill: #A29C92; font-size: 14px; }
    #ou .offs { fill: #A29C92; font-size: 12px; }
    #ou .is-focus .offt, #ou .is-focus .offs { font-weight: 400; }
    #ou .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #ou .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #ou .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #ou .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #ou .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #ou .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #ou .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #ou .lbl { font-size: 15px; }
    #ou .lbl-b { font-size: 15px; font-weight: 700; }
    #ou .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #ou .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #ou .cap { font-size: 13px; fill: #5E5850; }
    #ou .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #ou .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #ou .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #ou .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #ou .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #ou .band-y { fill: #FFF3C4; }
    #ou .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="ou-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="ou-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="ou-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="ou-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#ou-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#ou-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="here" data-only="1">
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>

  </g>
  <g data-key="dz" data-only="1"><text x="260" y="120" class="ttl">output of the last decoder · [3, 4]</text><text x="302.0" y="142" class="cap" text-anchor="middle">x1</text><text x="392.0" y="142" class="cap" text-anchor="middle">x2</text><text x="482.0" y="142" class="cap" text-anchor="middle">x3</text><text x="572.0" y="142" class="cap" text-anchor="middle">x4</text><text x="248" y="172.0" class="lbl" text-anchor="end">pos 0</text><rect x="260" y="150" width="84" height="34" rx="4" class="cell" /><text x="302.0" y="172.0" class="num" text-anchor="middle">−0.760</text><rect x="350" y="150" width="84" height="34" rx="4" class="cell" /><text x="392.0" y="172.0" class="num" text-anchor="middle">0.587</text><rect x="440" y="150" width="84" height="34" rx="4" class="cell" /><text x="482.0" y="172.0" class="num" text-anchor="middle">−1.151</text><rect x="530" y="150" width="84" height="34" rx="4" class="cell" /><text x="572.0" y="172.0" class="num" text-anchor="middle">1.324</text><text x="248" y="212.0" class="lbl" text-anchor="end">pos 1</text><rect x="260" y="190" width="84" height="34" rx="4" class="cell" /><text x="302.0" y="212.0" class="num" text-anchor="middle">0.553</text><rect x="350" y="190" width="84" height="34" rx="4" class="cell" /><text x="392.0" y="212.0" class="num" text-anchor="middle">−0.669</text><rect x="440" y="190" width="84" height="34" rx="4" class="cell" /><text x="482.0" y="212.0" class="num" text-anchor="middle">−1.215</text><rect x="530" y="190" width="84" height="34" rx="4" class="cell" /><text x="572.0" y="212.0" class="num" text-anchor="middle">1.331</text><text x="248" y="252.0" class="lbl" text-anchor="end">pos 2</text><rect x="260" y="230" width="84" height="34" rx="4" class="cell" /><text x="302.0" y="252.0" class="num" text-anchor="middle">−0.129</text><rect x="350" y="230" width="84" height="34" rx="4" class="cell" /><text x="392.0" y="252.0" class="num" text-anchor="middle">−0.253</text><rect x="440" y="230" width="84" height="34" rx="4" class="cell" /><text x="482.0" y="252.0" class="num" text-anchor="middle">−1.196</text><rect x="530" y="230" width="84" height="34" rx="4" class="cell" /><text x="572.0" y="252.0" class="num" text-anchor="middle">1.578</text><text x="260" y="320" class="shape">[T, d] = [3, 4]  →  Linear  →  [T, |V|] = [3, 4]</text><text x="260" y="346" class="cap">toy vocabulary: Hola, nada, De, END</text></g>
  <g data-key="lg" data-only="1"><foreignObject x="260" y="95.46" width="193" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\text{logits} = z\,W_{out} + b"></div></foreignObject><text x="315.0" y="140" class="cap" text-anchor="middle">Hola</text><text x="431.0" y="140" class="cap" text-anchor="middle">nada</text><text x="547.0" y="140" class="cap" text-anchor="middle">De</text><text x="663.0" y="140" class="cap" text-anchor="middle">END</text><text x="248" y="178.0" class="lbl" text-anchor="end">pos 0</text><rect x="260" y="150" width="110" height="46" rx="4" class="cell"/><text x="315.0" y="178.0" class="num" text-anchor="middle">0.000</text><rect x="376" y="150" width="110" height="46" rx="4" class="cell"/><text x="431.0" y="178.0" class="num" text-anchor="middle">−0.743</text><rect x="492" y="150" width="110" height="46" rx="4" class="cell"/><text x="547.0" y="178.0" class="num" text-anchor="middle">1.271</text><rect x="608" y="150" width="110" height="46" rx="4" class="cell"/><text x="663.0" y="178.0" class="num" text-anchor="middle">0.107</text><text x="248" y="230.0" class="lbl" text-anchor="end">pos 1</text><rect x="260" y="202" width="110" height="46" rx="4" class="cell"/><text x="315.0" y="230.0" class="num" text-anchor="middle">0.000</text><rect x="376" y="202" width="110" height="46" rx="4" class="cell"/><text x="431.0" y="230.0" class="num" text-anchor="middle">1.056</text><rect x="492" y="202" width="110" height="46" rx="4" class="cell"/><text x="547.0" y="230.0" class="num" text-anchor="middle">−0.922</text><rect x="608" y="202" width="110" height="46" rx="4" class="cell"/><text x="663.0" y="230.0" class="num" text-anchor="middle">0.610</text><text x="248" y="282.0" class="lbl" text-anchor="end">pos 2</text><rect x="260" y="254" width="110" height="46" rx="4" class="cell"/><text x="315.0" y="282.0" class="num" text-anchor="middle">0.000</text><rect x="376" y="254" width="110" height="46" rx="4" class="cell"/><text x="431.0" y="282.0" class="num" text-anchor="middle">0.287</text><rect x="492" y="254" width="110" height="46" rx="4" class="cell"/><text x="547.0" y="282.0" class="num" text-anchor="middle">0.052</text><rect x="608" y="254" width="110" height="46" rx="4" class="cell"/><text x="663.0" y="282.0" class="num" text-anchor="middle">0.717</text><rect x="489" y="147" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="373" y="199" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="605" y="251" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><text x="260" y="330" class="cap">real-valued scores: can be negative, not probabilities yet · yellow frame: the target</text></g>
  <g data-key="pr" data-only="1"><text x="260" y="116" class="ttl">softmax over each row · sum = 1</text><text x="315.0" y="140" class="cap" text-anchor="middle">Hola</text><text x="431.0" y="140" class="cap" text-anchor="middle">nada</text><text x="547.0" y="140" class="cap" text-anchor="middle">De</text><text x="663.0" y="140" class="cap" text-anchor="middle">END</text><text x="248" y="178.0" class="lbl" text-anchor="end">pos 0</text><rect x="260" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.19" stroke="#E4E1D7"/><text x="315.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">16.3%</text><rect x="376" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.12" stroke="#E4E1D7"/><text x="431.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">7.7%</text><rect x="492" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.52" stroke="#E4E1D7"/><text x="547.0" y="178.0" class="num" text-anchor="middle" style="fill:#fff">57.9%</text><rect x="608" y="150" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.20" stroke="#E4E1D7"/><text x="663.0" y="178.0" class="num" text-anchor="middle" style="fill:#111">18.1%</text><text x="248" y="230.0" class="lbl" text-anchor="end">pos 1</text><rect x="260" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.19" stroke="#E4E1D7"/><text x="315.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">16.4%</text><rect x="376" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.44" stroke="#E4E1D7"/><text x="431.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">47.0%</text><rect x="492" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.11" stroke="#E4E1D7"/><text x="547.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">6.5%</text><rect x="608" y="202" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.30" stroke="#E4E1D7"/><text x="663.0" y="230.0" class="num" text-anchor="middle" style="fill:#111">30.1%</text><text x="248" y="282.0" class="lbl" text-anchor="end">pos 2</text><rect x="260" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.21" stroke="#E4E1D7"/><text x="315.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">18.4%</text><rect x="376" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.26" stroke="#E4E1D7"/><text x="431.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">24.5%</text><rect x="492" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.22" stroke="#E4E1D7"/><text x="547.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">19.4%</text><rect x="608" y="254" width="110" height="46" rx="4" fill="#73B222" fill-opacity="0.36" stroke="#E4E1D7"/><text x="663.0" y="282.0" class="num" text-anchor="middle" style="fill:#111">37.7%</text><rect x="489" y="147" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="373" y="199" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/><rect x="605" y="251" width="116" height="52" rx="6" fill="none" stroke="#C29E08" stroke-width="2.2"/></g>
  <g data-key="pk" data-only="1"><text x="200" y="360" class="ttl">argmax of each row → word</text><rect x="200" y="376" width="190" height="54" rx="8" class="bg"/><text x="295" y="400" class="lbl-b" text-anchor="middle">pos 0: De</text><text x="295" y="420" class="cap" text-anchor="middle">57.9% · matches target</text><rect x="410" y="376" width="190" height="54" rx="8" class="bg"/><text x="505" y="400" class="lbl-b" text-anchor="middle">pos 1: nada</text><text x="505" y="420" class="cap" text-anchor="middle">47.0% · matches target</text><rect x="620" y="376" width="190" height="54" rx="8" class="bg"/><text x="715" y="400" class="lbl-b" text-anchor="middle">pos 2: END</text><text x="715" y="420" class="cap" text-anchor="middle">37.7% · matches target</text><text x="200" y="466" class="cap">at inference the chosen token is added to the decoder input, and the step repeats until END</text></g>
  <g data-key="ce" data-only="1"><foreignObject x="170" y="79.46" width="376" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>probability of the correct word and its penalty <span data-tex="-\ln p"></span></span></div></foreignObject><text x="156" y="145" class="lbl" text-anchor="end">De</text><rect x="170" y="120" width="400" height="36" rx="4" fill="#F4F3EF"/><rect x="170" y="120" width="231.7" height="36" rx="4" class="bg"/><text x="411.7" y="144" class="lbl-b">57.9%</text><foreignObject x="600" y="123.46" width="116" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="-\ln p = 0.546"></div></foreignObject><text x="156" y="205" class="lbl" text-anchor="end">nada</text><rect x="170" y="180" width="400" height="36" rx="4" fill="#F4F3EF"/><rect x="170" y="180" width="188.1" height="36" rx="4" class="bg"/><text x="368.1" y="204" class="lbl-b">47.0%</text><foreignObject x="600" y="183.46" width="116" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="-\ln p = 0.755"></div></foreignObject><text x="156" y="265" class="lbl" text-anchor="end">END</text><rect x="170" y="240" width="400" height="36" rx="4" fill="#F4F3EF"/><rect x="170" y="240" width="150.8" height="36" rx="4" class="bg"/><text x="330.8" y="264" class="lbl-b">37.7%</text><foreignObject x="600" y="243.46" width="116" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="-\ln p = 0.976"></div></foreignObject><foreignObject x="170" y="315.38" width="351" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:700" data-tex="\mathcal{L} = (0.546 + 0.755 + 0.976)/3 = 0.759"></div></foreignObject><text x="170" y="370" class="cap">all three argmax are right, but the loss is far from zero: cross-entropy penalizes low confidence</text></g>
  <g data-key="tr" data-only="1"><foreignObject x="120" y="79.46" width="531" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400"><span>logit gradient: <span data-tex="p - y"></span> · a step of 0.25 updates only <span data-tex="W_{out}"></span> and <span data-tex="b"></span></span></div></foreignObject><text x="120" y="140" class="cap">steps</text><text x="250" y="140" class="cap">loss</text><text x="400" y="140" class="cap">p(De)</text><text x="560" y="140" class="cap">p(nada)</text><text x="740" y="140" class="cap">p(END)</text><line x1="120" x2="880" y1="150" y2="150" stroke="#E4E1D7"/><text x="120" y="176" class="num">0</text><text x="250" y="176" class="num" style="font-weight:700">0.759</text><text x="400" y="176" class="num">57.9%</text><text x="560" y="176" class="num">47.0%</text><text x="740" y="176" class="num">37.7%</text><line x1="120" x2="880" y1="194" y2="194" stroke="#E4E1D7"/><text x="120" y="220" class="num">1</text><text x="250" y="220" class="num" style="font-weight:700">0.706</text><text x="400" y="220" class="num">60.7%</text><text x="560" y="220" class="num">49.9%</text><text x="740" y="220" class="num">39.7%</text><line x1="120" x2="880" y1="238" y2="238" stroke="#E4E1D7"/><text x="120" y="264" class="num">10</text><text x="250" y="264" class="num" style="font-weight:700">0.527</text><text x="400" y="264" class="num">70.9%</text><text x="560" y="264" class="num">61.1%</text><text x="740" y="264" class="num">47.6%</text><line x1="120" x2="880" y1="282" y2="282" stroke="#E4E1D7"/><text x="120" y="308" class="num">50</text><text x="250" y="308" class="num" style="font-weight:700">0.323</text><text x="400" y="308" class="num">82.3%</text><text x="560" y="308" class="num">74.6%</text><text x="740" y="308" class="num">61.9%</text><text x="120" y="380" class="cap">in the full model the same signal p − y goes back through the decoder, cross-attention and the encoder to the embedding tables</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch here" data-focus="here">
      <div class="step-kicker">Step 1 · where we are in the transformer</div>
      <h4>The last step: projection onto the vocabulary</h4>
      <p>Linear + Softmax above the decoder stack is highlighted. Here a stream of width <code>d_model</code> turns back into words for the first time.</p>
    </div>
    <div class="step-panel" data-on="dz" data-focus="dz">
      <div class="step-kicker">Step 2 · input</div>
      <h4>One vector per translation position</h4>
      <p>The last decoder has output a <code>[3, 4]</code> matrix. The same matrix W_out will turn each row into |V| scores.</p>
    </div>
    <div class="step-panel" data-on="lg" data-focus="lg">
      <div class="step-kicker">Step 3 · Linear</div>
      <h4>Logits: one number per word</h4>
      <p>For each position we get four scores. They can be negative and do not sum to 1; only softmax makes them probabilities.</p>
    </div>
    <div class="step-panel" data-on="pr" data-focus="pr">
      <div class="step-kicker">Step 4 · Softmax</div>
      <h4>Three independent distributions</h4>
      <p>Softmax is applied to each row separately: the values are nonnegative and sum to 1.</p>
    </div>
    <div class="step-panel" data-on="pr pk" data-focus="pk">
      <div class="step-kicker">Step 5 · choosing a token</div>
      <h4>argmax turns a distribution into a word</h4>
      <p>At all three positions the maximum falls on the correct word. At inference the choice is made one token per step: argmax, sampling or beam search.</p>
    </div>
    <div class="step-panel" data-on="ce" data-focus="ce">
      <div class="step-kicker">Step 6 · cross-entropy</div>
      <h4>A penalty for low confidence</h4>
      <p>For a one-hot target the loss of a position is <code>−ln p</code> of the correct word. The mean loss is 0.759: the choice is already right, but the probabilities 58%, 47% and 38% are still far from one.</p>
    </div>
    <div class="step-panel" data-on="tr" data-focus="tr">
      <div class="step-kicker">Step 7 · a training step</div>
      <h4>The gradient p − y moves the weights</h4>
      <p>The gradient with respect to the logits equals “predicted minus correct”. A single step lowers the loss to 0.706, and 50 steps lower it to 0.323: the probabilities of the correct words grow.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Key point:</strong> at inference the distribution is used to choose the next token. In training the loss gives a gradient to the output layer and, in the full model, to all the preceding blocks.</div>

<hr>

<h2 id="summary">Chapter 11. The whole architecture in one chain</h2>

<p>After ten chapters the whole route fits into five large stages: Token IDs → Embedding, + Position Encoding, Encoder + Attention, Decoder + Cross-Attention, and Linear → Softmax → Token. In the interactive below the diagram stays on the screen and lights up stage by stage.</p>

<p>Along this path the shape of the data changes only twice: at the input, when integer IDs turn into vectors of width <code>d_model</code>, and at the very output, when a vector is projected onto the vocabulary. Between these two points the stream keeps the same shape <code>[B, L, d]</code>, so blocks can be stacked to any depth.</p>

<div class="stage" id="stageSm" tabindex="0">
  <div class="stage-figure">
<svg id="sm" viewBox="0 0 960 560" role="img" aria-label="The whole architecture: transformer blocks light up stage by stage">
  <style>
    #sm { font-family: Helvetica, Arial, sans-serif; }
    #sm text { fill: #111111; }
    #sm .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #sm .offt { fill: #A29C92; font-size: 14px; }
    #sm .offs { fill: #A29C92; font-size: 12px; }
    #sm .is-focus .offt, #sm .is-focus .offs { font-weight: 400; }
    #sm .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #sm .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #sm .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #sm .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #sm .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #sm .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #sm .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #sm .lbl { font-size: 15px; }
    #sm .lbl-b { font-size: 15px; font-weight: 700; }
    #sm .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #sm .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #sm .cap { font-size: 13px; fill: #5E5850; }
    #sm .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #sm .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #sm .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #sm .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #sm .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #sm .band-y { fill: #FFF3C4; }
    #sm .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="sm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="sm-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="sm-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="sm-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#sm-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#sm-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="h1" data-only="1">
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>

  </g>
  <g data-key="h2" data-only="1">
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>

  </g>
  <g data-key="h3" data-only="1">
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h4" data-only="1">
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#sm-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>

  </g>
  <g data-key="h5" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#sm-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>

  </g>
  <g data-key="h6" data-only="1">
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#sm-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>
<text x="228" y="482" class="cap" style="fill:#245A98;font-weight:700" text-anchor="end">[B, L]</text><text x="228" y="416" class="cap" style="fill:#245A98;font-weight:700" text-anchor="end">[B, L, d]</text><text x="228" y="170" class="cap" style="fill:#245A98;font-weight:700" text-anchor="end">[B, L, d]</text><text x="760" y="482" class="cap" style="fill:#245A98;font-weight:700">[B, T]</text><text x="760" y="92" class="cap" style="fill:#245A98;font-weight:700">[B, T, d]</text><text x="742" y="30" class="cap" style="fill:#4d7a14;font-weight:700">[B, T, |V|]</text>
  </g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch h1" data-focus="h1">
      <div class="step-kicker">Stage 1 · Chapters 1, 3</div>
      <h4>Token IDs → Embedding</h4>
      <p>Integer IDs select rows of two tables: the source language for the encoder and the target language for the shifted translation. The shape changes for the first time: <code>[B, L]</code> → <code>[B, L, d]</code>.</p>
    </div>
    <div class="step-panel" data-on="arch h2" data-focus="h2">
      <div class="step-kicker">Stage 2 · Chapters 2, 4</div>
      <h4>+ Position Encoding</h4>
      <p>The code of its position is added to each vector. The width does not change, and the numbers now carry the order.</p>
    </div>
    <div class="step-panel" data-on="arch h3" data-focus="h3">
      <div class="step-kicker">Stage 3 · Chapters 5–7</div>
      <h4>Encoder + Attention</h4>
      <p>Self-attention mixes the source positions, Feed Forward recomputes each one separately; N layers give the memory <span class="math-inline" data-tex="H^N"></span>.</p>
    </div>
    <div class="step-panel" data-on="arch h4" data-focus="h4">
      <div class="step-kicker">Stage 4 · Chapters 8, 9</div>
      <h4>Decoder + Cross-Attention</h4>
      <p>Masked self-attention looks at what is already said, cross-attention at the encoder memory. Masks decide which positions may mix with which.</p>
    </div>
    <div class="step-panel" data-on="arch h5" data-focus="h5">
      <div class="step-kicker">Stage 5 · Chapter 10</div>
      <h4>Linear → Softmax → Token</h4>
      <p>The decoder vector is projected onto the vocabulary, softmax gives a distribution, and in training cross-entropy gives the gradient <code>p − y</code>.</p>
    </div>
    <div class="step-panel" data-on="arch h6" data-focus="h6">
      <div class="step-kicker">Summary · shapes</div>
      <h4>The shape changes only twice</h4>
      <p>At the input IDs become vectors, at the output vectors become vocabulary scores. Between these points the stream keeps one shape <code>[B, L, d]</code>, so blocks can be stacked to any depth.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout"><strong>Summary:</strong> the Transformer keeps a sequence of vectors along the whole main path. Attention mixes information between positions, masks limit the allowed connections, and the final Linear + Softmax converts the internal representation back to the space of the vocabulary.</div>

<hr>

<h2 id="pytorch">Chapter 12. Implementation in PyTorch</h2>

<p>Now let’s build the same architecture in code. No <code>nn.Transformer</code> and no ready-made <code>F.scaled_dot_product_attention</code>: each block of the diagram has its own class of a few lines, and every line can be matched to a chapter of the article. All the code fits into one file, <code>transformer.py</code>, of about 250 lines. Three scripts go with it: toy training, a check of the numbers against the article, and tests of the architecture’s properties.</p>

<p>Read the code the same way as the previous chapters: follow the tensor shape. The code comments give it everywhere: <code>B</code> is the batch, <code>L</code> and <code>T</code> are the lengths of the source and the translation, <code>d</code> is <code>d_model</code>, <code>h</code> is the number of heads, <code>V</code> is the vocabulary. First let’s see which class is responsible for which block of the diagram.</p>

<div class="stage" id="stagePt" tabindex="0">
  <div class="stage-figure">
<svg id="pt" viewBox="0 0 960 560" role="img" aria-label="Implementation: which PyTorch classes correspond to the transformer blocks">
  <style>
    #pt { font-family: Helvetica, Arial, sans-serif; }
    #pt text { fill: #111111; }
    #pt .off { fill: #FFFFFF; stroke: #D9D5CC; stroke-width: 1.2; }
    #pt .offt { fill: #A29C92; font-size: 14px; }
    #pt .offs { fill: #A29C92; font-size: 12px; }
    #pt .is-focus .offt, #pt .is-focus .offs { font-weight: 400; }
    #pt .bx { fill: #EAF2FA; stroke: #3576C0; stroke-width: 1.8; }
    #pt .by { fill: #FFF8D9; stroke: #C29E08; stroke-width: 1.8; }
    #pt .bg { fill: #F0FAF0; stroke: #73B222; stroke-width: 1.8; }
    #pt .br { fill: #FDECEC; stroke: #C30B0A; stroke-width: 1.6; }
    #pt .chip { fill: #FFFFFF; stroke: #CAD7E5; stroke-width: 1.3; }
    #pt .chip-sp { fill: #F4F3EF; stroke: #BDB7AC; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #pt .cell { fill: #FFFFFF; stroke: #E4E1D7; stroke-width: 1; }
    #pt .lbl { font-size: 15px; }
    #pt .lbl-b { font-size: 15px; font-weight: 700; }
    #pt .num { font-size: 14px; font-family: "Courier New", Courier, monospace; }
    #pt .id { font-size: 15px; font-family: "Courier New", Courier, monospace; fill: #245A98; }
    #pt .cap { font-size: 13px; fill: #5E5850; }
    #pt .ttl { font-size: 14px; fill: #5E5850; letter-spacing: .04em; }
    #pt .shape { font-size: 17px; font-weight: 700; font-family: "Courier New", Courier, monospace; }
    #pt .edge { stroke: #9A948A; stroke-width: 1.4; fill: none; }
    #pt .edge-y { stroke: #C29E08; stroke-width: 1.8; fill: none; }
    #pt .line { stroke: #D9D5CC; stroke-width: 1.4; fill: none; }
    #pt .band-y { fill: #FFF3C4; }
    #pt .band-g { fill: #E5F4D6; }
  </style>
  <defs>
    <marker id="pt-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9A948A"/>
    </marker>
    <marker id="pt-arwy" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C29E08"/>
    </marker>
    <marker id="pt-arwo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C9C4BA"/>
    </marker>
    <marker id="pt-arwr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
  </defs>
  <g data-key="arch" data-only="1">
<path d="M330 496 V180" class="line"/><path d="M330 180 V160 H480 V240 H533" class="line" marker-end="url(#pt-arwo)"/>
<path d="M630 496 V78" class="line" marker-end="url(#pt-arwo)"/><path d="M630 40 V22" class="line"/>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#E4E1D7"/>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#E4E1D7"/>
<text x="206" y="258" class="offt" text-anchor="end">Encoder</text>
<text x="206" y="276" class="offs" text-anchor="end">× N</text>
<text x="754" y="218" class="offt">Decoder</text><text x="754" y="236" class="offs">× N</text>
<text x="630" y="16" class="offs" text-anchor="middle">next-token probabilities</text>
<rect x="250" y="490" width="160" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="330" y="510" class="lbl" text-anchor="middle">You are welcome</text><rect x="520" y="490" width="220" height="30" rx="7" fill="#FAFAF7" stroke="#E4E1D7"/><text x="630" y="510" class="lbl" text-anchor="middle">&lt;START&gt; De nada</text><text x="330" y="540" class="cap" text-anchor="middle">source sentence</text><text x="630" y="540" class="cap" text-anchor="middle">translation shifted right</text>
  </g>
  <g data-key="c1" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="bx"/><text x="330.0" y="447.0" class="lbl-b" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="bx"/><text x="630.0" y="447.0" class="lbl-b" text-anchor="middle">Output Embedding</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">TokenEmbedding</text><foreignObject x="40" y="46.82" width="164" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>nn.Embedding × <span data-tex="\sqrt{d}"></span></span></div></foreignObject>
  </g>
  <g data-key="c2" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="330" cy="384" r="13" class="by"/><text x="330" y="389" class="lbl-b" text-anchor="middle">+</text><text x="312" y="389" class="lbl-b" text-anchor="end">Position Encoding</text>
<circle cx="630" cy="384" r="13" class="by"/><text x="630" y="389" class="lbl-b" text-anchor="middle">+</text><text x="648" y="389" class="lbl-b" text-anchor="start">Position Encoding</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">PositionalEncoding</text><text x="40" y="66" class="cap">register_buffer("pe")</text>
  </g>
  <g data-key="c3" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">MultiHeadAttention</text><text x="40" y="66" class="cap">scaled_dot_product_attention inside</text>
  </g>
  <g data-key="c4" data-only="1">
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">FeedForward</text><text x="40" y="66" class="cap">Linear → ReLU → Linear</text>
  </g>
  <g data-key="c5" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">AddNorm</text><text x="40" y="66" class="cap">LayerNorm(x + sublayer(x))</text>
  </g>
  <g data-key="c6" data-only="1">
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="220" y="180" width="220" height="164" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<rect x="235" y="296" width="190" height="36" rx="6" class="br"/><text x="330.0" y="319.0" class="lbl-b" text-anchor="middle">Multi-Head Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="235" y="226" width="190" height="34" rx="6" class="by"/><text x="330.0" y="248.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="bx"/><text x="330.0" y="212.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">EncoderLayer × N = Encoder</text><text x="40" y="66" class="cap">nn.ModuleList</text>
  </g>
  <g data-key="c7" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="off"/><text x="630.0" y="63.0" class="offt" text-anchor="middle">Linear + Softmax</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="520" y="100" width="220" height="244" rx="10" fill="none" stroke="#3576C0" stroke-width="2"/>
<path d="M330 180 V160 H480 V240 H533" fill="none" stroke="#C30B0A" stroke-width="2.2" marker-end="url(#pt-arwr)"/><foreignObject x="344" y="132.82" width="100" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>memory <span data-tex="H^N"></span></span></div></foreignObject>
<rect x="535" y="296" width="190" height="36" rx="6" class="br"/><text x="630.0" y="319.0" class="lbl-b" text-anchor="middle" style="font-size:13px">Masked Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="284.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="br"/><text x="630.0" y="245.0" class="lbl-b" text-anchor="middle">Cross-Attention</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="210.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="by"/><text x="630.0" y="172.0" class="lbl-b" text-anchor="middle">Feed Forward</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="bx"/><text x="630.0" y="136.0" class="lbl-b" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">DecoderLayer × N = Decoder</text><text x="40" y="66" class="cap">self_attn, cross_attn, ff</text>
  </g>
  <g data-key="c8" data-only="1">
<rect x="235" y="226" width="190" height="34" rx="6" class="off"/><text x="330.0" y="248.0" class="offt" text-anchor="middle">Feed Forward</text>
<circle cx="330" cy="384" r="13" class="off"/><text x="330" y="389" class="offt" text-anchor="middle">+</text><text x="312" y="389" class="offt" text-anchor="end">Position Encoding</text>
<rect x="550" y="124" width="160" height="16" rx="6" class="off"/><text x="630.0" y="136.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="535" y="150" width="190" height="34" rx="6" class="off"/><text x="630.0" y="172.0" class="offt" text-anchor="middle">Feed Forward</text>
<rect x="550" y="198" width="160" height="16" rx="6" class="off"/><text x="630.0" y="210.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<circle cx="630" cy="384" r="13" class="off"/><text x="630" y="389" class="offt" text-anchor="middle">+</text><text x="648" y="389" class="offt" text-anchor="start">Position Encoding</text>
<rect x="535" y="296" width="190" height="36" rx="6" class="off"/><text x="630.0" y="319.0" class="offt" text-anchor="middle">Masked Multi-Head Attention</text>
<rect x="235" y="296" width="190" height="36" rx="6" class="off"/><text x="330.0" y="319.0" class="offt" text-anchor="middle">Multi-Head Attention</text>
<rect x="550" y="272" width="160" height="16" rx="6" class="off"/><text x="630.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="220" y="424" width="220" height="36" rx="8" class="off"/><text x="330.0" y="447.0" class="offt" text-anchor="middle">Input Embedding</text>
<rect x="520" y="424" width="220" height="36" rx="8" class="off"/><text x="630.0" y="447.0" class="offt" text-anchor="middle">Output Embedding</text>
<rect x="535" y="222" width="190" height="36" rx="6" class="off"/><text x="630.0" y="245.0" class="offt" text-anchor="middle">Cross-Attention</text>
<rect x="250" y="272" width="160" height="16" rx="6" class="off"/><text x="330.0" y="284.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="250" y="200" width="160" height="16" rx="6" class="off"/><text x="330.0" y="212.0" class="offs" text-anchor="middle" style="font-size:12px">Add &amp; Norm</text>
<rect x="540" y="40" width="180" height="36" rx="6" class="bg"/><text x="630.0" y="63.0" class="lbl-b" text-anchor="middle">Linear + Softmax</text>
<text x="40" y="44" class="lbl-b" style="font-family:'Courier New',monospace;font-size:18px;fill:#245A98">Transformer.generator</text><text x="40" y="66" class="cap">nn.Linear(d, V), weight tying</text>
  </g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="arch c1" data-focus="c1">
      <div class="step-kicker">Step 1 · Ch. 1</div>
      <h4>Two embedding tables</h4>
      <p>One class, two instances: <code>src_embed</code> and <code>tgt_embed</code>. Shape <code>[B, L] → [B, L, d]</code>.</p>
    </div>
    <div class="step-panel" data-on="arch c2" data-focus="c2">
      <div class="step-kicker">Step 2 · Ch. 2</div>
      <h4>The positional code is stored as a buffer, not a parameter</h4>
      <p>The PE matrix is computed once in the constructor and stored as a buffer: it is saved with the model but not trained.</p>
    </div>
    <div class="step-panel" data-on="arch c3" data-focus="c3">
      <div class="step-kicker">Step 3 · Ch. 6–7</div>
      <h4>One class for three attention blocks</h4>
      <p>Self-attention, masked self-attention and cross-attention are three instances of one <code>MultiHeadAttention</code>. Only the arguments <code>query, key, value, mask</code> differ.</p>
    </div>
    <div class="step-panel" data-on="arch c4" data-focus="c4">
      <div class="step-kicker">Step 4 · Ch. 5</div>
      <h4>Position-wise network</h4>
      <p>Two <code>nn.Linear</code> with ReLU. It is applied to the whole tensor <code>[B, L, d]</code> along the last axis, that is, to each position separately.</p>
    </div>
    <div class="step-panel" data-on="arch c5" data-focus="c5">
      <div class="step-kicker">Step 5 · Ch. 5</div>
      <h4>The wrapper of every sublayer</h4>
      <p><code>AddNorm</code> takes a sublayer as a function and applies the residual plus LayerNorm. The <code>pre_ln</code> flag switches to the modern order.</p>
    </div>
    <div class="step-panel" data-on="arch c6" data-focus="c6">
      <div class="step-kicker">Step 6 · Ch. 5</div>
      <h4>Encoder layer and stack</h4>
      <p>A layer has two sublayers in two <code>AddNorm</code>. The stack is an <code>nn.ModuleList</code> of N layers with independent weights.</p>
    </div>
    <div class="step-panel" data-on="arch c7" data-focus="c7">
      <div class="step-kicker">Step 7 · Ch. 8–9</div>
      <h4>Decoder layer and stack</h4>
      <p>Three sublayers; cross-attention receives the encoder memory. The masks are built in <code>Transformer.decode</code>.</p>
    </div>
    <div class="step-panel" data-on="arch c8" data-focus="c8">
      <div class="step-kicker">Step 8 · Ch. 10</div>
      <h4>Projection onto the vocabulary</h4>
      <p>One <code>nn.Linear</code>; the model needs no softmax: <code>F.cross_entropy</code> applies it in training, and at inference argmax is enough.</p>
    </div>
  </div>
</div>
<p class="stage-hint">The first step shows where the block sits in the transformer. The ← → keys work when the scene is in focus.</p>

<div class="callout-blue"><strong>Why there are so few classes:</strong> all the blocks of the diagram are built from five basic classes: <code>TokenEmbedding</code>, <code>PositionalEncoding</code>, <code>MultiHeadAttention</code>, <code>FeedForward</code>, <code>AddNorm</code>; the other classes only connect them. This works because attention in all three places is computed by the same <code>MultiHeadAttention</code>, and Add &amp; Norm is the same wrapper everywhere.</div>

<h3>Input: embeddings and the positional code</h3>

<p>The embedding here is an ordinary <code>nn.Embedding</code>, that is, a <code>[V, d]</code> table with a row lookup by ID. In the original paper its output is multiplied by <span class="math-inline" data-tex="\sqrt{d_{model}}"></span> to make the scale of the embeddings comparable to the positional code (the teaching numbers of Chapters 1–4 did not have this factor). The positional code is computed once and registered as a buffer.</p>

```python
class TokenEmbedding(nn.Module):
    """ID → row of the trainable table E of shape [V, d]."""

    def __init__(self, vocab_size: int, d_model: int, scale: bool = True):
        super().__init__()
        self.table = nn.Embedding(vocab_size, d_model)
        # The original paper multiplies embeddings by √d_model to make their scale
        # comparable to the positional code. The article's toy numbers skip this.
        self.scale = math.sqrt(d_model) if scale else 1.0

    def forward(self, ids: torch.Tensor) -> torch.Tensor:  # [B, L] -> [B, L, d]
        return self.table(ids) * self.scale
```

```python
class PositionalEncoding(nn.Module):
    """Sinusoidal encoding: PE(pos, 2i) = sin(pos / 10000^(2i/d)), PE(pos, 2i+1) = cos(...)."""

    def __init__(self, d_model: int, max_len: int = 512, dropout: float = 0.0):
        super().__init__()
        pos = torch.arange(max_len).unsqueeze(1)                        # [max_len, 1]
        freq = torch.pow(10000.0, -torch.arange(0, d_model, 2) / d_model)  # [d/2]
        pe = torch.zeros(max_len, d_model)
        pe[:, 0::2] = torch.sin(pos * freq)
        pe[:, 1::2] = torch.cos(pos * freq)
        # buffer: saved with the model but not trained
        self.register_buffer("pe", pe)
        self.dropout = nn.Dropout(dropout)

    def forward(self, x: torch.Tensor) -> torch.Tensor:  # [B, L, d] -> [B, L, d]
        # PE[:L] has shape [L, d] and is replicated along the batch (broadcast, Ch. 3)
        return self.dropout(x + self.pe[: x.size(1)])
```

<h3>Scaled Dot-Product Attention</h3>

<p>The five operations from the Chapter 6 diagram take five lines. The mask is boolean: <code>True</code> means the pair is allowed; <code>masked_fill</code> puts −∞ into the forbidden cells before softmax. Thanks to broadcasting, one function works both with a <code>[B, 1, 1, L]</code> mask (PAD) and with a <code>[1, 1, T, T]</code> one (causal).</p>

```python
def scaled_dot_product_attention(q, k, v, mask=None):
    """
    q: [B, h, Lq, d_k]   k, v: [B, h, Lk, d_k]
    mask: bool, broadcast to [B, h, Lq, Lk]; True: the connection is allowed
    """
    d_k = q.size(-1)
    scores = q @ k.transpose(-2, -1)          # MatMul   -> [B, h, Lq, Lk]
    scores = scores / math.sqrt(d_k)          # Scale
    if mask is not None:                      # Mask (opt.): −∞ before softmax
        scores = scores.masked_fill(~mask, float("-inf"))
    weights = scores.softmax(dim=-1)          # SoftMax over keys, rows sum to 1
    return weights @ v, weights               # MatMul with V -> [B, h, Lq, d_k]
```

<h3>Multi-Head Attention</h3>

<p>The implementation does not create h separate projections: h matrices <code>[d, d_k]</code> are stored as one <code>nn.Linear(d, d)</code>, and the heads are obtained by rearranging axes: <code>[B, L, d] → [B, L, h, d_k] → [B, h, L, d_k]</code>. All heads are computed by one matrix multiplication, in parallel, as described in Chapter 7. Concat does the reverse rearrangement, and <code>W_o</code> comes after it.</p>

```python
class MultiHeadAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, dropout: float = 0.0):
        super().__init__()
        assert d_model % n_heads == 0, "d_model must be divisible by the number of heads"
        self.h, self.d_k = n_heads, d_model // n_heads
        # One Linear [d, d] = h projections [d, d_k] joined along the output
        self.w_q = nn.Linear(d_model, d_model)
        self.w_k = nn.Linear(d_model, d_model)
        self.w_v = nn.Linear(d_model, d_model)
        self.w_o = nn.Linear(d_model, d_model)
        self.dropout = nn.Dropout(dropout)
        self.weights = None  # last attention weights, for visualization

    def _split(self, x):  # [B, L, d] -> [B, h, L, d_k]
        B, L, _ = x.shape
        return x.view(B, L, self.h, self.d_k).transpose(1, 2)

    def forward(self, query, key, value, mask=None):
        # self-attention: query = key = value = x;  cross: query = decoder, key = value = memory
        q = self._split(self.w_q(query))
        k = self._split(self.w_k(key))
        v = self._split(self.w_v(value))
        z, self.weights = scaled_dot_product_attention(q, k, v, mask)  # [B, h, Lq, d_k]
        B, _, Lq, _ = z.shape
        z = z.transpose(1, 2).contiguous().view(B, Lq, self.h * self.d_k)  # Concat -> [B, Lq, d]
        return self.dropout(self.w_o(z))                                    # Wᴼ     -> [B, Lq, d]
```

<h3>Feed Forward and Add &amp; Norm</h3>

<p><code>nn.Linear</code> in PyTorch acts on the last axis, so Feed Forward is automatically applied to each position separately, with no loop and no rearranging. <code>AddNorm</code> receives the sublayer as a function, so one wrapper fits both attention with its masks and Feed Forward.</p>

```python
class FeedForward(nn.Module):
    """FFN(y) = max(0, yW₁ + b₁)W₂ + b₂, separately for each position, d -> d_ff -> d."""

    def __init__(self, d_model: int, d_ff: int, dropout: float = 0.0):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(d_model, d_ff), nn.ReLU(), nn.Dropout(dropout), nn.Linear(d_ff, d_model)
        )

    def forward(self, x):  # [B, L, d] -> [B, L, d]
        return self.net(x)
```

```python
class AddNorm(nn.Module):
    """Post-LN, as in the original: LayerNorm(x + Sublayer(x)).
    pre_ln=True gives the modern version: x + Sublayer(LayerNorm(x))."""

    def __init__(self, d_model: int, dropout: float = 0.0, pre_ln: bool = False):
        super().__init__()
        self.norm = nn.LayerNorm(d_model)  # γ, β: trainable vectors of length d
        self.dropout = nn.Dropout(dropout)
        self.pre_ln = pre_ln

    def forward(self, x, sublayer):
        if self.pre_ln:
            return x + self.dropout(sublayer(self.norm(x)))
        return self.norm(x + self.dropout(sublayer(x)))
```

<h3>Layers and stacks</h3>

<p>An encoder layer has two <code>AddNorm</code> in a row. A decoder layer has three, and in the second one the query comes from the decoder and the keys and values from <code>memory</code>. The stack is an <code>nn.ModuleList</code>: each layer is created anew, so all of them have their own weights.</p>

```python
class EncoderLayer(nn.Module):
    """Two sublayers: self-attention and Feed Forward, each in Add & Norm."""

    def __init__(self, d_model, n_heads, d_ff, dropout=0.0, pre_ln=False):
        super().__init__()
        self.self_attn = MultiHeadAttention(d_model, n_heads, dropout)
        self.ff = FeedForward(d_model, d_ff, dropout)
        self.add_norm1 = AddNorm(d_model, dropout, pre_ln)
        self.add_norm2 = AddNorm(d_model, dropout, pre_ln)

    def forward(self, x, src_mask):  # [B, L, d] -> [B, L, d]
        x = self.add_norm1(x, lambda y: self.self_attn(y, y, y, src_mask))
        return self.add_norm2(x, self.ff)
```

```python
class DecoderLayer(nn.Module):
    """Three sublayers: masked self-attention, cross-attention to the memory, Feed Forward."""

    def __init__(self, d_model, n_heads, d_ff, dropout=0.0, pre_ln=False):
        super().__init__()
        self.self_attn = MultiHeadAttention(d_model, n_heads, dropout)
        self.cross_attn = MultiHeadAttention(d_model, n_heads, dropout)
        self.ff = FeedForward(d_model, d_ff, dropout)
        self.add_norm1 = AddNorm(d_model, dropout, pre_ln)
        self.add_norm2 = AddNorm(d_model, dropout, pre_ln)
        self.add_norm3 = AddNorm(d_model, dropout, pre_ln)

    def forward(self, y, memory, tgt_mask, src_mask):  # y: [B, T, d], memory: [B, L, d]
        # "what have I already said": Q, K, V from the translation, the future is hidden
        y = self.add_norm1(y, lambda t: self.self_attn(t, t, t, tgt_mask))
        # "what was in the source": Q from the decoder, K and V from the encoder memory
        y = self.add_norm2(y, lambda t: self.cross_attn(t, memory, memory, src_mask))
        return self.add_norm3(y, self.ff)  # -> [B, T, d]
```

```python
class Encoder(nn.Module):
    def __init__(self, n_layers, d_model, n_heads, d_ff, dropout=0.0, pre_ln=False):
        super().__init__()
        # N layers of the same design but with independent weights
        self.layers = nn.ModuleList(
            EncoderLayer(d_model, n_heads, d_ff, dropout, pre_ln) for _ in range(n_layers)
        )
        # Pre-LN needs a final normalization after the stack
        self.final_norm = nn.LayerNorm(d_model) if pre_ln else nn.Identity()

    def forward(self, x, src_mask):  # -> memory Hᴺ: [B, L, d]
        for layer in self.layers:
            x = layer(x, src_mask)
        return self.final_norm(x)
```

<h3>Masks</h3>

<p>Two functions from Chapter 8. The shapes are chosen so that the mask expands to <code>[B, h, T, L]</code> without copying. For the decoder’s masked self-attention both masks are combined with <code>&amp;</code>: a pair is allowed only if the key is not PAD <em>and</em> not in the future.</p>

```python
def make_pad_mask(ids: torch.Tensor, pad_id: int) -> torch.Tensor:
    """[B, L] -> [B, 1, 1, L]: True where the key is a real token, not PAD."""
    return (ids != pad_id)[:, None, None, :]
```

```python
def make_causal_mask(T: int, device=None) -> torch.Tensor:
    """[1, 1, T, T]: lower triangle, a position sees itself and everything to the left."""
    return torch.tril(torch.ones(T, T, dtype=torch.bool, device=device))[None, None]
```

<h3>The whole model</h3>

<p><code>encode</code> and <code>decode</code> are separate because at inference the encoder is called once and the decoder at every generation step. <code>generator</code> returns logits; no softmax is needed inside the model, <code>F.cross_entropy</code> will do it. The <code>tie_weights</code> flag turns on weight tying from Chapter 10: <code>W_out</code> and the Output Embedding table become the same tensor.</p>

```python
class Transformer(nn.Module):
    def __init__(self, src_vocab, tgt_vocab, d_model=512, n_heads=8, n_layers=6, d_ff=2048,
                 dropout=0.1, pad_id=0, max_len=512, pre_ln=False, tie_weights=True):
        super().__init__()
        self.pad_id = pad_id
        self.src_embed = TokenEmbedding(src_vocab, d_model)   # Input Embedding
        self.tgt_embed = TokenEmbedding(tgt_vocab, d_model)   # Output Embedding
        self.pos = PositionalEncoding(d_model, max_len, dropout)
        self.encoder = Encoder(n_layers, d_model, n_heads, d_ff, dropout, pre_ln)
        self.decoder = Decoder(n_layers, d_model, n_heads, d_ff, dropout, pre_ln)
        self.generator = nn.Linear(d_model, tgt_vocab)         # W_out: [d, V]
        if tie_weights:  # weight tying: W_out is the transposed Output Embedding table
            self.generator.weight = self.tgt_embed.table.weight
        for p in self.parameters():
            if p.dim() > 1:
                nn.init.xavier_uniform_(p)

    def encode(self, src):                                    # [B, L] -> [B, L, d]
        src_mask = make_pad_mask(src, self.pad_id)
        return self.encoder(self.pos(self.src_embed(src)), src_mask), src_mask

    def decode(self, tgt_in, memory, src_mask):               # [B, T] -> [B, T, V]
        T = tgt_in.size(1)
        tgt_mask = make_pad_mask(tgt_in, self.pad_id) & make_causal_mask(T, tgt_in.device)
        y = self.decoder(self.pos(self.tgt_embed(tgt_in)), memory, tgt_mask, src_mask)
        return self.generator(y)                              # logits, softmax is inside the loss

    def forward(self, src, tgt_in):
        memory, src_mask = self.encode(src)
        return self.decode(tgt_in, memory, src_mask)
```

<h3>Training and generation</h3>

<p>Teacher forcing takes one line: <code>shift_right</code> puts <code>&lt;START&gt;</code> at the start of the target and drops the last token. The loss is cross-entropy over all positions at once, and <code>ignore_index</code> excludes PAD from the target. Generation is a loop in which the argmax of the last position is appended to the decoder input each time.</p>

```python
def shift_right(tgt: torch.Tensor, start_id: int):
    """Teacher forcing: target “De nada <END>” -> input “<START> De nada”."""
    return torch.cat([torch.full_like(tgt[:, :1], start_id), tgt[:, :-1]], dim=1)
```

```python
def translation_loss(logits, tgt, pad_id, label_smoothing=0.0):
    """Cross-entropy over all translation positions, PAD in the target is ignored."""
    return F.cross_entropy(logits.reshape(-1, logits.size(-1)), tgt.reshape(-1),
                           ignore_index=pad_id, label_smoothing=label_smoothing)
```

```python
@torch.no_grad()
def greedy_decode(model, src, start_id, end_id, max_len=20):
    """Inference: the encoder once, the decoder one token per step until <END>."""
    model.eval()
    memory, src_mask = model.encode(src)
    out = torch.full((src.size(0), 1), start_id, dtype=torch.long, device=src.device)
    for _ in range(max_len):
        logits = model.decode(out, memory, src_mask)          # [B, t, V]
        next_id = logits[:, -1].argmax(-1, keepdim=True)      # take only the last position
        out = torch.cat([out, next_id], dim=1)
        if (next_id == end_id).all():
            break
    return out[:, 1:]
```

<p>Toy run: ten sentence pairs, <code>d_model = 32</code>, 4 heads, 2 layers, 44 thousand parameters, 300 Adam steps on a CPU, a few seconds.</p>

```python
model = Transformer(len(src_vocab), len(tgt_vocab), d_model=32, n_heads=4, n_layers=2,
                    d_ff=64, dropout=0.1, pad_id=PAD)
print("parameters:", sum(p.numel() for p in model.parameters()))   # 43989
optimizer = torch.optim.Adam(model.parameters(), lr=2e-3, betas=(0.9, 0.98))

for step in range(1, 301):
    model.train()
    logits = model(src, tgt_in)                  # [B, T, V], all positions in one pass
    loss = translation_loss(logits, tgt, PAD, label_smoothing=0.05)
    optimizer.zero_grad()
    loss.backward()                              # the gradient p − y reaches the embeddings
    optimizer.step()
    if step in (1, 50, 100, 200, 300):
        print(f"step {step:3d}  loss {loss.item():.3f}")  # 3.677, 0.991, 0.502, 0.383, 0.387
```


<div class="worked-example">
  <div class="worked-label">How to read this</div>
  <p class="worked-reading">The loss stops at about 0.38 instead of zero. The reason is label smoothing: the target is “smeared” by 5%, and the model is not supposed to be 100% sure. The translation of “you are welcome” is correct, although the word “welcome” also appears in another sentence of the corpus: the model tells them apart by context. On a corpus like this the model memorizes rather than generalizes; the run only checks that all the blocks are connected correctly.</p>
</div>

<h3>Checking against the article</h3>

<p>The code must give exactly the numbers computed in the chapters. The script <code>check_article_numbers.py</code> plugs in the teaching data (the embeddings of “You are welcome”, the matrices W<sub>Q</sub>, W<sub>K</sub>, W<sub>V</sub> from Chapter 6, the scores from Chapter 8, the logits from Chapter 10) and compares the result with the numbers in the text.</p>

<p>All eight checks pass: <span class="math-inline" data-tex="PE(1)"></span>, <span class="math-inline" data-tex="X[1]"></span>, LayerNorm after the first addition, the attention weights and the head output for “are”, softmax without and with the mask, the causal mask, and cross-entropy 0.759.</p>

<p>The second script, <code>test_properties.py</code>, checks behavior that was described in words: extra PADs do not change the translation, a decoder position does not see future ones, and in the encoder every word affects all positions. All three checks pass.</p>


<div class="callout-yellow"><strong>What to change for a real task:</strong> a subword tokenizer (BPE or SentencePiece) instead of words, batches sorted by length, the learning rate schedule with warmup from the original paper, <code>pre_ln=True</code> for deep models, a KV cache in <code>greedy_decode</code>, and beam search instead of argmax. PyTorch also has ready-made modules: <code>nn.MultiheadAttention</code>, <code>F.scaled_dot_product_attention</code> with fast kernels, <code>nn.Transformer</code>; after this chapter you know what is inside each of them.</div>

<div class="callout"><strong>Key point:</strong> the whole architecture is assembled from five small classes. The three attention blocks are created by one class with different arguments, Add &amp; Norm is one wrapper everywhere, and the stack holds a list of identical layers with different weights.</div>

<hr>

<h2 id="recall">What you should be able to reproduce from memory</h2>

<ol class="end-list">
  <li><strong>Two embedding tables.</strong> Input Embedding for the source language, Output Embedding for the target language; the second always works with the sequence shifted right.</li>
  <li><strong>The position is added, not appended.</strong> <code>X[j] = E[token_j] + PE(j)</code>: the sum keeps the stream width that residual connections require.</li>
  <li><strong>The shape of the main path is constant.</strong> <code>[B, L, d]</code> from the first block to the last; Feed Forward expands inside but returns <code>d_model</code> at its output.</li>
  <li><strong>An encoder layer has two sublayers.</strong> Self-attention mixes positions, Feed Forward processes each position separately; both are wrapped in <code>Add &amp; Norm</code>.</li>
  <li><strong>There is one attention formula for the whole model.</strong> <span class="math-inline" data-tex="\mathrm{softmax}(QK^\top/\sqrt{d_k})\,V"></span>; only the sources of Q, K, V and the set of allowed keys differ.</li>
  <li><strong>Heads divide the width, they do not multiply the work.</strong> <code>d_k = d_model / h</code>, and concatenation plus <code>W_O</code> bring the vector back to <code>d_model</code>.</li>
  <li><strong>The mask is applied before softmax.</strong> <code>−∞</code> is added to a forbidden pair; the padding mask removes <code>PAD</code>, the causal mask hides future positions.</li>
  <li><strong>A decoder layer has three sublayers.</strong> Masked self-attention looks at what is already said, cross-attention at the encoder memory <code>H<sup>N</sup></code>, then comes Feed Forward.</li>
  <li><strong>The output is projected onto the vocabulary.</strong> Linear gives logits, softmax a distribution, and in training cross-entropy gives the gradient <code>p − y</code>.</li>
  <li><strong>The code has five basic classes.</strong> <code>TokenEmbedding</code>, <code>PositionalEncoding</code>, <code>MultiHeadAttention</code>, <code>FeedForward</code>, <code>AddNorm</code>; heads are made with <code>view</code> and <code>transpose</code>, masks are boolean tensors that broadcasting stretches to <code>[B, h, T, L]</code>.</li>
</ol>

<p>The main path of the model keeps a constant width. Information is processed in it in two ways: along the stream, when each position is recomputed on its own, and across it, when attention mixes positions with each other. Masks and the sources of Q, K, V determine which positions may mix with which.</p>

<p class="tiny">Numbers in the examples: the embeddings, IDs and weights (W<sub>Q</sub>, W<sub>K</sub>, W<sub>V</sub>, <span class="math-inline" data-tex="W_1"></span>, <span class="math-inline" data-tex="W_2"></span>, <span class="math-inline" data-tex="W^O"></span>, W_out) were set for illustration and do not come from a trained model. The positional code, attention weights, LayerNorm, head outputs, softmax and cross-entropy were computed by a script with the same formulas and the same data as in the interactives. The Feed Forward weights in Chapter 5 were chosen to reproduce the hidden layer and the FFN output for “are”; the rows You and welcome were obtained with the same LayerNorm. The scores in Chapter 8 are made up for teaching. The encoder memory in Chapters 6 and 9 was obtained after one teaching layer instead of a full stack; the training steps in Chapter 10 change only W_out and the bias. Values are rounded to three decimals, in Chapter 7 to two; the dimensions are reduced: <code>d_model</code> = 4 or 8 instead of 512, <code>d_ff</code> = 8 instead of 2048.</p>
