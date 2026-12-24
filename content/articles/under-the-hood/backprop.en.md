<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .mg { font-family: Helvetica, Arial, sans-serif; }
  .mg .cap { font-size: 13px; fill: #5E5850; }
  .mg .mm { font-size: 12px; fill: #5E5850; }
  .mg .legend { font-size: 13px; fill: #5E5850; }
  .mx .mx-c { cursor: pointer; outline: none; }
  .mx .mx-c:hover rect { stroke-width: 2.2; }
  .mx .mx-c:focus-visible rect { stroke: #D83BB9; stroke-width: 2.6; }
  .mx .is-focus .mx-c rect { stroke-width: 2.2; }
  .mx .is-src rect { stroke: #D83BB9; stroke-width: 2.6; }
  .mx .is-pick rect { fill: #FBE6F7; stroke: #D83BB9; stroke-width: 3; }
  .mx .mx-a { animation: mxPop .35s ease-out both; animation-delay: var(--d, 0s); transform-box: fill-box; transform-origin: center; }
  .mx .mx-flash { animation: mxFlash var(--t, 1.8s) linear var(--d, 0s) both; pointer-events: none; }
  .mx .mx-fly { animation: mxFly var(--t, 1s) ease-in-out var(--d, 0s) both; }
  .mx .mx-merge { animation: mxMerge var(--t, .8s) ease-in var(--d, 0s) both; pointer-events: none; }
  @keyframes mxPop { from { opacity: 0; transform: scale(.7); } to { opacity: 1; transform: none; } }
  @keyframes mxFlash { 0% { opacity: 0; } 8%, 92% { opacity: 1; } 100% { opacity: 0; } }
  @keyframes mxFly { from { transform: translate(var(--dx), var(--dy)); } to { transform: none; } }
  @keyframes mxMerge { from { transform: none; opacity: 1; } to { transform: translate(var(--dx), var(--dy)); opacity: 0; } }
  @media (prefers-reduced-motion: reduce) {
    .mx .mx-a, .mx .mx-fly { animation: none; }
    .mx .mx-flash, .mx .mx-merge { display: none; }
  }
  .prose .mx-why { min-height: 76px; padding: 8px 14px; border-top: 1px solid #E5E1D8; color: #111111; background: #FFFFFF; display: flex; align-items: center; justify-content: center; text-align: center; font-size: 15px; overflow-x: auto; }
  .prose .mx-why-hint { font-size: 14px; color: #5E5850; }
  .prose .bp-live { border: 1px solid var(--border); border-radius: 16px; padding: 18px 20px; margin: 26px 0; background: var(--bg-elev); }
  .prose .bp-live-figure { margin-top: 14px; background: #FFFFFF; border: 1px solid #E0DDD3; border-radius: 10px; color: #111111; }
  .prose .bp-live-figure svg { display: block; width: 100%; height: auto; font-family: Helvetica, Arial, sans-serif; touch-action: pan-y; }
  .prose .bp-chips { display: flex; flex-wrap: wrap; gap: 6px; }
  .prose .bp-chip { font: inherit; font-size: 13px; color: var(--text); background: transparent; border: 1px solid var(--border); border-radius: 999px; padding: 3px 11px; cursor: pointer; }
  .prose .bp-chip:hover { border-color: #C29E08; }
  .prose .bp-chip.is-on { border-color: #C29E08; background: rgba(194, 158, 8, .16); font-weight: 700; }
  .prose .bp-controls { display: flex; flex-wrap: wrap; align-items: flex-end; gap: 14px 22px; margin-top: 16px; }
  .prose .bp-control { flex: 1 1 240px; }
  .prose .bp-control label { display: flex; justify-content: space-between; gap: 10px; font-size: 14px; color: var(--text-muted); margin-bottom: 6px; }
  .prose .bp-control output { font-variant-numeric: tabular-nums; font-weight: 700; color: var(--text); }
  .prose .bp-control input[type=range] { width: 100%; accent-color: #C29E08; }
  .prose .bp-buttons { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
  .prose .bp-btn { font: inherit; font-size: 14px; font-weight: 700; color: var(--text); background: var(--bg-elev); border: 1px solid var(--accent); border-radius: 9px; padding: 6px 14px; cursor: pointer; }
  .prose .bp-btn:hover { background: var(--accent); color: var(--bg-elev); }
  .prose .bp-routes { margin-top: 12px; border: 1px solid var(--border); border-radius: 10px; }
  .prose .bp-route { display: grid; grid-template-columns: 112px minmax(0, 1fr); align-items: center; gap: 8px; padding: 7px 10px; border-top: 1px solid var(--border-soft); font-size: 13.5px; }
  .prose .bp-route:first-child { border-top: none; }
  .prose .bp-route-name { font-size: 13px; color: var(--text-muted); }
  .prose .bp-route-math { overflow-x: auto; text-align: center; }
  .prose .bp-route.is-total { background: rgba(195, 11, 10, .06); }
  .prose .bp-route.is-total .bp-route-name { color: var(--text); font-weight: 700; }
  .prose .bp-two { display: grid; grid-template-columns: minmax(0, 3fr) minmax(0, 2fr); gap: 14px; align-items: stretch; }
  .prose .bp-two .bp-metrics { margin-top: 14px; grid-template-columns: 1fr; align-content: stretch; }
  .prose .bp-metrics { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 10px; margin-top: 14px; }
  .prose .bp-metric { border: 1px solid var(--border); border-radius: 10px; padding: 7px 10px; }
  .prose .bp-metric span { display: block; font-size: 12px; color: var(--text-muted); line-height: 1.3; }
  .prose .bp-metric strong { font-size: 15.5px; font-variant-numeric: tabular-nums; }
  .prose .bp-metrics-5 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .prose .bp-status { margin: 10px 0 0; font-size: 14px; color: var(--text-muted); min-height: 21px; }
  @media (max-width: 620px) {
    .prose .bp-two { grid-template-columns: minmax(0, 1fr); }
    .prose .bp-route { grid-template-columns: minmax(0, 1fr); }
  }
</style>

<p class="lead">
  To find out how the total error depends on a particular parameter, follow the arrows of the diagram from the error to that parameter and multiply what is written on each segment of the path. This is what backprop does. Its other details answer two questions: how to avoid computing the same thing twice, and how to pack the result into matrices.
</p>

<p>
  We start with the chain rule in a picture: we build a computational graph from the bottom up on a small numerical example, and then replace the node names in the same graph with <span class="math-inline" data-tex="x"></span>, <span class="math-inline" data-tex="w"></span>, <span class="math-inline" data-tex="z"></span>, <span class="math-inline" data-tex="h"></span> and <span class="math-inline" data-tex="E"></span>. This gives us a neuron, and the reasoning stays the same. Then we derive the gradients <strong>for all the parameters</strong> of a 2-2-2 network in the same way: eight weights and four biases, each written out explicitly.
</p>

<div class="callout-blue">
  <strong>How the interactives work:</strong> each formula stands above the column it belongs to: <span class="math-inline" data-tex="\mathbf z^{(1)} = \mathbf W^{(1)}\mathbf x^{(0)} + \mathbf b^{(1)}"></span> above the summing nodes, <span class="math-inline" data-tex="\mathbf h^{(1)} = \sigma (\mathbf z^{(1)})"></span> above the activations. The notes accumulate, so by the end of a scene you see the whole pass. The cell-by-cell expansion of the matrices is in the step description below the diagram, and a caption under the diagram itself gives the shapes of the layer’s parameters. The weight <span class="math-inline" data-tex="W^{(\ell)}_{ij}"></span> on a connection leads from neuron <span class="math-inline" data-tex="j"></span> to neuron <span class="math-inline" data-tex="i"></span>. The graphs in Part 1 grow <strong>from the bottom up</strong>: the input is at the bottom, the result is at the top, and the red labels on the edges show derivatives.
</div>

<div class="callout-yellow">
  <strong>Every derivation is shown twice.</strong> First comes a scene in variables, and right below it a scene in numbers with the same steps and the same highlighting. The matrix notation used in framework code comes at the end of the part and in two matrix scenes: there you can click any cell with a number and see how it is computed.
</div>

<div class="semantic-key" aria-label="Color key of the article">
  <span><i style="background:#5E5850"></i>forward pass: forward arrows</span> <span><i style="background:#C30B0A"></i>backward pass: backward arrows and derivatives</span> <span><i style="background:#C29E08"></i>trainable parameters</span> <span><i style="background:#73B222"></i>what the model computed</span> <span><i style="background:#3576C0"></i>input and target</span>
</div>



## Part 1. The chain rule: the only tool we need

<p>
  Backprop uses one mathematical tool: the rule for differentiating a composite function, also called the chain rule. Beyond it, the algorithm has no clever optimization and no special theory for neural networks, so we start with this rule.
</p>

### The derivative as a transfer coefficient

<p>
  For backprop, the derivative answers one question: <strong>if we shift the input by a small amount, how much will the output shift?</strong> We shifted <span class="math-inline" data-tex="u"></span> by 0.001 and the output shifted by 0.028, so the transfer coefficient is 28.
</p>

<div class="math-display" data-tex="\Delta s \;\approx\; \frac{ds}{du}\cdot \Delta u"></div>

<p>
  Suppose there is an intermediate quantity between the input and the output: <span class="math-inline" data-tex="u"></span> moves <span class="math-inline" data-tex="v"></span>, and <span class="math-inline" data-tex="v"></span> moves <span class="math-inline" data-tex="s"></span>. If the first link passes the shift on with coefficient 2 and the second with coefficient 14, the input moves the output 28 times as much. The coefficients are <em>multiplied</em>: this is the chain rule.
</p>

<div class="math-display" data-tex="\frac{ds}{du} \;=\; \frac{ds}{dv}\cdot\frac{dv}{du}"></div>

<div class="callout-blue">
  <strong>Why multiplication.</strong> The shift <span class="math-inline" data-tex="\Delta u"></span> first turns into <span class="math-inline" data-tex="\Delta v = 2\cdot \Delta u"></span>, and that shift turns into <span class="math-inline" data-tex="\Delta s = 14\cdot \Delta v = 14\cdot 2\cdot \Delta u"></span>. The factors accumulate along the path one after another, because each link works with the result of the previous one.
</div>

### At a fork, the contributions add up

<p>
  The second rule is needed when the input affects the result in several ways at once: for example, the same <span class="math-inline" data-tex="u"></span> appears in both the first factor and the second. Then a shift of <span class="math-inline" data-tex="u"></span> acts through <em>both</em> routes, and their effects add up.
</p>

<div class="math-display" data-tex="\frac{ds}{du} \;=\; \sum_{k} \frac{\partial s}{\partial v_k}\cdot\frac{dv_k}{du}"></div>

<p>
  There will be no other rules in this article: from here on, only the length of the paths and the width of the forks grow.
</p>

### Interactive 1 · the graph is built from the bottom up

<p>
  Take an expression that is awkward to differentiate directly. We cut it into elementary operations, build a graph from them bottom to top, run a number through the graph, and then go back from top to bottom, multiplying what is written on the edges.
</p>

<div class="stage" id="stageGraph" tabindex="0">
  <div class="stage-figure">
<svg id="gb" viewBox="0 0 960 660" role="img" aria-label="The computational graph is built from the bottom up, then the derivative is read along the paths">
  <style>
    #gb { font-family: Helvetica, Arial, sans-serif; }
    #gb .cap { font-size: 14px; fill: #5E5850; }
    #gb .nd { fill: #FFFFFF; stroke: #3576C0; stroke-width: 2; }
    #gb .ndr { fill: #F0FAF0; stroke: #73B222; stroke-width: 2; }
    #gb .nl { font-size: 17px; fill: #111111; }
    #gb .nv { font-size: 15px; fill: #3576C0; font-weight: 700; }
    #gb .ed { stroke: #9FBEE0; stroke-width: 2.4; fill: none; }
    #gb .hp { stroke: #C30B0A; stroke-width: 6; fill: none; opacity: .32; stroke-linecap: round; }
    #gb .dl { font-size: 13px; fill: #C30B0A; }
    #gb .card { fill: #FFFFFF; stroke: #E0DACE; stroke-width: 1.5; }
    #gb .ct { font-size: 13px; fill: #5E5850; }
    #gb .note { font-size: 14px; }
    #gb .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="gb-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9FBEE0"/>
    </marker>
  </defs>

  <foreignObject x="40" y="8.96" width="880" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;text-align:left;justify-content:flex-start"><span>The expression to differentiate with respect to <span data-tex="u"></span></span></div></foreignObject>

  <g data-key="expr">
    <foreignObject x="40" y="44" width="520" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="s = \bigl(3u\,(u+1)\bigr)^{2}, \qquad u = 1"></div>
    </foreignObject>
  </g>

  <g data-key="nu">
    <rect x="250" y="492" width="170" height="58" rx="12" class="nd"/>
    <foreignObject x="275" y="489.88" width="120" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span>input <span data-tex="u"></span></span></div></foreignObject>
  </g>

  <g data-key="n1">
    <line x1="315" y1="492" x2="222" y2="434" class="ed" marker-end="url(#gb-arw)"/>
    <line x1="355" y1="492" x2="448" y2="434" class="ed" marker-end="url(#gb-arw)"/>
    <rect x="110" y="372" width="170" height="58" rx="12" class="nd"/>
    <rect x="390" y="372" width="170" height="58" rx="12" class="nd"/>
    <foreignObject x="125.5" y="369.88" width="139" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="p = u + 1"></div></foreignObject>
    <foreignObject x="415" y="369.88" width="120" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="q = 3u"></div></foreignObject>
  </g>

  <g data-key="n2">
    <line x1="222" y1="372" x2="315" y2="314" class="ed" marker-end="url(#gb-arw)"/>
    <line x1="448" y1="372" x2="355" y2="314" class="ed" marker-end="url(#gb-arw)"/>
    <rect x="250" y="252" width="170" height="58" rx="12" class="nd"/>
    <foreignObject x="265.5" y="249.88" width="139" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="r = p \cdot  q"></div></foreignObject>
  </g>

  <g data-key="n3">
    <line x1="335" y1="252" x2="335" y2="194" class="ed" marker-end="url(#gb-arw)"/>
    <rect x="250" y="132" width="170" height="58" rx="12" class="ndr"/>
    <foreignObject x="275" y="129.88" width="120" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="s = r^{2}"></div></foreignObject>
  </g>

  <g data-key="vl" data-only="1">
    <foreignObject x="275" y="514.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="u = 1"></div></foreignObject>
    <foreignObject x="135" y="394.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="p = 2"></div></foreignObject>
    <foreignObject x="415" y="394.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="q = 3"></div></foreignObject>
    <foreignObject x="275" y="274.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="r = 6"></div></foreignObject>
    <foreignObject x="275" y="154.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="s = 36"></div></foreignObject>
  </g>

  <g data-key="dr" data-only="1">
    <foreignObject x="79" y="430.32" width="139" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:right;justify-content:flex-end" data-tex="dp/du = 1"></div></foreignObject>
    <foreignObject x="452" y="430.32" width="139" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="dq/du = 3"></div></foreignObject>
    <foreignObject x="69" y="314.32" width="183" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:right;justify-content:flex-end" data-tex="\partial r/\partial p = q = 3"></div></foreignObject>
    <foreignObject x="418" y="314.32" width="183" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="\partial r/\partial q = p = 2"></div></foreignObject>
    <foreignObject x="352" y="204.32" width="205" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="ds/dr = 2r = 12"></div></foreignObject>
  </g>

  <g data-key="p1" data-only="1">
    <line x1="315" y1="492" x2="222" y2="434" class="hp"/>
    <line x1="222" y1="372" x2="315" y2="314" class="hp"/>
    <line x1="335" y1="252" x2="335" y2="194" class="hp"/>
    <rect x="600" y="132" width="340" height="80" rx="12" class="card"/>
    <foreignObject x="616" y="134.32" width="271" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;text-align:left;justify-content:flex-start"><span>Path 1: <span data-tex="u"></span> → <span data-tex="p"></span> → <span data-tex="r"></span> → <span data-tex="s"></span></span></div></foreignObject>
    <foreignObject x="612" y="162" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="12 \cdot 3 \cdot 1 = 36"></div>
    </foreignObject>
  </g>

  <g data-key="p2" data-only="1">
    <line x1="355" y1="492" x2="448" y2="434" class="hp" stroke-dasharray="10 7"/>
    <line x1="448" y1="372" x2="355" y2="314" class="hp" stroke-dasharray="10 7"/>
    <rect x="600" y="232" width="340" height="80" rx="12" class="card"/>
    <foreignObject x="616" y="234.32" width="271" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;text-align:left;justify-content:flex-start"><span>Path 2: <span data-tex="u"></span> → <span data-tex="q"></span> → <span data-tex="r"></span> → <span data-tex="s"></span></span></div></foreignObject>
    <foreignObject x="612" y="262" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="12 \cdot 2 \cdot 3 = 72"></div>
    </foreignObject>
  </g>

  <g data-key="sm" data-only="1">
    <rect x="600" y="332" width="340" height="80" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
    <text x="616" y="356" class="ct">Sum over paths</text>
    <foreignObject x="612" y="362" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\frac{ds}{du} = 36 + 72 = 108"></div>
    </foreignObject>
  </g>

  <g data-key="ck" data-only="1">
    <rect x="600" y="432" width="340" height="80" rx="12" class="card"/>
    <text x="616" y="456" class="ct">Direct check</text>
    <foreignObject x="612" y="462" width="316" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="18u(u+1)(2u+1)\big|_{u=1} = 108"></div>
    </foreignObject>
  </g>

  <g data-key="nb" data-only="1">
    <rect x="40" y="576" width="880" height="44" rx="9" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
    <foreignObject x="40" y="579.96" width="880" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400;text-align:center;justify-content:center"><span>A neural network is built the same way: the nodes are <span data-tex="z"></span> and <span data-tex="h"></span>, and the error <span data-tex="E"></span> plays the role of <span data-tex="s"></span></span></div></foreignObject>
  </g>

  <text x="40" y="644" class="legend">blue: nodes and forward pass values · red: local derivatives and paths · green: result</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="expr nu" data-focus="nu">
      <div class="step-kicker">Step 1 · foundation</div>
      <h4>We start at the bottom, with the input</h4>
      <p>At the bottom of the graph is the variable we will differentiate with respect to: <span class="math-inline" data-tex="u"></span>. Everything else will grow above it.</p>
      <p>There is one building rule: <strong>each node holds one elementary operation</strong> whose derivative you know by heart. The more complex the expression, the more nodes there are, but the formulas in them stay simple.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1" data-focus="n1">
      <div class="step-kicker">Step 2 · first level</div>
      <h4>Two arrows leave the input: this is a fork</h4>
      <p>Inside <span class="math-inline" data-tex="3u(u+1)"></span> the quantity <span class="math-inline" data-tex="u"></span> is used twice: once in the bracket <span class="math-inline" data-tex="u + 1"></span> and once in the factor <span class="math-inline" data-tex="3u"></span>. We name these pieces <span class="math-inline" data-tex="p"></span> and <span class="math-inline" data-tex="q"></span>.</p>
      <p>The fork follows from the expression itself. In a network it appears for the same reason: the output of one neuron goes to several neurons of the next layer.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2" data-focus="n2">
      <div class="step-kicker">Step 3 · merging</div>
      <h4>The branches meet again in one node</h4>
      <p>The node <span class="math-inline" data-tex="r = p \cdot  q"></span> takes both branches. It does not know that <span class="math-inline" data-tex="p"></span> and <span class="math-inline" data-tex="q"></span> grew from a common root: it only multiplies its two inputs.</p>
      <p>This is why differentiation can be automated: each node only needs to know its own operation and its own inputs.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3" data-focus="n3">
      <div class="step-kicker">Step 4 · top node</div>
      <h4>The graph is complete: four operations instead of one long formula</h4>
      <p>The last node squares <span class="math-inline" data-tex="r"></span>. At the top of the graph is the quantity whose derivative we are looking for. In a network, the error will take its place.</p>
      <p>All the derivatives in the graph are simple: add one, multiply by three, multiply two numbers, square.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl" data-focus="vl">
      <div class="step-kicker">Step 5 · forward pass</div>
      <h4>We send a number up the graph and remember everything</h4>
      <p>With <span class="math-inline" data-tex="u = 1"></span> we get <span class="math-inline" data-tex="p = 2"></span>, <span class="math-inline" data-tex="q = 3"></span>, <span class="math-inline" data-tex="r = 6"></span> and <span class="math-inline" data-tex="s = 36"></span>. The values are computed in the same order in which the graph was built: from the bottom up.</p>
      <p>We do not throw the intermediate numbers away: in the next step the derivatives will be expressed through them. Networks store activations for the same reason.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr" data-focus="dr">
      <div class="step-kicker">Step 6 · local derivatives</div>
      <h4>We write one small number on each edge</h4>
      <p>The edge <span class="math-inline" data-tex="u \to  p"></span>: the derivative of the sum is 1. The edge <span class="math-inline" data-tex="u \to  q"></span>: 3. For multiplication, the derivative with respect to one input equals the other input, so <span class="math-inline" data-tex="\partial r/\partial p = q = 3"></span> and <span class="math-inline" data-tex="\partial r/\partial q = p = 2"></span>. At the top, <span class="math-inline" data-tex="ds/dr = 2r = 12"></span>.</p>
      <p>Each number is <em>local</em>: to compute it, you only need the operation in the node and the values saved during the forward pass.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr p1" data-focus="p1">
      <div class="step-kicker">Step 7 · first route</div>
      <h4>We go from top to bottom and multiply what is on the edges</h4>
      <p>The route <span class="math-inline" data-tex="u \to  p \to  r \to  s"></span> consists of three edges with the numbers 1, 3 and
      12. Multiply them: 12 · 3 · 1 = 36. This is the contribution of <em>one</em> route from <span class="math-inline" data-tex="u"></span> to <span class="math-inline" data-tex="s"></span>.</p>
      <p>Values go up, derivatives are read going down. Hence the name: backpropagation.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr p1 p2" data-focus="p2">
      <div class="step-kicker">Step 8 · second route</div>
      <h4>The second path is computed the same way</h4>
      <p>The route <span class="math-inline" data-tex="u \to  q \to  r \to  s"></span> gives 12 · 2 · 3 = 72. The top edge <span class="math-inline" data-tex="r \to  s"></span> belongs to both routes: we computed its derivative once and use it twice.</p>
      <p>This is where backprop gets its speed: the shared segments of a path are not recomputed for each parameter.</p>
    </div>
    <div class="step-panel" data-on="expr nu n1 n2 n3 vl dr p1 p2 sm ck nb" data-focus="sm ck">
      <div class="step-kicker">Step 9 · sum and check</div>
      <h4>We add the routes and compare with direct differentiation</h4>
      <div class="worked-example">
        <div class="worked-label">Numerical example · two ways to get one answer</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Along the graph and directly</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">via p</div>
            <div class="math-display worked-trace-math" data-tex="12 \cdot 3 \cdot 1 = 36"></div>
            <div class="worked-trace-note">derivatives along the first route</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">via q</div>
            <div class="math-display worked-trace-math" data-tex="12 \cdot 2 \cdot 3 = 72"></div>
            <div class="worked-trace-note">the same along the second route</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">directly</div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} s = 9u^{2}(u+1)^{2} \\ \frac{ds}{du} = 18u(u+1)(2u+1) = 108 \end{gathered}"></div>
            <div class="worked-trace-note">we expanded the brackets and differentiated as usual</div>
          </div>
        </div>
        <p class="worked-reading">36 + 72 = 108, and direct differentiation gives the same. The sum over paths is exact, it is not an approximation. Following the graph is mechanical, while the direct way requires care with the brackets.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### Interactive 2 · a neuron as the same chain

<p>
  Now we move on to a neuron. Only the node names in the graph above change, there is no new math.
</p>

<table class="shape-table">
  <tr><th>In the graph from Interactive 1</th><th>In a neuron</th><th>What is on the edge</th></tr>
  <tr><td>input <span class="math-inline" data-tex="u"></span></td><td>input <span class="math-inline" data-tex="x"></span> and parameters <span class="math-inline" data-tex="w"></span>, <span class="math-inline" data-tex="b"></span></td><td>what we differentiate with respect to</td></tr>
  <tr><td>intermediate node <span class="math-inline" data-tex="r"></span></td><td>summing node <span class="math-inline" data-tex="z = wx + b"></span></td><td><span class="math-inline" data-tex="\partial z/\partial w = x"></span></td></tr>
  <tr><td>one more node</td><td>activation <span class="math-inline" data-tex="h = \sigma (z)"></span></td><td><span class="math-inline" data-tex="\partial h/\partial z = h(1 - h)"></span></td></tr>
  <tr><td>top node <span class="math-inline" data-tex="s"></span></td><td>error <span class="math-inline" data-tex="E = (h - y)^{2}"></span></td><td><span class="math-inline" data-tex="\partial E/\partial h = 2(h - y)"></span></td></tr>
</table>

<p>
  Take one neuron with one input: <span class="math-inline" data-tex="x = 0.5"></span>, weight <span class="math-inline" data-tex="w = 0.4"></span>, bias <span class="math-inline" data-tex="b = 0.1"></span>, correct answer <span class="math-inline" data-tex="y = 1"></span>. Backprop answers the question: <strong>how much will the error change if we nudge the weight?</strong>
</p>

<div class="stage" id="stageNeuron" tabindex="0">
  <div class="stage-figure">
<svg id="nc" viewBox="0 0 960 700" role="img" aria-label="A neuron as a chain of nodes: input, summing node, activation, error, and the derivative with respect to the weight along the chain">
  <style>
    #nc { font-family: Helvetica, Arial, sans-serif; }
    #nc .cap { font-size: 14px; fill: #5E5850; }
    #nc .nd { fill: #FFFFFF; stroke: #3576C0; stroke-width: 2; }
    #nc .np { fill: #FFFBEB; stroke: #C29E08; stroke-width: 2; }
    #nc .ne { fill: #FFF2F2; stroke: #C30B0A; stroke-width: 2; }
    #nc .nl { font-size: 17px; fill: #111111; }
    #nc .ns { font-size: 15px; fill: #111111; }
    #nc .nv { font-size: 15px; fill: #3576C0; font-weight: 700; }
    #nc .ed { stroke: #9FBEE0; stroke-width: 2.4; fill: none; }
    #nc .dl { font-size: 13px; fill: #C30B0A; }
    #nc .card { fill: #FFFFFF; stroke: #E0DACE; stroke-width: 1.5; }
    #nc .ct { font-size: 13px; fill: #5E5850; }
    #nc .note { font-size: 14px; }
    #nc .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="nc-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9FBEE0"/>
    </marker>
  </defs>

  <text x="40" y="32" class="cap">One neuron split into elementary nodes</text>

  <g data-key="ex">
    <foreignObject x="40" y="44" width="560" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-md" data-tex="z = wx + b,\quad h = \sigma(z),\quad E = (h-y)^{2}"></div>
    </foreignObject>
  </g>

  <g data-key="gr">
    <line x1="170" y1="456" x2="285" y2="406" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="330" y1="456" x2="330" y2="406" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="490" y1="456" x2="375" y2="406" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="330" y1="344" x2="330" y2="294" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="330" y1="232" x2="330" y2="182" class="ed" marker-end="url(#nc-arw)"/>
    <line x1="470" y1="149" x2="449" y2="149" class="ed" marker-end="url(#nc-arw)"/>
    <rect x="110" y="456" width="120" height="58" rx="12" class="nd"/>
    <rect x="270" y="456" width="120" height="58" rx="12" class="np"/>
    <rect x="430" y="456" width="120" height="58" rx="12" class="np"/>
    <rect x="215" y="344" width="230" height="58" rx="12" class="nd"/>
    <rect x="215" y="232" width="230" height="58" rx="12" class="nd"/>
    <rect x="215" y="120" width="230" height="58" rx="12" class="ne"/>
    <rect x="470" y="120" width="120" height="58" rx="12" class="nd"/>
    <foreignObject x="110" y="456.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span>input <span data-tex="x"></span></span></div></foreignObject>
    <foreignObject x="270" y="456.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span>weight <span data-tex="w"></span></span></div></foreignObject>
    <foreignObject x="415" y="456.6" width="150" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span>bias <span data-tex="b"></span></span></div></foreignObject>
    <foreignObject x="255" y="341.88" width="150" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="z = wx + b"></div></foreignObject>
    <foreignObject x="266" y="229.88" width="128" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="h = \sigma (z)"></div></foreignObject>
    <foreignObject x="244" y="117.88" width="172" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#111111;font-weight:400;text-align:center;justify-content:center" data-tex="E = (h - y)^{2}"></div></foreignObject>
    <foreignObject x="470" y="120.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;text-align:center;justify-content:center"><span>target <span data-tex="y"></span></span></div></foreignObject>
  </g>

  <g data-key="vl" data-only="1">
    <text x="170" y="503" class="nv" text-anchor="middle">0.5</text>
    <text x="330" y="503" class="nv" text-anchor="middle">0.4</text>
    <text x="490" y="503" class="nv" text-anchor="middle">0.1</text>
    <foreignObject x="270" y="366.6" width="120" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="z = 0.3"></div></foreignObject>
    <foreignObject x="255" y="254.6" width="150" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="h = 0.5744"></div></foreignObject>
    <foreignObject x="255" y="142.6" width="150" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#3576C0;font-weight:700;text-align:center;justify-content:center" data-tex="E = 0.1811"></div></foreignObject>
    <text x="530" y="167" class="nv" text-anchor="middle">1</text>
  </g>

  <g data-key="d1" data-only="1">
    <foreignObject x="352" y="184.32" width="326" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="\partial E/\partial h = 2(h - y) = -0.8511"></div></foreignObject>
  </g>

  <g data-key="d2" data-only="1">
    <foreignObject x="352" y="296.32" width="315" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:left;justify-content:flex-start" data-tex="\partial h/\partial z = h(1 - h) = 0.2445"></div></foreignObject>
  </g>

  <g data-key="dp" data-only="1">
    <foreignObject x="67.5" y="512.32" width="205" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:center;justify-content:center" data-tex="\partial z/\partial x = w = 0.4"></div></foreignObject>
    <foreignObject x="227.5" y="512.32" width="205" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:center;justify-content:center" data-tex="\partial z/\partial w = x = 0.5"></div></foreignObject>
    <foreignObject x="420.5" y="512.32" width="139" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400;text-align:center;justify-content:center" data-tex="\partial z/\partial b = 1"></div></foreignObject>
  </g>

  <g data-key="dl" data-only="1">
    <rect x="610" y="224" width="330" height="86" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
    <text x="626" y="248" class="ct">Error signal at the sum</text>
    <foreignObject x="622" y="254" width="306" height="46">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\delta = \frac{\partial E}{\partial z} = -0.8511 \cdot 0.2445 = -0.2081"></div>
    </foreignObject>
  </g>

  <g data-key="cg" data-only="1">
    <rect x="610" y="326" width="330" height="104" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
    <text x="626" y="350" class="ct">Parameter gradients</text>
    <foreignObject x="622" y="356" width="306" height="34">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\partial E/\partial w = \delta\,x = -0.1040"></div>
    </foreignObject>
    <foreignObject x="622" y="390" width="306" height="34">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\partial E/\partial b = \delta = -0.2081"></div>
    </foreignObject>
  </g>

  <g data-key="ck" data-only="1">
    <rect x="610" y="446" width="330" height="80" rx="12" class="card"/>
    <text x="626" y="470" class="ct">Finite difference check</text>
    <foreignObject x="622" y="476" width="306" height="40">
      <div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-sm" data-tex="\frac{E(w+\varepsilon)-E(w-\varepsilon)}{2\varepsilon} = -0.1040"></div>
    </foreignObject>
  </g>

  <g data-key="nb" data-only="1">
    <rect x="40" y="590" width="880" height="48" rx="9" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
    <foreignObject x="40" y="595.96" width="880" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#A30908;font-weight:400;text-align:center;justify-content:center"><span><span data-tex="h(1-h)"></span> is at most 0.25: each layer multiplies the gradient passing through it by a small number</span></div></foreignObject>
  </g>

  <foreignObject x="40" y="650.32" width="880" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400;text-align:left;justify-content:flex-start"><span>blue: data and values · yellow: parameters · red: error, derivatives, signal <span data-tex="\delta"></span></span></div></foreignObject>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="ex gr" data-focus="gr">
      <div class="step-kicker">Step 1 · the same bottom-up construction</div>
      <h4>A neuron as a chain of three operations</h4>
      <p>At the bottom are the input and the parameters, above them the summing node <span class="math-inline" data-tex="z"></span>, above it the nonlinearity <span class="math-inline" data-tex="h"></span>, and at the top the error <span class="math-inline" data-tex="E"></span>, which compares the prediction with the target <span class="math-inline" data-tex="y"></span>.</p>
      <p>The structure is the same as in the first interactive, but instead of a fork there is a long vertical chain. Branching will return when there are several neurons.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl" data-focus="vl">
      <div class="step-kicker">Step 2 · forward pass</div>
      <h4>We compute from the bottom up and save every value</h4>
      <p><span class="math-inline" data-tex="z = 0.4 \cdot  0.5 + 0.1 = 0.3"></span>, then <span class="math-inline" data-tex="h = \sigma (0.3) = 0.5744"></span>, then <span class="math-inline" data-tex="E = (0.5744 - 1)^{2} = 0.1811"></span>.</p>
      <p>The neuron predicted 0.57 instead of 1. The backward pass finds out in which direction to change <span class="math-inline" data-tex="w"></span> and <span class="math-inline" data-tex="b"></span> to make 0.1811 smaller.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1" data-focus="d1">
      <div class="step-kicker">Step 3 · top link</div>
      <h4>How sensitive the error is to the prediction</h4>
      <p><span class="math-inline" data-tex="E = (h - y)^{2}"></span>, so <span class="math-inline" data-tex="\partial E/\partial h = 2(h - y) = -0.8511"></span>. The minus sign means that <em>increasing</em> the prediction <em>decreases</em> the error: we are still short of the target.</p>
      <p>The backward pass starts here: with the derivative of the error with respect to the prediction.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2" data-focus="d2">
      <div class="step-kicker">Step 4 · second link</div>
      <h4>The derivative of the sigmoid is expressed through a value we already have</h4>
      <p>For the sigmoid, <span class="math-inline" data-tex="\partial h/\partial z = h(1 - h)"></span>. The value <span class="math-inline" data-tex="h = 0.5744"></span> is already in memory from the forward pass, so <span class="math-inline" data-tex="0.5744 \cdot  0.4256 = 0.2445"></span>.</p>
      <p>This is why frameworks store activations: without them, the backward pass would have to start by repeating the forward pass.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl" data-focus="dl">
      <div class="step-kicker">Step 5 · combining two links</div>
      <h4>We multiply the top two edges and name the result</h4>
      <p><span class="math-inline" data-tex="\delta  = \partial E/\partial z = (-0.8511) \cdot  0.2445 = -0.2081"></span>. This is the chain rule: two transfer coefficients in a row.</p>
      <p>The quantity <span class="math-inline" data-tex="\delta"></span> is called the error signal at the summing node. It is needed for the weight, for the bias and for the input, so it is computed once and reused.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl dp" data-focus="dp">
      <div class="step-kicker">Step 6 · bottom edges</div>
      <h4>Derivatives of the summing node</h4>
      <p><span class="math-inline" data-tex="z = wx + b"></span> is linear, so <span class="math-inline" data-tex="\partial z/\partial w = x"></span>, <span class="math-inline" data-tex="\partial z/\partial b = 1"></span>, <span class="math-inline" data-tex="\partial z/\partial x = w"></span>. All these numbers are already on the diagram.</p>
      <p>The derivative with respect to the weight equals the input, and the derivative with respect to the input equals the weight. Later this will give us the matrix transpose.</p>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl dp cg" data-focus="cg">
      <div class="step-kicker">Step 7 · gradients</div>
      <h4>Parameter gradient = error signal × what came in along the edge</h4>
      <div class="worked-example">
        <div class="worked-label">Numerical example · one neuron, x = 0.5, w = 0.4, b = 0.1, y = 1</div>
        <div class="worked-trace">
          <div class="worked-trace-title">The whole chain</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">weight</div>
            <div class="math-display worked-trace-math" data-tex="\frac{\partial E}{\partial w} = (-0.8511)\cdot 0.2445 \cdot 0.5 = -0.1040"></div>
            <div class="worked-trace-note">the three edges of the path E → h → z → w, multiplied one after another</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">bias</div>
            <div class="math-display worked-trace-math" data-tex="\frac{\partial E}{\partial b} = \delta \cdot 1 = -0.2081"></div>
            <div class="worked-trace-note">the last edge equals one, so the gradient equals δ</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">input</div>
            <div class="math-display worked-trace-math" data-tex="\frac{\partial E}{\partial x} = \delta \cdot w = -0.0832"></div>
            <div class="worked-trace-note">this number will travel further down, to the previous layer</div>
          </div>
        </div>
        <p class="worked-reading">The gradient for the weight is negative, so increasing <span class="math-inline" data-tex="w"></span> decreases the error, and the descent step will move the weight up. It is half the gradient for the bias, because the input is <span class="math-inline" data-tex="x = 0.5"></span>: the smaller the input on an edge, the smaller the gradient of that weight.</p>
      </div>
    </div>
    <div class="step-panel" data-on="ex gr vl d1 d2 dl dp cg ck nb" data-focus="ck nb">
      <div class="step-kicker">Step 8 · check and consequence</div>
      <h4>We compare with the numerical derivative and look at the factor 0.2445</h4>
      <p>Shift <span class="math-inline" data-tex="w"></span> by <span class="math-inline" data-tex="\varepsilon  = 10^{-6}"></span> in both directions and divide the difference of the errors by <span class="math-inline" data-tex="2\varepsilon"></span>: we get the same −0.1040. This is the usual way to catch a mistake in a derivation: if the analytical and numerical gradients disagree, the mistake is in the analytical one.</p>
      <p>The factor <span class="math-inline" data-tex="h(1 - h) = 0.2445"></span> is never greater than 0.25. In a chain of ten sigmoid layers the gradient is multiplied by such a number ten times and reaches the first layer almost equal to zero. This is the vanishing gradient.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  Together, the two interactives give the complete algorithm. In a network, every weight has its own path to the error. Derivatives are multiplied along the path, and if there are several paths (as for any weight outside the last layer), their contributions add up. The remaining parts show how to traverse all the paths without computing anything twice, and how to write the result with matrices.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> a derivative is read as a route through the graph: multiply the local derivatives along the path and add the results over all paths. The local derivatives are simple and are computed from the values saved during the forward pass.
</div>

<p class="tiny">
  All numbers in this part were computed by a script and rounded to four decimal places. The analytical gradients of the neuron were checked against numerical ones (central difference, <span class="math-inline" data-tex="\varepsilon  = 10^{-6}"></span>): the discrepancy is less than 10⁻⁸.
</p>

---

## Part 2. The network graph: the forward pass

<p>
  A neuron is usually drawn as a single circle. That is convenient for the forward pass but not for deriving gradients: the circle hides two operations with different derivatives. So we cut every neuron in two: the <strong>summing node</strong> <span class="math-inline" data-tex="z"></span> adds the weighted inputs and the bias, and the <strong>activation</strong> <span class="math-inline" data-tex="h"></span> applies the nonlinearity.
</p>

<div class="math-display" data-tex="\mathbf z^{(\ell)} = \mathbf W^{(\ell)} \mathbf h^{(\ell-1)} + \mathbf b^{(\ell)}, \qquad \mathbf h^{(\ell)} = \sigma\!\left(\mathbf z^{(\ell)}\right), \qquad \mathbf h^{(0)} = \mathbf x^{(0)}"></div>

### Notation

<p>
  The superscript in parentheses is the layer number, the subscript is the node number. Weights have two subscripts: <span class="math-inline" data-tex="W^{(2)}_{21}"></span> leads from node 1 of the previous layer to node 2 of the current one. With this notation the rows of the matrix <span class="math-inline" data-tex="W"></span> match the rows of the diagram, and the indices read as the usual “row, column” address.
</p>

<table class="shape-table">
  <tr><th>Notation</th><th>What it is</th><th>Shape</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf x^{(0)}"></span></td><td>input</td><td>2</td><td>(0.5, 0.8)</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf W^{(1)}, \mathbf W^{(2)}"></span></td><td>layer weights</td><td>2×2</td><td>we set them ourselves</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf b^{(1)}, \mathbf b^{(2)}"></span></td><td>biases</td><td>2</td><td>we set them ourselves</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)}"></span></td><td>sum before the activation</td><td>2</td><td>computed</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf h^{(\ell)}"></span></td><td>activation</td><td>2</td><td>computed</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf y"></span></td><td>target</td><td>2</td><td>(1, 0)</td></tr>
  <tr><td><span class="math-inline" data-tex="E"></span></td><td>total error</td><td>number</td><td>0.3183</td></tr>
</table>

### Interactive 3 · the forward pass in variables

<div class="stage" id="stageFw" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fw" viewBox="0 0 960 512" role="img" aria-label="Forward pass: a network graph where every neuron is split into a summing node and an activation">
<defs><marker id="fw-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fw-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fw-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">input and target</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(1)}"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(1)}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(2)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(2)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>error <span data-tex="E"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">input</text><text x="192" y="128" class="cap" text-anchor="middle">sum</text><text x="300" y="128" class="cap" text-anchor="middle">activation</text><text x="462" y="128" class="cap" text-anchor="middle">sum</text><text x="570" y="128" class="cap" text-anchor="middle">activation</text><text x="716" y="128" class="cap" text-anchor="middle">error</text><text x="880" y="128" class="cap" text-anchor="middle">total</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input: 2 numbers</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 1: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 2: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss: sum over the two outputs</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="2" y="46" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)} = (x^{(0)}_1,\; x^{(0)}_2)^{\top}"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="2" y="68" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf y = \left(y_1,\; y_2\right)^{\!\top}"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="141" y="46" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)} = \mathbf W^{(1)} \mathbf x^{(0)} + \mathbf b^{(1)}"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="141" y="68" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \sigma\!\left(\mathbf z^{(1)}\right)"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="401" y="46" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)} = \mathbf W^{(2)} \mathbf h^{(1)} + \mathbf b^{(2)}"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="401" y="68" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \sigma\!\left(\mathbf z^{(2)}\right)"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="640" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="e^{(3)}_i = \tfrac{1}{2}(h^{(2)}_i - y_i)^{2}"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="640" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="E = e^{(3)}_1 + e^{(3)}_2"></div></foreignObject></g>
<g data-key="nin"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject></g>
<g data-key="gy"><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fw-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fw-arb)"/></g>
<g data-key="ew1"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{11}"></div></foreignObject><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{21}"></div></foreignObject><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{12}"></div></foreignObject><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="nz1"><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject></g>
<g data-key="na1"><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject></g>
<g data-key="ew2"><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="nz2"><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject></g>
<g data-key="na2"><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject></g>
<g data-key="ner"><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fw-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject></g>
<g data-key="cch" data-only="1"><rect x="40" y="444" width="880" height="30" rx="9" fill="#F4F7EE" stroke="#73B222" stroke-opacity=".6"/><foreignObject x="50" y="447.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#4F7A16;font-weight:400"><span>These values stay in memory: the backward pass takes them ready-made</span></div></foreignObject></g>
<text x="40" y="496" class="legend">gray arrows: forward pass · blue: data · yellow: trainable numbers · green: what the model computed · red: loss</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="D1 D2 nin gy mm0" data-focus="nin gy">
      <div class="step-kicker">Step 1 · what is given</div>
      <h4>One example and one target</h4>
      <p>We feed in two numbers and set the pair <span class="math-inline" data-tex="\mathbf y"></span> as the target. Everything we compute next refers to this single example: in real training the gradients are averaged over a batch, but the formulas do not change.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 nin ew1 mm1" data-focus="ew1">
      <div class="step-kicker">Step 2 · layer parameters</div>
      <h4>Weights on the edges, biases in the small circles</h4>
      <p>The matrix <span class="math-inline" data-tex="\mathbf W^{(1)}"></span> is the four highlighted edges, and <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> is the two small circles above and below the summing nodes, each with its own edge. The caption under the diagram lists the parameters of this layer: a 2×2 matrix and a vector of length 2. It is convenient to assume that a one always comes in along the bias edge: in Part 3 this immediately gives the formula for <span class="math-inline" data-tex="\partial E/\partial b"></span>.</p>
      <div class="math-display" data-tex="\mathbf W^{(1)} = \begin{pmatrix} W^{(1)}_{11} &amp; W^{(1)}_{12} \\ W^{(1)}_{21} &amp; W^{(1)}_{22} \end{pmatrix}, \qquad \mathbf b^{(1)} = \begin{pmatrix} b^{(1)}_1 \\ b^{(1)}_2 \end{pmatrix}"></div>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 nin ew1 nz1 mm1" data-focus="nz1">
      <div class="step-kicker">Step 3 · summing node</div>
      <h4>The only place where the weights take part in the computation</h4>
      <p>Above this column is the compact form. Below is the same form expanded cell by cell: a <em>row</em> of the matrix corresponds to one node of the next layer, and a <em>column</em> to one input.</p>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(1)}_1 \\ z^{(1)}_2 \end{pmatrix} = \begin{pmatrix} W^{(1)}_{11} &amp; W^{(1)}_{12} \\ W^{(1)}_{21} &amp; W^{(1)}_{22} \end{pmatrix}\begin{pmatrix} x^{(0)}_1 \\ x^{(0)}_2 \end{pmatrix} + \begin{pmatrix} b^{(1)}_1 \\ b^{(1)}_2 \end{pmatrix}"></div>
      <p>The derivative with respect to a weight comes from here: this is the only line of the algorithm that contains <span class="math-inline" data-tex="W"></span>.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 nz1 na1 mm2" data-focus="na1">
      <div class="step-kicker">Step 4 · activation</div>
      <h4>The nonlinearity is applied to each component</h4>
      <div class="math-display" data-tex="\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} = \begin{pmatrix} \sigma\!\left(z^{(1)}_1\right) \\ \sigma\!\left(z^{(1)}_2\right) \end{pmatrix}, \qquad \sigma(s) = \frac{1}{1 + e^{-s}}"></div>
      <p>The components do not mix. In the backward pass the derivative of the activation will not mix them either, so elementwise multiplication is enough and no matrix is needed.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 na1 ew2 nz2 mm3" data-focus="ew2 nz2">
      <div class="step-kicker">Step 5 · second layer</div>
      <h4>The same operation once more</h4>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(2)}_1 \\ z^{(2)}_2 \end{pmatrix} = \begin{pmatrix} W^{(2)}_{11} &amp; W^{(2)}_{12} \\ W^{(2)}_{21} &amp; W^{(2)}_{22} \end{pmatrix}\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} + \begin{pmatrix} b^{(2)}_1 \\ b^{(2)}_2 \end{pmatrix}"></div>
      <p>The second layer does not know that there was a first one before it: it sees a vector of inputs. That is why we will end up with one formula for any layer.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 nz2 na2 mm4" data-focus="na2">
      <div class="step-kicker">Step 6 · output</div>
      <h4>The activations of the second layer are the network’s answer</h4>
      <p>Two numbers between 0 and 1. The formulas accumulated at the top now read from left to right, just like the diagram: input, layer 1, layer 2, error.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 na2 gy ner mm5" data-focus="ner">
      <div class="step-kicker">Step 7 · error</div>
      <h4>Two separate errors and their sum</h4>
      <div class="math-display" data-tex="E = \tfrac{1}{2}\left(h^{(2)}_1 - y_1\right)^{2} + \tfrac{1}{2}\left(h^{(2)}_2 - y_2\right)^{2}"></div>
      <p><span class="math-inline" data-tex="E"></span> is a sum, so the derivative of <span class="math-inline" data-tex="E"></span> with respect to any single <span class="math-inline" data-tex="e"></span> equals one, and the first step back adds nothing to the product.</p>
      <p>The node <span class="math-inline" data-tex="E"></span> is outlined in red: the backward pass will start from it.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 nin gy ew1 nz1 na1 ew2 nz2 na2 ner cch" data-focus="cch">
      <div class="step-kicker">Step 8 · why remember all this</div>
      <h4>The forward pass leaves a cache behind</h4>
      <p>The formulas of the backward pass consist almost entirely of these quantities. If they were not stored, every gradient would require a separate recomputation of the network. The price is memory: it grows with the depth of the network and the batch size, not only with the number of parameters.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### Interactive 4 · the same pass in numbers

<p>
  The steps match the previous scene, only the formulas at the top and the numbers on the diagram change. You can step through both scenes in parallel.
</p>

<div class="stage" id="stageFwn" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fwn" viewBox="0 0 960 512" role="img" aria-label="Forward pass in numbers: values appear next to the graph nodes">
<defs><marker id="fwn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fwn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fwn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">input and target</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(1)}"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(1)}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf z^{(2)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\mathbf h^{(2)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>error <span data-tex="E"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">input</text><text x="192" y="128" class="cap" text-anchor="middle">sum</text><text x="300" y="128" class="cap" text-anchor="middle">activation</text><text x="462" y="128" class="cap" text-anchor="middle">sum</text><text x="570" y="128" class="cap" text-anchor="middle">activation</text><text x="716" y="128" class="cap" text-anchor="middle">error</text><text x="880" y="128" class="cap" text-anchor="middle">total</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input: 2 numbers</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 1: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 2: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss: sum over the two outputs</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="2" y="46" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)} = \left(0.5,\; 0.8\right)^{\!\top}"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="2" y="68" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf y = \left(1,\; 0\right)^{\!\top}"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="141" y="46" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)} = \left(0.0150,\; 0.3400\right)^{\!\top}"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="141" y="68" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \left(0.5037,\; 0.5842\right)^{\!\top}"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="401" y="46" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)} = \left(0.1266,\; 0.6013\right)^{\!\top}"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="401" y="68" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \left(0.5316,\; 0.6459\right)^{\!\top}"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="640" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf e^{(3)} = \left(0.1097,\; 0.2086\right)^{\!\top}"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="640" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="E = 0.3183"></div></foreignObject></g>
<g data-key="sg1" data-only="1"><foreignObject x="141" y="90" width="210" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(1)}\right) = \left(0.2500,\; 0.2429\right)^{\!\top}"></div></foreignObject></g>
<g data-key="sg2" data-only="1"><foreignObject x="401" y="90" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(2)}\right) = \left(0.2490,\; 0.2287\right)^{\!\top}"></div></foreignObject></g>
<g data-key="nin"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject></g>
<g data-key="gy"><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fwn-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="0"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fwn-arb)"/></g>
<g data-key="ew1"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="0.10"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="-0.10"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.15"></div></foreignObject><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.40"></div></foreignObject><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="-0.20"></div></foreignObject><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.30"></div></foreignObject></g>
<g data-key="nz1"><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject></g>
<g data-key="na1"><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject></g>
<g data-key="ew2"><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="0.05"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="0.15"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.50"></div></foreignObject><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.20"></div></foreignObject><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="-0.30"></div></foreignObject><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.60"></div></foreignObject></g>
<g data-key="nz2"><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject></g>
<g data-key="na2"><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject></g>
<g data-key="ner"><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fwn-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject></g>
<g data-key="vin" data-only="1"><foreignObject x="19" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5"></div></foreignObject><foreignObject x="19" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.8"></div></foreignObject></g>
<g data-key="vz1" data-only="1"><foreignObject x="149" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.0150"></div></foreignObject><foreignObject x="149" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.3400"></div></foreignObject></g>
<g data-key="va1" data-only="1"><foreignObject x="257" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5037"></div></foreignObject><foreignObject x="257" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5842"></div></foreignObject></g>
<g data-key="vz2" data-only="1"><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.1266"></div></foreignObject><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.6013"></div></foreignObject></g>
<g data-key="va2" data-only="1"><foreignObject x="527" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5316"></div></foreignObject><foreignObject x="527" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.6459"></div></foreignObject></g>
<g data-key="ver" data-only="1"><foreignObject x="673" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.1097"></div></foreignObject><foreignObject x="673" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.2086"></div></foreignObject><foreignObject x="840" y="302" width="80" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.3183"></div></foreignObject></g>
<g data-key="cch" data-only="1"><rect x="40" y="444" width="880" height="30" rx="9" fill="#F4F7EE" stroke="#73B222" stroke-opacity=".6"/><foreignObject x="50" y="447.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#4F7A16;font-weight:400"><span>These values stay in memory: the backward pass takes them ready-made</span></div></foreignObject></g>
<text x="40" y="496" class="legend">gray arrows: forward pass · blue: data · yellow: trainable numbers · green: what the model computed · red: loss</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="D1 D2 nin gy mm0 vin" data-focus="nin gy">
      <div class="step-kicker">Step 1 · data</div>
      <h4>Input (0.5, 0.8), target (1, 0)</h4>
      <p>The network should produce a one at the first output and a zero at the second.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 nin ew1 mm1 vin" data-focus="ew1">
      <div class="step-kicker">Step 2 · parameters</div>
      <h4>The twelve numbers we are going to train</h4>
      <div class="math-display" data-tex="\begin{gathered} \mathbf W^{(1)} = \begin{pmatrix} 0.15 &amp; -0.20 \\ 0.40 &amp; 0.30 \end{pmatrix}, \quad \mathbf b^{(1)} = \begin{pmatrix} 0.10 \\ -0.10 \end{pmatrix} \\[6pt] \mathbf W^{(2)} = \begin{pmatrix} 0.50 &amp; -0.30 \\ 0.20 &amp; 0.60 \end{pmatrix}, \quad \mathbf b^{(2)} = \begin{pmatrix} 0.05 \\ 0.15 \end{pmatrix} \end{gathered}"></div>
      <p>The values are arbitrary but have different signs: this lets us see how signs propagate backward.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 nin ew1 nz1 mm1 vin vz1" data-focus="nz1">
      <div class="step-kicker">Step 3 · summing node</div>
      <h4>The first node is almost zero</h4>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(1)}_1 \\ z^{(1)}_2 \end{pmatrix} = \begin{pmatrix} 0.15 &amp; -0.20 \\ 0.40 &amp; 0.30 \end{pmatrix}\begin{pmatrix} 0.5 \\ 0.8 \end{pmatrix} + \begin{pmatrix} 0.10 \\ -0.10 \end{pmatrix} = \begin{pmatrix} 0.0150 \\ 0.3400 \end{pmatrix}"></div>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the same data all the way through</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Expanding the rows</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.15\cdot 0.5 + (-0.20)\cdot 0.8 + 0.10 = 0.0150"></div>
            <div class="worked-trace-note">the inputs pull in opposite directions</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.40\cdot 0.5 + 0.30\cdot 0.8 - 0.10 = 0.3400"></div>
            <div class="worked-trace-note">here both pull in the same direction</div>
          </div>
        </div>
        <p class="worked-reading">In the first node the contributions almost canceled each other out. We will see the same cancellation in the backward pass.</p>
      </div>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 nz1 na1 mm2 vin vz1 va1" data-focus="na1">
      <div class="step-kicker">Step 4 · activation</div>
      <h4>Almost zero at the input gives almost 0.5 at the output</h4>
      <p>At zero the sigmoid passes through its midpoint, so <span class="math-inline" data-tex="h^{(1)}_{1}"></span> came out as 0.5037. At this point the derivative of the sigmoid is at its maximum of 0.25: we will need this in Part 7.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 na1 ew2 nz2 mm3 vin vz1 va1 vz2" data-focus="ew2 nz2">
      <div class="step-kicker">Step 5 · second layer</div>
      <h4>Computing the output sums</h4>
      <div class="math-display" data-tex="\begin{pmatrix} z^{(2)}_1 \\ z^{(2)}_2 \end{pmatrix} = \begin{pmatrix} 0.50 &amp; -0.30 \\ 0.20 &amp; 0.60 \end{pmatrix}\begin{pmatrix} 0.5037 \\ 0.5842 \end{pmatrix} + \begin{pmatrix} 0.05 \\ 0.15 \end{pmatrix} = \begin{pmatrix} 0.1266 \\ 0.6013 \end{pmatrix}"></div>
      <p>Here we use the <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> we already have. The same numbers will later enter the gradients of <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> without recomputation.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 nz2 na2 mm4 vin vz1 va1 vz2 va2" data-focus="na2">
      <div class="step-kicker">Step 6 · the network’s answer</div>
      <h4>0.5316 and 0.6459</h4>
      <p>The first output falls short of the target 1, the second is far above the target 0.</p>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 na2 gy ner mm5 vin vz1 va1 vz2 va2 ver" data-focus="ner">
      <div class="step-kicker">Step 7 · error</div>
      <h4>The second output’s error is almost twice as large</h4>
      <div class="worked-example">
        <div class="worked-label">Numerical example · where we missed</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>We got</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} = (0.5316,\; 0.6459)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Error</span>
            <div class="math-display worked-math" data-tex="E = 0.1097 + 0.2086 = 0.3183"></div>
          </div>
        </div>
        <p class="worked-reading">The second output contributes almost twice as much to the total error. The gradients coming from it will also be larger: you can see this in Part 3.</p>
      </div>
    </div>
    <div class="step-panel" data-on="D1 D2 A1 A2 B1 B2 C1 C2 nin gy ew1 nz1 na1 ew2 nz2 na2 ner cch vin vz1 va1 vz2 va2 ver sg1 sg2" data-focus="cch">
      <div class="step-kicker">Step 8 · cache</div>
      <h4>Thirteen numbers from which the whole backward pass is assembled</h4>
      <p>The derivatives of the sigmoid at the points <span class="math-inline" data-tex="z"></span> have appeared at the top: they are computed from the activations we already saved. From here on we do not recompute the network.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>


### Interactive 5 · the forward pass in matrix form

<p>
  The diagram with circles shows what affects what, but it does not show <em>shapes</em>. In code, a dimension mismatch is exactly the mistake beginners often make. So we go through the same formulas again, but now each matrix is a set of cells.
</p>

<p>
  At the top are all the matrices of the two layers, and their cells are filled in step by step. Below is the operation of the current step: a pink frame shows which row is being multiplied by which column and which edges of the network this involves. Click any cell with a number to see how it is computed.
</p>

<div class="stage" id="stageMfw" tabindex="0">
  <div class="stage-figure">
<svg class="mg mx" id="mfw" viewBox="0 0 760 416" role="img" aria-label="Forward pass in matrix form: all the matrices of the two layers at the top, the operation of the current step at the bottom"><defs><marker id="mxarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker></defs><text x="14" y="62" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">layer 1</text><text x="14" y="140" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">layer 2</text><text x="127" y="62.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="255" y="62.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><line x1="323" y1="58" x2="341" y2="58" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="407" y1="58" x2="425" y2="58" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><text x="127" y="140.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="255" y="140.1" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><line x1="323" y1="136" x2="341" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="407" y1="136" x2="425" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><path d="M 458.0 82 V 86 H 90.0 V 94" fill="none" stroke="#BDB6A9" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="491" y1="136" x2="511" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="577" y1="136" x2="607" y2="136" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><foreignObject x="50" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf x^{(0)}"></div></foreignObject><foreignObject x="124" y="14" width="136" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(1)}"></div></foreignObject><foreignObject x="250" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(1)}"></div></foreignObject><foreignObject x="334" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(1)}"></div></foreignObject><foreignObject x="418" y="14" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="50" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="124" y="92" width="136" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="250" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(2)}"></div></foreignObject><foreignObject x="334" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(2)}"></div></foreignObject><foreignObject x="418" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)}"></div></foreignObject><foreignObject x="504" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf y"></div></foreignObject><foreignObject x="600" y="92" width="80" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="E"></div></foreignObject><g data-key="dat"><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="62" y="36" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="90" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="62" y="58" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="90" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="136" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="192" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="136" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="192" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><g class="mx-c" data-c="b1.0" role="button" tabindex="0" aria-label="b1.0"><rect x="262" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.10</text></g><g class="mx-c" data-c="b1.1" role="button" tabindex="0" aria-label="b1.1"><rect x="262" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.10</text></g><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="136" y="114" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="192" y="114" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="136" y="136" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="164" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="192" y="136" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="220" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="b2.0" role="button" tabindex="0" aria-label="b2.0"><rect x="262" y="114" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.05</text></g><g class="mx-c" data-c="b2.1" role="button" tabindex="0" aria-label="b2.1"><rect x="262" y="136" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="290" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="y.0" role="button" tabindex="0" aria-label="y.0"><rect x="516" y="114" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="544" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">1</text></g><g class="mx-c" data-c="y.1" role="button" tabindex="0" aria-label="y.1"><rect x="516" y="136" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="544" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0</text></g></g><g data-key="e1" data-only="1"><rect x="346" y="36" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="346" y="58" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f1" data-only="1"><g class="mx-c" data-c="z1.0" role="button" tabindex="0" aria-label="z1.0"><rect x="346" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.0150</text></g><g class="mx-c" data-c="z1.1" role="button" tabindex="0" aria-label="z1.1"><rect x="346" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.3400</text></g></g><g data-key="e2" data-only="1"><rect x="430" y="36" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="430" y="58" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="62" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="62" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f2" data-only="1"><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="430" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="430" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="62" y="114" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="90" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="62" y="136" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="90" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g></g><g data-key="e3" data-only="1"><rect x="346" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="346" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f3" data-only="1"><g class="mx-c" data-c="z2.0" role="button" tabindex="0" aria-label="z2.0"><rect x="346" y="114" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.1266</text></g><g class="mx-c" data-c="z2.1" role="button" tabindex="0" aria-label="z2.1"><rect x="346" y="136" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="374" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.6013</text></g></g><g data-key="e4" data-only="1"><rect x="430" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="430" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f4" data-only="1"><g class="mx-c" data-c="h2.0" role="button" tabindex="0" aria-label="h2.0"><rect x="430" y="114" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="129.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5316</text></g><g class="mx-c" data-c="h2.1" role="button" tabindex="0" aria-label="h2.1"><rect x="430" y="136" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="458" y="151.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.6459</text></g></g><g data-key="e5" data-only="1"><rect x="612" y="125" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f5" data-only="1"><g class="mx-c" data-c="E" role="button" tabindex="0" aria-label="E"><rect x="612" y="125" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="640" y="140.32" font-size="12" font-weight="600" text-anchor="middle" fill="#4C8316">0.3183</text></g></g><line x1="14" y1="176" x2="746" y2="176" stroke="#E5E1D8" stroke-width="1.2"/><g data-key="b1" data-only="1"><text x="30" y="200" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">How to read a weight matrix</text><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="150" y="234" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="183" y="257.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="216" y="234" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="249" y="257.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="150" y="270" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="183" y="293.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="216" y="270" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="249" y="293.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><foreignObject x="150" y="209" width="66" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\text{from } x_{1}"></div></foreignObject><foreignObject x="216" y="209" width="66" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\text{from } x_{2}"></div></foreignObject><foreignObject x="82" y="240" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end;text-align:right" data-tex="\text{to } z_{1}"></div></foreignObject><foreignObject x="82" y="276" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end;text-align:right" data-tex="\text{to } z_{2}"></div></foreignObject><rect class="mx-flash" style="--d:0.3s;--t:1.9s" x="148" y="232" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.3s;--t:1.9s" x="148" y="268" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:4.3s;--t:1.9s" x="148" y="232" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:6.3s;--t:1.9s" x="214" y="232" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><line x1="485" y1="236" x2="635" y2="236" stroke="#BDB6A9" stroke-width="1.5"/><line x1="485" y1="304" x2="635" y2="236" stroke="#BDB6A9" stroke-width="1.5"/><line x1="485" y1="236" x2="635" y2="304" stroke="#BDB6A9" stroke-width="1.5"/><line x1="485" y1="304" x2="635" y2="304" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:0.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:0.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:4.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:4.3s;--t:1.9s" x1="485" y1="236" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:6.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="236" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:6.3s;--t:1.9s" x1="485" y1="304" x2="635" y2="304" stroke="#D83BB9" stroke-width="3.2"/><text x="530" y="240" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">0.15</text><text x="530" y="287.6" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">−0.20</text><text x="530" y="260.4" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">0.40</text><text x="530" y="308" font-size="11.5" font-weight="600" fill="#7A6305" text-anchor="middle" paint-order="stroke" stroke="#FFFFFF" stroke-width="3.5">0.30</text><circle cx="470" cy="236" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="455" y="223" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_1"></div></foreignObject><circle cx="470" cy="304" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="455" y="291" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_2"></div></foreignObject><circle cx="650" cy="236" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="635" y="223" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="650" cy="304" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="635" y="291" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject><text x="380" y="352" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">A matrix row is all the edges entering one node. A column is all the edges leaving one input.</text></g><g data-key="b2" data-only="1"><foreignObject x="66" y="179" width="152" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(1)}"></div></foreignObject><foreignObject x="216" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf x^{(0)}"></div></foreignObject><foreignObject x="324" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(1)}"></div></foreignObject><foreignObject x="434" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(1)}"></div></foreignObject><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="76" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="142" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="76" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="142" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="226" y="208" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="259" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="226" y="244" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="259" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g><g class="mx-c" data-c="b1.0" role="button" tabindex="0" aria-label="b1.0"><rect x="334" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.10</text></g><g class="mx-c" data-c="b1.1" role="button" tabindex="0" aria-label="b1.1"><rect x="334" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.10</text></g><text x="313" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><text x="422" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.7s"><g class="mx-c" data-c="z1.0" role="button" tabindex="0" aria-label="z1.0"><rect x="444" y="208" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="231.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.0150</text></g></g><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="74" y="206" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="332" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="442" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:4.1s"><g class="mx-c" data-c="z1.1" role="button" tabindex="0" aria-label="z1.1"><rect x="444" y="244" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="267.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.3400</text></g></g><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="74" y="242" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="332" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="442" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="142" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="259" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="367" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="477" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="14" y="322" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">row 1</text><g class="mx-a" style="--d:0.5s"><text x="109" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.075</text></g><g class="mx-a" style="--d:0.9s"><text x="175" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.160</text></g><g class="mx-a" style="--d:1.3s"><text x="367" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.100</text></g><g class="mx-a" style="--d:1.7s"><text x="477" y="322" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.0150</text></g><text x="14" y="347" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">row 2</text><g class="mx-a" style="--d:2.9s"><text x="109" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.200</text></g><g class="mx-a" style="--d:3.3s"><text x="175" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.240</text></g><g class="mx-a" style="--d:3.7s"><text x="367" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.100</text></g><g class="mx-a" style="--d:4.1s"><text x="477" y="347" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.3400</text></g><line x1="601" y1="226" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="226" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="226" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="278" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="226" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="278" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><circle cx="586" cy="226" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="571" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_1"></div></foreignObject><circle cx="586" cy="278" r="15" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="571" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="x_2"></div></foreignObject><circle cx="722" cy="226" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="722" cy="278" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject></g><g data-key="b3" data-only="1"><foreignObject x="28" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(1)}"></div></foreignObject><foreignObject x="624" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><g class="mx-c" data-c="z1.0" role="button" tabindex="0" aria-label="z1.0"><rect x="40" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.0150</text></g><g class="mx-c" data-c="z1.1" role="button" tabindex="0" aria-label="z1.1"><rect x="40" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.3400</text></g><line x1="176" y1="344" x2="556" y2="344" stroke="#5E5850" stroke-width="1.3"/><line x1="366" y1="190" x2="366" y2="344" stroke="#D8D4C8" stroke-width="1.2"/><line x1="176" y1="267" x2="556" y2="267" stroke="#EDEAE2" stroke-width="1.1"/><text x="170" y="271" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0.5</text><text x="170" y="198" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">1</text><text x="170" y="347" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0</text><polyline points="176.0,336.7 179.8,336.3 183.6,335.8 187.4,335.3 191.2,334.8 195.0,334.3 198.8,333.7 202.6,333.2 206.4,332.5 210.2,331.9 214.0,331.2 217.8,330.5 221.6,329.7 225.4,328.9 229.2,328.1 233.0,327.2 236.8,326.3 240.6,325.3 244.4,324.3 248.2,323.3 252.0,322.2 255.8,321.0 259.6,319.8 263.4,318.6 267.2,317.3 271.0,315.9 274.8,314.5 278.6,313.0 282.4,311.5 286.2,310.0 290.0,308.4 293.8,306.7 297.6,305.0 301.4,303.2 305.2,301.4 309.0,299.5 312.8,297.6 316.6,295.6 320.4,293.6 324.2,291.5 328.0,289.4 331.8,287.3 335.6,285.1 339.4,282.9 343.2,280.7 347.0,278.5 350.8,276.2 354.6,273.9 358.4,271.6 362.2,269.3 366.0,267.0 369.8,264.7 373.6,262.4 377.4,260.1 381.2,257.8 385.0,255.5 388.8,253.3 392.6,251.1 396.4,248.9 400.2,246.7 404.0,244.6 407.8,242.5 411.6,240.4 415.4,238.4 419.2,236.4 423.0,234.5 426.8,232.6 430.6,230.8 434.4,229.0 438.2,227.3 442.0,225.6 445.8,224.0 449.6,222.5 453.4,221.0 457.2,219.5 461.0,218.1 464.8,216.7 468.6,215.4 472.4,214.2 476.2,213.0 480.0,211.8 483.8,210.7 487.6,209.7 491.4,208.7 495.2,207.7 499.0,206.8 502.8,205.9 506.6,205.1 510.4,204.3 514.2,203.5 518.0,202.8 521.8,202.1 525.6,201.5 529.4,200.8 533.2,200.3 537.0,199.7 540.8,199.2 544.6,198.7 548.4,198.2 552.2,197.7 556.0,197.3" fill="none" stroke="#73B222" stroke-width="2.2"/><line x1="112" y1="262" x2="144" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="562" y1="262" x2="630" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><foreignObject x="111" y="235" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma"></div></foreignObject><rect class="mx-flash" style="--d:0.3s;--t:2s" x="38" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:0.6s"><line x1="366.95" y1="344" x2="366.95" y2="266.423" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="366.95" y1="266.423" x2="556" y2="266.423" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="367.0" cy="266.4" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:0.6s"><foreignObject x="353.95" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{1}"></div></foreignObject></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="636" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g></g><rect class="mx-flash" style="--d:1.2s;--t:1.1s" x="634" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.4s;--t:2s" x="38" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:2.7s"><line x1="387.533" y1="344" x2="387.533" y2="254.035" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="387.533" y1="254.035" x2="556" y2="254.035" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="387.5" cy="254.0" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:2.7s"><foreignObject x="374.533" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{2}"></div></foreignObject></g><g class="mx-a" style="--d:3.4s"><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="636" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g></g><rect class="mx-flash" style="--d:3.3s;--t:1.1s" x="634" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="73" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="669" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="370" y="384" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Each cell goes through the sigmoid on its own, so the shape does not change.</text></g><g data-key="b4" data-only="1"><foreignObject x="66" y="179" width="152" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="216" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="324" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(2)}"></div></foreignObject><foreignObject x="434" y="179" width="86" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(2)}"></div></foreignObject><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="76" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="142" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="76" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="109" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="142" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="175" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="226" y="208" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="259" y="231.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="226" y="244" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="259" y="267.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><g class="mx-c" data-c="b2.0" role="button" tabindex="0" aria-label="b2.0"><rect x="334" y="208" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="231.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.05</text></g><g class="mx-c" data-c="b2.1" role="button" tabindex="0" aria-label="b2.1"><rect x="334" y="244" width="66" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="367" y="267.4" font-size="15" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><text x="313" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><text x="422" y="250.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.7s"><g class="mx-c" data-c="z2.0" role="button" tabindex="0" aria-label="z2.0"><rect x="444" y="208" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="231.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1266</text></g></g><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="74" y="206" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="332" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:2.2s" x="442" y="206" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:4.1s"><g class="mx-c" data-c="z2.1" role="button" tabindex="0" aria-label="z2.1"><rect x="444" y="244" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="477" y="267.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6013</text></g></g><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="74" y="242" width="136" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="224" y="206" width="70" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="332" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.6s;--t:2.2s" x="442" y="242" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="142" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="259" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="367" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="477" y="297" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="14" y="322" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">row 1</text><g class="mx-a" style="--d:0.5s"><text x="109" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.2519</text></g><g class="mx-a" style="--d:0.9s"><text x="175" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.1753</text></g><g class="mx-a" style="--d:1.3s"><text x="367" y="322" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.0500</text></g><g class="mx-a" style="--d:1.7s"><text x="477" y="322" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.1266</text></g><text x="14" y="347" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">row 2</text><g class="mx-a" style="--d:2.9s"><text x="109" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.1007</text></g><g class="mx-a" style="--d:3.3s"><text x="175" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.3505</text></g><g class="mx-a" style="--d:3.7s"><text x="367" y="347" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.1500</text></g><g class="mx-a" style="--d:4.1s"><text x="477" y="347" font-size="14" fill="#4C8316" text-anchor="middle" font-weight="700">= 0.6013</text></g><line x1="601" y1="226" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="226" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="226" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line x1="601" y1="278" x2="707" y2="278" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="226" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:0.2s;--t:2.2s" x1="601" y1="278" x2="707" y2="226" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="226" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:2.6s;--t:2.2s" x1="601" y1="278" x2="707" y2="278" stroke="#D83BB9" stroke-width="3.2"/><circle cx="586" cy="226" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="571" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_1"></div></foreignObject><circle cx="586" cy="278" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="571" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_2"></div></foreignObject><circle cx="722" cy="226" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="213" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="722" cy="278" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="707" y="265" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject></g><g data-key="b5" data-only="1"><foreignObject x="28" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf z^{(2)}"></div></foreignObject><foreignObject x="624" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)}"></div></foreignObject><g class="mx-c" data-c="z2.0" role="button" tabindex="0" aria-label="z2.0"><rect x="40" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1266</text></g><g class="mx-c" data-c="z2.1" role="button" tabindex="0" aria-label="z2.1"><rect x="40" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="73" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6013</text></g><line x1="176" y1="344" x2="556" y2="344" stroke="#5E5850" stroke-width="1.3"/><line x1="366" y1="190" x2="366" y2="344" stroke="#D8D4C8" stroke-width="1.2"/><line x1="176" y1="267" x2="556" y2="267" stroke="#EDEAE2" stroke-width="1.1"/><text x="170" y="271" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0.5</text><text x="170" y="198" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">1</text><text x="170" y="347" font-size="11" fill="#8A8378" text-anchor="end" font-weight="400">0</text><polyline points="176.0,336.7 179.8,336.3 183.6,335.8 187.4,335.3 191.2,334.8 195.0,334.3 198.8,333.7 202.6,333.2 206.4,332.5 210.2,331.9 214.0,331.2 217.8,330.5 221.6,329.7 225.4,328.9 229.2,328.1 233.0,327.2 236.8,326.3 240.6,325.3 244.4,324.3 248.2,323.3 252.0,322.2 255.8,321.0 259.6,319.8 263.4,318.6 267.2,317.3 271.0,315.9 274.8,314.5 278.6,313.0 282.4,311.5 286.2,310.0 290.0,308.4 293.8,306.7 297.6,305.0 301.4,303.2 305.2,301.4 309.0,299.5 312.8,297.6 316.6,295.6 320.4,293.6 324.2,291.5 328.0,289.4 331.8,287.3 335.6,285.1 339.4,282.9 343.2,280.7 347.0,278.5 350.8,276.2 354.6,273.9 358.4,271.6 362.2,269.3 366.0,267.0 369.8,264.7 373.6,262.4 377.4,260.1 381.2,257.8 385.0,255.5 388.8,253.3 392.6,251.1 396.4,248.9 400.2,246.7 404.0,244.6 407.8,242.5 411.6,240.4 415.4,238.4 419.2,236.4 423.0,234.5 426.8,232.6 430.6,230.8 434.4,229.0 438.2,227.3 442.0,225.6 445.8,224.0 449.6,222.5 453.4,221.0 457.2,219.5 461.0,218.1 464.8,216.7 468.6,215.4 472.4,214.2 476.2,213.0 480.0,211.8 483.8,210.7 487.6,209.7 491.4,208.7 495.2,207.7 499.0,206.8 502.8,205.9 506.6,205.1 510.4,204.3 514.2,203.5 518.0,202.8 521.8,202.1 525.6,201.5 529.4,200.8 533.2,200.3 537.0,199.7 540.8,199.2 544.6,198.7 548.4,198.2 552.2,197.7 556.0,197.3" fill="none" stroke="#73B222" stroke-width="2.2"/><line x1="112" y1="262" x2="144" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="562" y1="262" x2="630" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><foreignObject x="111" y="235" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma"></div></foreignObject><rect class="mx-flash" style="--d:0.3s;--t:2s" x="38" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:0.6s"><line x1="374.019" y1="344" x2="374.019" y2="262.132" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="374.019" y1="262.132" x2="556" y2="262.132" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="374.0" cy="262.1" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:0.6s"><foreignObject x="361.019" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{1}"></div></foreignObject></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="h2.0" role="button" tabindex="0" aria-label="h2.0"><rect x="636" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5316</text></g></g><rect class="mx-flash" style="--d:1.2s;--t:1.1s" x="634" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.4s;--t:2s" x="38" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:2.7s"><line x1="404.08" y1="344" x2="404.08" y2="244.524" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><line x1="404.08" y1="244.524" x2="556" y2="244.524" stroke="#73B222" stroke-width="1.3" stroke-dasharray="4 3"/><circle cx="404.1" cy="244.5" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:2.7s"><foreignObject x="391.08" y="347" width="26" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z_{2}"></div></foreignObject></g><g class="mx-a" style="--d:3.4s"><g class="mx-c" data-c="h2.1" role="button" tabindex="0" aria-label="h2.1"><rect x="636" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="669" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6459</text></g></g><rect class="mx-flash" style="--d:3.3s;--t:1.1s" x="634" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="73" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="669" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="370" y="384" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">Each cell goes through the sigmoid on its own, so the shape does not change.</text></g><g data-key="b6" data-only="1"><foreignObject x="4" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)}"></div></foreignObject><foreignObject x="104" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf y"></div></foreignObject><foreignObject x="204" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)} - \mathbf y"></div></foreignObject><foreignObject x="342" y="193" width="110" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\tfrac12(\cdot)^2"></div></foreignObject><g class="mx-c" data-c="h2.0" role="button" tabindex="0" aria-label="h2.0"><rect x="26" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="59" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5316</text></g><g class="mx-c" data-c="h2.1" role="button" tabindex="0" aria-label="h2.1"><rect x="26" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="59" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.6459</text></g><g class="mx-c" data-c="y.0" role="button" tabindex="0" aria-label="y.0"><rect x="126" y="226" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="159" y="249.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">1</text></g><g class="mx-c" data-c="y.1" role="button" tabindex="0" aria-label="y.1"><rect x="126" y="262" width="66" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="159" y="285.4" font-size="15" font-weight="600" text-anchor="middle" fill="#2A5E9B">0</text></g><text x="109" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">−</text><text x="209" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:0.4s"><g class="mx-c" data-c="d.0" role="button" tabindex="0" aria-label="d.0"><rect x="226" y="226" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="259" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.4684</text></g><g class="mx-c" data-c="d.1" role="button" tabindex="0" aria-label="d.1"><rect x="226" y="262" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="259" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.6459</text></g></g><g class="mx-a" style="--d:1.1s"><line x1="300" y1="262" x2="356" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="e.0" role="button" tabindex="0" aria-label="e.0"><rect x="364" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1097</text></g><g class="mx-c" data-c="e.1" role="button" tabindex="0" aria-label="e.1"><rect x="364" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2086</text></g></g><g class="mx-a" style="--d:2.1s"><line x1="438" y1="262" x2="492" y2="262" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/></g><g class="mx-merge" style="--dx:143px;--dy:18px;--d:2.1s;--t:0.8s"><rect x="364" y="226" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.1097</text></g><g class="mx-merge" style="--dx:143px;--dy:-18px;--d:2.1s;--t:0.8s"><rect x="364" y="262" width="66" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="397" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2086</text></g><g class="mx-a" style="--d:2.8s"><g class="mx-c" data-c="E" role="button" tabindex="0" aria-label="E"><rect x="500" y="238" width="80" height="48" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="540" y="268.12" font-size="17" font-weight="600" text-anchor="middle" fill="#4C8316">0.3183</text></g></g><foreignObject x="510" y="195" width="60" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:16px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="E"></div></foreignObject><text x="59" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="159" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="259" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="397" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><g class="mx-a" style="--d:3s"><text x="540" y="315" font-size="12.5" fill="#4C8316" text-anchor="middle" font-weight="700">one number</text></g></g><g data-key="b7" data-only="1"><text x="30" y="202" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">The same rules for a layer with 4 inputs and 3 outputs</text><rect x="90" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="112" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="134" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="156" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="90" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="112" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="134" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="156" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="90" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="112" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="134" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="156" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="240" y="240" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="240" y="262" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="240" y="284" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="240" y="306" width="22" height="22" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.1"/><rect x="340" y="240" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="340" y="262" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><rect x="340" y="284" width="22" height="22" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.1"/><g class="mx-a" style="--d:0.6s"><rect x="440" y="240" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="440" y="262" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="440" y="284" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/></g><g class="mx-a" style="--d:1s"><rect x="560" y="240" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="560" y="262" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/><rect x="560" y="284" width="22" height="22" fill="#EDF7DD" stroke="#73B222" stroke-width="1.1"/></g><text x="204" y="280.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="299" y="280.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">+</text><text x="399" y="280.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:0.9s"><line x1="474" y1="273" x2="548" y2="273" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/></g><g class="mx-a" style="--d:0.9s"><foreignObject x="495" y="246" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma"></div></foreignObject></g><foreignObject x="84" y="210" width="100" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 4]"></div></foreignObject><foreignObject x="216" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[4 \times 1]"></div></foreignObject><foreignObject x="316" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 1]"></div></foreignObject><foreignObject x="416" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 1]"></div></foreignObject><foreignObject x="536" y="210" width="70" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="[3 \times 1]"></div></foreignObject><rect class="mx-flash" style="--d:0.2s;--t:1.1s" x="88" y="238" width="92" height="70" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.2s;--t:1.1s" x="238" y="238" width="26" height="92" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><line x1="90" y1="318" x2="178" y2="318" stroke="#D83BB9" stroke-width="2.2"/><text x="134" y="334" font-size="12.5" fill="#A02A88" text-anchor="middle" font-weight="700">width 4</text><line x1="270" y1="240" x2="270" y2="328" stroke="#D83BB9" stroke-width="2.2"/><text x="276" y="342" font-size="12.5" fill="#A02A88" text-anchor="middle" font-weight="700">height 4</text></g><text x="14" y="408" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">blue: input and target · yellow: parameters · green: computed by the model · pink frame: what is used now</text></svg>
<div class="mx-why" aria-live="polite"><span class="mx-why-hint">Click a cell with a number: its calculation will appear here.</span></div>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="dat e1 e2 e3 e4 e5 b1" data-focus="dat">
      <div class="step-kicker">Step 1 · the initial matrices</div>
      <h4>Six matrices: the input, the target and the parameters of two layers</h4>
      <p>Row <span class="math-inline" data-tex="i"></span> of the matrix <span class="math-inline" data-tex="\mathbf W^{(1)}"></span> holds the weights leading to node <span class="math-inline" data-tex="i"></span> of the next layer, and column <span class="math-inline" data-tex="j"></span> holds the weights leaving input <span class="math-inline" data-tex="j"></span>. The cells of the sums and activations are still empty, we will fill them in one by one.</p>
      <p>Matrix multiplication comes down to dot products. Cell <span class="math-inline" data-tex="i"></span> of the result is the product of row <span class="math-inline" data-tex="i"></span> and the whole vector:</p>
      <div class="math-display" data-tex="\left(\mathbf W^{(1)} \mathbf x^{(0)}\right)_i = \sum_{j} W^{(1)}_{ij}\, x^{(0)}_j"></div>
    </div>
    <div class="step-panel" data-on="dat f1 e2 e3 e4 e5 b2" data-focus="f1">
      <div class="step-kicker">Step 2 · first layer sums</div>
      <h4>Two rows, two dot products</h4>
      <p>The shapes fit like this: <span class="math-inline" data-tex="(2\times 2) \cdot  (2\times 1)"></span> gives <span class="math-inline" data-tex="(2\times 1)"></span>, and the two in the middle disappears. The bias is added component by component and becomes the third term in each row.</p>
      <div class="worked-example">
        <div class="worked-label">Expanding row by row</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> = (0.15, −0.20; 0.40, 0.30), <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> = (0.5, 0.8), <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> = (0.10, −0.10)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.15\cdot 0.5 + (-0.20)\cdot 0.8 + 0.10 \\ = 0.075 - 0.160 + 0.100 = 0.0150 \end{gathered}"></div>
            <div class="worked-trace-note">the input contributions almost canceled each other out</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.40\cdot 0.5 + 0.30\cdot 0.8 + (-0.10) \\ = 0.200 + 0.240 - 0.100 = 0.3400 \end{gathered}"></div>
            <div class="worked-trace-note">here both inputs pull in the same direction</div>
          </div>
        </div>
        <p class="worked-reading">The first hidden node received almost zero, so its activation will be almost 0.5: at zero the sigmoid passes through its midpoint.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 f2 e3 e4 e5 b3" data-focus="f2">
      <div class="step-kicker">Step 3 · activation</div>
      <h4>The sigmoid: one number per cell</h4>
      <p>The function is applied to each cell separately, so the shape does not change.</p>
      <div class="math-display" data-tex="h^{(1)}_1 = \frac{1}{1 + e^{-0.0150}} = 0.5037, \qquad h^{(1)}_2 = \frac{1}{1 + e^{-0.3400}} = 0.5842"></div>
      <p>Around zero the sigmoid is almost linear with slope ¼: the input 0.0150 moved the output away from the midpoint by about 0.0037, that is, by a quarter of the input.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 e4 e5 b4" data-focus="f3">
      <div class="step-kicker">Step 4 · second layer sums</div>
      <h4>The same block with a different input</h4>
      <p>Instead of <span class="math-inline" data-tex="\mathbf x^{(0)}"></span>, the dot products now take <span class="math-inline" data-tex="\mathbf h^{(1)}"></span>. The rows work the same way, so a deep network is one block repeated.</p>
      <div class="worked-example">
        <div class="worked-label">Expanding row by row</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\mathbf W^{(2)}"></span> = (0.50, −0.30; 0.20, 0.60), <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> = (0.5037, 0.5842), <span class="math-inline" data-tex="\mathbf b^{(2)}"></span> = (0.05, 0.15)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(2)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.50\cdot 0.5037 + (-0.30)\cdot 0.5842 + 0.05 \\ = 0.2519 - 0.1753 + 0.0500 = 0.1266 \end{gathered}"></div>
            <div class="worked-trace-note">the second hidden node works against the first</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(2)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.20\cdot 0.5037 + 0.60\cdot 0.5842 + 0.15 \\ = 0.1008 + 0.3505 + 0.1500 = 0.6013 \end{gathered}"></div>
            <div class="worked-trace-note">both nodes and the bias add up</div>
          </div>
        </div>
        <p class="worked-reading">The signs in the matrix rows decide whether the contributions add up or cancel. For the second output all the contributions added up, so it is further from zero.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 e5 b5" data-focus="f4">
      <div class="step-kicker">Step 5 · network output</div>
      <h4>0.5316 and 0.6459</h4>
      <div class="math-display" data-tex="h^{(2)}_1 = \frac{1}{1 + e^{-0.1266}} = 0.5316, \qquad h^{(2)}_2 = \frac{1}{1 + e^{-0.6013}} = 0.6459"></div>
      <p>The first output should have been a one and the second a zero. The misses go in opposite directions: −0.4684 and +0.6459. The backward pass will start with these two differences.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b6" data-focus="f5">
      <div class="step-kicker">Step 6 · error</div>
      <h4>The only place where the dimension drops to a scalar</h4>
      <p>The difference <span class="math-inline" data-tex="\mathbf h^{(2)} - \mathbf y"></span> is still a column <span class="math-inline" data-tex="(2\times 1)"></span>, but half the squared norm collapses it into one number.</p>
      <div class="math-display" data-tex="E = \tfrac{1}{2}\left(0.5316 - 1\right)^{2} + \tfrac{1}{2}\left(0.6459 - 0\right)^{2} = \tfrac{1}{2}(0.4684)^{2} + \tfrac{1}{2}(0.6459)^{2}"></div>
      <div class="math-display" data-tex="E = 0.1097 + 0.2086 = 0.3183"></div>
      <p>The contribution of the second output is almost twice as large, and the gradients from it will be larger too.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b7" data-focus="">
      <div class="step-kicker">Step 7 · the shape rule</div>
      <h4>What to remember about dimensions</h4>
      <div class="worked-example">
        <div class="worked-label">Shape check · a layer from m inputs to n outputs</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Three required matches</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">multiplication</div>
            <div class="math-display worked-trace-math" data-tex="[n \times m]\cdot[m \times 1] = [n \times 1]"></div>
            <div class="worked-trace-note">the width of the matrix equals the height of the input</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">bias</div>
            <div class="math-display worked-trace-math" data-tex="[n \times 1] + [n \times 1] = [n \times 1]"></div>
            <div class="worked-trace-note">added component by component</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">activation</div>
            <div class="math-display worked-trace-math" data-tex="\sigma\!\left([n \times 1]\right) = [n \times 1]"></div>
            <div class="worked-trace-note">does not touch the shape at all</div>
          </div>
        </div>
        <p class="worked-reading">The output shape of a layer is set only by the height of its weight matrix. If the dimensions fit, the code almost certainly does what you intended.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-blue">
  <strong>About batches:</strong> in real code the input is usually a matrix <span class="math-inline" data-tex="[B\times m]"></span> with one row per example of the mini-batch, not a column, and then the formula is written in the mirrored form <span class="math-inline" data-tex="Z = XW + b"></span>. The math is the same, but everything is transposed. We stick with columns so that the indices match the network diagram.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> by splitting a neuron into a summing node and an activation, we got a diagram where every edge and every node has its own simple derivative, and the forward pass saved all the numbers those derivatives will need.
</div>

---

## Part 3. The last layer: a chain for each parameter

<p>
  The last layer has six parameters: four weights and two biases. For each of them we need an answer to the question “how much will <span class="math-inline" data-tex="E"></span> change if we move this parameter”. We will derive all six and see that they differ by a single factor.
</p>

<p>
  On the diagram every node is a function and every edge is multiplication by a weight. Moving back from <span class="math-inline" data-tex="E"></span>, at each step we take the derivative of the current node with respect to the previous one and multiply it by what has accumulated.
</p>

<div class="math-display" data-tex="\frac{\partial E}{\partial W^{(2)}_{ij}} = \underbrace{\frac{\partial E}{\partial e^{(3)}_i}}_{=\,1}\cdot\frac{\partial e^{(3)}_i}{\partial h^{(2)}_i}\cdot\frac{\partial h^{(2)}_i}{\partial z^{(2)}_i}\cdot\frac{\partial z^{(2)}_i}{\partial W^{(2)}_{ij}}"></div>

<div class="callout-blue">
  <strong>Why the chain contains only one error:</strong> the weight <span class="math-inline" data-tex="W^{(2)}_{ij}"></span> affects exactly one output. The diagram has no path from it to the second error, so that error is not in the formula. For first-layer weights this is no longer true: forks will appear there.
</div>

<p>The three factors we need can be read straight from the diagram:</p>

<table class="shape-table">
  <tr><th>Derivative</th><th>What it equals</th><th>Where it comes from</th></tr>
  <tr><td><span class="math-inline" data-tex="\partial e/\partial h"></span></td><td><span class="math-inline" data-tex="h - \mathbf y"></span></td><td>from the chosen loss function</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial h/\partial z"></span></td><td><span class="math-inline" data-tex="\sigma '(z)"></span></td><td>the activation acts elementwise</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial z/\partial w"></span></td><td>what entered the edge</td><td>the sum is linear in the weights</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial z/\partial b"></span></td><td><span class="math-inline" data-tex="1"></span></td><td>the bias enters without a factor</td></tr>
</table>

### Interactive 6 · six chains in variables

<div class="stage" id="stageLt" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="lt" viewBox="0 0 960 600" role="img" aria-label="The chain of derivatives for each weight and bias of the last layer on the network graph">
<defs><marker id="lt-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="lt-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="lt-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">what we look for</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_1"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{1j}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_2"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{2j}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(2)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">input</text><text x="192" y="128" class="cap" text-anchor="middle">sum</text><text x="300" y="128" class="cap" text-anchor="middle">activation</text><text x="462" y="128" class="cap" text-anchor="middle">sum</text><text x="570" y="128" class="cap" text-anchor="middle">activation</text><text x="716" y="128" class="cap" text-anchor="middle">error</text><text x="880" y="128" class="cap" text-anchor="middle">total</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input: 2 numbers</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 1: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 2: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss: sum over the two outputs</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial \mathbf W^{(2)} = \,?"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial W^{(2)}_{ij} = h^{(1)}_j"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial b^{(2)}_i = 1"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="200" y="46" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_1 = \left(h^{(2)}_1 - y_1\right)\sigma'\!\left(z^{(2)}_1\right)"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="200" y="68" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_2 = \left(h^{(2)}_2 - y_2\right)\sigma'\!\left(z^{(2)}_2\right)"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="535" y="46" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial e^{(3)}_i = 1"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="535" y="68" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial e^{(3)}_i / \partial h^{(2)}_i = h^{(2)}_i - y_i"></div></foreignObject></g>
<g data-key="C3" data-only="1"><foreignObject x="535" y="90" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial h^{(2)}_i / \partial z^{(2)}_i = \sigma'\!\left(z^{(2)}_i\right)"></div></foreignObject></g>
<g data-key="left"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/></g>
<g data-key="map"><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#lt-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#lt-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#lt-arb)"/></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="325" y1="212" x2="437" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="226.881" x2="441.911" y2="317.119" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="317.119" x2="441.911" y2="226.881" stroke="#C29E08" stroke-width="3.4"/><line x1="325" y1="332" x2="437" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="462" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="462" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out1" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="793" y="220" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="h^{(2)}_1 - y_1"></div></foreignObject><foreignObject x="464" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(2)}_1\right)"></div></foreignObject><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1"></div></foreignObject></g>
<g data-key="out2" data-only="1"><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="793" y="304" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="h^{(2)}_2 - y_2"></div></foreignObject><foreignObject x="464" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(2)}_2\right)"></div></foreignObject><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="462" y1="185.5" x2="462" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="480" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(2)}_1"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="462" y1="358.5" x2="462" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#lt-arr)"/><foreignObject x="480" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(2)}_2"></div></foreignObject></g>
<g data-key="q11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{11} = \delta^{(2)}_1\, h^{(1)}_1"></div></foreignObject></g>
<g data-key="q12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{12} = \delta^{(2)}_1\, h^{(1)}_2"></div></foreignObject></g>
<g data-key="gb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{1} = \delta^{(2)}_1"></div></foreignObject></g>
<g data-key="q21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{21} = \delta^{(2)}_2\, h^{(1)}_1"></div></foreignObject></g>
<g data-key="q22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{22} = \delta^{(2)}_2\, h^{(1)}_2"></div></foreignObject></g>
<g data-key="gb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{2} = \delta^{(2)}_2"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFFBEB" stroke="#C29E08" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8F7406;font-weight:400"><span>Six layer parameters, six chains: only the last factor differs</span></div></foreignObject></g>
<text x="40" y="590" class="legend">red: backward pass and derivatives · yellow: parameters and their signal · finished gradients collect at the bottom</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 allw pb yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">Step 1 · what we look for</div>
      <h4>Six numbers, not one</h4>
      <p>The four weights and two biases of the last layer. The local derivatives of each column will appear above it, and the finished gradients will collect at the bottom: by the last step all six will be there side by side.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 out1 yl11 yl12 yl21 yl22 mm1" data-focus="out1">
      <div class="step-kicker">Step 2 · the shared piece for output 1</div>
      <h4>The path from the error to the first output’s sum</h4>
      <p>It is the same for all parameters leading to node <span class="math-inline" data-tex="z^{(2)}_{1}"></span>. We compute it once and call it delta.</p>
      <div class="math-display" data-tex="\delta^{(2)}_1 = \frac{\partial E}{\partial z^{(2)}_1} = \frac{\partial E}{\partial e^{(3)}_1}\cdot\frac{\partial e^{(3)}_1}{\partial h^{(2)}_1}\cdot\frac{\partial h^{(2)}_1}{\partial z^{(2)}_1} = 1\cdot\left(h^{(2)}_1 - y_1\right)\cdot\sigma'\!\left(z^{(2)}_1\right)"></div>
      <p>Delta shows how sensitive the total error is to the sum at this node.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 out1 w11 yl12 yl21 yl22 mm2" data-focus="w11">
      <div class="step-kicker">Step 3 · parameter 1 of 6</div>
      <h4>The weight from the first hidden node to the first output</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(2)}_{11}} = \frac{\partial E}{\partial z^{(2)}_1}\cdot\frac{\partial z^{(2)}_1}{\partial W^{(2)}_{11}} = \delta^{(2)}_1\, h^{(1)}_1"></div>
      <p>The last factor is added to the shared piece: what entered the edge.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 q12 out1 w11 w12 yl21 yl22 mm2" data-focus="w12">
      <div class="step-kicker">Step 4 · parameter 2 of 6</div>
      <h4>The weight from the second hidden node to the same output</h4>
      <p>The beginning of the chain is the same: compare the two formulas at the bottom. Only the end has changed: now <span class="math-inline" data-tex="h^{(1)}_{2}"></span> comes in along the edge.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 out2 w11 w12 yl21 yl22 mm3" data-focus="out2">
      <div class="step-kicker">Step 5 · the shared piece for output 2</div>
      <h4>The second delta</h4>
      <p>This mirrors the first one, but with index 2: another error and another point where the sigmoid’s derivative is taken. Two output nodes have two deltas.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 out2 w11 w12 w21 yl22 mm4" data-focus="w21">
      <div class="step-kicker">Step 6 · parameter 3 of 6</div>
      <h4>The weight from the first hidden node to the second output</h4>
      <p>The delta is the second one, and the edge input is again <span class="math-inline" data-tex="h^{(1)}_{1}"></span>. The first index of the weight selects the delta, the second selects the activation.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 q22 out2 w11 w12 w21 w22 mm4" data-focus="w22">
      <div class="step-kicker">Step 7 · parameter 4 of 6</div>
      <h4>The last weight of the layer</h4>
      <p>The four formulas stand side by side at the bottom, and all have the form “delta of the output node × activation of the input node”. The top row belongs to the first output, the bottom row to the second: this is already a 2×2 matrix.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 A2 q11 q12 q21 q22 gb1 gb2 out1 out2 w11 w12 w21 w22 ab1 ab2 pb mm5" data-focus="ab1 ab2 pb">
      <div class="step-kicker">Step 8 · parameters 5 and 6</div>
      <h4>For biases the factor equals one</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial b^{(2)}_i} = \frac{\partial E}{\partial z^{(2)}_i}\cdot\underbrace{\frac{\partial z^{(2)}_i}{\partial b^{(2)}_i}}_{=\,1} = \delta^{(2)}_i"></div>
      <p>That is why the input is not a separate factor in the formula for the bias gradient, unlike the formula for the weight gradient.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 q11 q12 q21 q22 gb1 gb2 w11 w12 w21 w22 ab1 ab2 sum mm5" data-focus="sum">
      <div class="step-kicker">Step 9 · summary</div>
      <h4>All six formulas on one screen</h4>
      <p>Each contains only a delta and an activation: the derivatives and the loss function are already inside <span class="math-inline" data-tex="\boldsymbol\delta^{(2)}"></span>. We put the four weight formulas into a table:</p>
      <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} \delta^{(2)}_1 h^{(1)}_1 &amp; \delta^{(2)}_1 h^{(1)}_2 \\ \delta^{(2)}_2 h^{(1)}_1 &amp; \delta^{(2)}_2 h^{(1)}_2 \end{pmatrix}"></div>
      <p>This uniformity lets us move on to matrices, which we do at the end of this part.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### Interactive 7 · the same six chains in numbers

<p>
  The steps match the previous scene: where the formula <span class="math-inline" data-tex="\delta^{(2)}_{1}\cdot h^{(1)}_{1}"></span> stood, now you see its value.
</p>

<div class="stage" id="stageLtn" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="ltn" viewBox="0 0 960 600" role="img" aria-label="The same six chains of the last layer with numbers substituted">
<defs><marker id="ltn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="ltn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="ltn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">what we look for</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="185" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_1"></span></span></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="335" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{1j}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\delta^{(2)}_2"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial W^{(2)}_{2j}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(2)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">input</text><text x="192" y="128" class="cap" text-anchor="middle">sum</text><text x="300" y="128" class="cap" text-anchor="middle">activation</text><text x="462" y="128" class="cap" text-anchor="middle">sum</text><text x="570" y="128" class="cap" text-anchor="middle">activation</text><text x="716" y="128" class="cap" text-anchor="middle">error</text><text x="880" y="128" class="cap" text-anchor="middle">total</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input: 2 numbers</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 1: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 2: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss: sum over the two outputs</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \left(0.5037,\; 0.5842\right)"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial W^{(2)}_{ij} = h^{(1)}_j"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_i / \partial b^{(2)}_i = 1"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="200" y="46" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_1 = (-0.4684)(0.2490) = -0.1166"></div></foreignObject></g>
<g data-key="B2" data-only="1"><foreignObject x="200" y="68" width="290" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(2)}_2 = (0.6459)(0.2287) = 0.1477"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="535" y="46" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial e^{(3)}_i = 1"></div></foreignObject></g>
<g data-key="C2" data-only="1"><foreignObject x="535" y="68" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} - \mathbf y = \left(-0.4684,\; 0.6459\right)"></div></foreignObject></g>
<g data-key="C3" data-only="1"><foreignObject x="535" y="90" width="390" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(2)}\right) = \left(0.2490,\; 0.2287\right)"></div></foreignObject></g>
<g data-key="left"><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/></g>
<g data-key="map"><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#ltn-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#ltn-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#ltn-arb)"/></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="325" y1="212" x2="437" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="226.881" x2="441.911" y2="317.119" stroke="#C29E08" stroke-width="3.4"/><line x1="320.089" y1="317.119" x2="441.911" y2="226.881" stroke="#C29E08" stroke-width="3.4"/><line x1="325" y1="332" x2="437" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="462" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="462" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out1" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="793" y="220" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="-0.4684"></div></foreignObject><foreignObject x="464" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2490"></div></foreignObject><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.1166"></div></foreignObject></g>
<g data-key="out2" data-only="1"><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="793" y="304" width="30" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="591" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="0.6459"></div></foreignObject><foreignObject x="464" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2287"></div></foreignObject><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.1477"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0588"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0744"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0681"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0863"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="462" y1="185.5" x2="462" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="480" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.1166"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="462" y1="358.5" x2="462" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#ltn-arr)"/><foreignObject x="480" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.1477"></div></foreignObject></g>
<g data-key="vh1" data-only="1"><foreignObject x="257" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5037"></div></foreignObject><foreignObject x="257" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5842"></div></foreignObject></g>
<g data-key="q11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{11} = (-0.1166)(0.5037) = -0.0588"></div></foreignObject></g>
<g data-key="q12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{12} = (-0.1166)(0.5842) = -0.0681"></div></foreignObject></g>
<g data-key="gb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{1} = -0.1166"></div></foreignObject></g>
<g data-key="q21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{21} = (0.1477)(0.5037) = 0.0744"></div></foreignObject></g>
<g data-key="q22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(2)}_{22} = (0.1477)(0.5842) = 0.0863"></div></foreignObject></g>
<g data-key="gb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(2)}_{2} = 0.1477"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFFBEB" stroke="#C29E08" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8F7406;font-weight:400"><span>Six layer parameters, six chains: only the last factor differs</span></div></foreignObject></g>
<text x="40" y="590" class="legend">red: backward pass and derivatives · yellow: parameters and their signal · finished gradients collect at the bottom</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 allw pb yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">Step 1 · what we take from the cache</div>
      <h4>We need four vectors</h4>
      <p>The activations of the first layer, the network output, the target and the derivative of the sigmoid at the points <span class="math-inline" data-tex="\mathbf z^{(2)}"></span>. All of this was already computed in the forward pass.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 out1 yl11 yl12 yl21 yl22 mm1" data-focus="out1">
      <div class="step-kicker">Step 2 · delta of the first output</div>
      <h4>Minus means “raise it”</h4>
      <p>The miss is −0.4684: the output is below the target. We multiply by the derivative of the sigmoid, 0.2490, which is almost at its maximum, and get <span class="math-inline" data-tex="\delta^{(2)}_{1} = -0.1166"></span>.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 out1 w11 yl12 yl21 yl22 mm2 vh1" data-focus="w11">
      <div class="step-kicker">Step 3 · parameter 1 of 6</div>
      <h4>−0.0588</h4>
      <p>The gradient is negative: the descent step goes in the opposite direction, so this weight will grow and the first output will rise.</p>
    </div>
    <div class="step-panel" data-on="map D1 C1 C2 C3 B1 A1 q11 q12 out1 w11 w12 yl21 yl22 mm2 vh1" data-focus="w12">
      <div class="step-kicker">Step 4 · parameter 2 of 6</div>
      <h4>−0.0681</h4>
      <p>The delta factor is the same, but the activation is larger (0.5842 versus 0.5037), so the gradient is also larger in absolute value. The weight from the node with the larger activation gets the larger correction.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 out2 w11 w12 yl21 yl22 mm3 vh1" data-focus="out2">
      <div class="step-kicker">Step 5 · delta of the second output</div>
      <h4>Plus means “lower it”</h4>
      <p>The miss is 0.6459 with a target of zero, the derivative is 0.2287, so <span class="math-inline" data-tex="\delta^{(2)}_{2} = 0.1477"></span>. In absolute value it is larger than the first delta: this output was further off.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 out2 w11 w12 w21 yl22 mm4 vh1" data-focus="w21">
      <div class="step-kicker">Step 6 · parameter 3 of 6</div>
      <h4>0.0744</h4>
      <p>Positive: the weight will decrease.</p>
    </div>
    <div class="step-panel" data-on="map C1 C2 C3 B1 B2 A1 q11 q12 q21 q22 out2 w11 w12 w21 w22 mm4 vh1" data-focus="w22">
      <div class="step-kicker">Step 7 · parameter 4 of 6</div>
      <h4>0.0863: the largest gradient among the layer’s weights</h4>
      <p>Here the largest delta meets the largest activation.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 A2 q11 q12 q21 q22 gb1 gb2 out1 out2 w11 w12 w21 w22 ab1 ab2 pb mm5 vh1" data-focus="ab1 ab2 pb">
      <div class="step-kicker">Step 8 · parameters 5 and 6</div>
      <h4>The bias gradients equal the deltas</h4>
      <p>−0.1166 and 0.1477, with no extra multiplication. Both are larger in absolute value than any weight gradient of this layer.</p>
    </div>
    <div class="step-panel" data-on="map B1 B2 q11 q12 q21 q22 gb1 gb2 w11 w12 w21 w22 ab1 ab2 sum mm5 vh1" data-focus="sum">
      <div class="step-kicker">Step 9 · summary</div>
      <h4>Six numbers of the last layer</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix}, \qquad \frac{\partial E}{\partial \mathbf b^{(2)}} = \begin{pmatrix} -0.1166 \\ 0.1477 \end{pmatrix}"></div>
      <div class="worked-example">
        <div class="worked-label">Numerical example · patterns in the matrix</div>
        <div class="worked-trace">
          <div class="worked-trace-title">What you can see without computing</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">rows</div>
            <div class="math-display worked-trace-math" data-tex="-0.0588 : -0.0681 \;=\; 0.0744 : 0.0863"></div>
            <div class="worked-trace-note">both rows are proportional to the same activation vector</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">signs</div>
            <div class="math-display worked-trace-math" data-tex="\mathrm{sign} = \mathrm{sign}\left(\boldsymbol\delta^{(2)}\right)"></div>
            <div class="worked-trace-note">the sign of a whole row is set by the delta of its output node</div>
          </div>
        </div>
        <p class="worked-reading">The gradient matrix is the product of two vectors, so its four numbers are not independent. We will write this as a matrix at the end of the part.</p>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### Six formulas in one expression

<p>
  In the four weight chains, the first two factors depend only on the output number and not on the node the weight comes from. So we can write delta as a whole vector:
</p>

<div class="math-display" data-tex="\boldsymbol\delta^{(2)} = \frac{\partial E}{\partial \mathbf h^{(2)}} \odot \sigma'\!\left(\mathbf z^{(2)}\right)"></div>

<div class="callout-blue">
  <strong>What <span class="math-inline" data-tex="\odot"></span> means:</strong> elementwise multiplication of vectors. Formally, this is the diagonal Jacobian matrix of the activation. The sigmoid is applied to each component separately, so everything off the diagonal is zero, and multiplying by such a matrix reduces to elementwise multiplication.
</div>

<p>
  Delta is the only quantity a layer passes to the neighboring layer. The four formulas <span class="math-inline" data-tex="\delta_i h_j"></span> are the cells of a multiplication table: the row shows where the edge goes, the column shows where it comes from. This match is the reason why the weight notation puts “to” first and “from” second. The delta vector written vertically and the activation vector written horizontally give the same table:
</p>

<div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(2)}} = \boldsymbol\delta^{(2)}\left(\mathbf h^{(1)}\right)^{\!\top}, \qquad \frac{\partial E}{\partial \mathbf b^{(2)}} = \boldsymbol\delta^{(2)} \\[6pt] \begin{pmatrix} -0.1166 \\ 0.1477 \end{pmatrix}\begin{pmatrix} 0.5037 &amp; 0.5842 \end{pmatrix} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix} \end{gathered}"></div>

<p>
  Dimension check: a 2×1 column times a 1×2 row gives 2×2, the shape of <span class="math-inline" data-tex="\mathbf W^{(2)}"></span>. A gradient always has the same shape as its parameter, otherwise we could not subtract it.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> all six gradients of the layer are built from two deltas. The gradient of a weight equals the delta of its output node multiplied by the input of the edge. The gradient of a bias equals the delta itself. In matrix notation this is <span class="math-inline" data-tex="\partial E/\partial \mathbf W = \boldsymbol\delta\, \mathbf h^{\top}"></span> and <span class="math-inline" data-tex="\partial E/\partial \mathbf b = \boldsymbol\delta"></span>.
</div>

---

## Part 4. The first layer: a fork forward, a sum backward

<p>
  The first-layer parameters bring something new. The activation <span class="math-inline" data-tex="h^{(1)}_{1}"></span> goes to all the nodes of the next layer, not just one, and affects the total error through each of them. So now there are several paths from a parameter to <span class="math-inline" data-tex="E"></span>.
</p>

<p>
  The rule is this: <strong>if several edges leave a node going forward, contributions come back along them, and these contributions add up.</strong>
</p>

<div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_j} = \sum_{k} \frac{\partial E}{\partial z^{(2)}_k}\cdot\frac{\partial z^{(2)}_k}{\partial h^{(1)}_j} = \sum_{k} \delta^{(2)}_k\, W^{(2)}_{kj}"></div>

<div class="callout-blue">
  <strong>Where the delta came from:</strong> we already computed the expression <span class="math-inline" data-tex="\partial E/\partial z^{(2)}_{k}"></span> in Part 3. The previously processed layer left a finished result, and nobody computes it a second time: this is why backprop is fast.
</div>

### Interactive 8 · six first-layer chains in variables

<div class="stage" id="stageFb" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fb" viewBox="0 0 960 600" role="img" aria-label="Forks and sums over branches when deriving the first-layer gradients on the network graph">
<defs><marker id="fb-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fb-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fb-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">what we look for</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="255" y="35" class="mm" text-anchor="middle">fork</text>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="405" y="35" class="mm" text-anchor="middle">sum of branches</text>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\boldsymbol\delta^{(1)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf W^{(1)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(1)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">input</text><text x="192" y="128" class="cap" text-anchor="middle">sum</text><text x="300" y="128" class="cap" text-anchor="middle">activation</text><text x="462" y="128" class="cap" text-anchor="middle">sum</text><text x="570" y="128" class="cap" text-anchor="middle">activation</text><text x="716" y="128" class="cap" text-anchor="middle">error</text><text x="880" y="128" class="cap" text-anchor="middle">total</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input: 2 numbers</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 1: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 2: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss: sum over the two outputs</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial \mathbf W^{(1)} = \,?"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial \mathbf b^{(1)} = \,?"></div></foreignObject></g>
<g data-key="D3" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(1)}_i / \partial W^{(1)}_{ij} = x^{(0)}_j"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="195" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_1 = \delta^{(2)}_1 W^{(2)}_{11} + \delta^{(2)}_2 W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="195" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_2 = \delta^{(2)}_1 W^{(2)}_{12} + \delta^{(2)}_2 W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="A3" data-only="1"><foreignObject x="195" y="90" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\delta^{(1)}_j = \partial E / \partial h^{(1)}_j \cdot \sigma'\!\left(z^{(1)}_j\right)"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="520" y="46" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(2)}_k / \partial h^{(1)}_j = W^{(2)}_{kj}"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="715" y="46" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\boldsymbol\delta^{(2)} = \partial E / \partial \mathbf z^{(2)}"></div></foreignObject></g>
<g data-key="map"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fb-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fb-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fb-arb)"/></g>
<g data-key="yk11" data-only="1"><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{11}"></div></foreignObject></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{11}"></div></foreignObject></g>
<g data-key="yk21" data-only="1"><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{21}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="yk12" data-only="1"><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{12}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{12}"></div></foreignObject></g>
<g data-key="yk22" data-only="1"><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="87" y1="212" x2="167" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="228.957" x2="173.63" y2="315.043" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="315.043" x2="173.63" y2="228.957" stroke="#C29E08" stroke-width="3.4"/><line x1="87" y1="332" x2="167" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="192" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="192" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1"></div></foreignObject><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2"></div></foreignObject></g>
<g data-key="fk1" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1 W^{(2)}_{11}"></div></foreignObject><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2 W^{(2)}_{21}"></div></foreignObject></g>
<g data-key="fk2" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_1 W^{(2)}_{12}"></div></foreignObject><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(2)}_2 W^{(2)}_{22}"></div></foreignObject></g>
<g data-key="tl1" data-only="1"><line x1="273.5" y1="212" x2="220" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="194" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(1)}_1\right)"></div></foreignObject><foreignObject x="149" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(1)}_1"></div></foreignObject></g>
<g data-key="tl2" data-only="1"><line x1="273.5" y1="332" x2="220" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="194" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="\sigma'\!\left(z^{(1)}_2\right)"></div></foreignObject><foreignObject x="149" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\delta^{(1)}_2"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="165.5" y1="212" x2="90" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{11}"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="172.528" y1="314.026" x2="82.574" y2="230.992" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{21}"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="172.528" y1="229.974" x2="82.574" y2="313.008" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{12}"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="165.5" y1="332" x2="90" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\partial W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="192" y1="185.5" x2="192" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="210" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(1)}_1"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="192" y1="358.5" x2="192" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fb-arr)"/><foreignObject x="210" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\partial b^{(1)}_2"></div></foreignObject></g>
<g data-key="r11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{11} = \delta^{(1)}_1 x^{(0)}_1"></div></foreignObject></g>
<g data-key="r12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{12} = \delta^{(1)}_1 x^{(0)}_2"></div></foreignObject></g>
<g data-key="rb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_1 = \delta^{(1)}_1"></div></foreignObject></g>
<g data-key="r21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{21} = \delta^{(1)}_2 x^{(0)}_1"></div></foreignObject></g>
<g data-key="r22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{22} = \delta^{(1)}_2 x^{(0)}_2"></div></foreignObject></g>
<g data-key="rb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_2 = \delta^{(1)}_2"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#9C0908;font-weight:400"><span>The signal reaches the first layer weakened: the branches partly cancel each other</span></div></foreignObject></g>
<text x="40" y="590" class="legend">red: backward pass and derivatives · yellow: parameters and their signal · finished gradients collect at the bottom</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 D2 allw pb yk11 yk12 yk21 yk22 yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">Step 1 · what we look for</div>
      <h4>Six parameters again</h4>
      <p>Four weights and two biases of the first layer. The answer has the same structure as before, but the path to it is longer.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm1" data-focus="fk1">
      <div class="step-kicker">Step 2 · fork</div>
      <h4>One node affects both outputs</h4>
      <p>Anything that changes <span class="math-inline" data-tex="h^{(1)}_{1}"></span> changes both <span class="math-inline" data-tex="z^{(2)}_{1}"></span> and <span class="math-inline" data-tex="z^{(2)}_{2}"></span>. The derivative of a linear node with respect to its input equals the edge weight, so both contributions can be read from the diagram.</p>
      <div class="math-display" data-tex="\frac{\partial z^{(2)}_k}{\partial h^{(1)}_j} = W^{(2)}_{kj}"></div>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm2" data-focus="fk1">
      <div class="step-kicker">Step 3 · sum for the first node</div>
      <h4>Adding the contributions of both branches</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_1} = \frac{\partial E}{\partial z^{(2)}_1}\frac{\partial z^{(2)}_1}{\partial h^{(1)}_1} + \frac{\partial E}{\partial z^{(2)}_2}\frac{\partial z^{(2)}_2}{\partial h^{(1)}_1} = \delta^{(2)}_1 W^{(2)}_{11} + \delta^{(2)}_2 W^{(2)}_{21}"></div>
      <p>The sum contains weights with different first indices and a common second index. This is a column of the matrix <span class="math-inline" data-tex="\mathbf W^{(2)}"></span>, and at the end of the part it will give us the transpose.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 A2 out fk1 fk2 yk11 yk12 yk21 yk22 mm2" data-focus="fk2">
      <div class="step-kicker">Step 4 · sum for the second node</div>
      <h4>The same for the second hidden node</h4>
      <p>Only the second index of the weights changes. The two sums stand side by side, and you can see that they share no weights.</p>
    </div>
    <div class="step-panel" data-on="map C1 A1 A2 A3 fk1 fk2 tl1 tl2 yk11 yk12 yk21 yk22 mm3" data-focus="tl1 tl2">
      <div class="step-kicker">Step 5 · first-layer deltas</div>
      <h4>We go through the activation and get the same quantity as before</h4>
      <div class="math-display" data-tex="\begin{pmatrix} \delta^{(1)}_1 \\ \delta^{(1)}_2 \end{pmatrix} = \begin{pmatrix} \partial E / \partial h^{(1)}_1 \\ \partial E / \partial h^{(1)}_2 \end{pmatrix} \odot \begin{pmatrix} \sigma'\!\left(z^{(1)}_1\right) \\ \sigma'\!\left(z^{(1)}_2\right) \end{pmatrix}"></div>
      <p>The definition is the same as for <span class="math-inline" data-tex="\boldsymbol\delta^{(2)}"></span>, only the layer is different. From here the first layer is computed like the last one: we have its deltas, and the rest was in Part 3.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 tl1 w11 w12 yk21 yk22 yl11 yl12 yl21 yl22 mm4" data-focus="w11 w12">
      <div class="step-kicker">Step 6 · parameters 1 and 2</div>
      <h4>Weights leading to the first hidden node</h4>
      <p>The last factor equals what entered the edge. For the first layer this is the network input itself.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 r21 r22 tl1 tl2 w11 w12 w21 w22 yl11 yl12 yl21 yl22 mm4" data-focus="w21 w22">
      <div class="step-kicker">Step 7 · parameters 3 and 4</div>
      <h4>Weights leading to the second hidden node</h4>
      <p>The second delta and the same two inputs. All four formulas again have the form “delta × input”.</p>
    </div>
    <div class="step-panel" data-on="map A3 D3 r11 r12 r21 r22 rb1 rb2 tl1 tl2 w11 w12 w21 w22 ab1 ab2 pb yl11 yl12 yl21 yl22 mm5" data-focus="ab1 ab2 pb">
      <div class="step-kicker">Step 8 · parameters 5 and 6</div>
      <h4>The bias gradients again equal the deltas</h4>
      <p>As in the last layer: <span class="math-inline" data-tex="\partial z/\partial b = 1"></span>.</p>
    </div>
    <div class="step-panel" data-on="map r11 r12 r21 r22 rb1 rb2 w11 w12 w21 w22 ab1 ab2 yl11 yl12 yl21 yl22 sum mm5" data-focus="sum">
      <div class="step-kicker">Step 9 · summary</div>
      <h4>All twelve gradients of the network are derived</h4>
      <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} \delta^{(1)}_1 x^{(0)}_1 &amp; \delta^{(1)}_1 x^{(0)}_2 \\ \delta^{(1)}_2 x^{(0)}_1 &amp; \delta^{(1)}_2 x^{(0)}_2 \end{pmatrix}"></div>
      <p>Six in Part 3 and six here. The first layer differs from the last by one line: how its delta is obtained.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### Interactive 9 · the same six chains in numbers

<div class="stage" id="stageFbn" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="fbn" viewBox="0 0 960 600" role="img" aria-label="The same first-layer derivation with numbers substituted">
<defs><marker id="fbn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="fbn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="fbn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="105" y="35" class="mm" text-anchor="middle">what we look for</text>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="255" y="35" class="mm" text-anchor="middle">fork</text>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="405" y="35" class="mm" text-anchor="middle">sum of branches</text>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="485" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\boldsymbol\delta^{(1)}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="635" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf W^{(1)}"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="785" y="15.68" width="140" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="\partial \mathbf b^{(1)}"></span></span></div></foreignObject>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="62" y="128" class="cap" text-anchor="middle">input</text><text x="192" y="128" class="cap" text-anchor="middle">sum</text><text x="300" y="128" class="cap" text-anchor="middle">activation</text><text x="462" y="128" class="cap" text-anchor="middle">sum</text><text x="570" y="128" class="cap" text-anchor="middle">activation</text><text x="716" y="128" class="cap" text-anchor="middle">error</text><text x="880" y="128" class="cap" text-anchor="middle">total</text>
<line x1="30" y1="414" x2="96" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="160" y1="414" x2="332" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="430" y1="414" x2="602" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><line x1="684" y1="414" x2="915" y2="414" stroke="#D8D4C8" stroke-width="1.2"/><foreignObject x="-2" y="415.68" width="130" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input: 2 numbers</span></div></foreignObject><foreignObject x="146" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 1: <span data-tex="\mathbf W^{(1)}\ 2\times 2,\ \mathbf b^{(1)}\ 2"></span></span></div></foreignObject><foreignObject x="416" y="415.68" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>layer 2: <span data-tex="\mathbf W^{(2)}\ 2\times 2,\ \mathbf b^{(2)}\ 2"></span></span></div></foreignObject><foreignObject x="680" y="415.68" width="240" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss: sum over the two outputs</span></div></foreignObject>
<g data-key="D1" data-only="1"><foreignObject x="1" y="46" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)} = \left(0.5,\; 0.8\right)"></div></foreignObject></g>
<g data-key="D2" data-only="1"><foreignObject x="1" y="68" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\sigma'\!\left(\mathbf z^{(1)}\right) = \left(0.2500,\; 0.2429\right)"></div></foreignObject></g>
<g data-key="D3" data-only="1"><foreignObject x="1" y="90" width="190" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial z^{(1)}_i / \partial W^{(1)}_{ij} = x^{(0)}_j"></div></foreignObject></g>
<g data-key="A1" data-only="1"><foreignObject x="195" y="46" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_1 = -0.0583 + 0.0295 = -0.0288"></div></foreignObject></g>
<g data-key="A2" data-only="1"><foreignObject x="195" y="68" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\partial E / \partial h^{(1)}_2 = 0.0350 + 0.0886 = 0.1236"></div></foreignObject></g>
<g data-key="A3" data-only="1"><foreignObject x="195" y="90" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\boldsymbol\delta^{(1)} = \left(-0.0072,\; 0.0300\right)"></div></foreignObject></g>
<g data-key="B1" data-only="1"><foreignObject x="500" y="68" width="180" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\mathbf W^{(2)} = \begin{pmatrix} 0.50 &amp; -0.30 \\ 0.20 &amp; 0.60 \end{pmatrix}"></div></foreignObject></g>
<g data-key="C1" data-only="1"><foreignObject x="685" y="46" width="230" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\boldsymbol\delta^{(2)} = \left(-0.1166,\; 0.1477\right)"></div></foreignObject></g>
<g data-key="map"><circle cx="62" cy="212" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="62" cy="332" r="25" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="33" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><line x1="88.5" y1="212" x2="164" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="81.472" y1="229.974" x2="171.426" y2="313.008" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="81.472" y1="314.026" x2="171.426" y2="230.992" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="88.5" y1="332" x2="164" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="192" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_1"></div></foreignObject><line x1="192" y1="172.5" x2="192" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="192" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="171" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(1)}_2"></div></foreignObject><line x1="192" y1="371.5" x2="192" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="192" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_1"></div></foreignObject><circle cx="192" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="163" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(1)}_2"></div></foreignObject><line x1="218.5" y1="212" x2="272" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="218.5" y1="332" x2="272" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="300" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_1"></div></foreignObject><circle cx="300" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="271" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(1)}_2"></div></foreignObject><line x1="326.5" y1="212" x2="434" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="321.294" y1="227.774" x2="439.5" y2="315.334" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="321.294" y1="316.226" x2="439.5" y2="228.666" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="326.5" y1="332" x2="434" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="462" cy="154" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_1"></div></foreignObject><line x1="462" y1="172.5" x2="462" y2="184" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="462" cy="390" r="17" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="441" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="b^{(2)}_2"></div></foreignObject><line x1="462" y1="371.5" x2="462" y2="360" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="462" cy="212" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_1"></div></foreignObject><circle cx="462" cy="332" r="25" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="433" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z^{(2)}_2"></div></foreignObject><line x1="488.5" y1="212" x2="542" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="488.5" y1="332" x2="542" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="570" cy="212" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_1"></div></foreignObject><circle cx="570" cy="332" r="25" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="541" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="h^{(2)}_2"></div></foreignObject><line x1="596.5" y1="212" x2="688" y2="212" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="596.5" y1="332" x2="688" y2="332" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="716" cy="212" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="187" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_1"></div></foreignObject><circle cx="716" cy="332" r="25" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="687" y="307" width="58" height="50"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="e^{(3)}_2"></div></foreignObject><line x1="740.887" y1="221.105" x2="850.887" y2="261.349" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><line x1="740.887" y1="322.895" x2="850.887" y2="282.651" stroke="#5E5850" stroke-width="1.8" marker-end="url(#fbn-arw)"/><circle cx="880" cy="272" r="28" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="848" y="244" width="64" height="56"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><circle cx="716" cy="154" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="137" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_1"></div></foreignObject><line x1="716" y1="172.5" x2="716" y2="184" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fbn-arb)"/><circle cx="716" cy="390" r="17" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="695" y="373" width="42" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#111111;font-weight:400" data-tex="y_2"></div></foreignObject><line x1="716" y1="371.5" x2="716" y2="360" stroke="#3576C0" stroke-width="1.8" marker-end="url(#fbn-arb)"/></g>
<g data-key="yk11" data-only="1"><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{11}"></div></foreignObject></g>
<g data-key="yl11" data-only="1"><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.50"></div></foreignObject></g>
<g data-key="yk21" data-only="1"><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{21}"></div></foreignObject></g>
<g data-key="yl21" data-only="1"><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.20"></div></foreignObject></g>
<g data-key="yk12" data-only="1"><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{12}"></div></foreignObject></g>
<g data-key="yl12" data-only="1"><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="-0.30"></div></foreignObject></g>
<g data-key="yk22" data-only="1"><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="W^{(1)}_{22}"></div></foreignObject></g>
<g data-key="yl22" data-only="1"><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#8F7406;font-weight:400" data-tex="0.60"></div></foreignObject></g>
<g data-key="allw" data-only="1"><line x1="87" y1="212" x2="167" y2="212" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="228.957" x2="173.63" y2="315.043" stroke="#C29E08" stroke-width="3.4"/><line x1="80.37" y1="315.043" x2="173.63" y2="228.957" stroke="#C29E08" stroke-width="3.4"/><line x1="87" y1="332" x2="167" y2="332" stroke="#C29E08" stroke-width="3.4"/></g>
<g data-key="pb" data-only="1"><circle cx="192" cy="154" r="19" fill="none" stroke="#C29E08" stroke-width="3"/><circle cx="192" cy="390" r="19" fill="none" stroke="#C29E08" stroke-width="3"/></g>
<g data-key="out" data-only="1"><line x1="852.296" y1="261.864" x2="742.295" y2="221.62" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="689.5" y1="212" x2="598" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="543.5" y1="212" x2="490" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="419" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.1166"></div></foreignObject><line x1="852.296" y1="282.136" x2="742.295" y2="322.38" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="689.5" y1="332" x2="598" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><line x1="543.5" y1="332" x2="490" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="419" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.1477"></div></foreignObject></g>
<g data-key="fk1" data-only="1"><line x1="435.5" y1="212" x2="328" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="343" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="-0.0583"></div></foreignObject><line x1="440.706" y1="316.226" x2="322.5" y2="228.666" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="341.14" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="+0.0295"></div></foreignObject></g>
<g data-key="fk2" data-only="1"><line x1="440.706" y1="227.774" x2="322.5" y2="315.334" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="341.14" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="+0.0350"></div></foreignObject><line x1="435.5" y1="332" x2="328" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="343" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="+0.0886"></div></foreignObject></g>
<g data-key="tl1" data-only="1"><line x1="273.5" y1="212" x2="220" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="194" y="187" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2500"></div></foreignObject><foreignObject x="149" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0072"></div></foreignObject></g>
<g data-key="tl2" data-only="1"><line x1="273.5" y1="332" x2="220" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="194" y="333" width="104" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#9C0908;font-weight:400" data-tex="0.2429"></div></foreignObject><foreignObject x="149" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0300"></div></foreignObject></g>
<g data-key="w11" data-only="1"><line x1="165.5" y1="212" x2="90" y2="212" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="89" y="187" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="-0.0036"></div></foreignObject></g>
<g data-key="w21" data-only="1"><line x1="172.528" y1="314.026" x2="82.574" y2="230.992" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="88.1" y="227" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="0.0150"></div></foreignObject></g>
<g data-key="w12" data-only="1"><line x1="172.528" y1="229.974" x2="82.574" y2="313.008" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="88.1" y="293" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="-0.0058"></div></foreignObject></g>
<g data-key="w22" data-only="1"><line x1="165.5" y1="332" x2="90" y2="332" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="89" y="334" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="0.0240"></div></foreignObject></g>
<g data-key="ab1" data-only="1"><line x1="192" y1="185.5" x2="192" y2="174" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="210" y="142" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="-0.0072"></div></foreignObject></g>
<g data-key="ab2" data-only="1"><line x1="192" y1="358.5" x2="192" y2="370" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#fbn-arr)"/><foreignObject x="210" y="378" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="0.0300"></div></foreignObject></g>
<g data-key="vin" data-only="1"><foreignObject x="19" y="239" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.5"></div></foreignObject><foreignObject x="19" y="283" width="86" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#3576C0;font-weight:400" data-tex="0.8"></div></foreignObject></g>
<g data-key="r11" data-only="1"><rect x="40" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{11} = (-0.0072)(0.5) = -0.0036"></div></foreignObject></g>
<g data-key="r12" data-only="1"><rect x="336" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{12} = (-0.0072)(0.8) = -0.0058"></div></foreignObject></g>
<g data-key="rb1" data-only="1"><rect x="632" y="446" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="446" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_1 = -0.0072"></div></foreignObject></g>
<g data-key="r21" data-only="1"><rect x="40" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="40" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{21} = (0.0300)(0.5) = 0.0150"></div></foreignObject></g>
<g data-key="r22" data-only="1"><rect x="336" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="336" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial W^{(1)}_{22} = (0.0300)(0.8) = 0.0240"></div></foreignObject></g>
<g data-key="rb2" data-only="1"><rect x="632" y="490" width="288" height="38" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="632" y="490" width="288" height="38"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\partial E / \partial b^{(1)}_2 = 0.0300"></div></foreignObject></g>
<g data-key="sum" data-only="1"><rect x="40" y="538" width="880" height="30" rx="9" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".6"/><foreignObject x="50" y="541.02" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#9C0908;font-weight:400"><span>The signal reaches the first layer weakened: the branches partly cancel each other</span></div></foreignObject></g>
<text x="40" y="590" class="legend">red: backward pass and derivatives · yellow: parameters and their signal · finished gradients collect at the bottom</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map D1 D2 allw pb yk11 yk12 yk21 yk22 yl11 yl12 yl21 yl22 mm0" data-focus="allw pb">
      <div class="step-kicker">Step 1 · what we take</div>
      <h4>The deltas of the next layer plus the cache</h4>
      <p>The deltas <span class="math-inline" data-tex="\boldsymbol\delta^{(2)}"></span> were already computed in Part 3, and the input and the sigmoid derivatives are in the cache. The matrix <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> is taken in its old form, before the update: weights change only after all the gradients have been computed.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm1" data-focus="fk1">
      <div class="step-kicker">Step 2 · fork</div>
      <h4>Two routes from one node</h4>
      <p>The first output pulls the activation up, the second pulls it down. In the next step we add them.</p>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 out fk1 yk11 yk12 yk21 yk22 yl12 yl22 mm2" data-focus="fk1">
      <div class="step-kicker">Step 3 · first sum</div>
      <h4>The branches cancel each other</h4>
      <div class="worked-example">
        <div class="worked-label">Numerical example · sum of branches</div>
        <div class="worked-trace">
          <div class="worked-trace-title">The contribution of each route</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">branch 1</div>
            <div class="math-display worked-trace-math" data-tex="(-0.1166)\cdot 0.50 = -0.0583"></div>
            <div class="worked-trace-note">the first output asks to raise the activation</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">branch 2</div>
            <div class="math-display worked-trace-math" data-tex="(0.1477)\cdot 0.20 = +0.0295"></div>
            <div class="worked-trace-note">the second output asks to lower it</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">sum</div>
            <div class="math-display worked-trace-math" data-tex="-0.0583 + 0.0295 = -0.0288"></div>
            <div class="worked-trace-note">the first branch is slightly larger in absolute value</div>
          </div>
        </div>
        <p class="worked-reading">The signal reaches the first layer weakened because the demands of the outputs are partly opposite.</p>
      </div>
    </div>
    <div class="step-panel" data-on="map D1 D2 C1 B1 A1 A2 out fk1 fk2 yk11 yk12 yk21 yk22 mm2" data-focus="fk2">
      <div class="step-kicker">Step 4 · second sum</div>
      <h4>Here the contributions add up instead</h4>
      <p>0.0350 and 0.0886 are both positive, because the second column of <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> has a different combination of signs. The total is 0.1236, four times the size of the first sum.</p>
    </div>
    <div class="step-panel" data-on="map C1 A1 A2 A3 fk1 fk2 tl1 tl2 yk11 yk12 yk21 yk22 mm3" data-focus="tl1 tl2">
      <div class="step-kicker">Step 5 · first-layer deltas</div>
      <h4>The derivative of the sigmoid makes both values four times smaller</h4>
      <p>The factors 0.2500 and 0.2429 are almost at the maximum, and the signal still became four times smaller: the derivative of the sigmoid never rises above 0.25.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 tl1 w11 w12 vin yk21 yk22 yl11 yl12 yl21 yl22 mm4" data-focus="w11 w12">
      <div class="step-kicker">Step 6 · parameters 1 and 2</div>
      <h4>−0.0036 and −0.0058</h4>
      <p>The ratio of these two numbers is 1.6, the ratio of the inputs 0.8 and 0.5. They share the same delta, so only the input makes them different.</p>
    </div>
    <div class="step-panel" data-on="map A1 A2 A3 D3 r11 r12 r21 r22 tl1 tl2 w11 w12 w21 w22 vin yl11 yl12 yl21 yl22 mm4" data-focus="w21 w22">
      <div class="step-kicker">Step 7 · parameters 3 and 4</div>
      <h4>0.0150 and 0.0240</h4>
      <p>The same ratio 1.6 and a different sign: the second delta is positive. Both rows of the gradient matrix are proportional to the same input vector.</p>
    </div>
    <div class="step-panel" data-on="map A3 D3 r11 r12 r21 r22 rb1 rb2 tl1 tl2 w11 w12 w21 w22 ab1 ab2 pb yl11 yl12 yl21 yl22 mm5" data-focus="ab1 ab2 pb">
      <div class="step-kicker">Step 8 · parameters 5 and 6</div>
      <h4>−0.0072 and 0.0300</h4>
      <p>The bias gradients are larger than the weight gradients of this layer: the inputs are less than one and make the product smaller, while the factor for a bias equals one.</p>
    </div>
    <div class="step-panel" data-on="map r11 r12 r21 r22 rb1 rb2 w11 w12 w21 w22 ab1 ab2 yl11 yl12 yl21 yl22 sum mm5" data-focus="sum">
      <div class="step-kicker">Step 9 · summary and comparison of the layers</div>
      <h4>The signal became six times weaker in a single layer</h4>
      <div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \\[6pt] \left\|\boldsymbol\delta^{(2)}\right\| = 0.1882 \;\to\; \left\|\boldsymbol\delta^{(1)}\right\| = 0.0309 \end{gathered}"></div>
      <p>Part of the loss comes from the branches canceling, part from the factor <span class="math-inline" data-tex="\sigma '"></span>, which is never greater than 0.25. This is how the vanishing gradient begins.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### Where the transpose comes from

<p>
  Look at the indices in the two sums. To collect the contribution for node <span class="math-inline" data-tex="j"></span> of the previous layer, we need the weights <span class="math-inline" data-tex="W^{(2)}_{kj}"></span> for all <span class="math-inline" data-tex="k"></span>, that is, column <span class="math-inline" data-tex="j"></span> of the matrix <span class="math-inline" data-tex="\mathbf W"></span>. Matrix multiplication reads rows, so the matrix has to be transposed.
</p>

<div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf h^{(\ell-1)}} = \left(\mathbf W^{(\ell)}\right)^{\!\top} \boldsymbol\delta^{(\ell)}"></div>

<div class="callout-blue">
  <strong>Why the transpose:</strong> going forward, the matrix <span class="math-inline" data-tex="\mathbf W"></span> distributes activations to the nodes of the next layer; going backward, the same matrix collects the contributions. It has to be read in the other direction, which gives <span class="math-inline" data-tex="\mathbf W^{\top}"></span>. In general, <span class="math-inline" data-tex="\mathbf W"></span> is the Jacobian of the linear layer.
</div>

<p>
  Next, the resulting vector is multiplied elementwise by the derivative of the activation, which gives the delta of the layer. This formula expresses the delta of a layer through the delta of the next layer: it is the recursion of the backward pass. The gradients are computed as in the last layer, except that the network input takes the place of the previous layer’s activations.
</p>

<div class="math-display" data-tex="\begin{gathered} \boldsymbol\delta^{(1)} = \left(\left(\mathbf W^{(2)}\right)^{\!\top} \boldsymbol\delta^{(2)}\right) \odot \sigma'\!\left(\mathbf z^{(1)}\right) \\[4pt] \frac{\partial E}{\partial \mathbf b^{(1)}} = \boldsymbol\delta^{(1)} \end{gathered}"></div>

<div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \boldsymbol\delta^{(1)}\left(\mathbf x^{(0)}\right)^{\!\top} \\[6pt] \begin{pmatrix} -0.0072 \\ 0.0300 \end{pmatrix}\begin{pmatrix} 0.5 &amp; 0.8 \end{pmatrix} = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \end{gathered}"></div>

<div class="callout">
  <strong>Key point of this part:</strong> depth adds only the summation over branches. Once the sum is computed and turned into a delta, the layer is processed in the same way as the last one. In matrix form, the sum over branches is multiplication by the transposed weight matrix.
</div>

---

## Part 5. The backward pass with matrices

<p>
  The backward pass consists of two actions repeated at every layer: recompute the delta, then turn it into parameter gradients. A single vector is passed between layers.
</p>

### Interactive 10 · the backward pass in matrix form

<p>
  At the top is everything the forward pass left behind, and under it the gradients, which are filled in one by one. Below is the operation of the current step: each cell of the outer product appears where its row meets its column, and the columns of <span class="math-inline" data-tex="\mathbf W^{(2)}"></span> move into the rows of <span class="math-inline" data-tex="\left(\mathbf W^{(2)}\right)^{\!\top}"></span>. You can click the cells, as in the forward pass. <strong>The shape of a gradient always matches the shape of its parameter</strong>, otherwise we could not subtract it in the descent step.
</p>

<div class="stage" id="stageMbw" tabindex="0">
  <div class="stage-figure">
<svg class="mg mx" id="mbw" viewBox="0 0 760 416" role="img" aria-label="Backward pass in matrix form: the cache and the gradients at the top, the operation of the current step at the bottom"><defs><marker id="mxarw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker></defs><text x="14" y="62" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">cache</text><text x="14" y="140" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">back</text><foreignObject x="47" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)} - \mathbf y"></div></foreignObject><foreignObject x="141" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(2)})"></div></foreignObject><foreignObject x="235" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="329" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(1)})"></div></foreignObject><foreignObject x="423" y="14" width="150" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="573" y="14" width="94" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf x^{(0)}"></div></foreignObject><foreignObject x="56" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><foreignObject x="126" y="92" width="132" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(2)}"></div></foreignObject><foreignObject x="252" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(2)}"></div></foreignObject><foreignObject x="328" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf h^{(1)}"></div></foreignObject><foreignObject x="404" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(1)}"></div></foreignObject><foreignObject x="474" y="92" width="132" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(1)}"></div></foreignObject><foreignObject x="600" y="92" width="76" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(1)}"></div></foreignObject><g data-key="dat"><g class="mx-c" data-c="d.0" role="button" tabindex="0" aria-label="d.0"><rect x="66" y="36" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#A1090A">−0.4684</text></g><g class="mx-c" data-c="d.1" role="button" tabindex="0" aria-label="d.1"><rect x="66" y="58" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#A1090A">0.6459</text></g><g class="mx-c" data-c="s2.0" role="button" tabindex="0" aria-label="s2.0"><rect x="160" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="188" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2490</text></g><g class="mx-c" data-c="s2.1" role="button" tabindex="0" aria-label="s2.1"><rect x="160" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="188" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2287</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="254" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="282" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="254" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="282" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><g class="mx-c" data-c="s1.0" role="button" tabindex="0" aria-label="s1.0"><rect x="348" y="36" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="376" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2500</text></g><g class="mx-c" data-c="s1.1" role="button" tabindex="0" aria-label="s1.1"><rect x="348" y="58" width="56" height="22" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="376" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#4C8316">0.2429</text></g><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="442" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="470" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="498" y="36" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="526" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="442" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="470" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="498" y="58" width="56" height="22" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="526" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="592" y="36" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="620" y="51.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="592" y="58" width="56" height="22" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="620" y="73.68" font-size="13" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g></g><g data-key="e1" data-only="1"><rect x="66" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="66" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f1" data-only="1"><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="66" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="66" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="94" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><g data-key="e2" data-only="1"><rect x="136" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="192" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="136" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="192" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="262" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="262" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f2" data-only="1"><g class="mx-c" data-c="gW2.0.0" role="button" tabindex="0" aria-label="gW2.0.0"><rect x="136" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="164" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0588</text></g><g class="mx-c" data-c="gW2.0.1" role="button" tabindex="0" aria-label="gW2.0.1"><rect x="192" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="220" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0681</text></g><g class="mx-c" data-c="gW2.1.0" role="button" tabindex="0" aria-label="gW2.1.0"><rect x="136" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="164" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0744</text></g><g class="mx-c" data-c="gW2.1.1" role="button" tabindex="0" aria-label="gW2.1.1"><rect x="192" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="220" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0863</text></g><g class="mx-c" data-c="gb2.0" role="button" tabindex="0" aria-label="gb2.0"><rect x="262" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="290" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="gb2.1" role="button" tabindex="0" aria-label="gb2.1"><rect x="262" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="290" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><g data-key="e3" data-only="1"><rect x="338" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="338" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f3" data-only="1"><g class="mx-c" data-c="dh1.0" role="button" tabindex="0" aria-label="dh1.0"><rect x="338" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="366" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0288</text></g><g class="mx-c" data-c="dh1.1" role="button" tabindex="0" aria-label="dh1.1"><rect x="338" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="366" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1236</text></g></g><g data-key="e4" data-only="1"><rect x="414" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="414" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f4" data-only="1"><g class="mx-c" data-c="D1.0" role="button" tabindex="0" aria-label="D1.0"><rect x="414" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="442" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="D1.1" role="button" tabindex="0" aria-label="D1.1"><rect x="414" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="442" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><g data-key="e5" data-only="1"><rect x="484" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="540" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="484" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="540" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="610" y="114" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><rect x="610" y="136" width="56" height="22" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/></g><g data-key="f5" data-only="1"><g class="mx-c" data-c="gW1.0.0" role="button" tabindex="0" aria-label="gW1.0.0"><rect x="484" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="512" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0036</text></g><g class="mx-c" data-c="gW1.0.1" role="button" tabindex="0" aria-label="gW1.0.1"><rect x="540" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="568" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0058</text></g><g class="mx-c" data-c="gW1.1.0" role="button" tabindex="0" aria-label="gW1.1.0"><rect x="484" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="512" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0150</text></g><g class="mx-c" data-c="gW1.1.1" role="button" tabindex="0" aria-label="gW1.1.1"><rect x="540" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="568" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0240</text></g><g class="mx-c" data-c="gb1.0" role="button" tabindex="0" aria-label="gb1.0"><rect x="610" y="114" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="638" y="129.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="gb1.1" role="button" tabindex="0" aria-label="gb1.1"><rect x="610" y="136" width="56" height="22" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="638" y="151.5" font-size="12.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><line x1="14" y1="176" x2="746" y2="176" stroke="#E5E1D8" stroke-width="1.2"/><g data-key="b1" data-only="1"><line x1="76" y1="362" x2="660" y2="362" stroke="#5E5850" stroke-width="1.3"/><line x1="76" y1="196" x2="76" y2="362" stroke="#5E5850" stroke-width="1.3"/><line x1="76" y1="208.296" x2="660" y2="208.296" stroke="#8A8378" stroke-width="1.2" stroke-dasharray="4 3"/><text x="84" y="201.296" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">ceiling 0.25</text><text x="69" y="212.296" font-size="11.5" fill="#8A8378" text-anchor="end" font-weight="400">0.25</text><text x="69" y="366" font-size="11.5" fill="#8A8378" text-anchor="end" font-weight="400">0</text><line x1="76" y1="362" x2="76" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="76" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">−3</text><line x1="173.333" y1="362" x2="173.333" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="173.333" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">−2</text><line x1="270.667" y1="362" x2="270.667" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="270.667" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">−1</text><line x1="368" y1="362" x2="368" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="368" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">0</text><line x1="465.333" y1="362" x2="465.333" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="465.333" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">1</text><line x1="562.667" y1="362" x2="562.667" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="562.667" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">2</text><line x1="660" y1="362" x2="660" y2="366" stroke="#5E5850" stroke-width="1.1"/><text x="660" y="380" font-size="11.5" fill="#8A8378" text-anchor="middle" font-weight="400">3</text><foreignObject x="664" y="350" width="24" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z"></div></foreignObject><foreignObject x="495" y="225" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(z) = h(1-h)"></div></foreignObject><polyline points="76.0,334.2 81.8,332.7 87.7,331.1 93.5,329.4 99.4,327.6 105.2,325.7 111.0,323.8 116.9,321.7 122.7,319.6 128.6,317.4 134.4,315.1 140.2,312.7 146.1,310.2 151.9,307.7 157.8,305.0 163.6,302.2 169.4,299.4 175.3,296.5 181.1,293.4 187.0,290.3 192.8,287.2 198.6,283.9 204.5,280.6 210.3,277.2 216.2,273.8 222.0,270.3 227.8,266.8 233.7,263.3 239.5,259.7 245.4,256.2 251.2,252.6 257.0,249.1 262.9,245.7 268.7,242.2 274.6,238.9 280.4,235.7 286.2,232.5 292.1,229.5 297.9,226.6 303.8,223.9 309.6,221.3 315.4,219.0 321.3,216.8 327.1,214.9 333.0,213.2 338.8,211.7 344.6,210.5 350.5,209.5 356.3,208.8 362.2,208.4 368.0,208.3 373.8,208.4 379.7,208.8 385.5,209.5 391.4,210.5 397.2,211.7 403.0,213.2 408.9,214.9 414.7,216.8 420.6,219.0 426.4,221.3 432.2,223.9 438.1,226.6 443.9,229.5 449.8,232.5 455.6,235.7 461.4,238.9 467.3,242.2 473.1,245.7 479.0,249.1 484.8,252.6 490.6,256.2 496.5,259.7 502.3,263.3 508.2,266.8 514.0,270.3 519.8,273.8 525.7,277.2 531.5,280.6 537.4,283.9 543.2,287.2 549.0,290.3 554.9,293.4 560.7,296.5 566.6,299.4 572.4,302.2 578.2,305.0 584.1,307.7 589.9,310.2 595.8,312.7 601.6,315.1 607.4,317.4 613.3,319.6 619.1,321.7 625.0,323.8 630.8,325.7 636.6,327.6 642.5,329.4 648.3,331.1 654.2,332.7 660.0,334.2" fill="none" stroke="#C30B0A" stroke-width="2.2"/><g class="mx-a" style="--d:0.3s"><line x1="369.46" y1="213.305" x2="244" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="219" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(1)}_1"></div></foreignObject><text x="244" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2500</text><circle cx="369.5" cy="208.3" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:0.75s"><line x1="380.324" y1="213.911" x2="340" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="315" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(2)}_1"></div></foreignObject><text x="340" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2490</text><circle cx="380.3" cy="208.9" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:1.2s"><line x1="401.093" y1="217.654" x2="436" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="411" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(1)}_2"></div></foreignObject><text x="436" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2429</text><circle cx="401.1" cy="212.7" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g><g class="mx-a" style="--d:1.65s"><line x1="426.523" y1="226.392" x2="532" y2="296" stroke="#BDB6A9" stroke-width="1.1"/><foreignObject x="507" y="297" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="z^{(2)}_2"></div></foreignObject><text x="532" y="342" font-size="13.5" fill="#4C8316" text-anchor="middle" font-weight="700">0.2287</text><circle cx="426.5" cy="221.4" r="5.5" fill="#73B222" stroke="#FFFFFF" stroke-width="2"/></g></g><g data-key="b2" data-only="1"><foreignObject x="121" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf h^{(2)} - \mathbf y"></div></foreignObject><foreignObject x="269" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(2)})"></div></foreignObject><foreignObject x="417" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><g class="mx-c" data-c="d.0" role="button" tabindex="0" aria-label="d.0"><rect x="170" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.4684</text></g><g class="mx-c" data-c="d.1" role="button" tabindex="0" aria-label="d.1"><rect x="170" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.6459</text></g><g class="mx-c" data-c="s2.0" role="button" tabindex="0" aria-label="s2.0"><rect x="318" y="232" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2490</text></g><g class="mx-c" data-c="s2.1" role="button" tabindex="0" aria-label="s2.1"><rect x="318" y="270" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2287</text></g><foreignObject x="260" y="250" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\odot"></div></foreignObject><text x="428" y="276.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.2s"><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="466" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="168" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="316" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.1s;--t:1s" x="464" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:3.2s"><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="466" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="168" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="316" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:3.1s;--t:1s" x="464" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="206" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="354" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="502" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text></g><g data-key="b3" data-only="1"><foreignObject x="118" y="261" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end;text-align:right" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><foreignObject x="428" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-start;text-align:left" data-tex="\left(\mathbf h^{(1)}\right)^{\!\top}"></div></foreignObject><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="182" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="182" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g><g class="mx-c" data-c="h1.0" role="button" tabindex="0" aria-label="h1.0"><rect x="268" y="194" width="74" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="305" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5037</text></g><g class="mx-c" data-c="h1.1" role="button" tabindex="0" aria-label="h1.1"><rect x="342" y="194" width="74" height="36" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="379" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.5842</text></g><rect x="268" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:0.55s"><g class="mx-c" data-c="gW2.0.0" role="button" tabindex="0" aria-label="gW2.0.0"><rect x="268" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0588</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="gW2.0.1" role="button" tabindex="0" aria-label="gW2.0.1"><rect x="342" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0681</text></g></g><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="268" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.05s"><g class="mx-c" data-c="gW2.1.0" role="button" tabindex="0" aria-label="gW2.1.0"><rect x="268" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0744</text></g></g><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.8s"><g class="mx-c" data-c="gW2.1.1" role="button" tabindex="0" aria-label="gW2.1.1"><rect x="342" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0863</text></g></g><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><foreignObject x="267" y="312" width="150" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(2)}"></div></foreignObject><text x="342" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1) · (1×2) = (2×2)</text><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.4s;--t:0.9s"><g class="mx-c" data-c="gb2.0" role="button" tabindex="0" aria-label="gb2.0"><rect x="490" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g></g><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.65s;--t:0.9s"><g class="mx-c" data-c="gb2.1" role="button" tabindex="0" aria-label="gb2.1"><rect x="490" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g><g class="mx-a" style="--d:4.1s"><foreignObject x="467" y="312" width="120" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(2)}"></div></foreignObject></g><g class="mx-a" style="--d:4.1s"><text x="527" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">same numbers</text></g></g><g data-key="b4" data-only="1"><foreignObject x="33" y="195" width="110" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="193" y="193" width="130" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\left(\mathbf W^{(2)}\right)^{\!\top}"></div></foreignObject><foreignObject x="338" y="195" width="70" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(2)}"></div></foreignObject><foreignObject x="426" y="195" width="110" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf h^{(1)}"></div></foreignObject><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="26" y="226" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="57" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="88" y="226" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="119" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="26" y="262" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="57" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="88" y="262" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="119" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.60</text></g><g class="mx-fly" style="--dx:-170px;--dy:0px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="196" y="226" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="227" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g></g><g class="mx-fly" style="--dx:-108px;--dy:-36px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="196" y="262" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="227" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">−0.30</text></g></g><g class="mx-fly" style="--dx:-232px;--dy:36px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="258" y="226" width="62" height="36" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="289" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g></g><g class="mx-fly" style="--dx:-170px;--dy:0px;--d:0.3s;--t:1.2s"><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="258" y="262" width="62" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="289" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.60</text></g></g><g class="mx-c" data-c="D2.0" role="button" tabindex="0" aria-label="D2.0"><rect x="342" y="226" width="62" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="373" y="248.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="D2.1" role="button" tabindex="0" aria-label="D2.1"><rect x="342" y="262" width="62" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="373" y="284.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g><text x="335" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">·</text><text x="426" y="268.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:3s"><g class="mx-c" data-c="dh1.0" role="button" tabindex="0" aria-label="dh1.0"><rect x="448" y="226" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="481" y="249.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0288</text></g></g><rect class="mx-flash" style="--d:1.7s;--t:2s" x="194" y="224" width="128" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.7s;--t:2s" x="340" y="224" width="66" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.9s;--t:0.8s" x="446" y="224" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:5.1s"><g class="mx-c" data-c="dh1.1" role="button" tabindex="0" aria-label="dh1.1"><rect x="448" y="262" width="66" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="481" y="285.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1236</text></g></g><rect class="mx-flash" style="--d:3.8s;--t:2s" x="194" y="260" width="128" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:3.8s;--t:2s" x="340" y="224" width="66" height="76" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:5s;--t:0.8s" x="446" y="260" width="70" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="88" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="258" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×2)</text><text x="373" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="481" y="315" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="14" y="334" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">node 1</text><g class="mx-a" style="--d:2s"><text x="227" y="334" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">−0.0583</text></g><g class="mx-a" style="--d:2.4s"><text x="289" y="334" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.0295</text></g><g class="mx-a" style="--d:2.8s"><text x="481" y="334" font-size="14" fill="#A1090A" text-anchor="middle" font-weight="700">= −0.0288</text></g><text x="14" y="359" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">node 2</text><g class="mx-a" style="--d:4.1s"><text x="227" y="359" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">0.0350</text></g><g class="mx-a" style="--d:4.5s"><text x="289" y="359" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">+0.0886</text></g><g class="mx-a" style="--d:4.9s"><text x="481" y="359" font-size="14" fill="#A1090A" text-anchor="middle" font-weight="700">= 0.1236</text></g><line x1="605" y1="234" x2="705" y2="234" stroke="#BDB6A9" stroke-width="1.5"/><line x1="605" y1="286" x2="705" y2="234" stroke="#BDB6A9" stroke-width="1.5"/><line x1="605" y1="234" x2="705" y2="286" stroke="#BDB6A9" stroke-width="1.5"/><line x1="605" y1="286" x2="705" y2="286" stroke="#BDB6A9" stroke-width="1.5"/><line class="mx-flash" style="--d:1.7s;--t:2s" x1="605" y1="234" x2="705" y2="234" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:1.7s;--t:2s" x1="605" y1="234" x2="705" y2="286" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:3.8s;--t:2s" x1="605" y1="286" x2="705" y2="234" stroke="#D83BB9" stroke-width="3.2"/><line class="mx-flash" style="--d:3.8s;--t:2s" x1="605" y1="286" x2="705" y2="286" stroke="#D83BB9" stroke-width="3.2"/><circle cx="590" cy="234" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="575" y="221" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_1"></div></foreignObject><circle cx="590" cy="286" r="15" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="575" y="273" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="h_2"></div></foreignObject><circle cx="720" cy="234" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="705" y="221" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_1"></div></foreignObject><circle cx="720" cy="286" r="15" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="705" y="273" width="30" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:12px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="z_2"></div></foreignObject><text x="655" y="332" font-size="12" fill="#8A8378" text-anchor="middle" font-weight="400">column: edges from one node</text></g><g data-key="b5" data-only="1"><foreignObject x="121" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf h^{(1)}"></div></foreignObject><foreignObject x="269" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\sigma'(\mathbf z^{(1)})"></div></foreignObject><foreignObject x="417" y="198" width="170" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\boldsymbol\delta^{(1)}"></div></foreignObject><g class="mx-c" data-c="dh1.0" role="button" tabindex="0" aria-label="dh1.0"><rect x="170" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0288</text></g><g class="mx-c" data-c="dh1.1" role="button" tabindex="0" aria-label="dh1.1"><rect x="170" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="206" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.1236</text></g><g class="mx-c" data-c="s1.0" role="button" tabindex="0" aria-label="s1.0"><rect x="318" y="232" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2500</text></g><g class="mx-c" data-c="s1.1" role="button" tabindex="0" aria-label="s1.1"><rect x="318" y="270" width="72" height="38" rx="3" fill="#EDF7DD" stroke="#73B222" stroke-width="1.2"/><text x="354" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#4C8316">0.2429</text></g><foreignObject x="260" y="250" width="40" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#5E5850;font-weight:400;justify-content:center;text-align:center" data-tex="\odot"></div></foreignObject><text x="428" y="276.8" font-size="20" fill="#5E5850" text-anchor="middle" font-weight="400">=</text><g class="mx-a" style="--d:1.2s"><g class="mx-c" data-c="D1.0" role="button" tabindex="0" aria-label="D1.0"><rect x="466" y="232" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="256.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="168" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:1.8s" x="316" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.1s;--t:1s" x="464" y="230" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><g class="mx-a" style="--d:3.2s"><g class="mx-c" data-c="D1.1" role="button" tabindex="0" aria-label="D1.1"><rect x="466" y="270" width="72" height="38" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="502" y="294.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="168" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.3s;--t:1.8s" x="316" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:3.1s;--t:1s" x="464" y="268" width="76" height="42" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><text x="206" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="354" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text><text x="502" y="326" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1)</text></g><g data-key="b6" data-only="1"><foreignObject x="118" y="261" width="56" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-end;text-align:right" data-tex="\boldsymbol\delta^{(1)}"></div></foreignObject><foreignObject x="428" y="197" width="90" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:flex-start;text-align:left" data-tex="\left(\mathbf x^{(0)}\right)^{\!\top}"></div></foreignObject><g class="mx-c" data-c="D1.0" role="button" tabindex="0" aria-label="D1.0"><rect x="182" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="D1.1" role="button" tabindex="0" aria-label="D1.1"><rect x="182" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="219" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g><g class="mx-c" data-c="x.0" role="button" tabindex="0" aria-label="x.0"><rect x="268" y="194" width="74" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="305" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.5</text></g><g class="mx-c" data-c="x.1" role="button" tabindex="0" aria-label="x.1"><rect x="342" y="194" width="74" height="36" rx="3" fill="#E8F0F7" stroke="#3576C0" stroke-width="1.2"/><text x="379" y="217.04" font-size="14" font-weight="600" text-anchor="middle" fill="#2A5E9B">0.8</text></g><rect x="268" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:0.55s"><g class="mx-c" data-c="gW1.0.0" role="button" tabindex="0" aria-label="gW1.0.0"><rect x="268" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0036</text></g></g><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:0.3s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="240" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="gW1.0.1" role="button" tabindex="0" aria-label="gW1.0.1"><rect x="342" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="262.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0058</text></g></g><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="180" y="238" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.05s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="268" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.05s"><g class="mx-c" data-c="gW1.1.0" role="button" tabindex="0" aria-label="gW1.1.0"><rect x="268" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="305" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0150</text></g></g><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:1.8s;--t:0.8s" x="266" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect x="342" y="276" width="74" height="36" rx="3" fill="#FAFAF8" stroke="#C9C2B8" stroke-width="1.2" stroke-dasharray="3 2"/><g class="mx-a" style="--d:2.8s"><g class="mx-c" data-c="gW1.1.1" role="button" tabindex="0" aria-label="gW1.1.1"><rect x="342" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="379" y="298.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0240</text></g></g><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="180" y="274" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><rect class="mx-flash" style="--d:2.55s;--t:0.8s" x="340" y="192" width="78" height="40" rx="5" fill="none" stroke="#D83BB9" stroke-width="2.6"/><foreignObject x="267" y="312" width="150" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(1)}"></div></foreignObject><text x="342" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">(2×1) · (1×2) = (2×2)</text><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.4s;--t:0.9s"><g class="mx-c" data-c="gb1.0" role="button" tabindex="0" aria-label="gb1.0"><rect x="490" y="240" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="263.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g></g><g class="mx-fly" style="--dx:-308px;--dy:0px;--d:3.65s;--t:0.9s"><g class="mx-c" data-c="gb1.1" role="button" tabindex="0" aria-label="gb1.1"><rect x="490" y="276" width="74" height="36" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="527" y="299.04" font-size="14" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><g class="mx-a" style="--d:4.1s"><foreignObject x="467" y="312" width="120" height="32"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(1)}"></div></foreignObject></g><g class="mx-a" style="--d:4.1s"><text x="527" y="358" font-size="12" fill="#968F85" text-anchor="middle" font-weight="400">same numbers</text></g></g><g data-key="b7" data-only="1"><foreignObject x="50" y="185" width="100" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(1)}"></div></foreignObject><foreignObject x="235" y="185" width="130" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(1)}"></div></foreignObject><foreignObject x="465" y="185" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(1)}"></div></foreignObject><foreignObject x="575" y="185" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(1)}"></div></foreignObject><g class="mx-c" data-c="W1.0.0" role="button" tabindex="0" aria-label="W1.0.0"><rect x="40" y="212" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><g class="mx-c" data-c="W1.0.1" role="button" tabindex="0" aria-label="W1.0.1"><rect x="100" y="212" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">−0.20</text></g><g class="mx-c" data-c="W1.1.0" role="button" tabindex="0" aria-label="W1.1.0"><rect x="40" y="242" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.40</text></g><g class="mx-c" data-c="W1.1.1" role="button" tabindex="0" aria-label="W1.1.1"><rect x="100" y="242" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.30</text></g><g class="mx-c" data-c="b1.0" role="button" tabindex="0" aria-label="b1.0"><rect x="470" y="212" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.10</text></g><g class="mx-c" data-c="b1.1" role="button" tabindex="0" aria-label="b1.1"><rect x="470" y="242" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">−0.10</text></g><line x1="170" y1="242" x2="230" y2="242" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="540" y1="242" x2="590" y2="242" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><g class="mx-a" style="--d:0.2s"><g class="mx-c" data-c="gW1.0.0" role="button" tabindex="0" aria-label="gW1.0.0"><rect x="240" y="212" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0036</text></g><g class="mx-c" data-c="gW1.0.1" role="button" tabindex="0" aria-label="gW1.0.1"><rect x="300" y="212" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0058</text></g><g class="mx-c" data-c="gW1.1.0" role="button" tabindex="0" aria-label="gW1.1.0"><rect x="240" y="242" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0150</text></g><g class="mx-c" data-c="gW1.1.1" role="button" tabindex="0" aria-label="gW1.1.1"><rect x="300" y="242" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0240</text></g></g><g class="mx-a" style="--d:0.5s"><g class="mx-c" data-c="gb1.0" role="button" tabindex="0" aria-label="gb1.0"><rect x="600" y="212" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="231.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0072</text></g><g class="mx-c" data-c="gb1.1" role="button" tabindex="0" aria-label="gb1.1"><rect x="600" y="242" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="261.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0300</text></g></g><foreignObject x="50" y="283" width="100" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf W^{(2)}"></div></foreignObject><foreignObject x="235" y="283" width="130" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf W^{(2)}"></div></foreignObject><foreignObject x="465" y="283" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\mathbf b^{(2)}"></div></foreignObject><foreignObject x="575" y="283" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400;justify-content:center;text-align:center" data-tex="\partial E/\partial \mathbf b^{(2)}"></div></foreignObject><g class="mx-c" data-c="W2.0.0" role="button" tabindex="0" aria-label="W2.0.0"><rect x="40" y="310" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.50</text></g><g class="mx-c" data-c="W2.0.1" role="button" tabindex="0" aria-label="W2.0.1"><rect x="100" y="310" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">−0.30</text></g><g class="mx-c" data-c="W2.1.0" role="button" tabindex="0" aria-label="W2.1.0"><rect x="40" y="340" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="70" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.20</text></g><g class="mx-c" data-c="W2.1.1" role="button" tabindex="0" aria-label="W2.1.1"><rect x="100" y="340" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="130" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.60</text></g><g class="mx-c" data-c="b2.0" role="button" tabindex="0" aria-label="b2.0"><rect x="470" y="310" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.05</text></g><g class="mx-c" data-c="b2.1" role="button" tabindex="0" aria-label="b2.1"><rect x="470" y="340" width="60" height="30" rx="3" fill="#FBF6DF" stroke="#C29E08" stroke-width="1.2"/><text x="500" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#7A6305">0.15</text></g><line x1="170" y1="340" x2="230" y2="340" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><line x1="540" y1="340" x2="590" y2="340" stroke="#5E5850" stroke-width="1.5" marker-end="url(#mxarw)"/><g class="mx-a" style="--d:1s"><g class="mx-c" data-c="gW2.0.0" role="button" tabindex="0" aria-label="gW2.0.0"><rect x="240" y="310" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0588</text></g><g class="mx-c" data-c="gW2.0.1" role="button" tabindex="0" aria-label="gW2.0.1"><rect x="300" y="310" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.0681</text></g><g class="mx-c" data-c="gW2.1.0" role="button" tabindex="0" aria-label="gW2.1.0"><rect x="240" y="340" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="270" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0744</text></g><g class="mx-c" data-c="gW2.1.1" role="button" tabindex="0" aria-label="gW2.1.1"><rect x="300" y="340" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="330" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.0863</text></g></g><g class="mx-a" style="--d:1.3s"><g class="mx-c" data-c="gb2.0" role="button" tabindex="0" aria-label="gb2.0"><rect x="600" y="310" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="329.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">−0.1166</text></g><g class="mx-c" data-c="gb2.1" role="button" tabindex="0" aria-label="gb2.1"><rect x="600" y="340" width="60" height="30" rx="3" fill="#FDE6E6" stroke="#C30B0A" stroke-width="1.2"/><text x="630" y="359.86" font-size="13.5" font-weight="600" text-anchor="middle" fill="#A1090A">0.1477</text></g></g></g><text x="14" y="408" font-size="12" fill="#8A8378" text-anchor="start" font-weight="400">red: gradients · green: values from the forward pass · yellow: parameters · pink frame: what is used now</text></svg>
<div class="mx-why" aria-live="polite"><span class="mx-why-hint">Click a cell with a number: its calculation will appear here.</span></div>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="dat e1 e2 e3 e4 e5 b1" data-focus="dat">
      <div class="step-kicker">Step 1 · what is already computed</div>
      <h4>The backward pass does not recompute the network</h4>
      <p>The top row holds everything the forward pass left behind: the output miss, the derivatives of the activations, the first-layer activations and the input itself. Plus the matrix <span class="math-inline" data-tex="\mathbf W^{(2)}"></span>, which we will read in the opposite direction.</p>
      <p>There is no need to compute the exponential again: the derivative of the sigmoid is expressed through the function itself, and its value is already in the cache.</p>
      <div class="math-display" data-tex="\sigma'(s) = \sigma(s)\left(1 - \sigma(s)\right) \quad\Longrightarrow\quad \sigma'\!\left(z^{(\ell)}_i\right) = h^{(\ell)}_i\left(1 - h^{(\ell)}_i\right)"></div>
      <div class="worked-example">
        <div class="worked-label">Derivatives of the activations · four multiplications</div>
        <div class="worked-trace">
          <div class="worked-trace-title">Everything comes from the saved <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> and <span class="math-inline" data-tex="\mathbf h^{(2)}"></span></div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(2)}_{1})"></span></div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.5316\cdot(1 - 0.5316) \\ = 0.5316\cdot 0.4684 = 0.2490 \end{gathered}"></div>
            <div class="worked-trace-note">almost the maximum: the output is close to 0.5</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(2)}_{2})"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.6459\cdot 0.3541 = 0.2287"></div>
            <div class="worked-trace-note">slightly less: the node is further from the midpoint</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(1)}_{1})"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.5037\cdot 0.4963 = 0.2500"></div>
            <div class="worked-trace-note">almost the ceiling of the sigmoid</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="\sigma'(z^{(1)}_{2})"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.5842\cdot 0.4158 = 0.2429"></div>
            <div class="worked-trace-note">close to the ceiling here too</div>
          </div>
        </div>
        <p class="worked-reading">All four factors lie between 0.22 and 0.25. Even in such a favorable case each layer makes the signal about four times smaller: this is where the vanishing gradient comes from.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 e2 e3 e4 e5 b2" data-focus="f1">
      <div class="step-kicker">Step 2 · delta of the last layer</div>
      <h4>Elementwise product of two columns</h4>
      <p>The symbol <span class="math-inline" data-tex="\odot"></span> requires equal shapes: <span class="math-inline" data-tex="(2\times 1) \odot  (2\times 1) = (2\times 1)"></span>. Matrix multiplication would be a mistake here: the components must not mix.</p>
      <div class="math-display" data-tex="\begin{gathered} \delta^{(2)}_1 = (-0.4684)\cdot 0.2490 = -0.1166 \\ \delta^{(2)}_2 = (0.6459)\cdot 0.2287 = 0.1477 \end{gathered}"></div>
      <p>The minus in the first cell means “raise the output”, the plus in the second means “lower it”. The layer passes this vector on.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 e3 e4 e5 b3" data-focus="f2">
      <div class="step-kicker">Step 3 · gradients of the layer 2 parameters</div>
      <h4>A column times a row gives a multiplication table</h4>
      <p><span class="math-inline" data-tex="(2\times 1) \cdot  (1\times 2) = (2\times 2)"></span>: the one in the middle collapses, and both outer dimensions remain. Cell <span class="math-inline" data-tex="(i, j)"></span> multiplies number <span class="math-inline" data-tex="i"></span> of the column by number <span class="math-inline" data-tex="j"></span> of the row.</p>
      <div class="math-display" data-tex="\left(\frac{\partial E}{\partial \mathbf W^{(2)}}\right)_{ij} = \delta^{(2)}_i\, h^{(1)}_j"></div>
      <div class="worked-example">
        <div class="worked-label">Four cells in turn</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\delta ^{(2)}"></span> = (−0.1166, 0.1477), <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> = (0.5037, 0.5842)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(1,1)</div>
            <div class="math-display worked-trace-math" data-tex="(-0.1166)\cdot 0.5037 = -0.0588"></div>
            <div class="worked-trace-note">first delta × first activation</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(1,2)</div>
            <div class="math-display worked-trace-math" data-tex="(-0.1166)\cdot 0.5842 = -0.0681"></div>
            <div class="worked-trace-note">the same delta, second activation</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(2,1)</div>
            <div class="math-display worked-trace-math" data-tex="(0.1477)\cdot 0.5037 = 0.0744"></div>
            <div class="worked-trace-note">second delta, first activation</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">(2,2)</div>
            <div class="math-display worked-trace-math" data-tex="(0.1477)\cdot 0.5842 = 0.0863"></div>
            <div class="worked-trace-note">the largest cell of the layer</div>
          </div>
        </div>
        <p class="worked-reading">The sign of a whole row is set by the delta, and the ratio within a row equals the ratio of the activations, 0.5037 to 0.5842. The rows are proportional, so the matrix has rank 1.</p>
      </div>
      <p>The gradient of the bias equals the same delta: <span class="math-inline" data-tex="\partial z/\partial b = 1"></span>, so there is no extra multiplication.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 e4 e5 b4" data-focus="f3">
      <div class="step-kicker">Step 4 · the signal moves to the layer below</div>
      <h4>The sum runs down a column</h4>
      <p>Cell <span class="math-inline" data-tex="j"></span> of the result collects the contributions of all output nodes, but it takes <em>column</em> <span class="math-inline" data-tex="j"></span> of the matrix. This is where the transpose comes from: the same four numbers are read in a different order.</p>
      <div class="math-display" data-tex="\left(\frac{\partial E}{\partial \mathbf h^{(1)}}\right)_j = \sum_{k} W^{(2)}_{kj}\, \delta^{(2)}_k"></div>
      <div class="worked-example">
        <div class="worked-label">Two columns of <span class="math-inline" data-tex="\mathbf W^{(2)}"></span>, two sums</div>
        <div class="worked-trace">
          <div class="worked-trace-title">The first column is (0.50, 0.20), the second (−0.30, 0.60)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">node 1</div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} 0.50\cdot(-0.1166) + 0.20\cdot(0.1477) \\ = -0.0583 + 0.0295 = -0.0288 \end{gathered}"></div>
            <div class="worked-trace-note">the branches pull in different directions and almost cancel</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name">node 2</div>
            <div class="math-display worked-trace-math" data-tex="\begin{gathered} (-0.30)\cdot(-0.1166) + 0.60\cdot(0.1477) \\ = 0.0350 + 0.0886 = 0.1236 \end{gathered}"></div>
            <div class="worked-trace-note">here both contributions are positive</div>
          </div>
        </div>
        <p class="worked-reading">The two hidden nodes received signals that differ by a factor of four, although the output deltas were almost equal in absolute value. The combination of signs in the columns decided it.</p>
      </div>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 e5 b5" data-focus="f4">
      <div class="step-kicker">Step 5 · delta of the first layer</div>
      <h4>The row repeats step 2 exactly</h4>
      <p>The vector <span class="math-inline" data-tex="(2\times 1)"></span> is multiplied elementwise by the derivative of the activation, which gives the delta. The only difference is where the first factor came from.</p>
      <div class="math-display" data-tex="\begin{gathered} \delta^{(1)}_1 = (-0.0288)\cdot 0.2500 = -0.0072 \\ \delta^{(1)}_2 = (0.1236)\cdot 0.2429 = 0.0300 \end{gathered}"></div>
      <p>The length of this vector is 0.0309 versus 0.1882 for the second-layer delta: the signal became six times smaller in one layer, although both factors <span class="math-inline" data-tex="\sigma'"></span> were almost at the maximum.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b6" data-focus="f5">
      <div class="step-kicker">Step 6 · gradients of the layer 1 parameters</div>
      <h4>The same row as in step 3</h4>
      <p>The outer product of the delta and the layer input. The input of the first layer is <span class="math-inline" data-tex="\mathbf x^{(0)} = (0.5, 0.8)"></span>.</p>
      <div class="math-display" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} (-0.0072)(0.5) &amp; (-0.0072)(0.8) \\ (0.0300)(0.5) &amp; (0.0300)(0.8) \end{pmatrix} \\[6pt] = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \end{gathered}"></div>
      <p>The ratio of the numbers within each row is 1.6, the ratio of the inputs 0.8 and 0.5. They share the same delta, only the input makes them different.</p>
    </div>
    <div class="step-panel" data-on="dat f1 f2 f3 f4 f5 b7" data-focus="">
      <div class="step-kicker">Step 7 · all twelve numbers</div>
      <h4>A gradient always has the same shape as its parameter</h4>
      <table class="shape-table">
        <tr><th>Parameter</th><th>Cell formula</th><th>Value</th></tr>
        <tr><td><span class="math-inline" data-tex="W^{(1)}_{11}, W^{(1)}_{12}"></span></td><td><span class="math-inline" data-tex="\delta ^{(1)}_{1}\cdot x_{1}, \delta ^{(1)}_{1}\cdot x_{2}"></span></td><td>−0.0036, −0.0058</td></tr>
        <tr><td><span class="math-inline" data-tex="W^{(1)}_{21}, W^{(1)}_{22}"></span></td><td><span class="math-inline" data-tex="\delta ^{(1)}_{2}\cdot x_{1}, \delta ^{(1)}_{2}\cdot x_{2}"></span></td><td>0.0150, 0.0240</td></tr>
        <tr><td><span class="math-inline" data-tex="b^{(1)}_{1}, b^{(1)}_{2}"></span></td><td><span class="math-inline" data-tex="\delta ^{(1)}_{1}, \delta ^{(1)}_{2}"></span></td><td>−0.0072, 0.0300</td></tr>
        <tr><td><span class="math-inline" data-tex="W^{(2)}_{11}, W^{(2)}_{12}"></span></td><td><span class="math-inline" data-tex="\delta ^{(2)}_{1}\cdot h^{(1)}_{1}, \delta ^{(2)}_{1}\cdot h^{(1)}_{2}"></span></td><td>−0.0588, −0.0681</td></tr>
        <tr><td><span class="math-inline" data-tex="W^{(2)}_{21}, W^{(2)}_{22}"></span></td><td><span class="math-inline" data-tex="\delta ^{(2)}_{2}\cdot h^{(1)}_{1}, \delta ^{(2)}_{2}\cdot h^{(1)}_{2}"></span></td><td>0.0744, 0.0863</td></tr>
        <tr><td><span class="math-inline" data-tex="b^{(2)}_{1}, b^{(2)}_{2}"></span></td><td><span class="math-inline" data-tex="\delta ^{(2)}_{1}, \delta ^{(2)}_{2}"></span></td><td>−0.1166, 0.1477</td></tr>
      </table>
      <p>If a gradient in your code does not have the shape of its parameter, you almost certainly forgot the transpose or swapped the factors in the outer product. Checking shapes catches both mistakes before you start debugging the numbers.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-yellow">
  <strong>How to check yourself:</strong> shift any parameter by <span class="math-inline" data-tex="\varepsilon  = 10^{-6}"></span> in both directions, run the forward pass twice and take <span class="math-inline" data-tex="(E_{+} - E_{-}) / 2\varepsilon"></span>. For all twelve numbers above, the difference from the analytical gradient does not exceed 5·10⁻¹¹: this is how the example was checked.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the backward pass is a loop of two actions per layer. Its cost is of the same order as one forward pass, regardless of the network depth and the number of parameters.
</div>

---

## Part 6. The computational graph: one path forward and four paths back

<p>
  So far the network has been taken apart node by node: eight weights and four biases, each with its own chain. Now we fold the whole picture into six boxes: the input, two sums, two activations and the error. This is a <strong>computational graph</strong>, the scheme frameworks use to compute gradients. On it the forward pass follows a single path from left to right, and backprop follows four routes from <span class="math-inline" data-tex="E"></span> back to the four parameters.
</p>

<p>
  The difference from Parts 2–5 is the scale: there we looked at individual numbers <span class="math-inline" data-tex="W^{(2)}_{21}"></span>, here each node is a whole vector or matrix. The formulas get shorter but mean the same.
</p>

<div class="callout-blue">
  <strong>Why one more picture:</strong> on the graph of neurons, the general form of the reasoning gets lost behind twelve special cases. A graph of six nodes is easy to remember, and you can restore the four gradients from it even if you have forgotten the specific indices.
</div>

### Interactive 11 · the forward pass on the computational graph

<p>
  The diagram unfolds from left to right. Under each node is the formula that computes it, and the values for our example are in the step description.
</p>

<div class="stage" id="stageCg" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="cg" viewBox="0 0 960 416" role="img" aria-label="Computational graph of the forward pass: six nodes and four parameters">
<defs><marker id="cg-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="cg-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="cg-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<text x="40" y="28" class="cap" text-anchor="start">Six nodes, the whole forward pass. Read an arrow as “goes into”.</text>
<g data-key="px"><rect x="6.0" y="141.0" width="128" height="62" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="6" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)}"></div></foreignObject><text x="70" y="250" class="cap" text-anchor="middle">example input</text></g>
<g data-key="py"><rect x="812.0" y="55.0" width="120" height="34" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="812" y="55" width="120" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf y"></div></foreignObject><line x1="872" y1="89" x2="872" y2="137.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#cg-arb)"/></g>
<g data-key="p1"><rect x="159.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="159" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(1)}"></div></foreignObject><line x1="190" y1="89" x2="209.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="231.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="231" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(1)}"></div></foreignObject><line x1="262" y1="89" x2="242.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/></g>
<g data-key="z1"><line x1="134.0" y1="172" x2="159.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="162.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="162" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)}"></div></foreignObject><foreignObject x="151" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)} = \mathbf W^{(1)}\mathbf x^{(0)} + \mathbf b^{(1)}"></div></foreignObject><text x="226" y="250" class="cap" text-anchor="middle">linear part</text></g>
<g data-key="a1"><line x1="290.0" y1="172" x2="315.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="318.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="318" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)}"></div></foreignObject><foreignObject x="307" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)} = \sigma\!\left(\mathbf z^{(1)}\right)"></div></foreignObject><text x="382" y="250" class="cap" text-anchor="middle">nonlinearity</text></g>
<g data-key="p2"><rect x="471.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="471" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(2)}"></div></foreignObject><line x1="502" y1="89" x2="521.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="543.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="543" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(2)}"></div></foreignObject><line x1="574" y1="89" x2="554.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/></g>
<g data-key="z2"><line x1="446.0" y1="172" x2="471.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="474.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="474" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)}"></div></foreignObject><foreignObject x="463" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)} = \mathbf W^{(2)}\mathbf h^{(1)} + \mathbf b^{(2)}"></div></foreignObject><text x="538" y="250" class="cap" text-anchor="middle">linear part</text></g>
<g data-key="a2"><line x1="602.0" y1="172" x2="627.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="630.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="630" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \hat{\mathbf y}"></div></foreignObject><foreignObject x="619" y="211" width="150" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \sigma\!\left(\mathbf z^{(2)}\right)"></div></foreignObject><text x="694" y="250" class="cap" text-anchor="middle">prediction</text></g>
<g data-key="er"><line x1="758.0" y1="172" x2="805.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#cg-arw)"/><rect x="804.0" y="141.0" width="136" height="62" rx="10" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2"/><foreignObject x="804" y="158" width="136" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject><foreignObject x="792" y="211" width="160" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#111111;font-weight:400" data-tex="E = \tfrac{1}{2}\left\|\mathbf h^{(2)} - \mathbf y\right\|^{2}"></div></foreignObject><text x="872" y="250" class="cap" text-anchor="middle">cost of the error</text></g>
<g data-key="comp" data-only="1"><rect x="40" y="278" width="880" height="44" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.4"/><foreignObject x="50" y="279" width="860" height="42"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="E = \tfrac{1}{2}\left\| \sigma\!\left(\mathbf W^{(2)}\sigma\!\left(\mathbf W^{(1)}\mathbf x^{(0)} + \mathbf b^{(1)}\right) + \mathbf b^{(2)}\right) - \mathbf y \right\|^{2}"></div></foreignObject></g>
<g data-key="cache" data-only="1"><rect x="40" y="330" width="880" height="44" rx="10" fill="#F7F5EE" stroke="#A8A296" stroke-width="1.4" stroke-dasharray="6 5"/><foreignObject x="50" y="338.96" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span>in memory until the backward pass: <span data-tex="\mathbf x^{(0)},\; \mathbf z^{(1)},\; \mathbf h^{(1)},\; \mathbf z^{(2)},\; \mathbf h^{(2)},\; \mathbf W^{(1)},\; \mathbf W^{(2)}"></span></span></div></foreignObject></g>
<text x="40" y="402" class="legend">green: what the forward pass computes · yellow: parameters · blue: data</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="px py" data-focus="px">
      <div class="step-kicker">Step 1 · what is given</div>
      <h4>Only two vectors come from outside</h4>
      <p>The input <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> comes in on the left, and the target <span class="math-inline" data-tex="\mathbf y"></span> comes from the upper right, straight into the error node. The target takes part in one operation, so it will appear in one factor of the gradient.</p>
          <div class="callout-blue">
        <strong>By index:</strong>
        <div class="math-display" data-tex="\mathbf x^{(0)} = \begin{pmatrix} x^{(0)}_1 \\ x^{(0)}_2 \end{pmatrix} = \begin{pmatrix} 0.5 \\ 0.8 \end{pmatrix}, \qquad \mathbf y = \begin{pmatrix} y_1 \\ y_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}"></div>
        <div class="math-display" data-tex="i,\, j \in \{1, 2\} \;\; \text{: node numbers in a layer}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1" data-focus="z1">
      <div class="step-kicker">Step 2 · first sum</div>
      <h4>Parameters enter the graph as separate nodes</h4>
      <p><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> and <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> are drawn as inputs of <span class="math-inline" data-tex="\mathbf z^{(1)}"></span>, so we can differentiate with respect to them just as with respect to any other input.</p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · one row of the matrix multiplication</div>
        <div class="worked-trace">
          <div class="worked-trace-title"><span class="math-inline" data-tex="\mathbf W^{(1)}"></span> = (0.15, −0.20; 0.40, 0.30), <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> = (0.5, 0.8), <span class="math-inline" data-tex="\mathbf b^{(1)}"></span> = (0.10, −0.10)</div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{1}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.15\cdot 0.5 + (-0.20)\cdot 0.8 + 0.10 = 0.0150"></div>
            <div class="worked-trace-note">the input contributions almost canceled each other out</div>
          </div>
          <div class="worked-trace-row">
            <div class="worked-trace-name"><span class="math-inline" data-tex="z^{(1)}_{2}"></span></div>
            <div class="math-display worked-trace-math" data-tex="0.40\cdot 0.5 + 0.30\cdot 0.8 + (-0.10) = 0.3400"></div>
            <div class="worked-trace-note">both terms pull in the same direction</div>
          </div>
        </div>
        <p class="worked-reading">The node <span class="math-inline" data-tex="\mathbf z^{(1)}"></span> stands for the whole layer. The two numbers inside it came from one operation.</p>
      </div>
          <div class="callout-blue">
        <strong>Matrix form of the first layer:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} z^{(1)}_1 \\ z^{(1)}_2 \end{pmatrix} = \begin{pmatrix} W^{(1)}_{11} &amp; W^{(1)}_{12} \\ W^{(1)}_{21} &amp; W^{(1)}_{22} \end{pmatrix}\begin{pmatrix} x^{(0)}_1 \\ x^{(0)}_2 \end{pmatrix} + \begin{pmatrix} b^{(1)}_1 \\ b^{(1)}_2 \end{pmatrix}"></div>
        <div class="math-display" data-tex="z^{(1)}_i = \sum_{j} W^{(1)}_{ij}\, x^{(0)}_j + b^{(1)}_i, \qquad W^{(1)}_{ij} : \; j \to i"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1" data-focus="a1">
      <div class="step-kicker">Step 3 · activation</div>
      <h4>The sigmoid is a separate node</h4>
      <p>The split from Part 2 is still here: <span class="math-inline" data-tex="z"></span> and <span class="math-inline" data-tex="h"></span> are different nodes. On the way back, the factor <span class="math-inline" data-tex="\sigma '"></span> will appear between them. If you merge them into one box, there is no place to put this factor.</p>
      <p>This node has no parameters: no arrow enters it from above. On the way back the signal passes straight through it.</p>
      <p>In our example <span class="math-inline" data-tex="\mathbf h^{(1)} = (0.5037,\ 0.5842)"></span>.</p>
          <div class="callout-blue">
        <strong>Matrix form of the activation:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} = \begin{pmatrix} \sigma\!\left(z^{(1)}_1\right) \\ \sigma\!\left(z^{(1)}_2\right) \end{pmatrix}, \qquad h^{(1)}_i = \sigma\!\left(z^{(1)}_i\right)"></div>
        <div class="math-display" data-tex="\sigma'\!\left(z^{(1)}_i\right) = h^{(1)}_i\left(1 - h^{(1)}_i\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2" data-focus="z2">
      <div class="step-kicker">Step 4 · second layer</div>
      <h4>The same pair of nodes with a different input</h4>
      <p>The formula for <span class="math-inline" data-tex="\mathbf z^{(2)}"></span> differs from the formula for <span class="math-inline" data-tex="\mathbf z^{(1)}"></span> in one thing: it takes <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> instead of <span class="math-inline" data-tex="\mathbf x^{(0)}"></span>. The depth of a network is one block repeated, with the previous output substituted each time.</p>
      <p>In our example <span class="math-inline" data-tex="\mathbf z^{(2)} = (0.1266,\ 0.6013)"></span>.</p>
          <div class="callout-blue">
        <strong>Matrix form of the second layer:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} z^{(2)}_1 \\ z^{(2)}_2 \end{pmatrix} = \begin{pmatrix} W^{(2)}_{11} &amp; W^{(2)}_{12} \\ W^{(2)}_{21} &amp; W^{(2)}_{22} \end{pmatrix}\begin{pmatrix} h^{(1)}_1 \\ h^{(1)}_2 \end{pmatrix} + \begin{pmatrix} b^{(2)}_1 \\ b^{(2)}_2 \end{pmatrix}"></div>
        <div class="math-display" data-tex="z^{(2)}_i = \sum_{j} W^{(2)}_{ij}\, h^{(1)}_j + b^{(2)}_i"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2" data-focus="a2">
      <div class="step-kicker">Step 5 · prediction</div>
      <h4>The output of the last activation is <span class="math-inline" data-tex="\hat{\mathbf y}"></span></h4>
      <p>There is no separate “prediction layer”: <span class="math-inline" data-tex="\mathbf h^{(2)}"></span> is an ordinary activation with no layer after it. The target (1, 0) is far away: 0.5316 instead of one and 0.6459 instead of zero.</p>
          <div class="callout-blue">
        <strong>By index:</strong>
        <div class="math-display" data-tex="\begin{pmatrix} h^{(2)}_1 \\ h^{(2)}_2 \end{pmatrix} = \begin{pmatrix} \sigma\!\left(z^{(2)}_1\right) \\ \sigma\!\left(z^{(2)}_2\right) \end{pmatrix}, \qquad h^{(2)}_i = \hat{y}_i = \sigma\!\left(z^{(2)}_i\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2 er" data-focus="er">
      <div class="step-kicker">Step 6 · cost</div>
      <h4>The error is also a node of the graph</h4>
      <p>Two arrows meet here: the prediction and the target. The way back starts from this node, so changing the loss function affects one factor, the very first one.</p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the error of this forward pass</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Misses by component</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} - \mathbf y = \left(-0.4684,\; 0.6459\right)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Total cost</span>
            <div class="math-display worked-math" data-tex="E = 0.1097 + 0.2086 = 0.3183"></div>
          </div>
        </div>
        <p class="worked-reading">The second output missed by more than the first and contributes almost twice as much to the total cost. Training makes this number smaller, and backprop computes the gradients for it.</p>
      </div>
          <div class="callout-blue">
        <strong>By index:</strong>
        <div class="math-display" data-tex="E = \tfrac{1}{2}\sum_i \left(h^{(2)}_i - y_i\right)^2 = \tfrac{1}{2}\left(h^{(2)}_1 - y_1\right)^2 + \tfrac{1}{2}\left(h^{(2)}_2 - y_2\right)^2"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2 er comp" data-focus="comp">
      <div class="step-kicker">Step 7 · the whole graph in one formula</div>
      <h4>A network as one long composition of functions</h4>
      <p>If we substitute each node into the next one, we get the line at the bottom. It shows that <span class="math-inline" data-tex="E"></span> depends on all four parameters through nested brackets.</p>
      <p>Nobody differentiates such a line directly: the chain rule takes the derivative of the composition one link at a time, moving along the graph from right to left.</p>
          <div class="callout-blue">
        <strong>The same composition by index:</strong>
        <div class="math-display" data-tex="h^{(2)}_i = \sigma\!\left(\sum_k W^{(2)}_{ik}\, \sigma\!\left(\sum_j W^{(1)}_{kj} x^{(0)}_j + b^{(1)}_k\right) + b^{(2)}_i\right)"></div>
        <div class="math-display" data-tex="E = \tfrac{1}{2}\sum_i \left(h^{(2)}_i - y_i\right)^2"></div>
      </div>
    </div>
    <div class="step-panel" data-on="px py p1 z1 a1 p2 z2 a2 er cache" data-focus="cache">
      <div class="step-kicker">Step 8 · what stays in memory</div>
      <h4>The forward pass leaves a cache behind</h4>
      <p>The backward pass does not recompute the network, it combines what is already computed. That is why all the intermediate nodes have to stay in memory until the end of the training step.</p>
      <p>Training memory grows with the depth of the network and the batch size, not only with the number of parameters.</p>
          <div class="callout-blue">
        <strong>What is in the cache, by index:</strong>
        <div class="math-display" data-tex="x^{(0)}_j,\quad z^{(1)}_i,\; h^{(1)}_i,\quad z^{(2)}_i,\; h^{(2)}_i,\quad W^{(1)}_{ij},\; W^{(2)}_{ij}"></div>
        <div class="math-display" data-tex="\mathbf W^{(\ell)} \in \mathbb{R}^{2\times 2}, \qquad \mathbf b^{(\ell)},\, \mathbf z^{(\ell)},\, \mathbf h^{(\ell)} \in \mathbb{R}^{2}"></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

### Interactive 12 · four paths back on the same graph

<p>
  The same six nodes in the same places. The reading direction changes: now we go from <span class="math-inline" data-tex="E"></span> to the left and write down the derivative on each segment of the path. The red arrows at the bottom show the factors of the chain rule, and the formulas under the diagram accumulate and give all four gradients by the end.
</p>

<div class="stage" id="stageGp" tabindex="0">
  <div class="stage-figure">
<svg class="mg" id="gp" viewBox="0 0 960 544" role="img" aria-label="Four backward pass paths on the computational graph">
<defs><marker id="gp-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker><marker id="gp-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker><marker id="gp-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker></defs>
<text x="40" y="28" class="cap" text-anchor="start">We read the same graph from right to left: a red arrow shows the derivative of one path segment.</text>
<rect x="159.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="159" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(1)}"></div></foreignObject><line x1="190" y1="89" x2="209.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="231.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="231" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(1)}"></div></foreignObject><line x1="262" y1="89" x2="242.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="471.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="471" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf W^{(2)}"></div></foreignObject><line x1="502" y1="89" x2="521.8" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="543.0" y="55.0" width="62" height="34" rx="10" fill="#E9E1C2" stroke="#C29E08" stroke-width="2"/><foreignObject x="543" y="55" width="62" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf b^{(2)}"></div></foreignObject><line x1="574" y1="89" x2="554.2" y2="137.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/>
<rect x="812.0" y="55.0" width="120" height="34" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="812" y="55" width="120" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf y"></div></foreignObject><line x1="872" y1="89" x2="872" y2="137.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#gp-arb)"/>
<rect x="6.0" y="141.0" width="128" height="62" rx="10" fill="#FFFFFF" stroke="#3576C0" stroke-width="2"/><foreignObject x="6" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf x^{(0)}"></div></foreignObject><line x1="134.0" y1="172" x2="159.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="162.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="162" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(1)}"></div></foreignObject><line x1="290.0" y1="172" x2="315.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="318.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="318" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(1)}"></div></foreignObject><line x1="446.0" y1="172" x2="471.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="474.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#C29E08" stroke-width="2"/><foreignObject x="474" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf z^{(2)}"></div></foreignObject><line x1="602.0" y1="172" x2="627.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="630.0" y="141.0" width="128" height="62" rx="10" fill="#F4F7EE" stroke="#73B222" stroke-width="2"/><foreignObject x="630" y="158" width="128" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\mathbf h^{(2)} = \hat{\mathbf y}"></div></foreignObject><line x1="758.0" y1="172" x2="805.0" y2="172" stroke="#5E5850" stroke-width="1.8" marker-end="url(#gp-arw)"/><rect x="804.0" y="141.0" width="136" height="62" rx="10" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2"/><foreignObject x="804" y="158" width="136" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="E"></div></foreignObject>
<g data-key="hW2" data-only="1"><rect x="466.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="hb2" data-only="1"><rect x="538.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="hW1" data-only="1"><rect x="154.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="hb1" data-only="1"><rect x="226.0" y="50.0" width="72" height="44" rx="9" fill="none" stroke="#C30B0A" stroke-width="1.8" stroke-dasharray="6 5"/></g>
<g data-key="bw1" data-only="1"><line x1="872" y1="222" x2="697" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="708" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial E/\partial \mathbf h^{(2)} = \mathbf h^{(2)} - \mathbf y"></div></foreignObject></g>
<g data-key="bw2" data-only="1"><line x1="694" y1="222" x2="541" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="541" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial \mathbf h^{(2)}/\partial \mathbf z^{(2)} = \sigma'\!\left(\mathbf z^{(2)}\right)"></div></foreignObject></g>
<g data-key="bw3" data-only="1"><line x1="538" y1="222" x2="385" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="385" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial \mathbf z^{(2)}/\partial \mathbf h^{(1)} = \left(\mathbf W^{(2)}\right)^{\!\top}"></div></foreignObject></g>
<g data-key="bw4" data-only="1"><line x1="382" y1="222" x2="229" y2="222" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="229" y="225" width="150" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11.5px;color:#9C0908;font-weight:400" data-tex="\partial \mathbf h^{(1)}/\partial \mathbf z^{(1)} = \sigma'\!\left(\mathbf z^{(1)}\right)"></div></foreignObject></g>
<g data-key="dl2" data-only="1"><path d="M 538 260 L 538 266 L 872 266 L 872 260" fill="none" stroke="#C30B0A" stroke-width="1.6"/><foreignObject x="555" y="267" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\boldsymbol\delta^{(2)} = (-0.1166,\ 0.1477)"></div></foreignObject></g>
<g data-key="dl1" data-only="1"><path d="M 226 260 L 226 266 L 530 266 L 530 260" fill="none" stroke="#C30B0A" stroke-width="1.6"/><foreignObject x="228" y="267" width="300" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#9C0908;font-weight:400" data-tex="\boldsymbol\delta^{(1)} = (-0.0072,\ 0.0300)"></div></foreignObject></g>
<g data-key="pw2" data-only="1"><line x1="521.8" y1="139.0" x2="502" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><line x1="554.2" y1="139.0" x2="574" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="431" y="101" width="70" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times \left(\mathbf h^{(1)}\right)^{\!\top}"></div></foreignObject><foreignObject x="580" y="101" width="40" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times 1"></div></foreignObject></g>
<g data-key="pw1" data-only="1"><line x1="209.8" y1="139.0" x2="190" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><line x1="242.2" y1="139.0" x2="262" y2="92" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#gp-arr)"/><foreignObject x="119" y="101" width="70" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times \left(\mathbf x^{(0)}\right)^{\!\top}"></div></foreignObject><foreignObject x="268" y="101" width="40" height="22"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#9C0908;font-weight:400" data-tex="\times 1"></div></foreignObject></g>
<g data-key="g4" data-only="1"><rect x="40" y="304" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="50" y="312.96" width="860" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400"><span>four routes from <span data-tex="E"></span> back: <span data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}},\ \frac{\partial E}{\partial \mathbf b^{(2)}},\ \frac{\partial E}{\partial \mathbf W^{(1)}},\ \frac{\partial E}{\partial \mathbf b^{(1)}}"></span></span></div></foreignObject></g>
<g data-key="f1" data-only="1"><rect x="40" y="304" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="304" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \frac{\partial E}{\partial \mathbf h^{(2)}}\cdot\frac{\partial \mathbf h^{(2)}}{\partial \mathbf z^{(2)}}\cdot\frac{\partial \mathbf z^{(2)}}{\partial \mathbf W^{(2)}} = \left(\mathbf h^{(2)} - \mathbf y\right)\odot\sigma'\!\left(\mathbf z^{(2)}\right)\left(\mathbf h^{(1)}\right)^{\!\top} = \boldsymbol\delta^{(2)}\left(\mathbf h^{(1)}\right)^{\!\top}"></div></foreignObject></g>
<g data-key="f2" data-only="1"><rect x="40" y="352" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="352" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf b^{(2)}} = \frac{\partial E}{\partial \mathbf h^{(2)}}\cdot\frac{\partial \mathbf h^{(2)}}{\partial \mathbf z^{(2)}}\cdot\frac{\partial \mathbf z^{(2)}}{\partial \mathbf b^{(2)}} = \boldsymbol\delta^{(2)}\cdot 1 = \boldsymbol\delta^{(2)}"></div></foreignObject></g>
<g data-key="f3" data-only="1"><rect x="40" y="400" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="400" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf W^{(1)}} = \frac{\partial E}{\partial \mathbf h^{(2)}}\frac{\partial \mathbf h^{(2)}}{\partial \mathbf z^{(2)}}\frac{\partial \mathbf z^{(2)}}{\partial \mathbf h^{(1)}}\frac{\partial \mathbf h^{(1)}}{\partial \mathbf z^{(1)}}\frac{\partial \mathbf z^{(1)}}{\partial \mathbf W^{(1)}} = \left(\left(\mathbf W^{(2)}\right)^{\!\top}\boldsymbol\delta^{(2)}\right)\odot\sigma'\!\left(\mathbf z^{(1)}\right)\left(\mathbf x^{(0)}\right)^{\!\top} = \boldsymbol\delta^{(1)}\left(\mathbf x^{(0)}\right)^{\!\top}"></div></foreignObject></g>
<g data-key="f4" data-only="1"><rect x="40" y="448" width="880" height="44" rx="10" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="45" y="448" width="870" height="44"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="\frac{\partial E}{\partial \mathbf b^{(1)}} = \frac{\partial E}{\partial \mathbf z^{(1)}}\cdot\frac{\partial \mathbf z^{(1)}}{\partial \mathbf b^{(1)}} = \boldsymbol\delta^{(1)}\cdot 1 = \boldsymbol\delta^{(1)}"></div></foreignObject></g>
<text x="40" y="512" class="legend">red: derivative of a path segment · dashed frame: the parameter whose gradient we derive</text>
<text x="40" y="530" class="legend">bracket: a factor computed once and shared by several routes</text>
</svg>

  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="g4 hW1 hb1 hW2 hb2" data-focus="g4">
      <div class="step-kicker">Step 1 · what we look for</div>
      <h4>Four parameters, four routes</h4>
      <p>The dashed frames mark the four nodes whose gradients we need. No arrow enters any of them: parameters are the leaves of the graph, and a route ends at them.</p>
      <p>The rule is the same for all four: go from <span class="math-inline" data-tex="E"></span> to the node against the arrows and multiply what is written on each segment.</p>
          <div class="callout-blue">
        <strong>What exactly we look for, by index:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(\ell)}} = \begin{pmatrix} \dfrac{\partial E}{\partial W^{(\ell)}_{11}} &amp; \dfrac{\partial E}{\partial W^{(\ell)}_{12}} \\[6pt] \dfrac{\partial E}{\partial W^{(\ell)}_{21}} &amp; \dfrac{\partial E}{\partial W^{(\ell)}_{22}} \end{pmatrix}, \qquad \frac{\partial E}{\partial \mathbf b^{(\ell)}} = \begin{pmatrix} \dfrac{\partial E}{\partial b^{(\ell)}_{1}} \\[6pt] \dfrac{\partial E}{\partial b^{(\ell)}_{2}} \end{pmatrix}"></div>
        <div class="math-display" data-tex="\ell \in \{1, 2\} \;\Rightarrow\; 8 + 4 = 12 \;\; \text{numbers}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW2 hb2 bw1" data-focus="bw1">
      <div class="step-kicker">Step 2 · first segment</div>
      <h4>The derivative of the loss with respect to the prediction</h4>
      <p>Here <span class="math-inline" data-tex="\mathbf y"></span> takes part, and nowhere else. For the squared error this factor equals the miss <span class="math-inline" data-tex="\mathbf h^{(2)} - \mathbf y"></span>. For cross-entropy it would be different, while the rest of the path would stay the same.</p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · the start of the backward pass</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Prediction and target</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} = (0.5316,\; 0.6459), \; \mathbf y = (1,\; 0)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>First factor</span>
            <div class="math-display worked-math" data-tex="\mathbf h^{(2)} - \mathbf y = \left(-0.4684,\; 0.6459\right)"></div>
          </div>
        </div>
        <p class="worked-reading">The sign tells us in which direction we missed. The first output is below the target, hence the minus; the second is above, hence the plus.</p>
      </div>
          <div class="callout-blue">
        <strong>By index:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(2)}_i} = h^{(2)}_i - y_i, \qquad \frac{\partial E}{\partial \mathbf h^{(2)}} = \begin{pmatrix} h^{(2)}_1 - y_1 \\ h^{(2)}_2 - y_2 \end{pmatrix}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW2 hb2 bw1 bw2 dl2" data-focus="bw2">
      <div class="step-kicker">Step 3 · second segment</div>
      <h4>Through the activation, elementwise</h4>
      <p>The sigmoid acts on each coordinate separately, so its derivative enters as an elementwise multiplication, not as a matrix. The product of the first two factors appears in all four routes, so it has a name: <span class="math-inline" data-tex="\delta ^{(2)}"></span>.</p>
      <p>This piece is computed once and used by all the paths that go through <span class="math-inline" data-tex="\mathbf z^{(2)}"></span>: this is what makes backprop fast.</p>
          <div class="callout-blue">
        <strong>By index:</strong>
        <div class="math-display" data-tex="\delta^{(2)}_i = \frac{\partial E}{\partial h^{(2)}_i}\cdot\sigma'\!\left(z^{(2)}_i\right) = \left(h^{(2)}_i - y_i\right) h^{(2)}_i \left(1 - h^{(2)}_i\right)"></div>
        <div class="math-display" data-tex="\boldsymbol\delta^{(2)} = \begin{pmatrix} \delta^{(2)}_1 \\ \delta^{(2)}_2 \end{pmatrix} = \left(\mathbf h^{(2)} - \mathbf y\right) \odot \sigma'\!\left(\mathbf z^{(2)}\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW2 hb2 bw1 bw2 dl2 pw2 f1 f2" data-focus="pw2">
      <div class="step-kicker">Step 4 · the route is finished</div>
      <h4>The last segment: from the summing node to its parameter</h4>
      <p>The derivative of <span class="math-inline" data-tex="\mathbf z^{(2)}"></span> with respect to the weights equals what entered them, that is, <span class="math-inline" data-tex="\mathbf h^{(1)}"></span>; with respect to the bias it equals one. We multiply <span class="math-inline" data-tex="\delta ^{(2)}"></span> by these factors and get both second-layer gradients at once.</p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · second-layer gradients</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Weights</span>
            <div class="math-display worked-math" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Biases</span>
            <div class="math-display worked-math" data-tex="\frac{\partial E}{\partial \mathbf b^{(2)}} = \left(-0.1166,\; 0.1477\right)^{\!\top}"></div>
          </div>
        </div>
        <p class="worked-reading">Two operations on <span class="math-inline" data-tex="\delta ^{(2)}"></span> gave the same six numbers that we derived one by one in Part 3.</p>
      </div>
          <div class="callout-blue">
        <strong>Second-layer gradients by index:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(2)}_{ij}} = \delta^{(2)}_i\, h^{(1)}_j, \qquad \frac{\partial E}{\partial b^{(2)}_i} = \delta^{(2)}_i"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} \delta^{(2)}_1 h^{(1)}_1 &amp; \delta^{(2)}_1 h^{(1)}_2 \\ \delta^{(2)}_2 h^{(1)}_1 &amp; \delta^{(2)}_2 h^{(1)}_2 \end{pmatrix} = \boldsymbol\delta^{(2)}\left(\mathbf h^{(1)}\right)^{\!\top}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 f1 f2 bw3" data-focus="bw3">
      <div class="step-kicker">Step 5 · further left</div>
      <h4>Back through the sum: the transposed matrix</h4>
      <p>To reach the first layer, we have to pass through the node <span class="math-inline" data-tex="\mathbf z^{(2)}"></span>. Going forward it multiplied by <span class="math-inline" data-tex="\mathbf W^{(2)}"></span>, going backward it multiplies by <span class="math-inline" data-tex="\mathbf W^{(2)\top}"></span>: the same matrix read by columns, because each activation of <span class="math-inline" data-tex="\mathbf h^{(1)}"></span> affected both outputs at once.</p>
          <div class="callout-blue">
        <strong>The sum over branches written out by index:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_1} = \delta^{(2)}_1 W^{(2)}_{11} + \delta^{(2)}_2 W^{(2)}_{21}"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_2} = \delta^{(2)}_1 W^{(2)}_{12} + \delta^{(2)}_2 W^{(2)}_{22}"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial h^{(1)}_j} = \sum_i \delta^{(2)}_i W^{(2)}_{ij} \qquad\Longleftrightarrow\qquad \frac{\partial E}{\partial \mathbf h^{(1)}} = \left(\mathbf W^{(2)}\right)^{\!\top}\boldsymbol\delta^{(2)}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 f1 f2 bw3 bw4 dl1" data-focus="bw4">
      <div class="step-kicker">Step 6 · the cycle repeats</div>
      <h4>One more activation, one more <span class="math-inline" data-tex="\sigma '"></span></h4>
      <p>The segment <span class="math-inline" data-tex="\mathbf h^{(1)} \to  \mathbf z^{(1)}"></span> works like the segment in step 3. The accumulated product is called <span class="math-inline" data-tex="\delta ^{(1)}"></span>. To the left of <span class="math-inline" data-tex="\mathbf z^{(1)}"></span> there is only the input, which needs no gradient.</p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · how many times weaker the signal became</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>Second-layer delta</span>
            <div class="math-display worked-math" data-tex="\boldsymbol\delta^{(2)} = \left(-0.1166,\; 0.1477\right)"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>First-layer delta</span>
            <div class="math-display worked-math" data-tex="\boldsymbol\delta^{(1)} = \left(-0.0072,\; 0.0300\right)"></div>
          </div>
        </div>
        <p class="worked-reading">Two extra factors along the way, and the signal became about six times weaker.</p>
      </div>
          <div class="callout-blue">
        <strong>By index:</strong>
        <div class="math-display" data-tex="\delta^{(1)}_j = \frac{\partial E}{\partial h^{(1)}_j}\cdot\sigma'\!\left(z^{(1)}_j\right) = \left(\sum_i \delta^{(2)}_i W^{(2)}_{ij}\right) h^{(1)}_j\left(1 - h^{(1)}_j\right)"></div>
        <div class="math-display" data-tex="\boldsymbol\delta^{(1)} = \left(\left(\mathbf W^{(2)}\right)^{\!\top}\boldsymbol\delta^{(2)}\right) \odot \sigma'\!\left(\mathbf z^{(1)}\right)"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 f1 f2 bw3 bw4 dl1 pw1 f3 f4" data-focus="pw1">
      <div class="step-kicker">Step 7 · the end of both routes</div>
      <h4>The last factor is the same, only the input is different</h4>
      <p>For the first layer <span class="math-inline" data-tex="\mathbf x^{(0)}"></span> enters the edge, and the bias again gives one. The first-layer routes differ from the second-layer ones by two extra factors in the middle.</p>
          <div class="callout-blue">
        <strong>First-layer gradients by index:</strong>
        <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(1)}_{ij}} = \delta^{(1)}_i\, x^{(0)}_j, \qquad \frac{\partial E}{\partial b^{(1)}_i} = \delta^{(1)}_i"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} \delta^{(1)}_1 x^{(0)}_1 &amp; \delta^{(1)}_1 x^{(0)}_2 \\ \delta^{(1)}_2 x^{(0)}_1 &amp; \delta^{(1)}_2 x^{(0)}_2 \end{pmatrix} = \boldsymbol\delta^{(1)}\left(\mathbf x^{(0)}\right)^{\!\top}"></div>
      </div>
    </div>
    <div class="step-panel" data-on="hW1 hb1 hW2 hb2 bw1 bw2 dl2 bw3 bw4 dl1 pw1 pw2 f1 f2 f3 f4" data-focus="f1 f2 f3 f4">
      <div class="step-kicker">Step 8 · all four gradients</div>
      <h4>One pass through the graph from right to left computes everything</h4>
      <p>The four lines at the bottom define all of backprop for our network. The shared part of the routes is computed once, and only the ends differ: the layer input for the weights, one for the biases.</p>
      <div class="worked-example">
        <div class="worked-label">Numerical example · all twelve numbers</div>
        <div class="worked-grid">
          <div class="worked-cell">
            <span>First layer</span>
            <div class="math-display worked-math" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(1)}} = \begin{pmatrix} -0.0036 &amp; -0.0058 \\ 0.0150 &amp; 0.0240 \end{pmatrix} \\[6pt] \frac{\partial E}{\partial \mathbf b^{(1)}} = \begin{pmatrix} -0.0072 \\ 0.0300 \end{pmatrix} \end{gathered}"></div>
          </div>
          <div class="worked-cell worked-result">
            <span>Second layer</span>
            <div class="math-display worked-math" data-tex="\begin{gathered} \frac{\partial E}{\partial \mathbf W^{(2)}} = \begin{pmatrix} -0.0588 &amp; -0.0681 \\ 0.0744 &amp; 0.0863 \end{pmatrix} \\[6pt] \frac{\partial E}{\partial \mathbf b^{(2)}} = \begin{pmatrix} -0.1166 \\ 0.1477 \end{pmatrix} \end{gathered}"></div>
          </div>
        </div>
        <p class="worked-reading">The first-layer gradients are an order of magnitude smaller: to reach them the signal also passed through <span class="math-inline" data-tex="\mathbf W^{(2)\top}"></span> and <span class="math-inline" data-tex="\sigma '"></span>.</p>
      </div>
          <div class="callout-blue">
        <strong>Both pairs of formulas as one rule:</strong>
        <div class="math-display" data-tex="\delta^{(2)}_i = \left(h^{(2)}_i - y_i\right)\sigma'\!\left(z^{(2)}_i\right), \qquad \delta^{(1)}_j = \left(\sum_i \delta^{(2)}_i W^{(2)}_{ij}\right)\sigma'\!\left(z^{(1)}_j\right)"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial W^{(\ell)}_{ij}} = \delta^{(\ell)}_i\, h^{(\ell-1)}_j, \qquad \frac{\partial E}{\partial b^{(\ell)}_i} = \delta^{(\ell)}_i, \qquad \mathbf h^{(0)} = \mathbf x^{(0)}"></div>
        <div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(\ell)}} = \boldsymbol\delta^{(\ell)}\left(\mathbf h^{(\ell-1)}\right)^{\!\top}, \qquad \frac{\partial E}{\partial \mathbf b^{(\ell)}} = \boldsymbol\delta^{(\ell)}"></div>
      </div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  The graph segments fit into a table: on the left is the type of segment, on the right is what it does to the signal in the backward pass.
</p>

<table class="shape-table">
  <tr><th>Path segment</th><th>What is on it</th><th>How it acts on the signal</th></tr>
  <tr><td><span class="math-inline" data-tex="E \to  \mathbf h^{(2)}"></span></td><td><span class="math-inline" data-tex="\mathbf h^{(2)} - \mathbf y"></span></td><td>sets the starting vector and the sign of the miss</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf h^{(\ell)} \to  \mathbf z^{(\ell)}"></span></td><td><span class="math-inline" data-tex="\sigma '(\mathbf z^{(\ell)})"></span></td><td>elementwise multiplication, always ≤ 0.25</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)} \to  \mathbf h^{(\ell-1)}"></span></td><td><span class="math-inline" data-tex="\mathbf W^{(\ell)\top}"></span></td><td>spreads the signal over the branches and adds it up</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)} \to  \mathbf W^{(\ell)}"></span></td><td><span class="math-inline" data-tex="(\mathbf h^{(\ell-1)})^{\top}"></span></td><td>outer product, the route is finished</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf z^{(\ell)} \to  \mathbf b^{(\ell)}"></span></td><td><span class="math-inline" data-tex="1"></span></td><td>changes nothing, the route is finished</td></tr>
</table>

### Interactive 13 · click any parameter

<p>
  You can check everything above by hand. Choose any of the twelve parameters: an edge on the graph, a bias or a button above the diagram. All the paths from <span class="math-inline" data-tex="E"></span> to this parameter turn red, and their product appears below. Then move the parameter with the slider and compare the forecast <span class="math-inline" data-tex="\Delta E \approx \frac{\partial E}{\partial \theta}\,\Delta"></span> with what the network actually computes.
</p>

<div class="bp-live" id="bpPick">
  <div class="bp-chips" id="bpPickChips" aria-label="Parameter selection"></div>
  <div class="bp-live-figure"><svg id="bpPickSvg" viewBox="0 0 720 316" role="img" aria-label="Graph of a 2-2-2 network with weights on the edges and biases. The paths from the error to the selected parameter are highlighted in red"></svg></div>
  <div class="bp-routes" id="bpPickRoutes" aria-live="polite"></div>
  <div class="bp-controls">
    <div class="bp-control"><label for="bpPickD"><span>Shift of <span id="bpPickName"></span> by Δ</span> <output id="bpPickDOut">+0.30</output></label>
      <input id="bpPickD" type="range" min="-1.5" max="1.5" step="0.01" value="0.3"></div>
    <button type="button" class="bp-btn" id="bpPickReset">Put it back</button>
  </div>
  <div class="bp-two">
    <div class="bp-live-figure"><svg id="bpPickPlot" viewBox="0 0 360 214" role="img" aria-label="The actual error and the gradient forecast as a function of the parameter shift"></svg></div>
    <div class="bp-metrics">
      <div class="bp-metric"><span>parameter value</span><strong id="bpPickVal">…</strong></div>
      <div class="bp-metric"><span>error E</span><strong id="bpPickE">…</strong></div>
      <div class="bp-metric"><span>forecast change in E</span><strong id="bpPickPred">…</strong></div>
      <div class="bp-metric"><span>actual change in E</span><strong id="bpPickReal">…</strong></div>
    </div>
  </div>
</div>

<p>What to check:</p>

<ul>
  <li><strong>One path or two.</strong> <span class="math-inline" data-tex="W^{(2)}_{22}"></span> has one path. <span class="math-inline" data-tex="W^{(1)}_{22}"></span> has two, and both are positive: 0.0068 and 0.0172 give 0.0240. For <span class="math-inline" data-tex="W^{(1)}_{11}"></span> the signs differ: −0.0073 and 0.0037 partly cancel, and −0.0036 remains.</li>
  <li><strong>The forecast is accurate near the point.</strong> For <span class="math-inline" data-tex="b^{(2)}_{2}"></span>, a shift of −0.1 gives a forecast of −0.0148 and an actual change of −0.0147. A shift of −1.5 gives a forecast of −0.2216 and an actual change of −0.1668: the curve has already moved away from the tangent.</li>
  <li><strong>The chain reacts at once.</strong> The values changed by the shift are marked in pink. A shift in the first layer changes everything to the right of it, a shift in the second layer does not touch the first.</li>
</ul>

### What happens next: a training step

<p>
  The gradient shows where the error grows fastest, so the parameters are moved in the opposite direction. The size of the step is set by the learning rate <span class="math-inline" data-tex="\alpha"></span>: backprop does not compute it, it is given from outside.
</p>

<div class="math-display" data-tex="\mathbf W^{(\ell)} \leftarrow \mathbf W^{(\ell)} - \alpha\,\frac{\partial E}{\partial \mathbf W^{(\ell)}}, \qquad \mathbf b^{(\ell)} \leftarrow \mathbf b^{(\ell)} - \alpha\,\frac{\partial E}{\partial \mathbf b^{(\ell)}}"></div>

<div class="worked-example">
  <div class="worked-label">Numerical example · one step with α = 0.5</div>
  <div class="worked-trace">
    <div class="worked-trace-title">Moving the second-layer parameters against the gradient</div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="W^{(2)}_{11}"></span></div>
      <div class="math-display worked-trace-math" data-tex="0.50 - 0.5\cdot(-0.0588) = 0.5294"></div>
      <div class="worked-trace-note">the gradient is negative, the weight grows</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name"><span class="math-inline" data-tex="b^{(2)}_{2}"></span></div>
      <div class="math-display worked-trace-math" data-tex="0.15 - 0.5\cdot 0.1477 = 0.0761"></div>
      <div class="worked-trace-note">the second output was too large, the bias goes down</div>
    </div>
    <div class="worked-trace-row">
      <div class="worked-trace-name">new E</div>
      <div class="math-display worked-trace-math" data-tex="0.3183 \;\rightarrow\; 0.2896"></div>
      <div class="worked-trace-note">forward pass with the new parameters</div>
    </div>
  </div>
  <p class="worked-reading">One step removed about 9% of the error on this example. Then the cycle repeats: a forward pass through the graph from left to right, a backward pass from right to left, a step, and a forward pass again.</p>
</div>

<div class="callout-yellow">
  <strong>Pitfall:</strong> the gradient is valid only at the point where it was computed. If <span class="math-inline" data-tex="\alpha"></span> is too large, the step goes into a region where the old direction no longer works, and the error starts jumping instead of falling. Making <span class="math-inline" data-tex="\alpha"></span> very small does not work either: training will almost stop.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> a network can be written as a graph of a few operations, and the gradient with respect to any parameter equals the product of what is written on the segments of the path from the error to that parameter. The four routes share a common beginning, so one pass through the graph from right to left gives all the gradients at once.
</div>

---

## Part 7. The general algorithm and why the gradient vanishes

<p>
  A network of any depth is described by the two lines of the forward pass, and every layer is processed the same way, whether it is the first or the hundredth.
</p>

<div class="math-display" data-tex="\mathbf z^{(\ell)} = \mathbf W^{(\ell)} \mathbf h^{(\ell-1)} + \mathbf b^{(\ell)}, \qquad \mathbf h^{(\ell)} = \sigma\!\left(\mathbf z^{(\ell)}\right), \qquad \mathbf h^{(0)} = \mathbf x^{(0)}"></div>

<p>
  The backward pass takes three lines. The first starts the process at the last layer, the second moves the delta one layer down, and the third turns the delta into gradients. Frameworks perform the same computations in reverse-mode automatic differentiation.
</p>

<div class="math-display" data-tex="\boldsymbol\delta^{(L)} = \frac{\partial E}{\partial \mathbf h^{(L)}} \odot \sigma'\!\left(\mathbf z^{(L)}\right)"></div>

<div class="math-display" data-tex="\boldsymbol\delta^{(\ell)} = \left(\left(\mathbf W^{(\ell+1)}\right)^{\!\top} \boldsymbol\delta^{(\ell+1)}\right) \odot \sigma'\!\left(\mathbf z^{(\ell)}\right)"></div>

<div class="math-display" data-tex="\frac{\partial E}{\partial \mathbf W^{(\ell)}} = \boldsymbol\delta^{(\ell)} \left(\mathbf h^{(\ell-1)}\right)^{\!\top}, \qquad \frac{\partial E}{\partial \mathbf b^{(\ell)}} = \boldsymbol\delta^{(\ell)}"></div>

<table class="shape-table">
  <tr><th>Quantity</th><th>Meaning</th><th>Shape for an n×m layer</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="\delta ^{(\ell)}"></span></td><td>sensitivity of the error to the layer’s sums</td><td>n</td><td>2</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf W^{(\ell)}"></span></td><td>layer weights</td><td>n×m</td><td>2×2</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial E/\partial \mathbf W^{(\ell)}"></span></td><td>gradient of the weights</td><td>n×m</td><td>2×2</td></tr>
  <tr><td><span class="math-inline" data-tex="\partial E/\partial \mathbf b^{(\ell)}"></span></td><td>gradient of the biases</td><td>n</td><td>2</td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf h^{(\ell-1)}"></span></td><td>layer input from the cache</td><td>m</td><td>2</td></tr>
</table>

### Why it is fast

<p>
  The naive approach moves the parameters one by one and watches how the error changes. It requires one forward pass per parameter: with a million parameters, that is a million passes for a single example. Backprop manages with <em>one</em> backward pass: each intermediate quantity is computed once and then used wherever it is needed.
</p>

<p>
  The price is memory. All the activations have to be kept until the end of the backward pass, so memory use grows with the depth of the network and the batch size. There are techniques to save memory, such as recomputing activations instead of storing them.
</p>

### The vanishing gradient

<p>
  In the recursion, the delta is multiplied by <span class="math-inline" data-tex="\sigma '(z)"></span> at every layer. For the sigmoid this factor never exceeds 0.25, and in the saturated regions it is close to zero. So on the way to the first layers the signal is multiplied by a small number again and again.
</p>

<div class="callout-red">
  <strong>What breaks:</strong> in a network of ten sigmoid layers, the gradient of the first layer contains ten factors <span class="math-inline" data-tex="\sigma '"></span>. Even in the best case, when each equals the maximum of 0.25, the product is about 10⁻⁶, and the first layers barely train. The effect is already visible in our network: one layer made the signal six times weaker.
</div>

<p>
  This is why ReLU is popular: its derivative equals one on the whole positive half-axis, and the recursion no longer weakens the signal systematically. ReLU has its own problem, “dead” neurons with a zero derivative, but deep networks do train with it. Residual connections, normalization and careful weight initialization serve the same purpose.
</p>

<div class="callout-yellow">
  <strong>A practical detail:</strong> ReLU is not differentiable at zero. In practice, any value from the interval [0, 1] is used at this point, a subgradient. This does not affect training: the probability of landing exactly on zero is zero.
</div>

### Interactive 14 · how the signal changes with depth

<p>
  This is a different network: from two to ten layers of four neurons each, with one input example. The weights are random, and the scale slider multiplies all of them by one number. The dots show the length of the delta <span class="math-inline" data-tex="\left\|\boldsymbol\delta^{(\ell)}\right\|"></span> at each layer on a logarithmic scale: equal vertical distances mean equal ratios. The numbers come from a real backward pass using the formulas above.
</p>

<div class="bp-live" id="bpVan">
  <div class="bp-chips">
    <button type="button" class="bp-chip" id="bpVanSig">sigmoid</button>
    <button type="button" class="bp-chip" id="bpVanRelu">ReLU</button>
  </div>
  <div class="bp-controls bp-controls-2">
    <div class="bp-control"><label for="bpVanL"><span>Layers</span> <output id="bpVanLOut">10</output></label>
      <input id="bpVanL" type="range" min="2" max="10" step="1" value="10"></div>
    <div class="bp-control"><label for="bpVanS"><span>Weight scale</span> <output id="bpVanSOut">1.00</output></label>
      <input id="bpVanS" type="range" min="0.25" max="12" step="0.25" value="1"></div>
  </div>
  <div class="bp-live-figure"><svg id="bpVanSvg" viewBox="0 0 720 306" role="img" aria-label="Length of the delta at each layer on a logarithmic scale"></svg></div>
  <p class="bp-status" id="bpVanStatus"></p>
  <div class="bp-metrics bp-metrics-5">
    <div class="bp-metric"><span>last-layer delta</span><strong id="bpVanLast">…</strong></div>
    <div class="bp-metric"><span>first-layer delta</span><strong id="bpVanFirst">…</strong></div>
    <div class="bp-metric"><span>signal at the first layer</span><strong id="bpVanRatio">…</strong></div>
    <div class="bp-metric"><span>mean activation derivative</span><strong id="bpVanMean">…</strong></div>
    <div class="bp-metric"><span>neurons with derivative ≈ 0</span><strong id="bpVanOff">…</strong></div>
  </div>
  <div class="bp-buttons">
    <button type="button" class="bp-btn" id="bpVanSeed">Other weights</button>
    <button type="button" class="bp-btn" id="bpVanReset">Reset</button>
  </div>
</div>

<p>What to check with the starting weights:</p>

<ul>
  <li><strong>Sigmoid, scale 1.</strong> The length of the delta falls from 0.28 at the last layer to 3·10⁻⁶ at the first, by a factor of about 90 thousand.</li>
  <li><strong>Larger weights mean less vanishing, up to a point.</strong> At scale 4 the drop is only by a factor of 48: large weights partly make up for the small derivative. At scale 12 the delta at the first layer is again 6·10⁻⁶, and 12 neurons out of 40 have an almost zero derivative: they are saturated.</li>
  <li><strong>ReLU, scale 2.</strong> The signal drops only by a factor of about 6, although there are still ten layers. At scale 4 the problem reverses: the delta grows by a factor of about 100 toward the first layer, which is an exploding gradient.</li>
  <li><strong>ReLU and the “Other weights” button.</strong> Click it several times: with some weights all the dots fall to zero. For this example, some layer has no active neurons: only zeros go further through the network, and the gradient does not reach any layer.</li>
</ul>

<div class="callout">
  <strong>Key point of this part:</strong> the shared segments of the chain let us compute all the gradients in one pass, and a long chain weakens the signal exponentially if the factors along the way are less than one.
</div>

---

## Part 8. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>A neuron is cut in two.</strong> The summing node <span class="math-inline" data-tex="z"></span> and the activation <span class="math-inline" data-tex="h"></span> are different nodes with different derivatives.</li>
  <li><strong>The gradient of a parameter is read as a route on the diagram.</strong> We go from the error to the edge and multiply what is written on each segment.</li>
  <li><strong>The derivative with respect to a weight equals what entered the edge:</strong> <span class="math-inline" data-tex="\partial z/\partial w = h"></span>. You can see this on the diagram.</li>
  <li><strong>The derivative with respect to an input equals the edge weight:</strong> <span class="math-inline" data-tex="\partial z/\partial h = w"></span>. This mirrors the previous point.</li>
  <li><strong>The derivative with respect to a bias equals one.</strong> So <span class="math-inline" data-tex="\partial E/\partial b = \delta"></span> without any extra multiplication.</li>
  <li><strong>A fork forward, a sum backward.</strong> If a node affects several next nodes, the contributions add up.</li>
  <li><strong>Delta is the signal accumulated at the summing node:</strong> <span class="math-inline" data-tex="\delta ^{(\ell)} = \partial E/\partial \mathbf z^{(\ell)}"></span>. The layer passes this vector on, and this makes the algorithm fast.</li>
  <li><strong>Two actions per layer.</strong> Recompute the delta using <span class="math-inline" data-tex="W^{\top}"></span> and <span class="math-inline" data-tex="\sigma '"></span>, then produce the gradients: the outer product for the weights, the delta itself for the biases.</li>
  <li><strong>Where the transpose comes from.</strong> Going forward the matrix distributes, going backward the same matrix collects and is read by columns.</li>
  <li><strong>The loss function appears in one line.</strong> Nothing else depends on it.</li>
  <li><strong>Vanishing follows from the recursion.</strong> Each layer multiplies the signal by <span class="math-inline" data-tex="\sigma '"></span>, so when <span class="math-inline" data-tex="\sigma ' &lt; 1"></span> it weakens with depth.</li>
</ol>

<p>
  In short: numbers go through the network diagram from left to right, and the derivative of the error comes back from right to left. Along the way it is multiplied by what is written on the edges and added up at the forks.
</p>

<p class="tiny">
  All numbers refer to an illustrative 2-2-2 network with a sigmoid, input (0.5, 0.8) and target (1, 0); the weights and biases are arbitrary. The intermediate values and all twelve gradients were computed by a script and checked against numerical derivatives with the central difference method: the discrepancy does not exceed 5·10⁻¹¹. Everything is rounded to four decimal places, so products of rounded numbers may differ from the given result in the last digit.
</p>

<script>
(function () {
  var NS = 'http://www.w3.org/2000/svg';
  var BLUE = '#3576C0', YELLOW = '#C29E08', YELT = '#7A6305', GREEN = '#73B222', GREENT = '#4C8316', RED = '#C30B0A', REDT = '#9C0908', GRAY = '#5E5850', MUTED = '#8A8378', RULE = '#BDB6A9';

  function $(id) { return document.getElementById(id); }
  function el(n, a, p) {
    var e = document.createElementNS(NS, n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (p) p.appendChild(e);
    return e;
  }
  function clear(n) { while (n.firstChild) n.removeChild(n.firstChild); }
  function txt(p, x, y, t, o) {
    o = o || {};
    var e = el('text', {x: x, y: y, 'font-size': o.s || 12, fill: o.c || GRAY, 'text-anchor': o.a || 'middle', 'font-weight': o.w || 400}, p);
    if (o.halo) { e.setAttribute('paint-order', 'stroke'); e.setAttribute('stroke', '#FFFFFF'); e.setAttribute('stroke-width', 3.5); }
    e.textContent = t;
    return e;
  }
  function tex(node, s, display) {
    if (window.katex) {
      try { window.katex.render(s, node, {throwOnError: false, strict: 'ignore', displayMode: !!display}); return; } catch (e) {}
    }
    node.textContent = s;
  }
  function texLabel(p, cx, cy, s, o) {
    o = o || {};
    var w = o.w || 44, h = o.h || 26;
    var fo = el('foreignObject', {x: cx - w / 2, y: cy - h / 2, width: w, height: h}, p);
    var d = document.createElementNS('http://www.w3.org/1999/xhtml', 'div');
    d.setAttribute('class', 'svg-math svg-math-fit svg-math-center');
    d.setAttribute('style', 'font-size:' + (o.s || 13) + 'px;color:' + (o.c || '#111111') + ';');
    tex(d, s);
    fo.appendChild(d);
  }
  function num(v, d) {
    if (d === undefined) d = 4;
    var s = Math.abs(v).toFixed(d);
    return (v < 0 && +s !== 0 ? '−' : '') + s;
  }
  function tn(v, d) { return num(v, d).replace('−', '-'); }
  function tp(v, d) { return v < 0 ? '(' + tn(v, d) + ')' : tn(v, d); }
  function signed(v, d) { return (v >= 0 ? '+' : '') + num(v, d); }
  function sig(z) { return 1 / (1 + Math.exp(-z)); }
  function setText(id, t) { $(id).textContent = t; }
  var SUP = {'0': '⁰', '1': '¹', '2': '²', '3': '³', '4': '⁴', '5': '⁵', '6': '⁶', '7': '⁷', '8': '⁸', '9': '⁹', '-': '⁻'};
  function sci(v, d) {
    if (v === 0) return '0';
    if (v >= 0.01 && v < 1000) return v.toFixed(v >= 10 ? 1 : 3);
    var p = v.toExponential(d).split('e'), n = String(+p[1]).split('').map(function (c) { return SUP[c]; }).join('');
    return p[0] + '·10' + n;
  }
  function razWord(s) {
    if (s.indexOf('.') >= 0 && s.indexOf('·') < 0) return '×';
    if (s.indexOf('·') >= 0) return '×';
    var n = parseInt(s.replace(/\s/g, ''), 10), a = n % 100, b = n % 10;
    return a >= 11 && a <= 14 ? '×' : b >= 2 && b <= 4 ? '×' : '×';
  }
  function times(v) {
    if (v >= 1e6) return sci(v, 1);
    if (v >= 1000) return Math.round(v / 100) * 100 >= 10000 ? String(Math.round(v / 1000)) + ' 000' : String(Math.round(v / 100) * 100).replace(/(\d)(\d{3})$/, '$1 $2');
    return v.toFixed(v >= 10 ? 0 : 1);
  }

  // ------------------------------------------------------------- matrix scenes: explain a cell on click
  function initWhy(WHY) {
    Object.keys(WHY).forEach(function (sid) {
      var st = $(sid);
      if (!st) return;
      var svg = st.querySelector('.stage-figure svg'), box = st.querySelector('.mx-why'), hint = box.innerHTML, table = WHY[sid];
      function reset() {
        svg.querySelectorAll('.is-pick, .is-src').forEach(function (n) { n.classList.remove('is-pick', 'is-src'); });
        box.innerHTML = hint;
      }
      function mark(id, cls) {
        svg.querySelectorAll('[data-c="' + id + '"]').forEach(function (n) { n.classList.add(cls); });
      }
      function pick(id) {
        var w = table[id];
        if (!w) return;
        reset();
        w.src.forEach(function (s) { mark(s, 'is-src'); });
        mark(id, 'is-pick');
        box.innerHTML = '';
        tex(box, w.tex);
      }
      svg.addEventListener('click', function (e) {
        var g = e.target.closest ? e.target.closest('.mx-c') : null;
        if (g) pick(g.getAttribute('data-c')); else reset();
      });
      svg.addEventListener('keydown', function (e) {
        if (e.key !== 'Enter' && e.key !== ' ') return;
        var g = e.target.closest ? e.target.closest('.mx-c') : null;
        if (g) { pick(g.getAttribute('data-c')); e.preventDefault(); }
      });
      st.querySelectorAll('[data-nav]').forEach(function (b) { b.addEventListener('click', reset); });
      st.addEventListener('keydown', function (e) { if (e.key === 'ArrowLeft' || e.key === 'ArrowRight') reset(); });
    });
  }

  // ------------------------------------------------------------- the 2-2-2 network with its 12 parameters
  var R = [0, 1];
  var X = [0.5, 0.8], Y = [1, 0];
  function start() { return {W1: [[0.15, -0.2], [0.4, 0.3]], b1: [0.1, -0.1], W2: [[0.5, -0.3], [0.2, 0.6]], b2: [0.05, 0.15]}; }
  function forward(p) {
    var z1 = R.map(function (i) { return p.W1[i][0] * X[0] + p.W1[i][1] * X[1] + p.b1[i]; });
    var h1 = z1.map(sig);
    var z2 = R.map(function (i) { return p.W2[i][0] * h1[0] + p.W2[i][1] * h1[1] + p.b2[i]; });
    var h2 = z2.map(sig);
    var e = R.map(function (i) { return 0.5 * (h2[i] - Y[i]) * (h2[i] - Y[i]); });
    return {z1: z1, h1: h1, z2: z2, h2: h2, e: e, E: e[0] + e[1]};
  }
  function ds(h) { return h * (1 - h); }
  function get(p, q) { return q.j === undefined ? p[q.k][q.i] : p[q.k][q.i][q.j]; }
  function put(p, q, v) { if (q.j === undefined) p[q.k][q.i] = v; else p[q.k][q.i][q.j] = v; }
  function routes(p, q) {
    var f = forward(p), out = [];
    if (q.k === 'W2' || q.k === 'b2') {
      var i = q.i, a = f.h2[i] - Y[i], s = ds(f.h2[i]), last = q.k === 'W2' ? f.h1[q.j] : 1;
      out.push({k: i, factors: [a, s, last], value: a * s * last});
      return {f: f, list: out, total: out[0].value};
    }
    var u = q.i, tail = q.k === 'W1' ? X[q.j] : 1, s1 = ds(f.h1[u]), total = 0;
    R.forEach(function (k) {
      var a2 = f.h2[k] - Y[k], s2 = ds(f.h2[k]), w = p.W2[k][u], v = a2 * s2 * w * s1 * tail;
      out.push({k: k, factors: [a2, s2, w, s1, tail], value: v});
      total += v;
    });
    return {f: f, list: out, total: total};
  }
  function nameOf(q) {
    var l = q.k.charAt(1);
    return q.j === undefined ? 'b^{(' + l + ')}_{' + (q.i + 1) + '}' : 'W^{(' + l + ')}_{' + (q.i + 1) + (q.j + 1) + '}';
  }

  function pickWidget() {
    var svg = $('bpPickSvg'), plot = $('bpPickPlot'), slider = $('bpPickD');
    if (!svg) return;
    var base = start(), sel = {k: 'W1', i: 0, j: 0};
    var CX = {x: 44, z1: 160, h1: 262, z2: 384, h2: 486, e: 588, E: 680}, RY = [100, 216], B_Y = [34, 282], RN = 18;
    var qs = [];
    ['W1', 'W2'].forEach(function (k) { R.forEach(function (i) { R.forEach(function (j) { qs.push({k: k, i: i, j: j}); }); }); });
    ['b1', 'b2'].forEach(function (k) { R.forEach(function (i) { qs.push({k: k, i: i}); }); });
    function same(a, b) { return a.k === b.k && a.i === b.i && a.j === b.j; }

    var chips = $('bpPickChips');
    qs.forEach(function (q) {
      var b = document.createElement('button');
      b.type = 'button'; b.className = 'bp-chip';
      tex(b, nameOf(q));
      b.addEventListener('click', function () { sel = q; draw(); });
      q.chip = b;
      chips.appendChild(b);
    });

    function moved() { var c = start(); put(c, sel, get(c, sel) + (+slider.value)); return c; }
    function seg(p, x1, y1, x2, y2, r1, r2, c, w, arrow) {
      var dx = x2 - x1, dy = y2 - y1, L = Math.sqrt(dx * dx + dy * dy), ux = dx / L, uy = dy / L;
      var ax = x1 + ux * r1, ay = y1 + uy * r1, bx = x2 - ux * r2, by = y2 - uy * r2;
      el('line', {x1: ax, y1: ay, x2: bx, y2: by, stroke: c, 'stroke-width': w}, p);
      if (arrow) {
        var s = 9;
        el('polygon', {points: bx + ',' + by + ' ' + (bx - ux * s - uy * s * 0.55) + ',' + (by - uy * s + ux * s * 0.55) + ' ' + (bx - ux * s + uy * s * 0.55) + ',' + (by - uy * s - ux * s * 0.55), fill: c}, p);
      }
    }
    function drawGraph(cur) {
      clear(svg);
      var f = forward(cur), f0 = forward(base), g = el('g', {}, svg), hot = el('g', {}, svg), top = el('g', {}, svg);
      var r = routes(base, sel), lay1 = sel.k === 'W1' || sel.k === 'b1', rk = {};
      r.list.forEach(function (rt) { rk[rt.k] = true; });
      function pEdge(q, x1, y1, x2, y2, val) {
        var on = same(q, sel);
        var routed = q.k === 'W2' && lay1 && q.j === sel.i && !on;
        if (!routed) seg(g, x1, y1, x2, y2, RN + 2, RN + 3, on ? YELLOW : RULE, on ? 4 : 1.5, true);
        var flat = y1 === y2, t = flat ? 0.42 : 0.3, lx = x1 + (x2 - x1) * t, ly = y1 + (y2 - y1) * t;
        txt(top, lx, flat ? ly - 8 : ly + 4, num(val, 2), {s: 11.5, c: YELT, w: on ? 700 : 600, halo: true});
        var hit = el('line', {x1: x1, y1: y1, x2: x2, y2: y2, stroke: 'transparent', 'stroke-width': 20, 'data-hit': '1', style: 'cursor:pointer'}, top);
        hit.addEventListener('click', function () { sel = q; draw(); });
      }
      R.forEach(function (i) {
        R.forEach(function (j) {
          pEdge({k: 'W1', i: i, j: j}, CX.x, RY[j], CX.z1, RY[i], cur.W1[i][j]);
          pEdge({k: 'W2', i: i, j: j}, CX.h1, RY[j], CX.z2, RY[i], cur.W2[i][j]);
        });
        if (!(lay1 && sel.i === i)) seg(g, CX.z1, RY[i], CX.h1, RY[i], RN + 2, RN + 3, RULE, 1.5, true);
        if (!rk[i]) {
          seg(g, CX.z2, RY[i], CX.h2, RY[i], RN + 2, RN + 3, RULE, 1.5, true);
          seg(g, CX.h2, RY[i], CX.e, RY[i], RN + 2, RN + 3, RULE, 1.5, true);
          seg(g, CX.e, RY[i], CX.E, 158, RN + 2, RN + 7, RULE, 1.5, true);
        }
      });
      // backward routes from E to the chosen parameter
      r.list.forEach(function (rt) {
        var k = rt.k;
        seg(hot, CX.E, 158, CX.e, RY[k], RN + 6, RN + 2, RED, 2.6, true);
        seg(hot, CX.e, RY[k], CX.h2, RY[k], RN + 1, RN + 2, RED, 2.6, true);
        seg(hot, CX.h2, RY[k], CX.z2, RY[k], RN + 1, RN + 2, RED, 2.6, true);
        if (sel.k === 'W1' || sel.k === 'b1') {
          seg(hot, CX.z2, RY[k], CX.h1, RY[sel.i], RN + 1, RN + 2, RED, 2.6, true);
          seg(hot, CX.h1, RY[sel.i], CX.z1, RY[sel.i], RN + 1, RN + 2, RED, 2.6, true);
        }
      });
      function node(cx, cy, s, st, fill, val, vc, changed) {
        el('circle', {cx: cx, cy: cy, r: RN, fill: fill, stroke: st, 'stroke-width': 2.1}, top);
        texLabel(top, cx, cy, s, {s: 12.5, w: 36});
        if (val !== null) txt(top, cx, cy + RN + 14, val, {s: 11.5, c: changed ? '#A02A88' : vc, w: changed ? 700 : 400, halo: true});
      }
      function ch(a, b) { return Math.abs(a - b) > 5e-5; }
      R.forEach(function (i) {
        var a = i + 1;
        node(CX.x, RY[i], 'x_{' + a + '}', BLUE, '#FFFFFF', num(X[i], 1), BLUE, false);
        node(CX.z1, RY[i], 'z^{(1)}_{' + a + '}', YELLOW, '#F4F7EE', num(f.z1[i]), GREENT, ch(f.z1[i], f0.z1[i]));
        node(CX.h1, RY[i], 'h^{(1)}_{' + a + '}', GREEN, '#F4F7EE', num(f.h1[i]), GREENT, ch(f.h1[i], f0.h1[i]));
        node(CX.z2, RY[i], 'z^{(2)}_{' + a + '}', YELLOW, '#F4F7EE', num(f.z2[i]), GREENT, ch(f.z2[i], f0.z2[i]));
        node(CX.h2, RY[i], 'h^{(2)}_{' + a + '}', GREEN, '#F4F7EE', num(f.h2[i]), GREENT, ch(f.h2[i], f0.h2[i]));
        node(CX.e, RY[i], 'e_{' + a + '}', RED, '#F4F7EE', num(f.e[i]), REDT, ch(f.e[i], f0.e[i]));
        ['1', '2'].forEach(function (l) {
          var cx = l === '1' ? CX.z1 : CX.z2, q = {k: 'b' + l, i: i}, on = same(q, sel);
          seg(g, cx, B_Y[i], cx, RY[i], 13, RN + 3, on ? YELLOW : RULE, on ? 4 : 1.5, true);
          var c = el('circle', {cx: cx, cy: B_Y[i], r: 13, fill: '#E9E1C2', stroke: YELLOW, 'stroke-width': on ? 3.4 : 1.8, style: 'cursor:pointer'}, top);
          texLabel(top, cx, B_Y[i], nameOf(q), {s: 10.5, w: 30});
          txt(top, cx + 18, B_Y[i] + 4, num(cur[q.k][i], 2), {s: 11.5, c: YELT, w: on ? 700 : 600, a: 'start', halo: true});
          var hit = el('circle', {cx: cx, cy: B_Y[i], r: 17, fill: 'transparent', style: 'cursor:pointer'}, top);
          hit.addEventListener('click', function () { sel = q; draw(); });
          c.setAttribute('pointer-events', 'none');
        });
      });
      el('circle', {cx: CX.E, cy: 158, r: 23, fill: '#F4F7EE', stroke: RED, 'stroke-width': 2.2}, top);
      texLabel(top, CX.E, 158, 'E', {s: 14, w: 40});
      txt(top, CX.E, 158 + 37, num(f.E), {s: 12, c: ch(f.E, f0.E) ? '#A02A88' : REDT, w: 700, halo: true});
    }

    function drawRoutes() {
      var box = $('bpPickRoutes'), r = routes(base, sel), l1 = sel.k === 'W1' || sel.k === 'b1';
      clear(box);
      var tail = sel.k === 'W1' ? 'x_{' + (sel.j + 1) + '}' : sel.k === 'W2' ? 'h^{(1)}_{' + (sel.j + 1) + '}' : '1';
      function line(cls, html, s, d) {
        var row = document.createElement('div');
        row.className = 'bp-route ' + cls;
        var a = document.createElement('span'); a.className = 'bp-route-name'; a.innerHTML = html;
        var b = document.createElement('span'); b.className = 'bp-route-math'; tex(b, s, d);
        row.appendChild(a); row.appendChild(b); box.appendChild(row);
        return a;
      }
      r.list.forEach(function (rt) {
        var k = rt.k + 1, sym, n = rt.factors.length;
        var nums = rt.factors.map(function (v, ix) {
          if (ix === n - 1 && v === 1) return '1';
          if (ix === n - 1 && sel.k === 'W1') return tn(v, 1);
          if (ix === 2 && l1) return tp(v, 2);
          return tp(v, 4);
        }).join('\\cdot ');
        if (l1) sym = '(h^{(2)}_{' + k + '} - y_{' + k + '})\\,\\sigma\'(z^{(2)}_{' + k + '})\\,W^{(2)}_{' + k + (sel.i + 1) + '}\\,\\sigma\'(z^{(1)}_{' + (sel.i + 1) + '})\\,' + tail;
        else sym = '(h^{(2)}_{' + k + '} - y_{' + k + '})\\,\\sigma\'(z^{(2)}_{' + k + '})\\,' + tail;
        var a = line('', '', '\\begin{gathered}' + sym + '\\\\ = ' + nums + ' = ' + tn(rt.value) + '\\end{gathered}');
        a.textContent = r.list.length > 1 ? 'path through ' : 'the only path';
        if (r.list.length > 1) { var m = document.createElement('span'); tex(m, 'z^{(2)}_{' + k + '}'); a.appendChild(m); }
      });
      var sum = r.list.length > 1 ? tn(r.list[0].value) + ' + ' + tp(r.list[1].value) + ' = ' : '';
      var a2 = line('is-total', '', '\\frac{\\partial E}{\\partial ' + nameOf(sel) + '} = ' + sum + tn(r.total));
      a2.textContent = r.list.length > 1 ? 'the paths add up' : 'total';
    }

    var drag = false;
    function drawPlot() {
      clear(plot);
      var r = routes(base, sel), g = r.total, D = +slider.value, E0 = r.f.E;
      var P = {l: 54, r: 348, t: 14, b: 176, x0: -1.5, x1: 1.5};
      function realE(dv) { var q = start(); put(q, sel, get(q, sel) + dv); return forward(q).E; }
      var lo = Infinity, hi = -Infinity, pts = [], i;
      for (i = 0; i <= 120; i++) {
        var dv = P.x0 + (P.x1 - P.x0) * i / 120, v = realE(dv), t = E0 + g * dv;
        pts.push([dv, v]);
        lo = Math.min(lo, v, t); hi = Math.max(hi, v, t);
      }
      var pad = (hi - lo) * 0.1 || 0.01;
      lo -= pad; hi += pad;
      function sx(v) { return P.l + (v - P.x0) / (P.x1 - P.x0) * (P.r - P.l); }
      function sy(v) { return P.b - (v - lo) / (hi - lo) * (P.b - P.t); }
      el('line', {x1: P.l, y1: P.b, x2: P.r, y2: P.b, stroke: GRAY, 'stroke-width': 1.2}, plot);
      el('line', {x1: P.l, y1: P.t, x2: P.l, y2: P.b, stroke: GRAY, 'stroke-width': 1.2}, plot);
      el('line', {x1: sx(0), y1: P.t, x2: sx(0), y2: P.b, stroke: '#E5E1D8', 'stroke-width': 1.2}, plot);
      [-1, 0, 1].forEach(function (v) {
        el('line', {x1: sx(v), y1: P.b, x2: sx(v), y2: P.b + 4, stroke: GRAY}, plot);
        txt(plot, sx(v), P.b + 17, v === 0 ? '0' : num(v, 0), {s: 11.5, c: MUTED});
      });
      var dec = hi - lo < 0.02 ? 4 : 3;
      [lo + pad, hi - pad].forEach(function (v) {
        el('line', {x1: P.l - 4, y1: sy(v), x2: P.l, y2: sy(v), stroke: GRAY}, plot);
        txt(plot, P.l - 7, sy(v) + 4, num(v, dec), {s: 11, c: MUTED, a: 'end'});
      });
      txt(plot, (P.l + P.r) / 2 + 6, P.b + 32, 'shift Δ', {s: 12, c: MUTED});
      el('polyline', {points: pts.map(function (p) { return sx(p[0]).toFixed(1) + ',' + sy(p[1]).toFixed(1); }).join(' '), fill: 'none', stroke: GRAY, 'stroke-width': 2.2}, plot);
      el('line', {x1: sx(P.x0), y1: sy(E0 + g * P.x0), x2: sx(P.x1), y2: sy(E0 + g * P.x1), stroke: RED, 'stroke-width': 2, 'stroke-dasharray': '6 4'}, plot);
      txt(plot, P.l + 6, P.t + 10, 'E', {s: 12, c: MUTED, a: 'start'});
      var LY = P.b + 32;
      el('line', {x1: P.l, y1: LY - 4, x2: P.l + 20, y2: LY - 4, stroke: GRAY, 'stroke-width': 2.2}, plot);
      txt(plot, P.l + 25, LY, 'actual', {s: 12, c: GRAY, a: 'start'});
      el('line', {x1: P.r - 74, y1: LY - 4, x2: P.r - 54, y2: LY - 4, stroke: RED, 'stroke-width': 2, 'stroke-dasharray': '5 3'}, plot);
      txt(plot, P.r, LY, 'forecast', {s: 12, c: GRAY, a: 'end'});
      var yR = sy(realE(D)), yP = sy(E0 + g * D);
      el('line', {x1: sx(D), y1: yR, x2: sx(D), y2: yP, stroke: '#D83BB9', 'stroke-width': 2.4}, plot);
      el('circle', {cx: sx(D), cy: yP, r: 5, fill: RED, stroke: '#FFFFFF', 'stroke-width': 1.6}, plot);
      el('circle', {cx: sx(D), cy: yR, r: 5.5, fill: GRAY, stroke: '#FFFFFF', 'stroke-width': 1.6}, plot);
      el('circle', {cx: sx(0), cy: sy(E0), r: 4, fill: '#FFFFFF', stroke: GRAY, 'stroke-width': 1.8}, plot);
      plot._sx = P;
    }
    function fromPointer(e) {
      var rect = plot.getBoundingClientRect(), P = plot._sx;
      var vx = (e.clientX - rect.left) / rect.width * 360;
      var v = P.x0 + (vx - P.l) / (P.r - P.l) * (P.x1 - P.x0);
      slider.value = Math.max(-1.5, Math.min(1.5, Math.round(v * 100) / 100));
      draw(true);
    }
    plot.addEventListener('pointerdown', function (e) { drag = true; if (plot.setPointerCapture) plot.setPointerCapture(e.pointerId); fromPointer(e); });
    plot.addEventListener('pointermove', function (e) { if (drag) fromPointer(e); });
    plot.addEventListener('pointerup', function () { drag = false; });

    function draw(light) {
      var D = +slider.value, cur = moved(), f = forward(cur), f0 = forward(base), r = routes(base, sel);
      qs.forEach(function (q) { q.chip.classList.toggle('is-on', same(q, sel)); q.chip.setAttribute('aria-pressed', same(q, sel) ? 'true' : 'false'); });
      drawGraph(cur);
      if (!light) drawRoutes();
      drawPlot();
      setText('bpPickDOut', signed(D, 2));
      tex($('bpPickName'), nameOf(sel));
      var pred = r.total * D, real = f.E - f0.E;
      setText('bpPickVal', num(get(base, sel), 2) + ' → ' + num(get(cur, sel), 2));
      setText('bpPickE', num(f0.E) + ' → ' + num(f.E));
      setText('bpPickPred', signed(pred));
      setText('bpPickReal', signed(real));
    }
    slider.addEventListener('input', function () { draw(true); });
    $('bpPickReset').addEventListener('click', function () { slider.value = 0; draw(true); });
    draw();
  }

  // ------------------------------------------------------------- how the signal changes with depth
  function vanishWidget() {
    var svg = $('bpVanSvg');
    if (!svg) return;
    var N = 4, MAXL = 10, INP = [0.5, 0.8, -0.3, 0.6], TGT = [1, 0, 1, 0];
    var act = 'sig', seed = 7;
    function rng(a) {
      return function () {
        a |= 0; a = a + 0x6D2B79F5 | 0;
        var t = Math.imul(a ^ a >>> 15, 1 | a);
        t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
        return ((t ^ t >>> 14) >>> 0) / 4294967296;
      };
    }
    function weights(sd) {
      var r = rng(sd), out = [];
      function gauss() { return Math.sqrt(-2 * Math.log(1 - r())) * Math.cos(2 * Math.PI * r()); }
      for (var l = 0; l < MAXL; l++) {
        var W = [];
        for (var i = 0; i < N; i++) { W.push([]); for (var j = 0; j < N; j++) W[i].push(gauss() / Math.sqrt(N)); }
        out.push(W);
      }
      return out;
    }
    function norm(v) { return Math.sqrt(v.reduce(function (s, a) { return s + a * a; }, 0)); }
    function fw(z) { return act === 'sig' ? sig(z) : Math.max(0, z); }
    function dfw(z, h) { return act === 'sig' ? h * (1 - h) : (z > 0 ? 1 : 0); }
    function compute(L, scale, sd) {
      var Ws = weights(sd), h = [INP], zs = [], l, i, j;
      for (l = 0; l < L; l++) {
        var z = [];
        for (i = 0; i < N; i++) { var s = 0; for (j = 0; j < N; j++) s += scale * Ws[l][i][j] * h[l][j]; z.push(s); }
        zs.push(z);
        h.push(z.map(fw));
      }
      var delta = new Array(L), slope = new Array(L);
      var last = h[L].map(function (v, k) { return v - TGT[k]; });
      for (l = L - 1; l >= 0; l--) {
        var d1 = dfwAll(zs[l], h[l + 1]);
        slope[l] = d1;
        delta[l] = last.map(function (v, k) { return v * d1[k]; });
        if (l > 0) {
          var nx = [];
          for (j = 0; j < N; j++) { var acc = 0; for (i = 0; i < N; i++) acc += scale * Ws[l][i][j] * delta[l][i]; nx.push(acc); }
          last = nx;
        }
      }
      return {delta: delta, slope: slope, L: L};
    }
    function dfwAll(z, h) { return z.map(function (v, k) { return dfw(v, h[k]); }); }

    var depth = $('bpVanL'), scale = $('bpVanS'), chips = {sig: $('bpVanSig'), relu: $('bpVanRelu')};
    function draw() {
      var L = +depth.value, s = +scale.value, r = compute(L, s, seed);
      setText('bpVanLOut', L); setText('bpVanSOut', num(s, 2));
      chips.sig.classList.toggle('is-on', act === 'sig'); chips.relu.classList.toggle('is-on', act === 'relu');
      chips.sig.setAttribute('aria-pressed', act === 'sig'); chips.relu.setAttribute('aria-pressed', act === 'relu');
      clear(svg);
      var P = {l: 64, r: 700, t: 18, b: 226, zero: 256};
      var vals = r.delta.map(norm), logs = vals.filter(function (v) { return v > 0; }).map(function (v) { return Math.log10(v); });
      var top = Math.max(0, Math.ceil(Math.max.apply(null, logs.concat([0])))), bot = Math.min(-6, Math.floor(Math.min.apply(null, logs.concat([-6]))));
      var step = (top - bot) > 18 ? 6 : (top - bot) > 9 ? 3 : 2;
      function sy(lg) { return P.b - (lg - bot) / (top - bot) * (P.b - P.t); }
      function sx(i) { return L === 1 ? (P.l + P.r) / 2 : P.l + 26 + i / (L - 1) * (P.r - P.l - 52); }
      for (var t = top; t >= bot; t -= step) {
        el('line', {x1: P.l, y1: sy(t), x2: P.r, y2: sy(t), stroke: '#EDEAE2', 'stroke-width': 1}, svg);
        texLabel(svg, P.l - 26, sy(t), '10^{' + t + '}', {s: 11.5, w: 46, c: MUTED});
      }
      el('line', {x1: P.l, y1: P.zero, x2: P.r, y2: P.zero, stroke: '#EDEAE2', 'stroke-width': 1}, svg);
      txt(svg, P.l - 12, P.zero + 4, '0', {s: 11.5, c: MUTED, a: 'end'});
      vals.forEach(function (v, i) { txt(svg, sx(i), P.zero + 22, i + 1, {s: 11.5, c: MUTED}); });
      txt(svg, (P.l + P.r) / 2, P.zero + 40, 'layer number (the signal goes from right to left)', {s: 12, c: MUTED});
      var path = [];
      vals.forEach(function (v, i) {
        if (v > 0) path.push(sx(i).toFixed(1) + ',' + sy(Math.log10(v)).toFixed(1));
        else { if (path.length > 1) el('polyline', {points: path.join(' '), fill: 'none', stroke: RED, 'stroke-width': 2}, svg); path = []; }
      });
      if (path.length > 1) el('polyline', {points: path.join(' '), fill: 'none', stroke: RED, 'stroke-width': 2}, svg);
      vals.forEach(function (v, i) {
        var cy = v > 0 ? sy(Math.log10(v)) : P.zero;
        el('circle', {cx: sx(i), cy: cy, r: 6, fill: v > 0 ? RED : '#FFFFFF', stroke: v > 0 ? '#FFFFFF' : RED, 'stroke-width': 2}, svg);
        if (i === 0 || i === L - 1) {
          var nb = vals[i === 0 ? 1 : L - 2], below = nb > v, ly = below ? cy + 20 : cy - 12;
          txt(svg, sx(i) + (i === 0 ? -10 : 10), Math.max(P.t + 2, ly), sci(v, 1), {s: 12.5, c: GRAY, w: 700, halo: true, a: i === 0 ? 'start' : 'end'});
        }
        var hit = el('rect', {x: sx(i) - 26, y: P.t, width: 52, height: P.zero - P.t + 26, fill: 'transparent'}, svg);
        hit.addEventListener('pointerenter', function () { showLayer(r, i, vals); });
        hit.addEventListener('click', function () { showLayer(r, i, vals); });
      });
      var a = vals[L - 1], b = vals[0];
      setText('bpVanLast', sci(a, 2));
      setText('bpVanFirst', sci(b, 2));
      var ratio = a > 0 && b > 0 ? b / a : null;
      setText('bpVanRatio', ratio === null ? 'the signal became zero' : ratio >= 1 ? 'up by ' + times(ratio) + ' ' + razWord(times(ratio)) : 'down by ' + times(1 / ratio) + ' ' + razWord(times(1 / ratio)));
      var all = [].concat.apply([], r.slope), mean = all.reduce(function (x, y) { return x + y; }, 0) / all.length, off = all.filter(function (v) { return v < 1e-3; }).length;
      setText('bpVanMean', num(mean, 3));
      setText('bpVanOff', off + ' of ' + all.length);
      setText('bpVanStatus', 'Hover over a dot to see the whole layer.');
    }
    function showLayer(r, i, vals) {
      var m = r.slope[i].reduce(function (a, b) { return a + b; }, 0) / r.slope[i].length;
      setText('bpVanStatus', 'Layer ' + (i + 1) + ': delta length ' + sci(vals[i], 2) + ', mean activation derivative ' + num(m, 3) + '.');
    }
    depth.addEventListener('input', draw);
    scale.addEventListener('input', draw);
    chips.sig.addEventListener('click', function () { act = 'sig'; draw(); });
    chips.relu.addEventListener('click', function () { act = 'relu'; draw(); });
    $('bpVanSeed').addEventListener('click', function () { seed += 1; draw(); });
    $('bpVanReset').addEventListener('click', function () { act = 'sig'; seed = 7; depth.value = 10; scale.value = 1; draw(); });
    draw();
  }

  [function () { initWhy({"stageMfw": {"x.0": {"tex": "\\begin{gathered} x^{(0)}_{1} = 0.5 \\\\ \\text{network input, a given number} \\end{gathered}", "src": []}, "y.0": {"tex": "\\begin{gathered} y_{1} = 1 \\\\ \\text{target, a given number} \\end{gathered}", "src": []}, "b1.0": {"tex": "\\begin{gathered} b^{(1)}_{1} = 0.10 \\\\ \\text{bias of node } z^{(1)}_{1}\\text{, a parameter} \\end{gathered}", "src": []}, "W1.0.0": {"tex": "\\begin{gathered} W^{(1)}_{11} = 0.15 \\\\ \\text{weight of the edge from } x^{(0)}_{1} \\text{ to } z^{(1)}_{1} \\end{gathered}", "src": []}, "W1.0.1": {"tex": "\\begin{gathered} W^{(1)}_{12} = -0.20 \\\\ \\text{weight of the edge from } x^{(0)}_{2} \\text{ to } z^{(1)}_{1} \\end{gathered}", "src": []}, "b2.0": {"tex": "\\begin{gathered} b^{(2)}_{1} = 0.05 \\\\ \\text{bias of node } z^{(2)}_{1}\\text{, a parameter} \\end{gathered}", "src": []}, "W2.0.0": {"tex": "\\begin{gathered} W^{(2)}_{11} = 0.50 \\\\ \\text{weight of the edge from } h^{(1)}_{1} \\text{ to } z^{(2)}_{1} \\end{gathered}", "src": []}, "W2.0.1": {"tex": "\\begin{gathered} W^{(2)}_{12} = -0.30 \\\\ \\text{weight of the edge from } h^{(1)}_{2} \\text{ to } z^{(2)}_{1} \\end{gathered}", "src": []}, "z1.0": {"tex": "\\begin{gathered} z^{(1)}_{1} = W^{(1)}_{11}x^{(0)}_{1} + W^{(1)}_{12}x^{(0)}_{2} + b^{(1)}_{1} \\\\ = 0.15\\cdot 0.5 + (-0.20)\\cdot 0.8 + 0.10 = 0.0150 \\end{gathered}", "src": ["W1.0.0", "W1.0.1", "x.0", "x.1", "b1.0"]}, "h1.0": {"tex": "\\begin{gathered} h^{(1)}_{1} = \\sigma(z^{(1)}_{1}) \\\\ = \\frac{1}{1 + e^{-0.0150}} = 0.5037 \\end{gathered}", "src": ["z1.0"]}, "z2.0": {"tex": "\\begin{gathered} z^{(2)}_{1} = W^{(2)}_{11}h^{(1)}_{1} + W^{(2)}_{12}h^{(1)}_{2} + b^{(2)}_{1} \\\\ = 0.50\\cdot 0.5037 + (-0.30)\\cdot 0.5842 + 0.05 = 0.1266 \\end{gathered}", "src": ["W2.0.0", "W2.0.1", "h1.0", "h1.1", "b2.0"]}, "h2.0": {"tex": "\\begin{gathered} h^{(2)}_{1} = \\sigma(z^{(2)}_{1}) \\\\ = \\frac{1}{1 + e^{-0.1266}} = 0.5316 \\end{gathered}", "src": ["z2.0"]}, "d.0": {"tex": "h^{(2)}_{1} - y_{1} = 0.5316 - 1 = -0.4684", "src": ["h2.0", "y.0"]}, "e.0": {"tex": "\\tfrac12\\left(h^{(2)}_{1} - y_{1}\\right)^2 = \\tfrac12 \\cdot (-0.4684)^2 = 0.1097", "src": ["d.0", "h2.0", "y.0"]}, "x.1": {"tex": "\\begin{gathered} x^{(0)}_{2} = 0.8 \\\\ \\text{network input, a given number} \\end{gathered}", "src": []}, "y.1": {"tex": "\\begin{gathered} y_{2} = 0 \\\\ \\text{target, a given number} \\end{gathered}", "src": []}, "b1.1": {"tex": "\\begin{gathered} b^{(1)}_{2} = -0.10 \\\\ \\text{bias of node } z^{(1)}_{2}\\text{, a parameter} \\end{gathered}", "src": []}, "W1.1.0": {"tex": "\\begin{gathered} W^{(1)}_{21} = 0.40 \\\\ \\text{weight of the edge from } x^{(0)}_{1} \\text{ to } z^{(1)}_{2} \\end{gathered}", "src": []}, "W1.1.1": {"tex": "\\begin{gathered} W^{(1)}_{22} = 0.30 \\\\ \\text{weight of the edge from } x^{(0)}_{2} \\text{ to } z^{(1)}_{2} \\end{gathered}", "src": []}, "b2.1": {"tex": "\\begin{gathered} b^{(2)}_{2} = 0.15 \\\\ \\text{bias of node } z^{(2)}_{2}\\text{, a parameter} \\end{gathered}", "src": []}, "W2.1.0": {"tex": "\\begin{gathered} W^{(2)}_{21} = 0.20 \\\\ \\text{weight of the edge from } h^{(1)}_{1} \\text{ to } z^{(2)}_{2} \\end{gathered}", "src": []}, "W2.1.1": {"tex": "\\begin{gathered} W^{(2)}_{22} = 0.60 \\\\ \\text{weight of the edge from } h^{(1)}_{2} \\text{ to } z^{(2)}_{2} \\end{gathered}", "src": []}, "z1.1": {"tex": "\\begin{gathered} z^{(1)}_{2} = W^{(1)}_{21}x^{(0)}_{1} + W^{(1)}_{22}x^{(0)}_{2} + b^{(1)}_{2} \\\\ = 0.40\\cdot 0.5 + 0.30\\cdot 0.8 + (-0.10) = 0.3400 \\end{gathered}", "src": ["W1.1.0", "W1.1.1", "x.0", "x.1", "b1.1"]}, "h1.1": {"tex": "\\begin{gathered} h^{(1)}_{2} = \\sigma(z^{(1)}_{2}) \\\\ = \\frac{1}{1 + e^{-0.3400}} = 0.5842 \\end{gathered}", "src": ["z1.1"]}, "z2.1": {"tex": "\\begin{gathered} z^{(2)}_{2} = W^{(2)}_{21}h^{(1)}_{1} + W^{(2)}_{22}h^{(1)}_{2} + b^{(2)}_{2} \\\\ = 0.20\\cdot 0.5037 + 0.60\\cdot 0.5842 + 0.15 = 0.6013 \\end{gathered}", "src": ["W2.1.0", "W2.1.1", "h1.0", "h1.1", "b2.1"]}, "h2.1": {"tex": "\\begin{gathered} h^{(2)}_{2} = \\sigma(z^{(2)}_{2}) \\\\ = \\frac{1}{1 + e^{-0.6013}} = 0.6459 \\end{gathered}", "src": ["z2.1"]}, "d.1": {"tex": "h^{(2)}_{2} - y_{2} = 0.6459 - 0 = 0.6459", "src": ["h2.1", "y.1"]}, "e.1": {"tex": "\\tfrac12\\left(h^{(2)}_{2} - y_{2}\\right)^2 = \\tfrac12 \\cdot 0.6459^2 = 0.2086", "src": ["d.1", "h2.1", "y.1"]}, "E": {"tex": "E = \\tfrac12\\left\\|\\mathbf h^{(2)} - \\mathbf y\\right\\|^2 = 0.1097 + 0.2086 = 0.3183", "src": ["h2.0", "h2.1", "y.0", "y.1", "e.0", "e.1"]}}, "stageMbw": {"d.0": {"tex": "\\begin{gathered} h^{(2)}_{1} - y_{1} = -0.4684 \\\\ \\text{output miss, left over from the forward pass} \\end{gathered}", "src": []}, "s2.0": {"tex": "\\sigma'(z^{(2)}_{1}) = h^{(2)}_{1}\\left(1 - h^{(2)}_{1}\\right) = 0.5316\\cdot 0.4684 = 0.2490", "src": []}, "s1.0": {"tex": "\\sigma'(z^{(1)}_{1}) = h^{(1)}_{1}\\left(1 - h^{(1)}_{1}\\right) = 0.5037\\cdot 0.4963 = 0.2500", "src": ["h1.0"]}, "h1.0": {"tex": "\\begin{gathered} h^{(1)}_{1} = 0.5037 \\\\ \\text{first-layer activation from the cache} \\end{gathered}", "src": []}, "x.0": {"tex": "\\begin{gathered} x^{(0)}_{1} = 0.5 \\\\ \\text{network input} \\end{gathered}", "src": []}, "D2.0": {"tex": "\\delta^{(2)}_{1} = \\left(h^{(2)}_{1} - y_{1}\\right)\\sigma'(z^{(2)}_{1}) = (-0.4684)\\cdot 0.2490 = -0.1166", "src": ["d.0", "s2.0"]}, "gb2.0": {"tex": "\\frac{\\partial E}{\\partial b^{(2)}_{1}} = \\delta^{(2)}_{1} = -0.1166", "src": ["D2.0"]}, "gb1.0": {"tex": "\\frac{\\partial E}{\\partial b^{(1)}_{1}} = \\delta^{(1)}_{1} = -0.0072", "src": ["D1.0"]}, "dh1.0": {"tex": "\\begin{gathered} \\frac{\\partial E}{\\partial h^{(1)}_{1}} = W^{(2)}_{11}\\delta^{(2)}_{1} + W^{(2)}_{21}\\delta^{(2)}_{2} \\\\ = 0.50\\cdot (-0.1166) + 0.20\\cdot 0.1477 = -0.0288 \\end{gathered}", "src": ["W2.0.0", "W2.1.0", "D2.0", "D2.1"]}, "D1.0": {"tex": "\\delta^{(1)}_{1} = \\frac{\\partial E}{\\partial h^{(1)}_{1}}\\,\\sigma'(z^{(1)}_{1}) = (-0.0288)\\cdot 0.2500 = -0.0072", "src": ["dh1.0", "s1.0"]}, "W2.0.0": {"tex": "\\begin{gathered} W^{(2)}_{11} = 0.50 \\\\ \\text{weight of the edge from } h^{(1)}_{1} \\text{ to } z^{(2)}_{1} \\end{gathered}", "src": []}, "W1.0.0": {"tex": "\\begin{gathered} W^{(1)}_{11} = 0.15 \\\\ \\text{weight of the edge from } x^{(0)}_{1} \\text{ to } z^{(1)}_{1} \\end{gathered}", "src": []}, "gW2.0.0": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{11}} = \\delta^{(2)}_{1}\\, h^{(1)}_{1} = (-0.1166)\\cdot 0.5037 = -0.0588", "src": ["D2.0", "h1.0"]}, "gW1.0.0": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{11}} = \\delta^{(1)}_{1}\\, x^{(0)}_{1} = (-0.0072)\\cdot 0.5 = -0.0036", "src": ["D1.0", "x.0"]}, "W2.0.1": {"tex": "\\begin{gathered} W^{(2)}_{12} = -0.30 \\\\ \\text{weight of the edge from } h^{(1)}_{2} \\text{ to } z^{(2)}_{1} \\end{gathered}", "src": []}, "W1.0.1": {"tex": "\\begin{gathered} W^{(1)}_{12} = -0.20 \\\\ \\text{weight of the edge from } x^{(0)}_{2} \\text{ to } z^{(1)}_{1} \\end{gathered}", "src": []}, "gW2.0.1": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{12}} = \\delta^{(2)}_{1}\\, h^{(1)}_{2} = (-0.1166)\\cdot 0.5842 = -0.0681", "src": ["D2.0", "h1.1"]}, "gW1.0.1": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{12}} = \\delta^{(1)}_{1}\\, x^{(0)}_{2} = (-0.0072)\\cdot 0.8 = -0.0058", "src": ["D1.0", "x.1"]}, "b2.0": {"tex": "b^{(2)}_{1} = 0.05", "src": []}, "b1.0": {"tex": "b^{(1)}_{1} = 0.10", "src": []}, "d.1": {"tex": "\\begin{gathered} h^{(2)}_{2} - y_{2} = 0.6459 \\\\ \\text{output miss, left over from the forward pass} \\end{gathered}", "src": []}, "s2.1": {"tex": "\\sigma'(z^{(2)}_{2}) = h^{(2)}_{2}\\left(1 - h^{(2)}_{2}\\right) = 0.6459\\cdot 0.3541 = 0.2287", "src": []}, "s1.1": {"tex": "\\sigma'(z^{(1)}_{2}) = h^{(1)}_{2}\\left(1 - h^{(1)}_{2}\\right) = 0.5842\\cdot 0.4158 = 0.2429", "src": ["h1.1"]}, "h1.1": {"tex": "\\begin{gathered} h^{(1)}_{2} = 0.5842 \\\\ \\text{first-layer activation from the cache} \\end{gathered}", "src": []}, "x.1": {"tex": "\\begin{gathered} x^{(0)}_{2} = 0.8 \\\\ \\text{network input} \\end{gathered}", "src": []}, "D2.1": {"tex": "\\delta^{(2)}_{2} = \\left(h^{(2)}_{2} - y_{2}\\right)\\sigma'(z^{(2)}_{2}) = 0.6459\\cdot 0.2287 = 0.1477", "src": ["d.1", "s2.1"]}, "gb2.1": {"tex": "\\frac{\\partial E}{\\partial b^{(2)}_{2}} = \\delta^{(2)}_{2} = 0.1477", "src": ["D2.1"]}, "gb1.1": {"tex": "\\frac{\\partial E}{\\partial b^{(1)}_{2}} = \\delta^{(1)}_{2} = 0.0300", "src": ["D1.1"]}, "dh1.1": {"tex": "\\begin{gathered} \\frac{\\partial E}{\\partial h^{(1)}_{2}} = W^{(2)}_{12}\\delta^{(2)}_{1} + W^{(2)}_{22}\\delta^{(2)}_{2} \\\\ = (-0.30)\\cdot (-0.1166) + 0.60\\cdot 0.1477 = 0.1236 \\end{gathered}", "src": ["W2.0.1", "W2.1.1", "D2.0", "D2.1"]}, "D1.1": {"tex": "\\delta^{(1)}_{2} = \\frac{\\partial E}{\\partial h^{(1)}_{2}}\\,\\sigma'(z^{(1)}_{2}) = 0.1236\\cdot 0.2429 = 0.0300", "src": ["dh1.1", "s1.1"]}, "W2.1.0": {"tex": "\\begin{gathered} W^{(2)}_{21} = 0.20 \\\\ \\text{weight of the edge from } h^{(1)}_{1} \\text{ to } z^{(2)}_{2} \\end{gathered}", "src": []}, "W1.1.0": {"tex": "\\begin{gathered} W^{(1)}_{21} = 0.40 \\\\ \\text{weight of the edge from } x^{(0)}_{1} \\text{ to } z^{(1)}_{2} \\end{gathered}", "src": []}, "gW2.1.0": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{21}} = \\delta^{(2)}_{2}\\, h^{(1)}_{1} = 0.1477\\cdot 0.5037 = 0.0744", "src": ["D2.1", "h1.0"]}, "gW1.1.0": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{21}} = \\delta^{(1)}_{2}\\, x^{(0)}_{1} = 0.0300\\cdot 0.5 = 0.0150", "src": ["D1.1", "x.0"]}, "W2.1.1": {"tex": "\\begin{gathered} W^{(2)}_{22} = 0.60 \\\\ \\text{weight of the edge from } h^{(1)}_{2} \\text{ to } z^{(2)}_{2} \\end{gathered}", "src": []}, "W1.1.1": {"tex": "\\begin{gathered} W^{(1)}_{22} = 0.30 \\\\ \\text{weight of the edge from } x^{(0)}_{2} \\text{ to } z^{(1)}_{2} \\end{gathered}", "src": []}, "gW2.1.1": {"tex": "\\frac{\\partial E}{\\partial W^{(2)}_{22}} = \\delta^{(2)}_{2}\\, h^{(1)}_{2} = 0.1477\\cdot 0.5842 = 0.0863", "src": ["D2.1", "h1.1"]}, "gW1.1.1": {"tex": "\\frac{\\partial E}{\\partial W^{(1)}_{22}} = \\delta^{(1)}_{2}\\, x^{(0)}_{2} = 0.0300\\cdot 0.8 = 0.0240", "src": ["D1.1", "x.1"]}, "b2.1": {"tex": "b^{(2)}_{2} = 0.15", "src": []}, "b1.1": {"tex": "b^{(1)}_{2} = -0.10", "src": []}}}); }, pickWidget, vanishWidget].forEach(function (fn) {
    try { fn(); } catch (e) { if (window.console) console.error('backprop widget', e); }
  });
})();
</script>
