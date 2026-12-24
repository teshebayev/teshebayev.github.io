<style>
  .rnn-svg text { font-family: Helvetica, Arial, sans-serif; }
  .rnn-svg .v-title { font-size: 19px; font-weight: 700; fill: #111; }
  .rnn-svg .v-small { font-size: 13px; fill: #5E5850; }
  .rnn-svg .v-tiny  { font-size: 12px; fill: #5E5850; }
  .rnn-svg .layer-name { font-size: 13px; font-weight: 700; fill: #111; }
  .rnn-svg .box-blue   { fill:#EAF2FA; stroke:#3576C0; stroke-width:2; }
  .rnn-svg .box-yellow { fill:#FFF8D9; stroke:#C29E08; stroke-width:2; }
  .rnn-svg .box-green  { fill:#F0FAF0; stroke:#73B222; stroke-width:2; }
  .rnn-svg .box-red    { fill:#FDECEC; stroke:#C30B0A; stroke-width:2; }
  .rnn-svg .edge-green { stroke:#73B222; stroke-width:2; fill:none; }
  .rnn-svg .edge-red   { stroke:#C30B0A; stroke-width:2; fill:none; }
  .rnn-svg .formula-bg { fill:#FAFAF8; stroke:#E4E1D7; stroke-width:1.5; }
  /* Портретная схема ролей выше остальных — держим её в разумной ширине. */
  .stage-figure #svgSaRoles { max-width: 430px; margin: 0 auto; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-figure .katex svg { height: inherit; min-width: 0; }
  #rnnUnrolledSvg .past .output-label .svg-math { color: #C9C2B8 !important; }
</style>


<p class="lead">Self-attention is easier to understand as a sequence of ideas: first see the bottleneck of an RNN, then build a context with ordinary attention, and only after that let every word become a query.</p>
<p>We follow one example, “I saw cats on mats”, all the way through: recurrent state, weighted sum, query/key/value, dot-product scores, scaling, softmax, the output <span class="math-inline" data-tex="o_i"></span>, and the final matrix form. Then, on a shorter example of three tokens, we compute forward and backward by hand, compare the gradient with a numerical one, and write the code.</p>
<div class="semantic-key" aria-label="Color code of the article">
  <span><i style="background:#3576C0"></i>input <span class="math-inline" data-tex="x"></span> and query <span class="math-inline" data-tex="q"></span></span> <span><i style="background:#C29E08"></i>key <span class="math-inline" data-tex="k"></span>, score and weight</span> <span><i style="background:#C30B0A"></i>value <span class="math-inline" data-tex="v"></span> and output <span class="math-inline" data-tex="o"></span></span> <span><i style="background:#73B222"></i>context and RNN hidden state</span> <span><i style="background:#D83BB9"></i>current step or selected item</span>
</div>
<div class="callout-blue"><strong>How to use the interactives:</strong> press “← Back” and “Next →”. The progress bar shows the current step, and in the self-attention diagrams you can also click on words and matrix cells.</div>
<h2 id="part-1">Part 1. An RNN reads a sequence</h2><p>
  A recurrent network processes a sequence from left to right. At step <code>t</code> it receives two vectors: the input of the current word <span class="math-inline" data-tex="x_t"></span> and its own <strong>hidden state</strong> from the previous step <span class="math-inline" data-tex="h_{t-1}"></span>. The same function computes the new state from them:
</p><div class="math-display" data-tex="h_t = f(x_t,\, h_{t-1}) = \tanh\left(W_{xh}\,x_t + W_{hh}\,h_{t-1} + b\right), \qquad y_t = g(h_t)"></div><p>
  The matrices <span class="math-inline" data-tex="W_{xh}"></span> and <span class="math-inline" data-tex="W_{hh}"></span> are the same at every step. The network does not keep separate weights for the second or the fifth word: it applies one layer many times, and that layer has a second input, its own result from the previous step. The initial state <span class="math-inline" data-tex="h_0"></span> is usually zero.
</p><p>Let’s watch the chain grow word by word.</p>

<div class="stage" id="stageRnnUnrolled" tabindex="0">
  <div class="stage-figure">
<svg id="rnnUnrolledSvg" viewBox="0 0 1100 570" role="img" aria-label="Blue input vectors at the bottom, green hidden states in the middle, red outputs at the top. Arrows carry information from bottom to top and from the previous state to the next one.">
  <style>#rnnUnrolledSvg .past .output{opacity:.35}#rnnUnrolledSvg .past .output-link{stroke:#C9C2B8;marker-end:url(#grayArrow)}</style>
  <defs><marker id="rnnUnrolledSvg-redArrow" markerWidth="7" markerHeight="7" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#5E5850"/></marker><marker id="grayArrow" markerWidth="7" markerHeight="7" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C9C2B8"/></marker></defs>
  <g data-key="step0" data-only="1"><g class="time-step current" data-step="0">
<rect class="focus-ring" x="46" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>

<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g></g>
  <g data-key="step1" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step current" data-step="1">
<rect class="focus-ring" x="221" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g></g>
  <g data-key="step2" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step current" data-step="2">
<rect class="focus-ring" x="396" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g></g>
  <g data-key="step3" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g><g class="time-step current" data-step="3">
<rect class="focus-ring" x="571" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">on</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>
<line class="output-link" x1="595" y1="207" x2="595" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="580" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M580 67.5h30 M580 95h30 M580 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="622" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
</g></g>
  <g data-key="step4" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">on</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>
<line class="output-link" x1="595" y1="207" x2="595" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="580" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M580 67.5h30 M580 95h30 M580 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="622" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
</g><g class="time-step current" data-step="4">
<rect class="focus-ring" x="746" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">mats</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>
<line class="output-link" x1="770" y1="207" x2="770" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="755" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M755 67.5h30 M755 95h30 M755 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="797" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{5}"></div></foreignObject></g>
</g></g>
  <g data-key="step5" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>
<line class="output-link" x1="70" y1="207" x2="70" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="55" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M55 67.5h30 M55 95h30 M55 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="97" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject></g>
</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>
<line class="output-link" x1="245" y1="207" x2="245" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="230" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M230 67.5h30 M230 95h30 M230 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="272" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject></g>
</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>
<line class="output-link" x1="420" y1="207" x2="420" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="405" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M405 67.5h30 M405 95h30 M405 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="447" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject></g>
</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">on</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>
<line class="output-link" x1="595" y1="207" x2="595" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="580" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M580 67.5h30 M580 95h30 M580 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="622" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
</g><g class="time-step past" data-step="4">

<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">mats</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>
<line class="output-link" x1="770" y1="207" x2="770" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="755" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M755 67.5h30 M755 95h30 M755 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="797" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{5}"></div></foreignObject></g>
</g><g class="time-step current" data-step="5">
<rect class="focus-ring" x="921" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="795" y1="270" x2="920" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="930" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M930 417.5h30 M930 445h30 M930 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{6}"></div></foreignObject><text x="945" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">&lt;eos&gt;</text></g>
<line class="input-link" x1="945" y1="382" x2="945" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="930" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M930 242.5h30 M930 270h30 M930 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{6}"></div></foreignObject></g>
<line class="output-link" x1="945" y1="207" x2="945" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnUnrolledSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="930" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M930 67.5h30 M930 95h30 M930 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="972" y="73.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y_{6}"></div></foreignObject></g>
</g></g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">Step 1 · “I”</div>
      <h4>Step 1. “I”: <span class="math-inline" data-tex="x_{1}"></span> → <span class="math-inline" data-tex="h_{1}"></span></h4>
      <p>The first input is the vector of the word “I”, <span class="math-inline" data-tex="x_{1}"></span>. Together with the initial state <span class="math-inline" data-tex="h_0"></span> it forms <span class="math-inline" data-tex="h_{1}"></span>. The output <span class="math-inline" data-tex="y_{1}"></span> can be computed from <span class="math-inline" data-tex="h_{1}"></span>. In this example we set the initial state to zero.</p>
      <div class="math-display" data-tex="h_{1} = f(x_{1}, h_{0}), \qquad h_{0} = 0"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">Step 2 · “saw”</div>
      <h4>Step 2. “saw”: <span class="math-inline" data-tex="x_{2}"></span> → <span class="math-inline" data-tex="h_{2}"></span></h4>
      <p>The input “saw”, <span class="math-inline" data-tex="x_{2}"></span>, is added. The network combines it with <span class="math-inline" data-tex="h_{1}"></span> and computes <span class="math-inline" data-tex="h_{2}"></span>. The new state already depends on two words: “I saw”.</p>
      <div class="math-display" data-tex="h_{2} = f(x_{2}, h_{1})"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">Step 3 · “cats”</div>
      <h4>Step 3. “cats”: <span class="math-inline" data-tex="x_{3}"></span> → <span class="math-inline" data-tex="h_{3}"></span></h4>
      <p>The input “cats”, <span class="math-inline" data-tex="x_{3}"></span>, is added. <span class="math-inline" data-tex="h_{3}"></span> combines the current input with information about the earlier words, passed through <span class="math-inline" data-tex="h_{2}"></span>. The chain grows from left to right.</p>
      <div class="math-display" data-tex="h_{3} = f(x_{3}, h_{2})"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">Step 4 · “on”</div>
      <h4>Step 4. “on”: <span class="math-inline" data-tex="x_{4}"></span> → <span class="math-inline" data-tex="h_{4}"></span></h4>
      <p>The next input is “on”, <span class="math-inline" data-tex="x_{4}"></span>. To compute <span class="math-inline" data-tex="h_{4}"></span> we need <span class="math-inline" data-tex="x_{4}"></span> and the <span class="math-inline" data-tex="h_{3}"></span> we already have. Information about the part of the sentence read so far travels on through the hidden state.</p>
      <div class="math-display" data-tex="h_{4} = f(x_{4}, h_{3})"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">Step 5 · “mats”</div>
      <h4>Step 5. “mats”: <span class="math-inline" data-tex="x_{5}"></span> → <span class="math-inline" data-tex="h_{5}"></span></h4>
      <p>“mats”, <span class="math-inline" data-tex="x_{5}"></span>, is added. The state <span class="math-inline" data-tex="h_{5}"></span> depends on the current word and on the whole chain of computations before it. The same function with shared weights is applied at every step.</p>
      <div class="math-display" data-tex="h_{5} = f(x_{5}, h_{4})"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">Step 6 · end of the sequence</div>
      <h4>Step 6. “&lt;eos&gt;”: <span class="math-inline" data-tex="x_{6}"></span> → <span class="math-inline" data-tex="h_{6}"></span></h4>
      <p>The last input is &lt;eos&gt;, the end-of-sequence marker. We get <span class="math-inline" data-tex="h_{6}"></span> and the output <span class="math-inline" data-tex="y_{6}"></span>. The whole chain is built: each new state was computed from the current input and the previous state.</p>
      <div class="math-display" data-tex="h_{6} = f(x_{6}, h_{5})"></div>
    </div>
  </div>
</div>

<p class="stage-hint">Six steps correspond to six tokens. Past outputs are dimmed: at each step only the current column matters.</p><div class="callout">
<strong>Key point of this part:</strong> everything an RNN knows about the part of the sentence it has read is stored in one vector <span class="math-inline" data-tex="h_t"></span>. Information about “I” reaches the last state <span class="math-inline" data-tex="h_6"></span> only through five consecutive recomputations of this vector.
</div><hr/><h2 id="part-2">Part 2. One output at the end and the bottleneck</h2><p>
  Many tasks need one answer for the whole sequence: the sentiment of a review, the class of a sentence, or, in a classic seq2seq translator, the vector from which the decoder starts generating the translation. In that case the intermediate outputs are not computed, and only the last state is used:
</p><div class="math-display" data-tex="y = g(h_6), \qquad h_6 = f\bigl(x_6,\, f(x_5,\, f(x_4,\, \dots))\bigr)"></div>

<div class="stage" id="stageRnnFinal" tabindex="0">
  <div class="stage-figure">
<svg id="rnnFinalSvg" viewBox="0 0 1100 570" role="img" aria-label="Blue input vectors at the bottom, green hidden states in the middle, and a single red output at the top that appears only at the last step. Arrows carry information from bottom to top and from the previous state to the next one.">
  <defs><marker id="rnnFinalSvg-redArrow" markerWidth="7" markerHeight="7" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#5E5850"/></marker></defs>
  <g data-key="step0" data-only="1"><g class="time-step current" data-step="0">
<rect class="focus-ring" x="46" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>

<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g></g>
  <g data-key="step1" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step current" data-step="1">
<rect class="focus-ring" x="221" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g></g>
  <g data-key="step2" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step current" data-step="2">
<rect class="focus-ring" x="396" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g></g>
  <g data-key="step3" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g><g class="time-step current" data-step="3">
<rect class="focus-ring" x="571" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">on</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>

</g></g>
  <g data-key="step4" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">on</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>

</g><g class="time-step current" data-step="4">
<rect class="focus-ring" x="746" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">mats</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>

</g></g>
  <g data-key="step5" data-only="1"><g class="time-step past" data-step="0">


<g class="input"><rect x="55" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M55 417.5h30 M55 445h30 M55 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><text x="70" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">I</text><text x="70" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="70" y1="382" x2="70" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="55" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M55 242.5h30 M55 270h30 M55 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="97" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{1}"></div></foreignObject></g>

</g><g class="time-step past" data-step="1">

<line class="recurrence" x1="95" y1="270" x2="220" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="230" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M230 417.5h30 M230 445h30 M230 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject><text x="245" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">saw</text><text x="245" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="245" y1="382" x2="245" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="230" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M230 242.5h30 M230 270h30 M230 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="272" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{2}"></div></foreignObject></g>

</g><g class="time-step past" data-step="2">

<line class="recurrence" x1="270" y1="270" x2="395" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="405" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M405 417.5h30 M405 445h30 M405 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{3}"></div></foreignObject><text x="420" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">cats</text><text x="420" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="420" y1="382" x2="420" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="405" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M405 242.5h30 M405 270h30 M405 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="447" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{3}"></div></foreignObject></g>

</g><g class="time-step past" data-step="3">

<line class="recurrence" x1="445" y1="270" x2="570" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="580" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M580 417.5h30 M580 445h30 M580 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{4}"></div></foreignObject><text x="595" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">on</text><text x="595" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="595" y1="382" x2="595" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="580" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M580 242.5h30 M580 270h30 M580 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="622" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{4}"></div></foreignObject></g>

</g><g class="time-step past" data-step="4">

<line class="recurrence" x1="620" y1="270" x2="745" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="755" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M755 417.5h30 M755 445h30 M755 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{5}"></div></foreignObject><text x="770" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#111">mats</text><text x="770" y="555" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g>
<line class="input-link" x1="770" y1="382" x2="770" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="755" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M755 242.5h30 M755 270h30 M755 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="797" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{5}"></div></foreignObject></g>

</g><g class="time-step current" data-step="5">
<rect class="focus-ring" x="921" y="207" width="48" height="126" rx="8" fill="none" stroke="#D83BB9" stroke-width="1.5"/>
<line class="recurrence" x1="795" y1="270" x2="920" y2="270" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="input"><rect x="930" y="390" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M930 417.5h30 M930 445h30 M930 472.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="423.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="x_{6}"></div></foreignObject><text x="945" y="529" font-size="23" text-anchor="middle" font-weight="700" fill="#D83BB9">&lt;eos&gt;</text></g>
<line class="input-link" x1="945" y1="382" x2="945" y2="333" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="hidden-state"><rect x="930" y="215" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M930 242.5h30 M930 270h30 M930 297.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="972" y="218.16" width="61" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="h_{6}"></div></foreignObject></g>
<line class="output-link" x1="945" y1="207" x2="945" y2="158" stroke="#5E5850" stroke-width="2" marker-end="url(#rnnFinalSvg-redArrow)" pathLength="1"/>
<g class="output"><rect x="930" y="40" width="30" height="110" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><path d="M930 67.5h30 M930 95h30 M930 122.5h30" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject class="output-label" x="972" y="73.16" width="50" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject></g>
</g></g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">Step 1 · “I”</div>
      <h4>Step 1. “I”: <span class="math-inline" data-tex="x_{1}"></span> → <span class="math-inline" data-tex="h_{1}"></span></h4>
      <p>The first input is the vector of the word “I”, <span class="math-inline" data-tex="x_{1}"></span>. Together with the initial state it forms <span class="math-inline" data-tex="h_{1}"></span>. The initial state here is zero. No output is computed yet: <span class="math-inline" data-tex="h_{1}"></span> is passed to the next step.</p>
      <div class="math-display" data-tex="h_{1} = f(x_{1}, h_{0}), \qquad h_{0} = 0"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">Step 2 · “saw”</div>
      <h4>Step 2. “saw”: <span class="math-inline" data-tex="x_{2}"></span> → <span class="math-inline" data-tex="h_{2}"></span></h4>
      <p>The input “saw”, <span class="math-inline" data-tex="x_{2}"></span>, is added. The network combines it with <span class="math-inline" data-tex="h_{1}"></span> and computes <span class="math-inline" data-tex="h_{2}"></span>. This intermediate state already depends on two words: “I saw”. It is passed on, and there is no separate output at this step.</p>
      <div class="math-display" data-tex="h_{2} = f(x_{2}, h_{1})"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">Step 3 · “cats”</div>
      <h4>Step 3. “cats”: <span class="math-inline" data-tex="x_{3}"></span> → <span class="math-inline" data-tex="h_{3}"></span></h4>
      <p>The input “cats”, <span class="math-inline" data-tex="x_{3}"></span>, is added. <span class="math-inline" data-tex="h_{3}"></span> combines the current input with information about the earlier words, passed through <span class="math-inline" data-tex="h_{2}"></span>. We keep updating the hidden state; the final output will appear at the end.</p>
      <div class="math-display" data-tex="h_{3} = f(x_{3}, h_{2})"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">Step 4 · “on”</div>
      <h4>Step 4. “on”: <span class="math-inline" data-tex="x_{4}"></span> → <span class="math-inline" data-tex="h_{4}"></span></h4>
      <p>The next input is “on”, <span class="math-inline" data-tex="x_{4}"></span>. <span class="math-inline" data-tex="h_{4}"></span> is computed from <span class="math-inline" data-tex="x_{4}"></span> and <span class="math-inline" data-tex="h_{3}"></span>. Information about the part of the sentence read so far is passed to the next step. No intermediate output is produced.</p>
      <div class="math-display" data-tex="h_{4} = f(x_{4}, h_{3})"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">Step 5 · “mats”</div>
      <h4>Step 5. “mats”: <span class="math-inline" data-tex="x_{5}"></span> → <span class="math-inline" data-tex="h_{5}"></span></h4>
      <p>“mats”, <span class="math-inline" data-tex="x_{5}"></span>, is added. The state <span class="math-inline" data-tex="h_{5}"></span> depends on the current word and on the whole chain of computations before it. Only the end-of-sequence marker is left to process, and there is still no output.</p>
      <div class="math-display" data-tex="h_{5} = f(x_{5}, h_{4})"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">Step 6 · the only output</div>
      <h4>Step 6. End of the sequence → the only output <span class="math-inline" data-tex="y"></span></h4>
      <p>The last input is &lt;eos&gt;, the end-of-sequence marker. First we get <span class="math-inline" data-tex="h_{6}"></span>, then we compute from it the only output <span class="math-inline" data-tex="y"></span> for the whole sequence. This is the “many inputs → one output” kind of RNN: the intermediate states passed information on, and the output is produced only at the end.</p>
      <div class="math-display" data-tex="h_{6} = f(x_{6}, h_{5}) \;\to\; y = g(h_{6})"></div>
    </div>
  </div>
</div>

<p class="stage-hint">The red output appears only at the sixth step, after the &lt;eos&gt; marker.</p><div class="callout-red">
<strong>Where it breaks:</strong> the size of <span class="math-inline" data-tex="h_6"></span> does not depend on the length of the sentence. Six words and sixty words are both squeezed into one vector of the same dimension. On top of that, the signal from the first word goes through every application of <span class="math-inline" data-tex="f"></span> in a row; during training the gradient takes the same path back and fades on the way. Such a network learns long dependencies poorly.
</div><div class="callout">
<strong>Key point of this part:</strong> an RNN passes on everything it has read through a single vector <span class="math-inline" data-tex="h_6"></span> of fixed size, no matter how many words the sentence has.
</div><hr/><h2 id="part-3">Part 3. Attention: a context built from all inputs</h2><p>
  The idea of attention is to keep the intermediate representations. Suppose we have the vectors of all six positions <span class="math-inline" data-tex="v_1, \dots, v_6"></span>; in an RNN with attention these are the hidden states of every step. Instead of the single last vector we take their <strong>weighted sum</strong>, where a weight shows how important the position is for the current query:
</p><div class="math-display" data-tex="c = \sum_{i=1}^{6} a_i\, v_i, \qquad a_i \ge 0, \quad \sum_{i=1}^{6} a_i = 1"></div><p>
  This vector is called the <strong>context</strong>. Each weight multiplies all components of its vector, so the dimension of <span class="math-inline" data-tex="c"></span> equals the dimension of each <span class="math-inline" data-tex="v_i"></span>. And since the weights are non-negative and add up to 1, the context is a mix of the inputs in the given proportions.
</p><div class="callout-blue">
<strong>Why this fixes the bottleneck:</strong> the path from any input to the context is now one multiplication and one addition long, not five recomputations. And if the first word matters for the query, a large weight is enough: there is no need to drag the word through the whole chain.
</div><p>Let’s see how the context is assembled one contribution at a time.</p>

<div class="stage" id="stageRnnAttn" tabindex="0">
  <div class="stage-figure">
<svg id="rnnAttnSvg" viewBox="0 0 1120 600" role="img" aria-label="Six blue vectors at the bottom. Their weighted contributions go one after another into a shared green context vector on the right. After all contributions are added up, the context is used to compute the output.">
  <defs><marker id="blackArrow" markerWidth="6" markerHeight="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"/></marker><marker id="rnnAttnSvg-redArrow" markerWidth="6" markerHeight="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C29E08"/></marker></defs>
  <g data-key="step0" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">One context, several sources</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Inputs <span data-tex="v_i"></span>: representations of words.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">In an RNN with attention these can be hidden states.</text><path class="contribution active-link" data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#C29E08" stroke-width="2.2" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source current-source" data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">I</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="1" opacity="0.3"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">saw</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="2" opacity="0.3"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">cats</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="3" opacity="0.3"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">on</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">mats</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Sum <span data-tex="c^{(1)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Contributions: 1 of 6</text><text x="937" y="331" font-size="16" fill="#5E5850">added</text></g></g>
  <g data-key="step1" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">One context, several sources</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Inputs <span data-tex="v_i"></span>: representations of words.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">In an RNN with attention these can be hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#C29E08" stroke-width="2.8" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">I</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source current-source" data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">saw</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="2" opacity="0.3"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">cats</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="3" opacity="0.3"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">on</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">mats</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Sum <span data-tex="c^{(2)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Contributions: 2 of 6</text><text x="937" y="331" font-size="16" fill="#5E5850">added</text></g></g>
  <g data-key="step2" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">One context, several sources</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Inputs <span data-tex="v_i"></span>: representations of words.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">In an RNN with attention these can be hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#C29E08" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">I</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">saw</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source current-source" data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">cats</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="3" opacity="0.3"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">on</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">mats</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Sum <span data-tex="c^{(3)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Contributions: 3 of 6</text><text x="937" y="331" font-size="16" fill="#5E5850">added</text></g></g>
  <g data-key="step3" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">One context, several sources</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Inputs <span data-tex="v_i"></span>: representations of words.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">In an RNN with attention these can be hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#111" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="3" d="M580 412 C580 299 754 290 885 290" fill="none" stroke="#C29E08" stroke-width="1.9000000000000001" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">I</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">saw</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">cats</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source current-source" data-index="3" opacity="1"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">on</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="4" opacity="0.3"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">mats</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Sum <span data-tex="c^{(4)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Contributions: 4 of 6</text><text x="937" y="331" font-size="16" fill="#5E5850">added</text></g></g>
  <g data-key="step4" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">One context, several sources</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Inputs <span data-tex="v_i"></span>: representations of words.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">In an RNN with attention these can be hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#111" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="3" d="M580 412 C580 299 754 290 885 290" fill="none" stroke="#111" stroke-width="1.9000000000000001" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="4" d="M745 412 C745 292 792 290 885 290" fill="none" stroke="#C29E08" stroke-width="2.2" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">I</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">saw</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">cats</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="3" opacity="1"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">on</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source current-source" data-index="4" opacity="1"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">mats</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="5" opacity="0.3"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="156" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Sum <span data-tex="c^{(5)}"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">Contributions: 5 of 6</text><text x="937" y="331" font-size="16" fill="#5E5850">added</text></g></g>
  <g data-key="step5" data-only="1"><text x="40" y="75" font-size="22" font-weight="700" fill="#111">One context, several sources</text><foreignObject x="40" y="84.38" width="322" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:17px;color:#5E5850;font-weight:400"><span>Inputs <span data-tex="v_i"></span>: representations of words.</span></div></foreignObject><text x="40" y="136" font-size="17" fill="#5E5850">In an RNN with attention these can be hidden states.</text><path class="contribution " data-source="0" d="M85 412 C85 320 640 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="1" d="M250 412 C250 313 678 290 885 290" fill="none" stroke="#111" stroke-width="2.8" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="2" d="M415 412 C415 306 716 290 885 290" fill="none" stroke="#111" stroke-width="3.0999999999999996" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="3" d="M580 412 C580 299 754 290 885 290" fill="none" stroke="#111" stroke-width="1.9000000000000001" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution " data-source="4" d="M745 412 C745 292 792 290 885 290" fill="none" stroke="#111" stroke-width="2.2" pathLength="1" marker-end="url(#blackArrow)"/><path class="contribution active-link" data-source="5" d="M910 412 C910 395 910 374 910 356" fill="none" stroke="#C29E08" stroke-width="1.6" pathLength="1" marker-end="url(#rnnAttnSvg-redArrow)"/><g class="source " data-index="0" opacity="1"><rect x="70" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M70 447.5h30 M70 475h30 M70 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="109" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{1}"></div></foreignObject><text x="110" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="85" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">I</text><text x="85" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="1" opacity="1"><rect x="235" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M235 447.5h30 M235 475h30 M235 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="274" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{2}"></div></foreignObject><text x="275" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">25%</text><text x="250" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">saw</text><text x="250" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="2" opacity="1"><rect x="400" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M400 447.5h30 M400 475h30 M400 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="439" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{3}"></div></foreignObject><text x="440" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">30%</text><text x="415" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">cats</text><text x="415" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="3" opacity="1"><rect x="565" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M565 447.5h30 M565 475h30 M565 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="604" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{4}"></div></foreignObject><text x="605" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">10%</text><text x="580" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">on</text><text x="580" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source " data-index="4" opacity="1"><rect x="730" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M730 447.5h30 M730 475h30 M730 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="769" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{5}"></div></foreignObject><text x="770" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">15%</text><text x="745" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#111">mats</text><text x="745" y="585" font-size="17" text-anchor="middle" fill="#5E5850">​</text></g><g class="source current-source" data-index="5" opacity="1"><rect x="895" y="420" width="30" height="110" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><path d="M895 447.5h30 M895 475h30 M895 502.5h30" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="934" y="454.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#5E5850;font-weight:400" data-tex="v_{6}"></div></foreignObject><text x="935" y="408" text-anchor="start" class="weight" font-size="19" fill="#8C7106">5%</text><text x="910" y="560" font-size="23" font-weight="700" text-anchor="middle" fill="#8C7106">&lt;eos&gt;</text></g><g class="context-flash"><rect x="895" y="230" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 257.5h30 M895 285h30 M895 312.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="247.8" width="153" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:700"><span>Context <span data-tex="c"></span></span></div></foreignObject><text x="937" y="307" font-size="16" fill="#5E5850">All 6 contributions</text><text x="937" y="331" font-size="16" fill="#5E5850">added</text></g><g class="final-output" id="finalOutput"><line x1="910" y1="222" x2="910" y2="163" stroke="#111" stroke-width="2" marker-end="url(#blackArrow)"/><rect x="895" y="40" width="30" height="110" rx="3" fill="#F0FAF0" stroke="#73B222" stroke-width="1.5"/><path d="M895 67.5h30 M895 95h30 M895 122.5h30" stroke="#73B222" stroke-opacity="0.45" stroke-width="1.5"/><foreignObject x="937" y="71.8" width="52" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:20px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject></g></g>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">Step 1 · contribution of “I”</div>
      <h4>Step 1. Add the contribution of “I”</h4>
      <p>We start with the vector of “I”: multiply <span class="math-inline" data-tex="v_{1}"></span> by the weight 0.15 and put the result into the sum. This is the first contribution to the future context. The other inputs are already available, but their contributions have not been added yet.</p>
      <div class="math-display" data-tex="c^{(1)} = 0.15 \cdot v_{1}"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">Step 2 · contribution of “saw”</div>
      <h4>Step 2. Add the contribution of “saw”</h4>
      <p>The vector of “saw” is multiplied by 0.25. Its contribution is added to the contribution of “I” we already have. Both vectors take part in one common sum.</p>
      <div class="math-display" data-tex="c^{(2)} = 0.15 \cdot v_{1} + 0.25 \cdot v_{2}"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">Step 3 · contribution of “cats”</div>
      <h4>Step 3. Add the contribution of “cats”</h4>
      <p>We add <span class="math-inline" data-tex="0.30 \cdot v_{3}"></span>, the contribution of “cats”. It has the largest weight in this teaching example. Each weight multiplies all components of its vector.</p>
      <div class="math-display" data-tex="c^{(3)} = 0.15 \cdot v_{1} + 0.25 \cdot v_{2} + 0.30 \cdot v_{3}"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">Step 4 · contribution of “on”</div>
      <h4>Step 4. Add the contribution of “on”</h4>
      <p>Now we add <span class="math-inline" data-tex="0.10 \cdot v_{4}"></span> for the word “on”. This gives a partial weighted sum of four vectors. At each step we add the matching components.</p>
      <div class="math-display" data-tex="c^{(4)} = 0.15 \cdot v_{1} + 0.25 \cdot v_{2} + 0.30 \cdot v_{3} + 0.10 \cdot v_{4}"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">Step 5 · contribution of “mats”</div>
      <h4>Step 5. Add the contribution of “mats”</h4>
      <p>We add <span class="math-inline" data-tex="0.15 \cdot v_{5}"></span> for the word “mats”. The contributions of the earlier words stay in the sum. The dimension of the context equals the dimension of each input <span class="math-inline" data-tex="v_i"></span>.</p>
      <div class="math-display" data-tex="c^{(5)} = 0.15 \cdot v_{1} + 0.25 \cdot v_{2} + 0.30 \cdot v_{3} + 0.10 \cdot v_{4} + 0.15 \cdot v_{5}"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">Step 6 · the context is ready</div>
      <h4>Step 6. The context is ready</h4>
      <p>We add the last contribution: <span class="math-inline" data-tex="0.05 \cdot v_{6}"></span> for &lt;eos&gt;. We have the context <span class="math-inline" data-tex="c"></span>, the weighted sum of all six vectors. It is used to compute the output. The contributions are shown one at a time for clarity; the summation can be done in parallel.</p>
      <div class="math-display" data-tex="c = 0.15 \cdot v_{1} + 0.25 \cdot v_{2} + 0.30 \cdot v_{3} + 0.10 \cdot v_{4} + 0.15 \cdot v_{5} + 0.05 \cdot v_{6}"></div>
    </div>
  </div>
</div>

<p class="stage-hint">The thickness of an arrow matches the weight. The contributions are shown one by one, but in the model the sum is computed in a single operation.</p><p>
  The diagram shows the vectors schematically. Let’s plug in numbers: for <span class="math-inline" data-tex="v_i"></span> we take teaching vectors of length 4 (the same numbers will later serve as values) and the weights from the interactive.
</p><table class="shape-table">
<tr><th>Position</th><th>Word</th><th><span class="math-inline" data-tex="v_i"></span></th><th><span class="math-inline" data-tex="a_i"></span></th><th><span class="math-inline" data-tex="a_i\, v_i"></span></th></tr>
<tr><td>1</td><td>I</td><td>(1, 0, 0, 1)</td><td>0.15</td><td>(0.15; 0; 0; 0.15)</td></tr>
<tr><td>2</td><td>saw</td><td>(0, 2, 0, 0)</td><td>0.25</td><td>(0; 0.50; 0; 0)</td></tr>
<tr><td>3</td><td>cats</td><td>(0, 0, 2, 1)</td><td>0.30</td><td>(0; 0; 0.60; 0.30)</td></tr>
<tr><td>4</td><td>on</td><td>(1, 0, 1, 0)</td><td>0.10</td><td>(0.10; 0; 0.10; 0)</td></tr>
<tr><td>5</td><td>mats</td><td>(0, 1, 1, 2)</td><td>0.15</td><td>(0; 0.15; 0.15; 0.30)</td></tr>
<tr><td>6</td><td>&lt;eos&gt;</td><td>(0, 0, 0, 1)</td><td>0.05</td><td>(0; 0; 0; 0.05)</td></tr>
</table><div class="callout-yellow">
<strong>A note on the interactive:</strong> the weights here are set in advance for one fixed query. The diagram only shows how the sum is assembled. How the model computes the weights itself is covered next, on the way to self-attention.
</div><div class="callout">
<strong>Key point of this part:</strong> attention replaces “the last state” with a weighted sum of all states: <span class="math-inline" data-tex="c = \sum_i a_i v_i"></span>. The weights are non-negative and add up to 1, and the dimension of the context equals the dimension of the inputs.
</div><hr/><h2 id="part-4">Part 4. Where attention weights come from</h2><p>
  It remains to see who sets the weights. They are computed from the vectors themselves. There is a <strong>query</strong>: the vector of whoever needs the context (in a translator it is the current state of the decoder). The query is compared with each <span class="math-inline" data-tex="v_i"></span> by a score function, and softmax turns the scores into a distribution:
</p><div class="math-display" data-tex="a_i = \operatorname{softmax}_i\bigl(\operatorname{score}(q,\, v_i)\bigr) = \frac{\exp\bigl(\operatorname{score}(q, v_i)\bigr)}{\sum_{j}\exp\bigl(\operatorname{score}(q, v_j)\bigr)}"></div><p>
  Softmax gives exactly the properties we asked of the weights: the exponential makes them positive, and dividing by the sum normalizes them to one.
</p><table class="shape-table">
<tr><th></th><th>RNN, one output</th><th>RNN + attention</th><th>Self-attention</th></tr>
<tr><td>What the output sees</td><td>only <span class="math-inline" data-tex="h_6"></span></td><td>all <span class="math-inline" data-tex="h_1, \dots, h_6"></span></td><td>all positions</td></tr>
<tr><td>Path from the first word to the output</td><td>5 recomputations of f</td><td>1 weighted sum</td><td>1 weighted sum</td></tr>
<tr><td>Who provides the query</td><td>—</td><td>the decoder</td><td>each word itself</td></tr>
<tr><td>Recurrence needed</td><td>yes</td><td>yes, for <span class="math-inline" data-tex="h_i"></span></td><td>no</td></tr>
</table><p>
  The last column shows the next step. If we remove recurrence completely and let <em>every</em> word of the sentence be a query to the others, we get <strong>self-attention</strong>: each position has its own context, and all of them can be computed in parallel.
</p><div class="callout">
<strong>Key point of this part:</strong> attention weights are not stored as parameters, they are computed: softmax of the similarity scores between the query and each vector.
</div><hr/><h2 id="part-5">Part 5. Self-attention: every word gets its own output</h2><p>
  In an RNN with attention there was one query: the state of the decoder. In <strong>self-attention</strong> each position of the sequence itself becomes the query in turn. Position <code>i</code> gets its own context, and it is called the <strong>output vector</strong> <span class="math-inline" data-tex="o_i"></span>:
</p><div class="math-display" data-tex="o_i = \sum_{j=1}^{6} a_{ij}\, v_j, \qquad i = 1, \dots, 6"></div><p>
  Six inputs give six outputs. Each <span class="math-inline" data-tex="o_i"></span> belongs to its own word but is built from information about the whole sentence: it is a new, “contextual” representation of the word.
</p>

<div class="stage" id="stageSaOutputs" tabindex="0">
  <div class="stage-figure">
<svg id="saOutputsSvg" viewBox="0 0 1080 500" role="img" aria-label="Six input vectors at the top. Below them are the words and dashed links to the selected position. Further down an arrow leads to its new output vector. At the next step another word is selected.">
  <defs><marker id="arrow" markerWidth="6" markerHeight="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"/></marker></defs>
  <g data-key="step0" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">I</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">saw</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">cats</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">on</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">mats</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="90" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="90" y2="274"/></g><g><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="90" y="307" font-size="24">I</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">saw</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">cats</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">on</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">mats</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(90 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(90 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{1}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step1" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">I</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">saw</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">cats</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">on</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">mats</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="270" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="270" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">I</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="270" y="307" font-size="24">saw</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">cats</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">on</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">mats</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(270 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(270 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{2}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step2" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">I</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">saw</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">cats</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">on</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">mats</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="450" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="450" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">I</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">saw</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="450" y="307" font-size="24">cats</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">on</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">mats</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(450 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(450 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{3}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step3" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">I</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">saw</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">cats</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">on</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">mats</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="630" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="630" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">I</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">saw</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">cats</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="630" y="307" font-size="24">on</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">mats</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(630 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(630 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{4}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step4" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">I</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">saw</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">cats</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">on</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">mats</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="810" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="810" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">I</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">saw</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">cats</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">on</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="810" y="307" font-size="24">mats</text><text text-anchor="middle" fill="#111" font-weight="400" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(810 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(810 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{5}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
  <g data-key="step5" data-only="1"><g><g transform="translate(90 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(270 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(450 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(630 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(810 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g><g transform="translate(990 10)"><rect x="-12" y="0" width="24" height="90" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"/><line x1="-12" x2="12" y1="22.5" y2="22.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="45" y2="45" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="67.5" y2="67.5" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"/></g></g><g><text text-anchor="middle" fill="#111" x="90" y="154" font-size="24">I</text><text text-anchor="middle" fill="#111" x="270" y="154" font-size="24">saw</text><text text-anchor="middle" fill="#111" x="450" y="154" font-size="24">cats</text><text text-anchor="middle" fill="#111" x="630" y="154" font-size="24">on</text><text text-anchor="middle" fill="#111" x="810" y="154" font-size="24">mats</text><text text-anchor="middle" fill="#111" x="990" y="154" font-size="24">&lt;eos&gt;</text></g><g><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="90" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="270" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="450" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="630" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="810" y1="175" x2="990" y2="274"/><line stroke="#5E5850" stroke-width="1.7" stroke-dasharray="5 4" x1="990" y1="175" x2="990" y2="274"/></g><g><text text-anchor="middle" fill="#111" font-weight="400" x="90" y="307" font-size="24">I</text><text text-anchor="middle" fill="#111" font-weight="400" x="270" y="307" font-size="24">saw</text><text text-anchor="middle" fill="#111" font-weight="400" x="450" y="307" font-size="24">cats</text><text text-anchor="middle" fill="#111" font-weight="400" x="630" y="307" font-size="24">on</text><text text-anchor="middle" fill="#111" font-weight="400" x="810" y="307" font-size="24">mats</text><text text-anchor="middle" fill="#D83BB9" font-weight="700" x="990" y="307" font-size="24">&lt;eos&gt;</text></g><g transform="translate(990 0)"><rect x="-20" y="4" width="40" height="102" rx="6" fill="none" stroke="#D83BB9" stroke-width="1.5"/><circle r="3.5" cy="274" fill="#D83BB9"/></g><g transform="translate(990 0)" opacity="1"><line x1="0" y1="323" x2="0" y2="356" stroke="#111" stroke-width="1.6" marker-end="url(#arrow)"/><foreignObject x="-29.5" y="355.52" width="59" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#A30908;font-weight:700" data-tex="o_{6}"></div></foreignObject><g transform="translate(0 400)"><rect x="-12" y="0" width="24" height="80" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"/><line x1="-12" x2="12" y1="20" y2="20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="40" y2="40" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/><line x1="-12" x2="12" y1="60" y2="60" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"/></g></g></g>
</svg>
  </div>

  <div class="word-row" role="group" aria-label="Choose the word whose output is being built">
    <button type="button" data-goto="0" aria-pressed="true">I</button>
    <button type="button" data-goto="1" aria-pressed="false">saw</button>
    <button type="button" data-goto="2" aria-pressed="false">cats</button>
    <button type="button" data-goto="3" aria-pressed="false">on</button>
    <button type="button" data-goto="4" aria-pressed="false">mats</button>
    <button type="button" data-goto="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">Step 1 · output for “I”</div>
      <h4>Step 1. “I” → <span class="math-inline" data-tex="o_{1}"></span></h4>
      <p>We select “I”. The query of this position is matched against the keys of all six inputs. The resulting weights define the sum of the values, that is, the output vector <span class="math-inline" data-tex="o_{1}"></span>: a new representation of “I” that takes the context into account.</p>
      <div class="math-display" data-tex="o_{1} = \sum_j a_{1j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">Step 2 · output for “saw”</div>
      <h4>Step 2. “saw” → <span class="math-inline" data-tex="o_{2}"></span></h4>
      <p>Now “saw” is selected. The input vectors are the same, but the query is different. Attention gets its own weights for this position and forms its output vector <span class="math-inline" data-tex="o_{2}"></span>.</p>
      <div class="math-display" data-tex="o_{2} = \sum_j a_{2j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">Step 3 · output for “cats”</div>
      <h4>Step 3. “cats” → <span class="math-inline" data-tex="o_{3}"></span></h4>
      <p>For “cats” we repeat the same computation: we look at all input positions, including the word itself. The result <span class="math-inline" data-tex="o_{3}"></span> belongs to “cats”, although it uses information from the whole sequence.</p>
      <div class="math-display" data-tex="o_{3} = \sum_j a_{3j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">Step 4 · output for “on”</div>
      <h4>Step 4. “on” → <span class="math-inline" data-tex="o_{4}"></span></h4>
      <p>The word “on” also gets its own output <span class="math-inline" data-tex="o_{4}"></span>. The dashed lines show the available links. The lines look the same, but this does not mean the weights are equal: they are computed for the current query.</p>
      <div class="math-display" data-tex="o_{4} = \sum_j a_{4j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">Step 5 · output for “mats”</div>
      <h4>Step 5. “mats” → <span class="math-inline" data-tex="o_{5}"></span></h4>
      <p>We select “mats” and get <span class="math-inline" data-tex="o_{5}"></span>. Each output belongs to its own position. Self-attention turns a sequence of input representations into a sequence of representations with context.</p>
      <div class="math-display" data-tex="o_{5} = \sum_j a_{5j}\, v_j"></div>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">Step 6 · output for “&lt;eos&gt;”</div>
      <h4>Step 6. “&lt;eos&gt;” → <span class="math-inline" data-tex="o_{6}"></span></h4>
      <p>For &lt;eos&gt; we compute <span class="math-inline" data-tex="o_{6}"></span>. In total, six input positions have six output vectors: <span class="math-inline" data-tex="o_1, \dots, o_6"></span>. We showed them one at a time for clarity; in the model these outputs can be computed in parallel. They are feature vectors, not predicted next words.</p>
      <div class="math-display" data-tex="o_{6} = \sum_j a_{6j}\, v_j"></div>
    </div>
  </div>
</div>

<p class="stage-hint">Click a word in the bottom row or press “Next”: the input vectors stay in place, only the position whose output is being built moves.</p><p>
  The links in this diagram are all drawn the same way. In reality each query position has its own set of weights: some words matter more, others less. The next diagram shows the weights as line thickness.
</p>

<div class="stage" id="stageSaLinks" tabindex="0">
  <div class="stage-figure">
<svg id="saLinksSvg" viewBox="0 0 1080 320" role="img" aria-label="Two rows contain the same sequence. Six lines connect the selected position in the bottom row with the words in the top row. Line thickness and percentages show the attention weights.">
  <g data-key="step0" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="4.6" stroke-opacity="0.623"/><line stroke-linecap="butt" x1="270" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="11.35" stroke-opacity="1.0"/><line stroke-linecap="butt" x1="450" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="5.35" stroke-opacity="0.665"/><line stroke-linecap="butt" x1="630" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="2.35" stroke-opacity="0.498"/><line stroke-linecap="butt" x1="810" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="990" y1="102" x2="90" y2="310" stroke="#C29E08" stroke-width="1.85" stroke-opacity="0.47"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">I</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">16%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="700">saw</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">43%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">cats</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">19%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">on</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">7%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">mats</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">5%</text></g><circle fill="#D83BB9" r="4" cx="90" cy="310"/></g>
  <g data-key="step1" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="6.6" stroke-opacity="0.735"/><line stroke-linecap="butt" x1="270" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="450" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="9.6" stroke-opacity="0.902"/><line stroke-linecap="butt" x1="630" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="2.85" stroke-opacity="0.526"/><line stroke-linecap="butt" x1="810" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="4.6" stroke-opacity="0.623"/><line stroke-linecap="butt" x1="990" y1="102" x2="270" y2="310" stroke="#C29E08" stroke-width="1.85" stroke-opacity="0.47"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">I</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">24%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="500">saw</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="700">cats</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">36%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">on</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">9%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">mats</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">16%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">5%</text></g><circle fill="#D83BB9" r="4" cx="270" cy="310"/></g>
  <g data-key="step2" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="4.85" stroke-opacity="0.638"/><line stroke-linecap="butt" x1="270" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="9.35" stroke-opacity="0.888"/><line stroke-linecap="butt" x1="450" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="4.1000000000000005" stroke-opacity="0.595"/><line stroke-linecap="butt" x1="630" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="3.35" stroke-opacity="0.553"/><line stroke-linecap="butt" x1="810" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="4.85" stroke-opacity="0.638"/><line stroke-linecap="butt" x1="990" y1="102" x2="450" y2="310" stroke="#C29E08" stroke-width="2.1" stroke-opacity="0.483"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">I</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">17%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="700">saw</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">35%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">cats</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">14%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">on</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">11%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">mats</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">17%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">6%</text></g><circle fill="#D83BB9" r="4" cx="450" cy="310"/></g>
  <g data-key="step3" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="2.35" stroke-opacity="0.498"/><line stroke-linecap="butt" x1="270" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="3.6" stroke-opacity="0.568"/><line stroke-linecap="butt" x1="450" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="7.6000000000000005" stroke-opacity="0.791"/><line stroke-linecap="butt" x1="630" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="810" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="9.85" stroke-opacity="0.917"/><line stroke-linecap="butt" x1="990" y1="102" x2="630" y2="310" stroke="#C29E08" stroke-width="2.1" stroke-opacity="0.483"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">I</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">7%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="500">saw</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">12%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">cats</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">28%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">on</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="700">mats</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">37%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">6%</text></g><circle fill="#D83BB9" r="4" cx="630" cy="310"/></g>
  <g data-key="step4" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="2.35" stroke-opacity="0.498"/><line stroke-linecap="butt" x1="270" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="4.35" stroke-opacity="0.609"/><line stroke-linecap="butt" x1="450" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="7.849999999999999" stroke-opacity="0.805"/><line stroke-linecap="butt" x1="630" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="9.1" stroke-opacity="0.874"/><line stroke-linecap="butt" x1="810" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/><line stroke-linecap="butt" x1="990" y1="102" x2="810" y2="310" stroke="#C29E08" stroke-width="1.85" stroke-opacity="0.47"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">I</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">7%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="500">saw</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">15%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">cats</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">29%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="700">on</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">34%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">mats</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">10%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">5%</text></g><circle fill="#D83BB9" r="4" cx="810" cy="310"/></g>
  <g data-key="step5" data-only="1"><g><line stroke-linecap="butt" x1="90" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="4.35" stroke-opacity="0.609"/><line stroke-linecap="butt" x1="270" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="6.35" stroke-opacity="0.721"/><line stroke-linecap="butt" x1="450" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="6.1" stroke-opacity="0.707"/><line stroke-linecap="butt" x1="630" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="3.6" stroke-opacity="0.568"/><line stroke-linecap="butt" x1="810" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="5.1" stroke-opacity="0.651"/><line stroke-linecap="butt" x1="990" y1="102" x2="990" y2="310" stroke="#C29E08" stroke-width="3.1" stroke-opacity="0.539"/></g><g><text text-anchor="middle" fill="#111" x="90" y="51" font-size="30" font-weight="500">I</text><text text-anchor="middle" fill="#8C7106" x="90" y="82" font-size="16">15%</text><text text-anchor="middle" fill="#111" x="270" y="51" font-size="30" font-weight="700">saw</text><text text-anchor="middle" fill="#8C7106" x="270" y="82" font-size="16">23%</text><text text-anchor="middle" fill="#111" x="450" y="51" font-size="30" font-weight="500">cats</text><text text-anchor="middle" fill="#8C7106" x="450" y="82" font-size="16">22%</text><text text-anchor="middle" fill="#111" x="630" y="51" font-size="30" font-weight="500">on</text><text text-anchor="middle" fill="#8C7106" x="630" y="82" font-size="16">12%</text><text text-anchor="middle" fill="#111" x="810" y="51" font-size="30" font-weight="500">mats</text><text text-anchor="middle" fill="#8C7106" x="810" y="82" font-size="16">18%</text><text text-anchor="middle" fill="#111" x="990" y="51" font-size="30" font-weight="500">&lt;eos&gt;</text><text text-anchor="middle" fill="#8C7106" x="990" y="82" font-size="16">10%</text></g><circle fill="#D83BB9" r="4" cx="990" cy="310"/></g>
</svg>
  </div>

  <div class="word-row" role="group" aria-label="Choose the word that provides the query">
    <button type="button" data-goto="0" aria-pressed="true">I</button>
    <button type="button" data-goto="1" aria-pressed="false">saw</button>
    <button type="button" data-goto="2" aria-pressed="false">cats</button>
    <button type="button" data-goto="3" aria-pressed="false">on</button>
    <button type="button" data-goto="4" aria-pressed="false">mats</button>
    <button type="button" data-goto="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">Step 1 · query: “I”</div>
      <h4>Step 1. Query: “I”</h4>
      <p>The query is taken from “I”. In this teaching distribution “saw” has the largest weight: 43%. All six words take part in forming the new representation of the position “I”.</p>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">Step 2 · query: “saw”</div>
      <h4>Step 2. Query: “saw”</h4>
      <p>Now the query is taken from “saw”. The set of words is the same, but the weights are different: “cats” makes the largest contribution in this example, 36%. The lines converge on the newly selected position.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">Step 3 · query: “cats”</div>
      <h4>Step 3. Query: “cats”</h4>
      <p>The query of “cats” is compared with the keys of all words, including itself. The largest weight in the example belongs to “saw”: 35%. The vertical line connects the selected word with its own position.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">Step 4 · query: “on”</div>
      <h4>Step 4. Query: “on”</h4>
      <p>We look from the position “on”. The largest weight here belongs to “mats”: 37%. Thinner lines mean smaller weights, not a missing link.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">Step 5 · query: “mats”</div>
      <h4>Step 5. Query: “mats”</h4>
      <p>Now “mats” is selected. In this distribution “on” has the largest weight, 34%, and “cats” is next with 29%. The weights define how the corresponding values are mixed.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">Step 6 · query: “&lt;eos&gt;”</div>
      <h4>Step 6. Query: “&lt;eos&gt;”</h4>
      <p>The last position is &lt;eos&gt;, the end-of-sequence marker. It also has its own query and its own weights. We went through the positions one by one; in self-attention their representations can be computed in parallel.</p>
    </div>
  </div>
</div>

<p class="stage-hint">Click a word in the bottom row or press “Next”: the bottom row shows where the query comes from, the top row shows the words attention looks at. The percentages at each step add up to 100%.</p><div class="callout-blue">
<strong>About these percentages:</strong> in the first two diagrams the weights come from teaching distributions made up for illustration. Starting with Part 7, the weights are computed from concrete numbers q and k, so for “I” the weight on “saw” will be 39%, not 43%. The exact number does not matter here: every word has its own row of weights.
</div><div class="callout">
<strong>Key point of this part:</strong> self-attention turns a sequence of six vectors into a sequence of six vectors of the same length; each output <span class="math-inline" data-tex="o_i"></span> is a mix of the values of the whole sentence with its own weights.
</div><hr/>

<h2 id="part-6">Part 6. Three roles: query, key, value</h2><p>
  If the scores were computed directly from the input vectors <span class="math-inline" data-tex="x_i"></span>, they would be symmetric (<span class="math-inline" data-tex="x_i \cdot x_j = x_j \cdot x_i"></span>), and “what to look for” would coincide with “what to give”. So each input is projected into three different vectors by three trainable matrices:
</p><div class="math-display" data-tex="q_i = x_i W_q, \qquad k_i = x_i W_k, \qquad v_i = x_i W_v"></div><table class="shape-table">
<tr><th>Vector</th><th>Role</th><th>Where it is used</th></tr>
<tr><td><strong>query</strong> <span class="math-inline" data-tex="q_i"></span></td><td>what position <span class="math-inline" data-tex="i"></span> is looking for</td><td>compared with the keys of all positions</td></tr>
<tr><td><strong>key</strong> <span class="math-inline" data-tex="k_j"></span></td><td>what position <span class="math-inline" data-tex="j"></span> is found by</td><td>part of the score <span class="math-inline" data-tex="s_{ij} = q_i \cdot k_j"></span></td></tr>
<tr><td><strong>value</strong> <span class="math-inline" data-tex="v_j"></span></td><td>what position <span class="math-inline" data-tex="j"></span> passes on</td><td>added into <span class="math-inline" data-tex="o_i"></span> with the weight <span class="math-inline" data-tex="a_{ij}"></span></td></tr>
</table><div class="stage" id="stageSaRoles" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaRoles" viewBox="0 0 530 670" role="img" aria-label="Six input vectors at the bottom. The blue query of the selected word is compared with all yellow keys. Softmax gives the weights for the sum of the red values. At the top is the output of the selected position.">
  <defs>
<marker id="mq-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#3576C0"></path></marker>
<marker id="mk-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C29E08"></path></marker>
<marker id="mv-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C30B0A"></path></marker>
<marker id="mz-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C30B0A"></path></marker>
<marker id="ms-sar" markerHeight="5" markerWidth="5" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#C9C2B8"></path></marker>
</defs>
  <g data-key="step0" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">I</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">saw</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">cats</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">on</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">mats</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="65" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="243.32" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="203.36" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="238.88" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="256.64" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="252.2" x2="65" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="259.6" x2="65" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="243.32" height="23.68"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="203.36" height="63.64"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="238.88" height="28.12"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="256.64" height="10.360000000000001"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="259.6" height="7.4"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(65 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(65 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="1"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">I</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">saw</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">cats</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">on</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">mats</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step1" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">I</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">saw</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">cats</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">on</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">mats</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="145" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="231.48000000000002" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="252.2" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="213.72" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="253.68" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="243.32" x2="145" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="259.6" x2="145" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="231.48000000000002" height="35.519999999999996"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="213.72" height="53.28"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="253.68" height="13.32"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="243.32" height="23.68"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="259.6" height="7.4"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(145 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(145 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">I</text></g><g opacity="1"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">saw</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">cats</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">on</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">mats</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step2" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">I</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">saw</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">cats</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">on</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">mats</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="225" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="241.84" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="215.2" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="246.28" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="250.72" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="241.84" x2="225" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="258.12" x2="225" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="241.84" height="25.16"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="215.2" height="51.8"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="246.28" height="20.720000000000002"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="250.72" height="16.28"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="241.84" height="25.16"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="258.12" height="8.879999999999999"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(225 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(225 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">I</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">saw</text></g><g opacity="1"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">cats</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">on</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">mats</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step3" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">I</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">saw</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">cats</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">on</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">mats</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="305" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="256.64" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="249.24" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="225.56" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="252.2" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="212.24" x2="305" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="258.12" x2="305" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="256.64" height="10.360000000000001"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="249.24" height="17.759999999999998"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="225.56" height="41.440000000000005"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="212.24" height="54.76"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="258.12" height="8.879999999999999"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(305 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(305 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">I</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">saw</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">cats</text></g><g opacity="1"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">on</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">mats</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step4" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">I</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">saw</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">cats</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">on</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">mats</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="385" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="256.64" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="244.8" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="224.08" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="216.68" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="252.2" x2="385" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="259.6" x2="385" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="256.64" height="10.360000000000001"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="244.8" height="22.2"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="224.08" height="42.919999999999995"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="216.68" height="50.32"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="259.6" height="7.4"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(385 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(385 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">I</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">saw</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">cats</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">on</text></g><g opacity="1"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">mats</text></g><g opacity="0.25"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
</g>
  <g data-key="step5" data-only="1">
<rect fill="#F4F3EF" height="350" stroke="#C9C2B8" stroke-dasharray="5 4" width="496" x="17" y="128"></rect>
<text fill="#5E5850" font-size="20" text-anchor="end" x="501" y="119">self-attention</text>
<g><rect x="33" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="65" y1="590" x2="65" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="55" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M55,522h20 M55,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="65" y1="502" x2="47" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="65" y1="502" x2="83" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="38.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M38.5,430h17 M38.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="74.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M74.5,430h17 M74.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="26.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="62.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="47" y1="409" x2="47" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="47" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="47" y1="331" x2="47" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M83 410 C97 350 97 309 83 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="65" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">I</text><text x="65" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="113" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="145" y1="590" x2="145" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="135" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M135,522h20 M135,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="145" y1="502" x2="127" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="145" y1="502" x2="163" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="118.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M118.5,430h17 M118.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="154.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M154.5,430h17 M154.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="106.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="142.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="127" y1="409" x2="127" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="127" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="127" y1="331" x2="127" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M163 410 C177 350 177 309 163 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="145" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">saw</text><text x="145" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="193" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="225" y1="590" x2="225" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="215" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M215,522h20 M215,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="225" y1="502" x2="207" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="225" y1="502" x2="243" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="198.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M198.5,430h17 M198.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="234.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M234.5,430h17 M234.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="186.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="222.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="207" y1="409" x2="207" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="207" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="207" y1="331" x2="207" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M243 410 C257 350 257 309 243 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="225" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">cats</text><text x="225" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="273" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="305" y1="590" x2="305" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="295" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M295,522h20 M295,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="305" y1="502" x2="287" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="305" y1="502" x2="323" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="278.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M278.5,430h17 M278.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="314.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M314.5,430h17 M314.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="266.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="302.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="287" y1="409" x2="287" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="287" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="287" y1="331" x2="287" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M323 410 C337 350 337 309 323 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="305" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">on</text><text x="305" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="353" y="491" width="64" height="140" rx="9" fill="none" opacity="0"></rect><line x1="385" y1="590" x2="385" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="375" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M375,522h20 M375,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="385" y1="502" x2="367" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="385" y1="502" x2="403" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="358.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M358.5,430h17 M358.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="394.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M394.5,430h17 M394.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="346.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="382.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="367" y1="409" x2="367" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="367" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="367" y1="331" x2="367" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M403 410 C417 350 417 309 403 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="385" y="614" font-size="22" text-anchor="middle" fill="#111" font-weight="600">mats</text><text x="385" y="643" font-size="20" text-anchor="middle" fill="#5E5850">​</text><rect x="433" y="491" width="64" height="140" rx="9" fill="none" opacity="1"></rect><line x1="465" y1="590" x2="465" y2="560" stroke="#C9C2B8" stroke-width="1.6" marker-end="url(#ms-sar)"></line><g><rect x="455" y="504" width="20" height="54" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M455,522h20 M455,540h20" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="465" y1="502" x2="447" y2="470" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><line x1="465" y1="502" x2="483" y2="470" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></line><g><rect x="438.5" y="412" width="17" height="54" rx="3" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.5"></rect><path d="M438.5,430h17 M438.5,448h17" stroke="#C29E08" stroke-opacity="0.45" stroke-width="1.5"></path></g><g><rect x="474.5" y="412" width="17" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M474.5,430h17 M474.5,448h17" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="426.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8C7106;font-weight:400" data-tex="k"></div></foreignObject><foreignObject x="462.5" y="467.1" width="41" height="33" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908;font-weight:400" data-tex="v"></div></foreignObject><line x1="447" y1="409" x2="447" y2="346" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><circle cx="447" cy="338" r="7" fill="#FFF8D9" stroke="#C29E08" stroke-width="1.4"></circle><line x1="447" y1="331" x2="447" y2="319" stroke="#C29E08" stroke-width="1.6" marker-end="url(#mk-sar)"></line><path d="M483 410 C497 350 497 309 483 270" fill="none" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mv-sar)"></path><text x="465" y="614" font-size="22" text-anchor="middle" fill="#2A5E9B" font-weight="600">&lt;eos&gt;</text><text x="465" y="643" font-size="20" text-anchor="middle" fill="#5E5850"></text></g><g><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="47" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="127" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="207" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="287" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="367" y2="345"></line><line stroke="#3576C0" stroke-width="1.5" marker-end="url(#mq-sar)" x1="465" y1="367" x2="447" y2="345"></line></g><g><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="47" y1="244.8" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="127" y1="232.96" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="207" y1="234.44" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="287" y1="249.24" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="367" y1="240.36" x2="465" y2="202"></line><line stroke="#C9C2B8" stroke-width="1.6" stroke-dasharray="2 3" marker-end="url(#ms-sar)" x1="447" y1="252.2" x2="465" y2="202"></line></g><g><rect x="40" width="14" fill="#FFF8D9" stroke="#C29E08" y="244.8" height="22.2"></rect><rect x="120" width="14" fill="#FFF8D9" stroke="#C29E08" y="232.96" height="34.04"></rect><rect x="200" width="14" fill="#FFF8D9" stroke="#C29E08" y="234.44" height="32.56"></rect><rect x="280" width="14" fill="#FFF8D9" stroke="#C29E08" y="249.24" height="17.759999999999998"></rect><rect x="360" width="14" fill="#FFF8D9" stroke="#C29E08" y="240.36" height="26.64"></rect><rect x="440" width="14" fill="#FFF8D9" stroke="#C29E08" y="252.2" height="14.8"></rect></g>
<rect fill="#F4F3EF" height="32" stroke="#C9C2B8" stroke-dasharray="5 4" width="470" x="30" y="284"></rect>
<text fill="#111111" font-size="21" text-anchor="middle" x="265" y="307">softmax</text>
<g transform="translate(465 0)"><line x1="0" y1="502" x2="0" y2="407" stroke="#3576C0" stroke-width="1.6" marker-end="url(#mq-sar)"></line><g><rect x="-8" y="369" width="16" height="36" rx="3" fill="#EAF2FA" stroke="#3576C0" stroke-width="1.5"></rect><path d="M-8,381h16 M-8,393h16" stroke="#3576C0" stroke-opacity="0.45" stroke-width="1.5"></path></g><foreignObject x="10" y="364.52" width="47" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:18px;color:#2A5E9B;font-weight:700" data-tex="q"></div></foreignObject></g><g transform="translate(465 0)"><g><rect x="-10" y="145" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M-10,163h20 M-10,181h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><line x1="0" y1="142" x2="0" y2="102" stroke="#C30B0A" stroke-width="1.6" marker-end="url(#mz-sar)"></line></g><g><g opacity="0.25"><g><rect x="55" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M55,62h20 M55,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="65" y="28" font-size="21" text-anchor="middle" fill="#111">I</text></g><g opacity="0.25"><g><rect x="135" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M135,62h20 M135,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="145" y="28" font-size="21" text-anchor="middle" fill="#111">saw</text></g><g opacity="0.25"><g><rect x="215" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M215,62h20 M215,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="225" y="28" font-size="21" text-anchor="middle" fill="#111">cats</text></g><g opacity="0.25"><g><rect x="295" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M295,62h20 M295,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="305" y="28" font-size="21" text-anchor="middle" fill="#111">on</text></g><g opacity="0.25"><g><rect x="375" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M375,62h20 M375,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="385" y="28" font-size="21" text-anchor="middle" fill="#111">mats</text></g><g opacity="1"><g><rect x="455" y="44" width="20" height="54" rx="3" fill="#FDECEC" stroke="#C30B0A" stroke-width="1.5"></rect><path d="M455,62h20 M455,80h20" stroke="#C30B0A" stroke-opacity="0.45" stroke-width="1.5"></path></g><text x="465" y="28" font-size="21" text-anchor="middle" fill="#111">&lt;eos&gt;</text></g></g>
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
    <div class="step-panel" data-on="step0" data-focus="step0">
      <div class="step-kicker">Step 1 · query “I”</div>
      <h4>Query: “I”</h4>
      <p>The vector of the word “I” gives the query <span class="math-inline" data-tex="q_1"></span>. It is compared with the keys of all six positions. After softmax their values are added up with the resulting weights, and this gives a new representation of the word “I”.</p>
    </div>
    <div class="step-panel" data-on="step1" data-focus="step1">
      <div class="step-kicker">Step 2 · query “saw”</div>
      <h4>Query: “saw”</h4>
      <p>Now the query comes from the word “saw”. The keys and values stay the same, but a different query gives different weights. The weighted sum becomes the output vector for “saw”.</p>
    </div>
    <div class="step-panel" data-on="step2" data-focus="step2">
      <div class="step-kicker">Step 3 · query “cats”</div>
      <h4>Query: “cats”</h4>
      <p>The query of “cats” collects information from the whole sequence. “cats” also has its own key and value: a word can take itself into account.</p>
    </div>
    <div class="step-panel" data-on="step3" data-focus="step3">
      <div class="step-kicker">Step 4 · query “on”</div>
      <h4>Query: “on”</h4>
      <p>Now attention looks from the position “on”. The query is compared with the same six keys, and the new set of weights defines how much each value contributes to the representation of “on”.</p>
    </div>
    <div class="step-panel" data-on="step4" data-focus="step4">
      <div class="step-kicker">Step 5 · query “mats”</div>
      <h4>Query: “mats”</h4>
      <p>The word “mats” becomes the source of the query. The weights and their weighted sum change once more. The output belongs to the current position, although it uses information from all the words.</p>
    </div>
    <div class="step-panel" data-on="step5" data-focus="step5">
      <div class="step-kicker">Step 6 · query “&lt;eos&gt;”</div>
      <h4>Query: “&lt;eos&gt;”</h4>
      <p>The last position is &lt;eos&gt;, the end-of-sequence marker. The same computation is done for it. Here we showed six positions one at a time; in a transformer they can be computed in parallel.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p><p>Where these vectors come from and why all words share the same matrices is shown in the next diagram.</p><div class="stage" id="stageSaProj" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaProj" viewBox="0 0 1080 660" role="img" aria-label="Projections q, k, v. At the top right are the six input vectors of the tokens. On the left are three weight matrices W_q, W_k, W_v. In the dashed frame each token has three vectors q, k, v.">
  <style>
    svg { --ink:#111; --muted:#5E5850; --card:#FFFFFF; --blue:#3576C0; font-family: Helvetica, Arial, sans-serif; }
    .ink { fill: var(--ink); }
    .muted { fill: var(--muted); }
    .box { stroke: #111; stroke-width: 1.5; }
    .word-t { cursor: pointer; }
  </style>
  <defs>
    <marker id="sap-arr" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="context-stroke"></path></marker>
    <marker id="sap-arrI" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"></path></marker>
  </defs>
  <g data-sap="top"></g>
  <g data-sap="frame"></g>
  <g data-sap="weights"></g>
  <g data-sap="roles"></g>
  <g data-sap="vecs"></g>
  <g data-sap="conn"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Choose a token">
    <button type="button" data-token="0" aria-pressed="true" aria-label="Token “I”">I</button>
    <button type="button" data-token="1" aria-pressed="false" aria-label="Token “saw”">saw</button>
    <button type="button" data-token="2" aria-pressed="false" aria-label="Token “cats”">cats</button>
    <button type="button" data-token="3" aria-pressed="false" aria-label="Token “on”">on</button>
    <button type="button" data-token="4" aria-pressed="false" aria-label="Token “mats”">mats</button>
    <button type="button" data-token="5" aria-pressed="false" aria-label="Token “&lt;eos&gt;”">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaProj');
  if (!stage) return;
  var svg = stage.querySelector('.stage-figure svg');
  if (!svg) return;
  var NS = 'http://www.w3.org/2000/svg';
  var G = function (name) { return svg.querySelector('[data-sap="' + name + '"]'); };

  var W = ['I', 'saw', 'cats', 'on', 'mats', '<eos>'], M = W.length, N = 7;
  var X0 = 280, CW = (1080 - X0) / M, VH = 64, XT = 104, XH = 100;
  var CX = function (i) { return X0 + (i + 0.5) * CW; };
  var ROWS = [
    { k: 'q', n: 'Q', fill: '#3576C0', ink: '#3576C0', dark: '#2A5E9B', y: 258, role: '$q$: what a token looks for' },
    { k: 'k', n: 'K', fill: '#C29E08', ink: '#C29E08', dark: '#8C7106', y: 376, role: '$k$: what it is found by' },
    { k: 'v', n: 'V', fill: '#C30B0A', ink: '#C30B0A', dark: '#A30908', y: 494, role: '$v$: what it passes on' }
  ];
  var esc = function (t) { return t.replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, a, p, txt) {
    a = recolor(tag, a);
    var n = document.createElementNS(NS, tag);
    for (var k in a) n.setAttribute(k, a[k]);
    if (txt != null) n.textContent = txt;
    p.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function vector(p, x, y, w, h, fill) {
    var g = el('g', {}, p);
    el('rect', { x: x - w / 2, y: y, width: w, height: h, fill: fill, 'class': 'box' }, g);
    for (var i = 1; i < 4; i++) {
      el('line', { x1: x - w / 2 + 1, x2: x + w / 2 - 1, y1: y + h * i / 4, y2: y + h * i / 4, stroke: fill, 'stroke-opacity': 0.45, 'stroke-width': 1.4 }, g);
    }
    return g;
  }
  function brace(p, x1, x2, y, up) {
    var m = (x1 + x2) / 2, d = up ? -1 : 1, r = 12;
    el('path', {
      d: 'M' + x1 + ' ' + (y + d * r) + ' Q' + x1 + ' ' + y + ' ' + (x1 + r) + ' ' + y +
         ' L' + (m - 8) + ' ' + y + ' Q' + m + ' ' + y + ' ' + m + ' ' + (y - d * 10) +
         ' Q' + m + ' ' + y + ' ' + (m + 8) + ' ' + y + ' L' + (x2 - r) + ' ' + y +
         ' Q' + x2 + ' ' + y + ' ' + x2 + ' ' + (y + d * r),
      fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.6
    }, p);
  }

  /* верх: подпись, слова, входные векторы */
  var top = G('top');
  el('text', { x: (X0 + 1080) / 2, y: 22, 'text-anchor': 'middle', 'font-size': 16, 'class': 'muted' }, top, 'Input vector of each token');
  brace(top, X0 + 12, 1068, 44, false);
  var xRing = [], words = [];
  W.forEach(function (w, j) {
    var t = el('text', { x: CX(j), y: 84, 'text-anchor': 'middle', 'font-size': 21, 'class': 'word-t' }, top, w);
    t.addEventListener('click', function () { setSel(j); });
    words.push(t);
    vector(top, CX(j), XT, 26, XH, '#3576C0');
    xRing.push(el('rect', { x: CX(j) - 21, y: XT - 7, width: 42, height: XH + 14, rx: 7, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 1.8 }, top));
  });

  /* рамка промежуточных векторов */
  var fr = G('frame');
  el('rect', { x: X0 + 6, y: 222, width: 1080 - X0 - 12, height: 362, fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.6, 'stroke-dasharray': '8 6' }, fr);
  brace(fr, X0 + 12, 1068, 606, true);
  el('text', { x: (X0 + 1080) / 2, y: 644, 'text-anchor': 'middle', 'font-size': 16, 'class': 'muted' }, fr, 'Intermediate vectors: the attention output is computed from them');

  /* матрицы весов */
  var wg = G('weights'), wBox = [];
  el('path', { d: 'M104 258 Q92 258 92 270 L92 398 Q92 408 82 408 Q92 408 92 418 L92 546 Q92 558 104 558', fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.6 }, wg);
  el('text', { x: 42, y: 402, 'text-anchor': 'middle', 'font-size': 16, 'class': 'ink' }, wg, 'Trainable');
  el('text', { x: 42, y: 422, 'text-anchor': 'middle', 'font-size': 16, 'class': 'ink' }, wg, 'weights');
  ROWS.forEach(function (r) {
    wBox.push(el('rect', { x: 112, y: r.y, width: 148, height: VH, fill: r.fill, 'class': 'box' }, wg));
    texLabel(wg, 186, r.y + 30, '$W_' + r.k + '$', { size: 24, w: 140 });
    texLabel(wg, 186, r.y + 54, '$d \\times d_k$', { size: 13, color: '#5E5850', w: 140 });
  });

  /* роли */
  var rolesG = G('roles');
  ROWS.forEach(function (r) {
    texLabel(rolesG, 112, r.y + VH + 19, r.role, { size: 13.5, weight: 700, color: r.dark, anchor: 'start', w: 168 });
  });

  /* векторы q, k, v */
  var vecsG = G('vecs');
  var vec = ROWS.map(function (r) {
    return W.map(function (w, j) {
      var g = el('g', {}, vecsG);
      sym(g, CX(j), r.y - 10, r.k, w, { size: 17, w: 120 });
      vector(g, CX(j), r.y, 24, VH, r.fill);
      return g;
    });
  });

  /* связи «x × W → вектор» */
  var connG = G('conn');
  var conn = ROWS.map(function (r) {
    var g = el('g', {}, connG), mid = r.y + VH / 2;
    var h = el('line', { x1: 262, y1: mid, y2: mid, stroke: r.ink, 'stroke-width': 2.2 }, g);
    var v = el('line', { y1: XT + XH + 2, y2: mid - 9, stroke: 'var(--ink)', 'stroke-width': 1.8, 'stroke-dasharray': '5 4' }, g);
    var c = el('circle', { cy: mid, r: 9, fill: 'var(--card)', stroke: r.ink, 'stroke-width': 2 }, g);
    var x = el('text', { y: mid + 5, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: r.ink }, g, '×');
    var a = el('line', { y1: mid, y2: mid, stroke: r.ink, 'stroke-width': 2.2, 'marker-end': 'url(#sap-arr)' }, g);
    return {
      g: g,
      place: function (j) {
        var jx = CX(j) - 38;
        h.setAttribute('x2', jx - 9);
        v.setAttribute('x1', jx); v.setAttribute('x2', jx);
        c.setAttribute('cx', jx);
        x.setAttribute('x', jx);
        a.setAttribute('x1', jx + 9); a.setAttribute('x2', CX(j) - 13);
      }
    };
  });

  /* ── плита управления: те же правила, что и у общего степпера ── */
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  buttons.forEach(function (b, j) { b.addEventListener('click', function () { setSel(j); }); });

  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kicker = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var fml = stage.querySelector('.math-display');

  var ticks = [];
  for (var t0 = 0; t0 < N; t0++) ticks.push(progress.appendChild(document.createElement('i')));

  var KICK = ['Step 1 · input x', 'Step 2 · three matrices', 'Step 3 · query', 'Step 4 · key', 'Step 5 · value', 'Step 6 · shared weights', 'Step 7 · why three vectors'];

  function setFormula(tex) {
    if (!fml) return;
    if (!tex) { fml.hidden = true; fml.textContent = ''; fml.setAttribute('data-tex', ''); return; }
    fml.hidden = false;
    fml.setAttribute('data-tex', tex);
    delete fml.dataset.rendered;
    if (window.katex) {
      try {
        window.katex.render(tex, fml, { throwOnError: false, displayMode: true, strict: 'ignore' });
        fml.dataset.rendered = '1';
        return;
      } catch (e) { /* падаем на текст ниже */ }
    }
    fml.textContent = tex;
  }

  var step = 0, sel = 0;
  var sb = function (b, s) { return inl(b + '_{' + wtex(s) + '}'); };
  var Wt = function (n) { return inl('W_' + n.toLowerCase()); };
  var tw = wtex;

  function render() {
    var st = step, w = W[sel], we = esc(w);

    xRing.forEach(function (r, j) { r.style.opacity = (j === sel && st >= 2 && st <= 4) || (st === 0 && j === sel) ? 1 : 0; });
    words.forEach(function (t, j) {
      t.setAttribute('fill', j === sel && st < 5 ? 'var(--blue)' : 'var(--ink)');
      t.setAttribute('font-weight', j === sel && st < 5 ? '700' : '400');
    });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === sel)); });
    G('weights').style.opacity = st >= 1 ? 1 : 0.15;
    wBox.forEach(function (b, i) { b.setAttribute('stroke-width', st === i + 2 ? 3 : 1.5); });
    vec.forEach(function (row, i) {
      row.forEach(function (g, j) {
        var on = st >= 5 || (st >= 2 && i <= st - 2 && j === sel);
        g.style.opacity = on ? 1 : 0.1;
      });
    });
    conn.forEach(function (c, i) { c.place(sel); c.g.style.opacity = st === i + 2 ? 1 : 0; });
    G('frame').style.opacity = st >= 5 ? 1 : 0;
    G('roles').style.opacity = st === 6 ? 1 : 0;

    var title, text, tex;
    if (st === 0) {
      title = 'Input vector of each token';
      text = 'Each token of the sentence has a vector ' + inl('x') + ' of dimension ' + inl('d') + ': the word embedding plus information about the position. These are the same input vectors as in the diagram about outputs. The selected token is “' + we + '”.';
      tex = 'x_{' + tw(w) + '} \\in \\mathbb{R}^{d}';
    } else if (st === 1) {
      title = 'Three weight matrices';
      text = 'On the left are three trainable matrices: ' + Wt('Q') + ', ' + Wt('K') + ' and ' + Wt('V') + '. They are shared by all positions: the same set of weights is applied to every token. These matrices change during training and are then fixed.';
      tex = 'W_q,\\; W_k,\\; W_v \\in \\mathbb{R}^{d \\times d_k}';
    } else if (st <= 4) {
      var r = ROWS[st - 2], nm = { q: 'Query', k: 'Key', v: 'Value' }[r.k];
      title = nm + ': ' + inl(r.k + '_{' + wtex(w) + '} = x_{' + wtex(w) + '}\\, W_' + r.k);
      text = [
        'We multiply the input vector of “' + we + '” by the matrix ' + Wt('Q') + ' and get the query ' + sb('q', w) + ' of dimension ' + inl('d_k') + '. The query describes what information this token is looking for in the others.',
        'The same vector ' + sb('x', w) + ', but a different matrix: ' + Wt('K') + '. This gives the key ' + sb('k', w) + '. A query is compared with the keys of all tokens, so the key is what this token is “found” by.',
        'The third matrix ' + Wt('V') + ' gives the value ' + sb('v', w) + '. The value holds the content that the token passes to others if they look at it.'
      ][st - 2];
      tex = r.k + '_{' + tw(w) + '} = x_{' + tw(w) + '}\\, W_{' + r.k + '}';
    } else if (st === 5) {
      title = 'The same weights for all tokens';
      text = 'The same three matrices are applied to every input vector. Six tokens give 6 × 3 = 18 intermediate vectors. The computations are independent, so the model does them in one matrix multiplication for the whole sequence.';
      tex = 'Q = X W_q, \\quad K = X W_k, \\quad V = X W_v \\quad (\\text{the rows of } X \\text{ are the vectors } x \\text{ of the tokens})';
    } else {
      title = 'Why three vectors are needed';
      text = 'The query and key are used only for the weights: ' + inl('q') + ' of one token is compared with ' + inl('k') + ' of all tokens, the scores are scaled and go through softmax. The values are added up with these weights into the output vector ' + inl('o') + '. These two stages are shown in the neighboring diagrams.';
      tex = 'a_{' + tw(w) + ',j} = \\operatorname{softmax}_{j}\\!\\left( q_{' + tw(w) + '} \\cdot k_{j} / \\sqrt{d_k} \\right), \\quad o_{' + tw(w) + '} = \\sum_{j} a_{' + tw(w) + ',j} \\cdot v_{j}';
    }

    kicker.textContent = KICK[st];
    titleEl.innerHTML = title;
    textEl.innerHTML = text;
    renderInl(titleEl); renderInl(textEl);
    setFormula(tex);

    ticks.forEach(function (tick, i) { tick.classList.toggle('done', i <= st); });
    counter.textContent = (st + 1) + ' of ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Restart ↺' : 'Next →';
    svg.setAttribute('aria-label', 'Projections q, k, v for the token “' + w + '”. At the top right are the six input vectors of the tokens. On the left are three weight matrices W_q, W_k, W_v. In the dashed frame each token has three vectors q, k, v.');
  }

  function move(delta) {
    var target = step + delta;
    if (target < 0) return;
    if (target >= N) target = 0;
    step = target;
    render();
  }
  function setSel(j) { sel = j; render(); }

  prevBtn.addEventListener('click', function () { move(-1); });
  nextBtn.addEventListener('click', function () { move(1); });
  stage.addEventListener('keydown', function (event) {
    if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
    if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
  });
  window.addEventListener('load', function () { if (window.katex && fml && fml.dataset.rendered !== '1') setFormula(fml.getAttribute('data-tex')); });

  render();
})();
</script>

<p class="stage-hint">Click a word to see its q, k, and v; use the buttons or the ← → keys to change steps.</p><div class="callout-yellow">
<strong>A practical detail:</strong> all positions share the same matrices <span class="math-inline" data-tex="W_q,\ W_k,\ W_v"></span>, so the number of parameters does not depend on the sentence length. The dimension <span class="math-inline" data-tex="d_k"></span> of q and k must be the same, otherwise their dot product is undefined; v can have a different one, <span class="math-inline" data-tex="d_v"></span>.
</div><div class="callout">
<strong>Key point of this part:</strong> q and k are needed only to compute the weights, and v is what these weights mix. The three roles are three trainable projections of one input.
</div><hr/><h2 id="part-7">Part 7. Scores, scaling, and softmax</h2><p>
  The similarity of a query and a key is measured by the <strong>dot product</strong>: multiply the components in pairs and add them up. Then we divide the scores by <span class="math-inline" data-tex="\sqrt{d_k}"></span> and normalize them with softmax over all positions:
</p><div class="math-display" data-tex="s_{ij} = q_i \cdot k_j, \qquad a_{ij} = \frac{\exp\bigl(s_{ij}/\sqrt{d_k}\bigr)}{\sum_{m}\exp\bigl(s_{im}/\sqrt{d_k}\bigr)}"></div><p>
  From here on, all the computation diagrams use the same teaching vectors with <span class="math-inline" data-tex="d_k = 4"></span>. For “I” the query is <span class="math-inline" data-tex="q_1 = (0, 2, 0, 1)"></span>.
</p><div class="stage" id="stageSaScores" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaScores" viewBox="0 0 1080 660" role="img" aria-label="Self-attention: scores and weights for the word “I”. Six key words at the top, the query word below them with dashed links. Under them are the pairs of query and key, their dot products, the scaled scores, and the weights after softmax.">
  <style>
    svg{--ink:#111;--muted:#5E5850;--card:#fff;--faint:#E4E1D7;--blue:#3576C0;--gold:#C29E08;--band:#FFF3F2;font-family:Helvetica,Arial,sans-serif}
    .ink{fill:var(--ink)}
    .muted{fill:var(--muted)}
    .box{stroke:#111;stroke-width:1.6}
    .cell{fill:#111;font-size:13px;text-anchor:middle}
    .qword{cursor:pointer}
    .halo{paint-order:stroke;stroke:var(--card);stroke-width:5px;stroke-linejoin:round}
  </style>
  <defs>
    <marker id="sas-arr" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"></path></marker>
  </defs>
  <g data-g="links"></g>
  <g data-g="weights"></g>
  <g data-g="keyWords"></g>
  <g data-g="queryWords"></g>
  <g data-g="point"></g>
  <g data-g="pairs"></g>
  <g data-g="band"></g>
  <g data-g="rowB"></g>
  <g data-g="rowC"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Choose the query word">
    <button type="button" data-token="0" aria-pressed="true">I</button>
    <button type="button" data-token="1" aria-pressed="false">saw</button>
    <button type="button" data-token="2" aria-pressed="false">cats</button>
    <button type="button" data-token="3" aria-pressed="false">on</button>
    <button type="button" data-token="4" aria-pressed="false">mats</button>
    <button type="button" data-token="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaScores');
  if (!stage) return;
  if (stage.dataset.sasReady === '1') return;
  stage.dataset.sasReady = '1';

  var NS = 'http://www.w3.org/2000/svg';
  var svg = stage.querySelector('.stage-figure svg');
  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kickerEl = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var mathEl = stage.querySelector('.math-display');
  if (!svg || !prevBtn || !nextBtn || !counter || !progress) return;
  var g = function (name) { return svg.querySelector('[data-g="' + name + '"]'); };

  // ---- data (verbatim from the original mini-page) ----
  var W = ['I', 'saw', 'cats', 'on', 'mats', '<eos>'];
  var Q = [[0,2,0,1],[1,0,2,0],[0,2,0,0],[0,0,0,2],[0,0,2,1],[1,1,1,1]]; // query-векторы
  var K = [[2,0,0,1],[0,2,0,0],[0,1,2,0],[0,0,1,2],[1,0,0,2],[0,0,0,1]]; // key-векторы
  var D = 4, R = Math.sqrt(D), N = 6, M = W.length;
  var CX = W.map(function (w, i) { return (i + 0.5) * 1080 / M; });
  var TOP = 64, PT = 200, C = 22, PY = 305;
  var FILL = { q: '#3576C0', k: '#C29E08', s: '#C29E08', a: '#C29E08' };
  var fmt = function (x) { return (Math.round(x * 100) / 100).toString().replace('.', '.'); };
  var f2 = function (x) { return x.toFixed(2).replace('.', '.'); };
  var esc = function (t) { return String(t).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, attrs, parent, text) {
    attrs = recolor(tag, attrs);
    var n = document.createElementNS(NS, tag);
    for (var k in attrs) n.setAttribute(k, attrs[k]);
    if (text != null) n.textContent = text;
    parent.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function calc(qi) {
    var s = K.map(function (k) {
      return k.reduce(function (acc, v, i) { return acc + v * Q[qi][i]; }, 0);
    });
    var sc = s.map(function (x) { return x / R; });
    var m = Math.max.apply(null, sc);
    var e = sc.map(function (x) { return Math.exp(x - m); });
    var z = e.reduce(function (a, b) { return a + b; }, 0);
    return { s: s, sc: sc, a: e.map(function (x) { return x / z; }) };
  }

  // ---- build the figure ----
  var links = W.map(function () {
    return el('line', { 'class': 'link', 'stroke-dasharray': '6 5', stroke: 'var(--ink)' }, g('links'));
  });
  var wl = W.map(function (w, j) {
    return el('text', { x: CX[j], y: 88, 'text-anchor': 'middle', 'font-size': 15, 'font-weight': 700, fill: 'var(--blue)', 'class': 'halo' }, g('weights'));
  });
  W.forEach(function (w, j) {
    el('text', { x: CX[j], y: 44, 'text-anchor': 'middle', 'font-size': 24, 'class': 'ink' }, g('keyWords'), w);
  });
  var qw = W.map(function (w, j) {
    var t = el('text', { x: CX[j], y: 234, 'text-anchor': 'middle', 'font-size': 24, 'class': 'qword' }, g('queryWords'), w);
    t.addEventListener('click', function () { setQuery(j); });
    return t;
  });
  var point = el('circle', { r: 4.5, cy: PT, fill: 'var(--blue)' }, g('point'));

  var pairs = W.map(function (w, j) {
    var cx = CX[j], grp = el('g', {}, g('pairs'));
    var ring = el('rect', { x: cx - 84, y: 268, width: 168, height: 230, rx: 12, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 1.6 }, grp);
    var qSub = sym(grp, cx - 18, 292, 'q', W[0], { w: 100 });
    sym(grp, cx + 46, 292, 'k', W[j], { anchor: 'start', w: 90 });
    var qv = [];
    for (var i = 0; i < 4; i++) {
      el('rect', { x: cx - 62 + i * C, y: PY, width: C, height: C, fill: FILL.q, 'class': 'box' }, grp);
      qv.push(el('text', { x: cx - 62 + i * C + C / 2, y: PY + 16, 'class': 'cell', fill: '#fff' }, grp));
    }
    for (var i2 = 0; i2 < 4; i2++) {
      el('rect', { x: cx + 30, y: PY + i2 * C, width: C, height: C, fill: FILL.k, 'class': 'box' }, grp);
      el('text', { x: cx + 30 + C / 2, y: PY + i2 * C + 16, 'class': 'cell', fill: '#111' }, grp, K[j][i2]);
    }
    el('text', { x: cx - 34, y: 440, 'text-anchor': 'middle', 'font-size': 20, 'class': 'ink' }, grp, '=');
    el('rect', { x: cx - 18, y: 410, width: 36, height: 36, fill: FILL.s, 'class': 'box' }, grp);
    var sv = el('text', { x: cx, y: 433, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, grp);
    var sSub = sym(grp, cx, 468, 's', '', { size: 15, w: 170 });
    var exp = texLabel(grp, cx, 490, '', { size: 12.5, color: '#5E5850', w: 176 });
    return { g: grp, ring: ring, qSub: qSub, qv: qv, sv: sv, sSub: sSub, exp: exp };
  });

  el('rect', { x: 8, y: 508, width: 1064, height: 58, rx: 12, fill: 'var(--band)', stroke: 'var(--gold)', 'stroke-width': 1.5 }, g('band'));
  el('text', { x: 22, y: 512, 'font-size': 14, 'font-weight': 700, fill: 'var(--gold)', 'class': 'halo' }, g('band'), 'softmax');
  var B = W.map(function (w, j) {
    var cx = CX[j];
    texLabel(g('rowB'), cx - 24, 542, '$s/\\sqrt{' + D + '} =$', { size: 14, anchor: 'end', w: 90 });
    el('rect', { x: cx - 18, y: 519, width: 36, height: 36, fill: FILL.s, 'class': 'box' }, g('rowB'));
    return el('text', { x: cx, y: 542, 'class': 'cell', fill: '#fff' }, g('rowB'));
  });
  var Cc = W.map(function (w, j) {
    var cx = CX[j];
    el('line', { x1: cx, y1: 570, x2: cx, y2: 598, stroke: 'var(--ink)', 'stroke-width': 1.6, 'marker-end': 'url(#sas-arr)' }, g('rowC'));
    var sub = sym(g('rowC'), cx - 24, 626, 'a', '', { anchor: 'end', size: 15, tail: ' =', w: 150 });
    el('rect', { x: cx - 18, y: 602, width: 36, height: 36, fill: FILL.a, 'class': 'box' }, g('rowC'));
    var v = el('text', { x: cx, y: 625, 'class': 'cell', fill: '#fff', 'font-weight': 700, 'font-size': 12.5 }, g('rowC'));
    return { sub: sub, v: v };
  });

  // ---- controls (same contract as the shared stage driver) ----
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  buttons.forEach(function (b, j) {
    b.setAttribute('aria-label', 'Query of the word “' + W[j] + '”');
    b.addEventListener('click', function () { setQuery(j); });
  });
  for (var t = 0; t < N; t++) progress.appendChild(document.createElement('i'));
  var ticks = Array.prototype.slice.call(progress.querySelectorAll('i'));

  // ---- formulas ----
  var texWord = function (w) { return String(w).split(',').map(wtex).join(','); };
  var lastTex = '';
  function setFormula(tex) {
    if (!mathEl) return;
    lastTex = tex || '';
    if (!lastTex) { mathEl.hidden = true; mathEl.setAttribute('data-tex', ''); return; }
    mathEl.hidden = false;
    mathEl.setAttribute('data-tex', lastTex);
    if (window.katex) {
      try {
        window.katex.render(lastTex.replace(/(\d),(\d\d)/g, '$1.$2'), mathEl, { throwOnError: false, displayMode: true, strict: 'ignore' });
        mathEl.dataset.rendered = '1';
        return;
      } catch (e) { /* fall through */ }
    }
    mathEl.textContent = lastTex;
  }
  window.addEventListener('load', function () {
    if (lastTex && window.katex && mathEl.dataset.rendered !== '1') setFormula(lastTex);
  });

  // ---- render ----
  var step = 0, qi = 0, px = CX[0];

  function geom() {
    point.setAttribute('cx', px);
    links.forEach(function (l, j) {
      l.setAttribute('x1', CX[j]);
      l.setAttribute('y1', TOP + 30);
      l.setAttribute('x2', px);
      l.setAttribute('y2', PT);
    });
  }

  function render() {
    var r = calc(qi), q = W[qi], st = step;
    var amax = Math.max.apply(null, r.a), best = r.a.indexOf(amax);

    pairs.forEach(function (p, j) {
      var shown = st >= 2 || j <= st, cur = st < 2 && j === st;
      p.qSub.put(q);
      p.sSub.put(q + ',' + W[j]);
      Q[qi].forEach(function (v, i) { p.qv[i].textContent = v; });
      p.g.style.opacity = shown ? 1 : 0.12;
      p.sv.textContent = shown ? r.s[j] : '?';
      p.ring.style.opacity = cur ? 1 : 0;
      p.exp.set('$' + Q[qi].map(function (v, i) { return v + '\\cdot ' + K[j][i]; }).join('+') + ' = ' + r.s[j] + '$');
      p.exp.style.opacity = cur ? 1 : 0;
      B[j].textContent = fmt(r.sc[j]);
      Cc[j].sub.put(q + ',' + W[j]);
      Cc[j].v.textContent = f2(r.a[j]);
      wl[j].textContent = f2(r.a[j]);
    });

    g('rowB').style.opacity = st >= 3 ? 1 : 0;
    g('band').style.opacity = st >= 4 ? 1 : 0;
    g('rowC').style.opacity = st >= 4 ? 1 : 0;
    g('weights').style.opacity = st === 5 ? 1 : 0;

    links.forEach(function (l, j) {
      var w = 1.7, c = 'var(--ink)', o = 0.65;
      if (st < 2) {
        if (j === st) { w = 2.8; o = 1; } else { c = 'var(--faint)'; o = 1; }
      } else if (st === 5) {
        w = 1 + 10 * r.a[j];
        o = 0.25 + 0.75 * r.a[j] / amax;
      }
      l.style.strokeWidth = w;
      l.setAttribute('stroke', c);
      l.style.opacity = o;
    });

    qw.forEach(function (tx, j) {
      tx.setAttribute('fill', j === qi ? 'var(--blue)' : 'var(--ink)');
      tx.setAttribute('font-weight', j === qi ? '700' : '400');
    });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === qi)); });

    var Q_ = esc(q), kicker, title, text, tex;
    if (st < 2) {
      var j0 = st, k0 = W[j0], K_ = esc(k0);
      kicker = 'Step ' + (st + 1) + ' · “' + Q_ + '” → “' + K_ + '”';
      title = 'Score “' + Q_ + '” → “' + K_ + '”';
      text = j0 === 0
        ? 'Query of the word “' + Q_ + '” is the row, the key of the word “' + K_ + '” is the column. Their dot product gives one number, the score ' + inl('s') + ': we multiply the components in pairs and add them up.' + (j0 === qi ? ' A word is also compared with itself.' : '')
        : 'The query is the same, the key is different, now “' + K_ + '”. The better the key matches the query, the larger the score.' + (j0 === qi ? ' Here it is the key of the query word itself.' : '');
      tex = 's_{' + texWord(q + ',' + k0) + '} = q_{' + texWord(q) + '} \\cdot k_{' + texWord(k0) + '} = '
          + Q[qi].map(function (v, i) { return v + '\\cdot ' + K[j0][i]; }).join(' + ') + ' = ' + r.s[j0];
    } else if (st === 2) {
      kicker = 'Step 3 · all six scores';
      title = 'All six scores for “' + Q_ + '”';
      text = 'We repeat the same computation for the other keys: “cats”, “on”, “mats”, “&lt;eos&gt;”. The query does not change. We get six raw scores, one for each position, including the word itself. They are not normalized, and their sum can be anything.';
      tex = 's_{' + texWord(q) + '\\text{,j}} = [ ' + r.s.join(' ; ') + ' ]';
    } else if (st === 3) {
      kicker = 'Step 4 · scaling';
      title = 'Divide by ' + inl('\\sqrt{d_k}');
      text = 'We divide each score by ' + inl('\\sqrt{d_k}') + '. Here the dimension of ' + inl('q') + ' and ' + inl('k') + ' is 4, so the divisor is 2. With a large dimension the dot products grow, softmax becomes too “sharp”, and the gradients almost vanish; the division keeps this in check.';
      tex = 's_{' + texWord(q) + '\\text{,j}} / \\sqrt{4} = [ ' + r.sc.map(fmt).join(' ; ') + ' ]';
    } else if (st === 4) {
      kicker = 'Step 5 · softmax';
      title = 'Softmax → attention weights';
      text = 'Softmax takes the exponential of each scaled score and divides it by the sum of the exponentials. The weights ' + inl('a') + ' become positive and add up to 1. This is how the attention of the word “' + Q_ + '” is distributed over all six positions.';
      tex = 'a_{' + texWord(q) + '\\text{,j}} = \\exp(s_{' + texWord(q) + '\\text{,j}}/\\sqrt{d_k}) / \\sum _{k} \\exp(s_{' + texWord(q) + '\\text{,k}}/\\sqrt{d_k}) = [ ' + r.a.map(f2).join(' ; ') + ' ]';
    } else {
      kicker = 'Step 6 · weights on the links';
      title = 'Weights on the links';
      text = 'The thickness of the dashed lines is now proportional to the weight: “' + Q_ + '” looks most at “' + esc(W[best]) + '” (' + inl('a = ' + f2(amax).replace(',', '.')) + '). The values are added up with these weights, which gives the output vector ' + inl('o_{' + wtex(q) + '}') + ' (the one shown in the diagram about the output of each word). Choose another word: the query will change, the keys will stay the same.';
      tex = 'o_{' + texWord(q) + '} = \\sum _{j} a_{' + texWord(q) + '\\text{,j}} \\cdot v_{j}, \\sum _{j} a_{' + texWord(q) + '\\text{,j}} = 1';
    }

    if (kickerEl) kickerEl.innerHTML = kicker;
    if (titleEl) titleEl.innerHTML = title;
    if (textEl) textEl.innerHTML = text;
    if (titleEl) renderInl(titleEl);
    if (textEl) renderInl(textEl);
    setFormula(tex);

    svg.setAttribute('aria-label', 'Self-attention: scores and weights for the word “' + q + '”. Six key words at the top, the query word below them with dashed links. Under them are the pairs of query and key, their dot products, the scaled scores, and the weights after softmax.');
    ticks.forEach(function (tick, i) { tick.classList.toggle('done', i <= st); });
    counter.textContent = (st + 1) + ' of ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Restart ↺' : 'Next →';
  }

  function move(delta) {
    var target = step + delta;
    if (target < 0) return;
    if (target >= N) target = 0;
    step = target;
    render();
  }
  function setQuery(i) {
    if (i === qi) return;
    qi = i;
    px = CX[i];
    geom();
    render();
  }

  prevBtn.addEventListener('click', function () { move(-1); });
  nextBtn.addEventListener('click', function () { move(1); });
  stage.addEventListener('keydown', function (event) {
    if (event.altKey || event.ctrlKey || event.metaKey) return;
    if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
    if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
  });

  geom();
  render();
})();
</script>

<p class="stage-hint">Click a word to make it the query and recompute the scores; use the buttons or the ← → keys to change steps.</p><div class="callout-red">
<strong>What happens without dividing by <span class="math-inline" data-tex="\sqrt{d_k}"></span>:</strong> in our example the weight of “saw” would grow from 0.39 to 0.66, and the distribution would become sharper. The effect gets stronger as the dimension grows: for random q and k with standard normal components, the spread of <span class="math-inline" data-tex="q \cdot k"></span> is <span class="math-inline" data-tex="\sqrt{d_k}"></span>: about 2 at <span class="math-inline" data-tex="d_k = 4"></span>, 8 at <span class="math-inline" data-tex="d_k = 64"></span>, and 22.6 at <span class="math-inline" data-tex="d_k = 512"></span>. Softmax of such scores is almost one-hot, and the gradients at the other positions vanish. Dividing by <span class="math-inline" data-tex="\sqrt{d_k}"></span> brings the spread back to one.
</div><div class="callout">
<strong>Key point of this part:</strong> the weight <span class="math-inline" data-tex="a_{ij}"></span> is the softmax of the scaled score <span class="math-inline" data-tex="q_i \cdot k_j / \sqrt{d_k}"></span>; the row of weights of each position is positive and adds up to 1.
</div><hr/><h2 id="part-8">Part 8. The full path to the output o</h2><p>
  Let’s connect the parts: for the selected word we compute the scores, turn them into weights, and add up the values with these weights. This is the same weighted sum as in Parts 3 and 5, only now the weights are computed, not given:
</p><div class="math-display" data-tex="o_i = \sum_{j} \operatorname{softmax}_j\!\left(\frac{q_i \cdot k_j}{\sqrt{d_k}}\right) v_j"></div><div class="stage" id="stageSaFull" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaFull" viewBox="0 0 1080 770" role="img" aria-label="The input vectors of six words at the top, with links from the query word. Below, for each position: the pair q and k, the score, the weight after softmax, the value. On the right is the output vector o as the weighted sum of the values.">
  <style>
    #svgSaFull{--ink:#111;--muted:#5E5850;--card:#fff;--blue:#3576C0;--gold:#C29E08;--band:#FFF3F2;font-family:Helvetica,Arial,sans-serif}
    #svgSaFull .ink{fill:var(--ink)}
    #svgSaFull .muted{fill:var(--muted)}
    #svgSaFull .box{stroke:#111;stroke-width:1.6}
    #svgSaFull .cell{fill:#111;font-size:12px;text-anchor:middle}
    #svgSaFull .qword{cursor:pointer}
    #svgSaFull .halo{paint-order:stroke;stroke:var(--card);stroke-width:5px;stroke-linejoin:round}
  </style>
  <defs><marker id="saf-arr" markerHeight="6" markerWidth="6" orient="auto" refX="9" refY="5" viewBox="0 0 10 10"><path d="M0 1 L10 5 L0 9z" fill="#111"></path></marker></defs>
  <g data-g="top"></g>
  <g data-g="links"></g>
  <g data-g="point"></g>
  <g data-g="pairs"></g>
  <g data-g="rowS"></g>
  <g data-g="band"></g>
  <g data-g="rowW"></g>
  <g data-g="out"></g>
  <g data-g="strip"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Choose the query word">
    <button type="button" data-token="0" aria-pressed="true" aria-label="Query of the word “I”">I</button>
    <button type="button" data-token="1" aria-pressed="false" aria-label="Query of the word “saw”">saw</button>
    <button type="button" data-token="2" aria-pressed="false" aria-label="Query of the word “cats”">cats</button>
    <button type="button" data-token="3" aria-pressed="false" aria-label="Query of the word “on”">on</button>
    <button type="button" data-token="4" aria-pressed="false" aria-label="Query of the word “mats”">mats</button>
    <button type="button" data-token="5" aria-pressed="false" aria-label="Query of the word “&lt;eos&gt;”">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live" aria-live="polite" aria-atomic="true">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaFull');
  if (!stage) return;
  var svg = stage.querySelector('.stage-figure svg');
  if (!svg) return;

  var NS = 'http://www.w3.org/2000/svg';
  var G = function (name) { return svg.querySelector('[data-g="' + name + '"]'); };

  // ── data & geometry (verbatim from the original mini-page) ──────────────
  var W = ['I', 'saw', 'cats', 'on', 'mats', '<eos>'], M = W.length, N = 6;
  var Q = [[0,2,0,1],[1,0,2,0],[0,2,0,0],[0,0,0,2],[0,0,2,1],[1,1,1,1]];
  var K = [[2,0,0,1],[0,2,0,0],[0,1,2,0],[0,0,1,2],[1,0,0,2],[0,0,0,1]];
  var V = [[1,0,0,1],[0,2,0,0],[0,0,2,1],[1,0,1,0],[0,1,1,2],[0,0,0,1]];
  var D = 4, R = Math.sqrt(D), C = 20, TOP = 150, PT = 228;
  var CX = function (i) { return 75 + 150 * i; };
  var F = { x:'#3576C0', q:'#3576C0', k:'#C29E08', s:'#C29E08', a:'#C29E08', v:'#C30B0A', z:'#C30B0A' };
  var f2 = function (x) { return x.toFixed(2).replace('.', '.'); };
  var esc = function (t) { return String(t).replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, a, p, t) {
    a = recolor(tag, a);
    var n = document.createElementNS(NS, tag);
    for (var k in a) n.setAttribute(k, a[k]);
    if (t != null) n.textContent = t;
    p.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function stripes(p, x, y, w, h, fill) {
    var g = el('g', {}, p);
    el('rect', { x: x - w / 2, y: y, width: w, height: h, fill: fill, 'class': 'box' }, g);
    for (var i = 1; i < 4; i++) {
      el('line', { x1: x - w / 2 + 1, x2: x + w / 2 - 1, y1: y + h * i / 4, y2: y + h * i / 4, stroke: fill, 'stroke-opacity': 0.45, 'stroke-width': 1.4 }, g);
    }
    return g;
  }
  function calc(qi) {
    var s = K.map(function (k) { return k.reduce(function (a, v, i) { return a + v * Q[qi][i]; }, 0); });
    var e = s.map(function (x) { return Math.exp(x / R); });
    var z = e.reduce(function (a, b) { return a + b; }, 0);
    var a = e.map(function (x) { return x / z; });
    return { s: s, a: a, out: [0,1,2,3].map(function (d) {
      return a.reduce(function (acc, w, j) { return acc + w * V[j][d]; }, 0);
    }) };
  }

  // ── build the static scaffolding ────────────────────────────────────────
  var top = G('top'), qw = [];
  W.forEach(function (w, j) {
    el('text', { x: CX(j), y: 22, 'text-anchor': 'middle', 'font-size': 19, 'class': 'ink' }, top, w);
    stripes(top, CX(j), 32, 22, 78, F.x);
    el('text', { x: CX(j), y: 140, 'text-anchor': 'middle', 'font-size': 21, 'class': 'ink' }, top, w);
    var t = el('text', { x: CX(j), y: 262, 'text-anchor': 'middle', 'font-size': 21, 'class': 'qword' }, top, w);
    t.addEventListener('click', function () { stopCycle(); setQuery(j); });
    qw.push(t);
  });
  texLabel(top, 990, 22, 'inputs $x$', { size: 14, color: '#5E5850', w: 120 });
  el('text', { x: 990, y: 140, 'text-anchor': 'middle', 'font-size': 14, 'class': 'muted' }, top, 'keys / values');
  el('text', { x: 990, y: 262, 'text-anchor': 'middle', 'font-size': 14, 'class': 'muted' }, top, 'query');

  var links = W.map(function () {
    return el('line', { 'class': 'link', 'stroke-dasharray': '6 5', stroke: 'var(--ink)' }, G('links'));
  });
  var point = el('circle', { r: 4.5, cy: PT, fill: 'var(--blue)' }, G('point'));

  // пары q · k
  var P = W.map(function (w, j) {
    var cx = CX(j), g = G('pairs');
    var qSub = sym(g, cx - 12, 300, 'q', W[0], { size: 15, w: 96 });
    sym(g, cx + 36, 300, 'k', w, { anchor: 'start', size: 14, w: 80 });
    var qv = [], i;
    for (i = 0; i < 4; i++) {
      el('rect', { x: cx - 52 + i * C, y: 310, width: C, height: C, fill: F.q, 'class': 'box' }, g);
      qv.push(el('text', { x: cx - 42 + i * C, y: 324, 'class': 'cell', fill: '#fff' }, g));
    }
    for (i = 0; i < 4; i++) {
      el('rect', { x: cx + 32, y: 310 + i * C, width: C, height: C, fill: F.k, 'class': 'box' }, g);
      el('text', { x: cx + 42, y: 324 + i * C, 'class': 'cell', fill: '#111' }, g, K[j][i]);
    }
    el('line', { x1: cx, y1: 394, x2: cx, y2: 414, stroke: 'var(--ink)', 'stroke-width': 1.5, 'marker-end': 'url(#saf-arr)' }, g);
    return { qSub: qSub, qv: qv };
  });

  // оценки
  var S = W.map(function (w, j) {
    var cx = CX(j), g = G('rowS');
    texLabel(g, cx - 22, 442, '$s =$', { size: 14, anchor: 'end', w: 50 });
    el('rect', { x: cx - 16, y: 420, width: 32, height: 32, fill: F.s, 'class': 'box' }, g);
    return el('text', { x: cx, y: 441, 'class': 'cell', fill: '#fff', 'font-weight': 700, 'font-size': 13 }, g);
  });

  // softmax
  el('rect', { x: 8, y: 466, width: 880, height: 56, rx: 12, fill: 'var(--band)', stroke: 'var(--gold)', 'stroke-width': 1.5 }, G('band'));
  var bandLbl = texLabel(G('band'), 124, 470, '$\\operatorname{softmax}(s/\\sqrt{4})$', { size: 14, weight: 700, color: '#C29E08', anchor: 'start', w: 150 });
  var bandWrap = bandLbl.fo.querySelector('div > span');
  bandWrap.style.background = 'var(--card)';
  bandWrap.style.padding = '0 4px';
  var A = W.map(function (w, j) {
    var cx = CX(j), g = G('band');
    el('line', { x1: cx, y1: 454, x2: cx, y2: 474, stroke: 'var(--ink)', 'stroke-width': 1.5, 'marker-end': 'url(#saf-arr)' }, g);
    var sub = sym(g, cx - 22, 502, 'a', '', { anchor: 'end', size: 14, tail: ' =', w: 128 });
    el('rect', { x: cx - 16, y: 478, width: 32, height: 32, fill: F.a, 'class': 'box' }, g);
    return { sub: sub, v: el('text', { x: cx, y: 499, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, g) };
  });

  // взвешенные values
  var Wv = W.map(function (w, j) {
    var cx = CX(j), g = G('rowW'), i;
    el('line', { x1: cx - 14, y1: 524, x2: cx - 14, y2: 568, stroke: 'var(--ink)', 'stroke-width': 1.5, 'marker-end': 'url(#saf-arr)' }, g);
    el('rect', { x: cx - 30, y: 574, width: 32, height: 32, fill: F.a, 'class': 'box' }, g);
    var av = el('text', { x: cx - 14, y: 595, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, g);
    el('text', { x: cx + 12, y: 595, 'text-anchor': 'middle', 'font-size': 14, 'class': 'ink' }, g, '·');
    sym(g, cx + 30, 562, 'v', w, { size: 14, w: 90 });
    for (i = 0; i < 4; i++) {
      el('rect', { x: cx + 20, y: 570 + i * C, width: C, height: C, fill: F.v, 'class': 'box' }, g);
      el('text', { x: cx + 30, y: 584 + i * C, 'class': 'cell', fill: '#111' }, g, V[j][i]);
    }
    el('text', { x: cx + 75, y: 620, 'text-anchor': 'middle', 'font-size': 22, 'class': 'ink' }, g, j < M - 1 ? '+' : '=');
    return av;
  });

  // выход
  var og = G('out'), zSub = sym(og, 965, 556, 'o', W[0], { size: 17, w: 110 }), zv = [];
  for (var zi = 0; zi < 4; zi++) {
    el('rect', { x: 940, y: 566 + zi * 24, width: 50, height: 24, fill: F.z, 'class': 'box' }, og);
    zv.push(el('text', { x: 965, y: 582 + zi * 24, 'class': 'cell', fill: '#fff', 'font-weight': 700 }, og));
  }

  // полоса всех выходов
  var sg = G('strip');
  el('text', { x: 8, y: 700, 'font-size': 14, 'class': 'muted' }, sg, 'Outputs for all positions:');
  var chips = W.map(function (w, j) {
    var cx = CX(j), g = el('g', {}, sg);
    el('rect', { x: cx - 30, y: 712, width: 60, height: 30, rx: 6, fill: F.z, 'class': 'box' }, g);
    texLabel(g, cx, 731, '$o_{' + wtex(w) + '}$', { size: 14, color: '#111111', w: 60 });
    return g;
  });
  var chipRing = el('rect', { y: 707, width: 70, height: 40, rx: 9, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 2 }, sg);

  // ── stage chrome (this script owns prev/next, counter and progress) ─────
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kicker = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var mathEl = stage.querySelector('.math-display');

  var ticks = [];
  for (var t1 = 0; t1 < N; t1++) ticks.push(progress.appendChild(document.createElement('i')));

  buttons.forEach(function (b, j) {
    b.addEventListener('click', function () { stopCycle(); setQuery(j); });
  });

  function setFormula(tex) {
    if (!mathEl) return;
    if (!tex) { mathEl.hidden = true; mathEl.removeAttribute('data-tex'); return; }
    mathEl.hidden = false;
    mathEl.setAttribute('data-tex', tex);
    mathEl.dataset.rendered = '';
    if (window.katex) {
      try {
        window.katex.render(tex.replace(/(\d),(\d\d)/g, '$1.$2'), mathEl, { throwOnError: false, displayMode: true, strict: 'ignore' });
        mathEl.dataset.rendered = '1';
        return;
      } catch (e) { /* fall through */ }
    }
    mathEl.textContent = tex;
  }
  window.addEventListener('load', function () {
    if (mathEl && mathEl.dataset.rendered !== '1') setFormula(mathEl.getAttribute('data-tex'));
  });

  // ── state ──────────────────────────────────────────────────────────────
  var step = 0, qi = 0, px = CX(0), frame = 0, timer = 0;
  var done = {};
  var reduced = function () { return matchMedia('(prefers-reduced-motion: reduce)').matches; };

  function geom() {
    point.setAttribute('cx', px);
    links.forEach(function (l, j) {
      l.setAttribute('x1', CX(j)); l.setAttribute('y1', TOP + 2);
      l.setAttribute('x2', px);    l.setAttribute('y2', PT);
    });
    chipRing.setAttribute('x', px - 35);
  }

  // A word as a TeX subscript. «<eos>» can't sit inside \text{}, so it gets
  // real math-mode angle brackets instead.
  var twx = wtex;
  var list = function (arr) { return '[\\; ' + arr.join(' \\;;\\; ') + ' \\;]'; };

  function render() {
    var r = calc(qi), q = W[qi], Qe = esc(q), st = step;
    var amax = Math.max.apply(null, r.a), best = r.a.indexOf(amax);

    P.forEach(function (p) {
      p.qSub.put(q);
      Q[qi].forEach(function (v, i) { p.qv[i].textContent = v; });
    });
    S.forEach(function (t, j) { t.textContent = r.s[j]; });
    A.forEach(function (x, j) { x.sub.put(q + ',' + W[j]); x.v.textContent = f2(r.a[j]); });
    Wv.forEach(function (t, j) { t.textContent = f2(r.a[j]); });
    zSub.put(q);
    zv.forEach(function (t, i) { t.textContent = f2(r.out[i]); });

    var vis = [['pairs',1],['rowS',1],['band',2],['rowW',3],['out',4],['strip',5]];
    vis.forEach(function (pair) { G(pair[0]).style.opacity = st >= pair[1] ? 1 : 0.1; });
    G('strip').style.opacity = st >= 5 ? 1 : 0;
    chips.forEach(function (c, j) { c.style.opacity = done[j] ? 1 : 0.15; });
    chipRing.style.opacity = st >= 5 ? 1 : 0;

    links.forEach(function (l, j) {
      var w = 1.7, o = 0.7;
      if (st >= 2) { w = 1 + 9 * r.a[j]; o = 0.25 + 0.75 * r.a[j] / amax; }
      l.style.strokeWidth = w; l.style.opacity = o;
    });
    qw.forEach(function (t, j) {
      t.setAttribute('fill', j === qi ? 'var(--blue)' : 'var(--ink)');
      t.setAttribute('font-weight', j === qi ? '700' : '400');
    });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === qi)); });

    var qt = twx(q), qs = qt + '\\text{,j}';
    var T = [
      ['Step 1 · inputs and links', 'Inputs and links',
       'All six input vectors stay in place. The selected word is “' + Qe + '”: its query will be compared with the keys of all positions, including the word itself. The dashed lines show these links.',
       'q_{' + qt + '} = x_{' + qt + '}W_q,\\quad k_{j} = x_{j}W_k,\\quad v_{j} = x_{j}W_v'],
      ['Step 2 · scores q·k', 'Scores q · k',
       'The same ' + inl('q_{' + qt + '}') + ' is multiplied by the key of each position (a dot product). This gives six scores ' + inl('s') + ': how well each position matches the query “' + Qe + '”.',
       's_{' + qs + '} = q_{' + qt + '} \\cdot k_{j} = ' + list(r.s)],
      ['Step 3 · softmax', 'Softmax → weights',
       'We divide the scores by ' + inl('\\sqrt{d_k} = 2') + ' and pass them through softmax. The weights ' + inl('a') + ' are positive and add up to 1. The thickness of the dashed lines now matches the weight: “' + Qe + '” looks most at “' + esc(W[best]) + '”.',
       'a_{' + qs + '} = \\operatorname{softmax}( s_{' + qs + '} / \\sqrt{4} ) = ' + list(r.a.map(f2))],
      ['Step 4 · weights × values', 'Weights multiply the values',
       'Each weight ' + inl('a_{' + qt + ',j}') + ' multiplies the value ' + inl('v_j') + ' of its position. Positions with a large weight add more to the result, those with a small one add almost nothing.',
       f2(amax) + ' \\cdot v_{' + twx(W[best]) + '} \\;\\; \\text{(the largest contribution)}'],
      ['Step 5 · sum = output', 'The sum is the output ' + inl('o_{' + qt + '}'),
       'We add up the weighted values of all six positions and get the output vector ' + inl('o_{' + qt + '}') + ': a new representation of “' + Qe + '” that takes the context of the whole sentence into account.',
       'o_{' + qt + '} = \\sum_{j} a_{' + qs + '} \\cdot v_{j} = ' + list(r.out.map(f2))],
      ['Step 6 · for every word', 'The same for every word',
       'Only the query changes, the keys and values are the same. Each position gets its own output. The diagram goes through the words one by one, and the finished vectors collect at the bottom: ' + inl('o') + '. In the model all six outputs are computed at once.',
       'O = \\operatorname{softmax}( Q K^{\\top} / \\sqrt{d_k} )\\, V']
    ][st];

    kicker.textContent = T[0];
    titleEl.innerHTML = T[1];
    textEl.innerHTML = T[2];
    renderInl(titleEl); renderInl(textEl);
    setFormula(T[3]);

    counter.textContent = (st + 1) + ' of ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Restart ↺' : 'Next →';
    ticks.forEach(function (tick, index) { tick.classList.toggle('done', index <= st); });
    svg.setAttribute('aria-label', 'Self-attention: output for the word “' + q + '”. The input vectors of six words at the top, with links from the query word. Below, for each position: the pair q and k, the score, the weight after softmax, the value. On the right is the output vector o as the weighted sum of the values.');
  }

  function setQuery(i) {
    if (step >= 4) done[i] = true;
    if (i === qi) { render(); return; }
    var from = px, to = CX(i);
    qi = i;
    render();
    cancelAnimationFrame(frame);
    if (reduced()) { px = to; geom(); return; }
    var t0 = performance.now();
    var tick = function (now) {
      var t = Math.min(1, (now - t0) / 550), e = t * t * (3 - 2 * t);
      px = from + (to - from) * e;
      geom();
      if (t < 1) frame = requestAnimationFrame(tick);
    };
    frame = requestAnimationFrame(tick);
  }
  function stopCycle() { clearTimeout(timer); timer = 0; }
  function cycle() {
    done = {};
    if (reduced()) { W.forEach(function (w, j) { done[j] = true; }); render(); return; }
    var j = 0;
    var run = function () {
      setQuery(j); j++;
      if (j < M) timer = setTimeout(run, 1300); else timer = 0;
    };
    run();
  }
  function go(i) {
    if (i < 0 || i >= N) return;
    stopCycle();
    step = i;
    if (step >= 4) done[qi] = true;
    render();
    if (step === 5) cycle();
  }

  nextBtn.addEventListener('click', function () { go((step + 1) % N); });
  prevBtn.addEventListener('click', function () { go(step - 1); });
  stage.addEventListener('keydown', function (e) {
    if (e.altKey || e.ctrlKey || e.metaKey) return;
    if (e.key === 'ArrowRight') { e.preventDefault(); go(Math.min(step + 1, N - 1)); }
    else if (e.key === 'ArrowLeft') { e.preventDefault(); go(Math.max(step - 1, 0)); }
  });

  geom();
  render();
})();
</script>

<p class="stage-hint">Click a word to follow the full path to its output <span class="math-inline" data-tex="o"></span>; use the buttons or the ← → keys to change steps.</p><div class="worked-example">
<div class="worked-label">Numerical example · output for the word “I”</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Substitute</span>
<div class="math-display worked-math" data-tex="o_{\text{I}} = 0.09\,v_{\text{I}} + 0.39\,v_{\text{saw}} + 0.14\,(v_{\text{cats}} + v_{\text{on}} + v_{\text{mats}}) + 0.09\,v_{\text{eos}}"></div>
</div>
<div class="worked-cell worked-result">
<span>Result</span>
<div class="math-display worked-math" data-tex="o_{\text{I}} = (0.23;\ 0.93;\ 0.58;\ 0.61)"></div>
</div>
</div>
<div class="worked-trace">
<div class="worked-trace-title">Two telling components</div>
<div class="worked-trace-row">
<div class="worked-trace-name"><span class="math-inline" data-tex="o_{\text{I}}[2]"></span></div>
<div class="math-display worked-trace-math" data-tex="0.39\cdot2 + 0.14\cdot1 = 0.93"></div>
<div class="worked-trace-note">84% of the component came from “saw”</div>
</div>
<div class="worked-trace-row">
<div class="worked-trace-name"><span class="math-inline" data-tex="o_{\text{I}}[3]"></span></div>
<div class="math-display worked-trace-math" data-tex="0.14\cdot(2 + 1 + 1) = 0.58"></div>
<div class="worked-trace-note">the three words have the same weight 0.14, and each contribution is proportional to its value</div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> the value of “I” itself is <code>(1, 0, 0, 1)</code>, while in its new representation the largest component is the second one, which came from “saw”. The self-attention output describes a word through the context it stands in.</p>
</div><div class="callout">
<strong>Key point of this part:</strong> the output of a word is the weighted sum of the values of all words with the weights <span class="math-inline" data-tex="\operatorname{softmax}(q \cdot k/\sqrt{d_k})"></span>. For another word only the query changes; the keys and values are the same.
</div><hr/><h2 id="part-9">Part 9. The matrix form of self-attention</h2><p>
  The computations for the six words are independent, so they are written with matrices. Stack the input vectors as rows of <code>X</code>, and the projections, scores, weights, and outputs come out for the whole sentence at once:
</p><div class="math-display" data-tex="Q = XW_q,\quad K = XW_k,\quad V = XW_v, \qquad O = \operatorname{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right) V"></div><table class="shape-table">
<tr><th>Matrix</th><th>Shape</th><th>What row i holds</th></tr>
<tr><td><span class="math-inline" data-tex="X"></span></td><td><span class="math-inline" data-tex="6 \times d"></span></td><td>the input vector of token <span class="math-inline" data-tex="i"></span></td></tr>
<tr><td><span class="math-inline" data-tex="Q,\ K,\ V"></span></td><td>6 × 4</td><td><span class="math-inline" data-tex="q_i,\ k_i,\ v_i"></span></td></tr>
<tr><td><span class="math-inline" data-tex="S = QK^{\top}"></span></td><td>6 × 6</td><td>the scores of word <span class="math-inline" data-tex="i"></span> with all words</td></tr>
<tr><td><span class="math-inline" data-tex="A = \operatorname{softmax}(S/\sqrt{4})"></span></td><td>6 × 6</td><td>the weights of word <span class="math-inline" data-tex="i"></span>, the row adds up to 1</td></tr>
<tr><td><span class="math-inline" data-tex="O = AV"></span></td><td>6 × 4</td><td>the output <span class="math-inline" data-tex="o_i"></span></td></tr>
</table><div class="stage" id="stageSaMatrix" tabindex="0">
  <div class="stage-figure">
<svg id="svgSaMatrix" viewBox="0 0 1080 660" role="img" aria-label="Self-attention in matrix form: projections of X into Q, K, and V; the product of Q and the transposed K gives the score matrix S; softmax over the rows and multiplication by V give the output matrix O">
  <style>
    svg { font-family: Helvetica, Arial, sans-serif; --ink: #111111; --muted: #5E5850; --card: #FFFFFF; --blue: #3576C0; }
    .ink { fill: var(--ink); }
    .muted { fill: var(--muted); }
    .cell { fill: #111111; font-size: 13px; text-anchor: middle; }
    .lab { font-size: 14px; fill: var(--muted); }
    .hit { cursor: pointer; }
    .hit:hover { stroke: #C29E08; stroke-width: 2; }
    .halo { paint-order: stroke; stroke: var(--card); stroke-width: 5px; stroke-linejoin: round; }
  </style>
  <defs>
    <marker id="sam-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0 1 L10 5 L0 9z" fill="var(--ink)"></path>
    </marker>
  </defs>
  <g data-g="A"></g>
  <g data-g="B"></g>
  <g data-g="C"></g>
  <g data-g="D"></g>
</svg>
  </div>
  <div class="word-row" role="group" aria-label="Choose a matrix row">
    <button type="button" data-token="0" aria-pressed="true">I</button>
    <button type="button" data-token="1" aria-pressed="false">saw</button>
    <button type="button" data-token="2" aria-pressed="false">cats</button>
    <button type="button" data-token="3" aria-pressed="false">on</button>
    <button type="button" data-token="4" aria-pressed="false">mats</button>
    <button type="button" data-token="5" aria-pressed="false">&lt;eos&gt;</button>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-live">
      <div class="step-kicker"></div>
      <h4></h4>
      <p></p>
      <div class="math-display" data-tex=""></div>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';
  var stage = document.getElementById('stageSaMatrix');
  if (!stage) return;
  var svg = stage.querySelector('.stage-figure svg');
  if (!svg) return;
  if (stage.dataset.ready === '1') return;
  stage.dataset.ready = '1';

  var NS = 'http://www.w3.org/2000/svg';
  var gA = svg.querySelector('[data-g="A"]');
  var gB = svg.querySelector('[data-g="B"]');
  var gC = svg.querySelector('[data-g="C"]');
  var gD = svg.querySelector('[data-g="D"]');
  var groups = [gA, gB, gC, gD];

  var wordRow = stage.querySelector('.word-row');
  var buttons = Array.prototype.slice.call(stage.querySelectorAll('.word-row button'));
  var prevBtn = stage.querySelector('[data-nav="prev"]');
  var nextBtn = stage.querySelector('[data-nav="next"]');
  var counter = stage.querySelector('.stage-counter');
  var progress = stage.querySelector('.stage-progress');
  var kicker = stage.querySelector('.step-kicker');
  var titleEl = stage.querySelector('.step-live h4');
  var textEl = stage.querySelector('.step-live p');
  var mathEl = stage.querySelector('.math-display');

  // ---- data (verbatim from the original mini-page) ----
  var W = ['I', 'saw', 'cats', 'on', 'mats', '<eos>'], N = 6;
  var Q = [[0,2,0,1],[1,0,2,0],[0,2,0,0],[0,0,0,2],[0,0,2,1],[1,1,1,1]];
  var K = [[2,0,0,1],[0,2,0,0],[0,1,2,0],[0,0,1,2],[1,0,0,2],[0,0,0,1]];
  var V = [[1,0,0,1],[0,2,0,0],[0,0,2,1],[1,0,1,0],[0,1,1,2],[0,0,0,1]];
  var S = Q.map(function (q) { return K.map(function (k) { return k.reduce(function (a, v, i) { return a + v * q[i]; }, 0); }); });
  var A = S.map(function (r) {
    var e = r.map(function (x) { return Math.exp(x / 2); });
    var z = e.reduce(function (a, b) { return a + b; }, 0);
    return e.map(function (x) { return x / z; });
  });
  var H = A.map(function (a) {
    return [0, 1, 2, 3].map(function (d) {
      return a.reduce(function (acc, w, j) { return acc + w * V[j][d]; }, 0);
    });
  });
  var F = { x: '#3576C0', q: '#3576C0', k: '#C29E08', v: '#C30B0A', s: '#C29E08', a: '#C29E08', h: '#C30B0A' };
  var f2 = function (x) { return x.toFixed(2).replace('.', '.'); };
  var esc = function (t) { return String(t).replace(/</g, '&lt;').replace(/>/g, '&gt;'); };

  var step = 0, sel = 0, col = S[0].indexOf(Math.max.apply(null, S[0]));

  // ---- svg helpers (verbatim geometry) ----
  /* Цвета как в rnn-from-zero: пастельная заливка, рамка основного цвета, тёмный текст. */
  var PASTEL = { '#3576C0': '#EAF2FA', '#C29E08': '#FFF8D9', '#73B222': '#F0FAF0', '#C30B0A': '#FDECEC' };
  function recolor(tag, a) {
    var f = String(a.fill || '').toUpperCase();
    if ((tag === 'rect' || tag === 'circle') && PASTEL[f]) {
      a.fill = PASTEL[f];
      if (a['class'] === 'box') { a['class'] = ''; a['stroke-width'] = 1.5; a.stroke = f; }
      else if (!a.stroke || a.stroke === '#111') a.stroke = f;
    }
    if (tag === 'text' && /^#fff(fff)?$/i.test(String(a.fill || ''))) a.fill = '#111';
    return a;
  }
  function el(tag, a, p, t) {
    a = recolor(tag, a);
    var n = document.createElementNS(NS, tag);
    for (var k in a) n.setAttribute(k, a[k]);
    if (t != null) n.textContent = t;
    p.appendChild(n);
    return n;
  }
  /* Подписи-формулы внутри SVG: в строке «$…$» — KaTeX, остальное — текст. */
  var XHTML = 'http://www.w3.org/1999/xhtml';
  var wtex = function (w) { return w === '<eos>' ? '\\langle \\text{eos} \\rangle' : '\\text{' + w + '}'; };
  var inl = function (t) { return '<span class="math-inline" data-tex="' + t.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;') + '"></span>'; };
  function kx(n, tex) {
    if (window.katex) {
      try { window.katex.render(tex, n, { throwOnError: false, strict: 'ignore' }); return; } catch (e) { /* текст ниже */ }
    }
    n.textContent = tex;
    if (!kx.wait) {
      kx.wait = setInterval(function () {
        if (!window.katex) return;
        clearInterval(kx.wait); kx.wait = 0;
        stage.querySelectorAll('.svg-math [data-tex], .step-live h4 [data-tex], .step-live p [data-tex]').forEach(function (m) { kx(m, m.getAttribute('data-tex')); });
      }, 100);
    }
  }
  function renderInl(root) { root.querySelectorAll('[data-tex]').forEach(function (n) { kx(n, n.getAttribute('data-tex')); }); }
  function texLabel(p, x, y, str, o) {
    o = o || {};
    var size = o.size || 15, w = o.w || 160, h = Math.round(size * 2.2), anchor = o.anchor || 'middle';
    var fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
    fo.setAttribute('x', anchor === 'middle' ? x - w / 2 : anchor === 'end' ? x - w : x);
    fo.setAttribute('y', y - 0.36 * size - h / 2);
    fo.setAttribute('width', w);
    fo.setAttribute('height', h);
    fo.setAttribute('pointer-events', 'none');
    var div = document.createElementNS(XHTML, 'div');
    div.setAttribute('class', 'svg-math svg-math-fit' + (anchor === 'middle' ? ' svg-math-center' : ''));
    div.setAttribute('style', 'font-size:' + size + 'px;color:' + (o.color || '#111111') + ';font-weight:' + (o.weight || 400) + (anchor === 'end' ? ';justify-content:flex-end' : ''));
    fo.appendChild(div);
    p.appendChild(fo);
    var api = {
      fo: fo, style: fo.style,
      set: function (str2) {
        var wrap = document.createElement('span');
        String(str2).split('$').forEach(function (part, i) {
          if (!part) return;
          var n = document.createElement('span');
          if (i % 2) { n.setAttribute('data-tex', part); kx(n, part); } else n.textContent = part;
          wrap.appendChild(n);
        });
        div.textContent = '';
        div.appendChild(wrap);
        return api;
      }
    };
    return api.set(str);
  }
  function sym(parent, x, y, base, sub, o) {
    o = o || {};
    var api = texLabel(parent, x, y, '', { size: o.size || 16, anchor: o.anchor, w: o.w || 150, color: o.color });
    api.put = function (sb2) {
      return api.set('$' + base + (sb2 ? '_{' + String(sb2).split(',').map(wtex).join(',\\,') + '}' : '') + (o.tail || '') + '$');
    };
    return api.put(sub);
  }
  function name(p, x, y, base, sub, sup, size, anchor) {
    return texLabel(p, x, y, '$' + base + (sup ? '^{\\top}' : '') + (sub ? '_{' + sub + '}' : '') + '$', { size: size || 22, anchor: anchor, w: 90 });
  }
  function brace(p, x1, x2, y, label, side) {
    side = side || 'top';
    var m = (x1 + x2) / 2, r = 8;
    if (side === 'top') {
      el('path', { d: 'M' + x1 + ' ' + (y + r) + ' Q' + x1 + ' ' + y + ' ' + (x1 + r) + ' ' + y + ' L' + (m - 6) + ' ' + y + ' Q' + m + ' ' + y + ' ' + m + ' ' + (y - 7) + ' Q' + m + ' ' + y + ' ' + (m + 6) + ' ' + y + ' L' + (x2 - r) + ' ' + y + ' Q' + x2 + ' ' + y + ' ' + x2 + ' ' + (y + r), fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.5 }, p);
      texLabel(p, m, y - 13, label, { size: 14, color: '#5E5850', w: 240 });
    } else {
      var y1 = x1, y2 = x2, x = y, mm = (y1 + y2) / 2, d = side === 'left' ? -1 : 1;
      el('path', { d: 'M' + (x - d * r) + ' ' + y1 + ' Q' + x + ' ' + y1 + ' ' + x + ' ' + (y1 + r) + ' L' + x + ' ' + (mm - 6) + ' Q' + x + ' ' + mm + ' ' + (x + d * 7) + ' ' + mm + ' Q' + x + ' ' + mm + ' ' + x + ' ' + (mm + 6) + ' L' + x + ' ' + (y2 - r) + ' Q' + x + ' ' + y2 + ' ' + (x - d * r) + ' ' + y2, fill: 'none', stroke: 'var(--ink)', 'stroke-width': 1.5 }, p);
      texLabel(p, x + d * 14, mm + 5, label, { size: 14, color: '#5E5850', anchor: side === 'left' ? 'end' : 'start', w: 140 });
    }
  }
  function contrast(fill) {
    return '#111';
  }
  function matrix(p, x, y, rows, cols, cw, ch, fill, vals, o) {
    o = o || {};
    var g = el('g', {}, p), cells = [], txt = [];
    for (var r = 0; r < rows; r++) {
      cells.push([]); txt.push([]);
      for (var c = 0; c < cols; c++) {
        var rc = el('rect', { x: x + c * cw, y: y + r * ch, width: cw, height: ch, fill: fill, stroke: '#111', 'stroke-width': 1, 'class': o.hit ? 'hit' : '' }, g);
        cells[r].push(rc);
        if (o.hit) (function (rr, cc) { rc.addEventListener('click', function () { o.hit(rr, cc); }); })(r, c);
        if (vals) {
          var t = el('text', { x: x + c * cw + cw / 2, y: y + r * ch + ch / 2 + 4.5, 'class': 'cell', fill: contrast(fill), 'pointer-events': 'none' }, g, vals[r][c]);
          txt[r].push(t);
        }
      }
    }
    el('rect', { x: x, y: y, width: cols * cw, height: rows * ch, fill: 'none', stroke: fill, 'stroke-width': 1.8 }, g);
    return { g: g, cells: cells, txt: txt, x: x, y: y, cw: cw, ch: ch, rows: rows, cols: cols };
  }
  function rowRing(p, m) {
    return el('rect', { x: m.x - 3, width: m.cols * m.cw + 6, height: m.ch + 6, rx: 4, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 2.4, 'pointer-events': 'none' }, p);
  }
  function colRing(p, m) {
    return el('rect', { y: m.y - 3, width: m.cw + 6, height: m.rows * m.ch + 6, rx: 4, fill: 'none', stroke: 'var(--blue)', 'stroke-width': 2.4, 'pointer-events': 'none' }, p);
  }
  function cellRing(p, m) {
    return el('rect', { width: m.cw + 6, height: m.ch + 6, rx: 4, fill: 'none', stroke: '#D83BB9', 'stroke-width': 2.6, 'pointer-events': 'none' }, p);
  }
  function rowLabels(p, m, x) {
    W.forEach(function (w, i) { el('text', { x: x, y: m.y + i * m.ch + m.ch / 2 + 5, 'text-anchor': 'end', 'font-size': 14, 'class': 'ink' }, p, w); });
  }
  function colLabels(p, m, y) {
    W.forEach(function (w, i) { el('text', { x: m.x + i * m.cw + m.cw / 2, y: y, 'text-anchor': 'middle', 'font-size': 12.5, 'class': 'ink' }, p, w); });
  }
  function pick(r, c) { sel = r; if (c != null) col = c; render(); }

  // ---- A: проекции ----
  var proj = [], ringsA = [];
  [['Q', F.q, Q, 'Queries'], ['K', F.k, K, 'Keys'], ['V', F.v, V, 'Values']].forEach(function (spec, r) {
    var n = spec[0], fill = spec[1], vals = spec[2], title = spec[3];
    var y = 70 + r * 196, ch = 20;
    var X = matrix(gA, 190, y, 6, 6, 28, ch, F.x, null, { hit: function (i) { pick(i); } });
    name(gA, 274, y + 68, 'X', '', null, 26);
    var Wm = matrix(gA, 388, y, 6, 4, 26, ch, fill, null);
    name(gA, 440, y + 68, 'W', n.toLowerCase(), null, 24);
    el('text', { x: 530, y: y + 70, 'text-anchor': 'middle', 'font-size': 30, 'class': 'ink' }, gA, '=');
    var R = matrix(gA, 580, y, 6, 4, 34, ch, fill, vals, { hit: function (i) { pick(i); } });
    el('text', { x: 752, y: y + 66, 'font-size': 19, 'font-weight': 700, 'class': 'ink' }, gA, title);
    name(gA, 760, y + 94, n, '', null, 20, 'start');
    rowLabels(gA, X, 180);
    ringsA.push([rowRing(gA, X), rowRing(gA, R)]);
    proj.push({ X: X, Wm: Wm, R: R });
  });
  brace(gA, 190, 358, 52, '$d = 6$ (input)');
  brace(gA, 388, 492, 52, '$d_k = d_v = 4$');
  brace(gA, 580, 716, 52, '$d_k = d_v = 4$');
  el('text', { x: 180, y: 58, 'text-anchor': 'end', 'class': 'lab' }, gA, 'rows = tokens');

  // ---- B: Q · Kᵀ = S ----
  var qB = matrix(gB, 90, 150, 6, 4, 32, 30, F.q, Q, { hit: function (i) { pick(i); } });
  rowLabels(gB, qB, 82); name(gB, 154, 355, 'Q');
  var kT = K[0].map(function (_, d) { return K.map(function (k) { return k[d]; }); });
  var kB = matrix(gB, 250, 150, 4, 6, 44, 30, F.k, kT, { hit: function (r, c) { pick(sel, c); } });
  colLabels(gB, kB, 140); name(gB, 382, 300, 'K', '', 'T');
  el('text', { x: 538, y: 246, 'text-anchor': 'middle', 'font-size': 30, 'class': 'ink' }, gB, '=');
  var sB = matrix(gB, 616, 150, 6, 6, 52, 30, F.s, S, { hit: function (r, c) { pick(r, c); } });
  colLabels(gB, sB, 140); rowLabels(gB, sB, 608); name(gB, 772, 355, 'S', '', '');
  brace(gB, 616, 928, 112, 'keys: 6 tokens');
  brace(gB, 150, 330, 940, 'queries: 6', 'right');
  brace(gB, 90, 218, 112, '$d_k = 4$');
  brace(gB, 250, 514, 112, 'tokens: 6');
  var rQB = rowRing(gB, qB), rSB = rowRing(gB, sB), cKB = colRing(gB, kB), cSB = cellRing(gB, sB);
  var bNote = texLabel(gB, 616, 400, '', { size: 16, color: '#C29E08', weight: 700, anchor: 'start', w: 460 });

  // ---- C: softmax(S/√d_k) · V = O ----
  var aTxt = A.map(function (r) { return r.map(f2); });
  var aC = matrix(gC, 110, 190, 6, 6, 54, 30, F.a, aTxt, { hit: function (i) { pick(i); } });
  rowLabels(gC, aC, 74); colLabels(gC, aC, 180);
  el('path', { d: 'M100 178 Q84 280 100 382', fill: 'none', stroke: 'var(--ink)', 'stroke-width': 2 }, gC);
  el('path', { d: 'M444 178 Q460 280 444 382', fill: 'none', stroke: 'var(--ink)', 'stroke-width': 2 }, gC);
  texLabel(gC, 272, 132, '$\\operatorname{softmax}(S/\\sqrt{4})$ over rows', { size: 18, weight: 700, w: 320 });
  texLabel(gC, 272, 410, '$A$: weights, each row adds up to 1', { size: 15, color: '#5E5850', w: 320 });
  el('text', { x: 486, y: 286, 'text-anchor': 'middle', 'font-size': 26, 'class': 'ink' }, gC, '·');
  var vC = matrix(gC, 512, 190, 6, 4, 32, 30, F.v, V);
  name(gC, 576, 410, 'V');
  el('text', { x: 684, y: 286, 'text-anchor': 'middle', 'font-size': 30, 'class': 'ink' }, gC, '=');
  var hC = matrix(gC, 720, 190, 6, 4, 56, 30, F.h, H.map(function (r) { return r.map(f2); }), { hit: function (i) { pick(i); } });
  rowLabels(gC, hC, 1020); name(gC, 832, 410, 'O');
  brace(gC, 720, 944, 150, '$d_v = 4$');
  brace(gC, 512, 640, 150, '$d_v = 4$');
  var rAC = rowRing(gC, aC), rHC = rowRing(gC, hC);

  // ---- D: цепочка форм ----
  var chain = [['X', '6 \\times d', F.x, 90, 60], ['Q,\\ K,\\ V', '6 \\times 4', F.q, 60, 60], ['S', '6 \\times 6', F.s, 90, 60], ['A', '6 \\times 6', F.a, 90, 60], ['O', '6 \\times 4', F.h, 60, 60]];
  var cx = 90;
  chain.forEach(function (spec, i) {
    var n = spec[0], d = spec[1], fill = spec[2], w = spec[3], h = 90;
    el('rect', { x: cx, y: 245, width: w, height: h, fill: fill, stroke: '#111', 'stroke-width': 1.6 }, gD);
    if (i === 1) {
      el('rect', { x: cx + 8, y: 253, width: w, height: h, fill: F.k, stroke: '#111', 'stroke-width': 1.6 }, gD);
      el('rect', { x: cx + 16, y: 261, width: w, height: h, fill: F.v, stroke: '#111', 'stroke-width': 1.6 }, gD);
    }
    texLabel(gD, cx + w / 2 + (i === 1 ? 8 : 0), 400, '$' + n + '$', { size: 20, w: 110 });
    texLabel(gD, cx + w / 2 + (i === 1 ? 8 : 0), 424, '$' + d + '$', { size: 15, color: '#5E5850', w: 110 });
    var lbl = ['', '\\cdot\\, W_q,\\ W_k,\\ W_v', 'QK^{\\top}', '\\operatorname{softmax}(\\cdot/\\sqrt{4})', 'AV'][i + 1];
    if (i < 4) {
      var x1 = cx + w + (i === 1 ? 30 : 14), x2 = x1 + 100;
      el('line', { x1: x1, y1: 290, x2: x2, y2: 290, stroke: 'var(--ink)', 'stroke-width': 1.8, 'marker-end': 'url(#sam-arr)' }, gD);
      texLabel(gD, (x1 + x2) / 2, 278, '$' + lbl + '$', { size: 14.5, w: 170 });
      cx = x2 + 14;
    }
  });
  texLabel(gD, 540, 500, '$O = \\operatorname{softmax}(QK^{\\top}/\\sqrt{d_k})\\, V$', { size: 24, w: 600 });
  texLabel(gD, 540, 540, 'Row $i$ of the matrix $O$ is the same output vector $o_i$ of word $i$ that we built piece by piece', { size: 16, color: '#5E5850', w: 900 });

  // ---- stepper chrome (mirrors initStageScenes) ----
  progress.innerHTML = '';
  for (var t = 0; t < N; t++) progress.appendChild(document.createElement('i'));
  var ticks = Array.prototype.slice.call(progress.querySelectorAll('i'));

  var sb = function (b, s) { return inl(b + '_{' + (s.length > 1 || s === 'I' ? wtex(s) : s.toLowerCase()) + '}'); };
  var stageOf = [0, 1, 1, 2, 2, 3];
  var KICKERS = ['Step 1 · Q, K, V at once', 'Step 2 · scores S', 'Step 3 · one cell', 'Step 4 · softmax over rows', 'Step 5 · A · V = O', 'Step 6 · the whole formula'];

  function tw(w) { return wtex(w); }
  function trow(w) { return '\\text{row “' + w + '”}'; }
  function ft(x) { return f2(x).replace(',', '.'); }

  function place(ring, m, r, c) {
    if (r != null) ring.setAttribute('y', m.y + r * m.ch - 3);
    if (c != null) ring.setAttribute('x', m.x + c * m.cw - 3);
  }

  function setMath(tex) {
    if (!tex) { mathEl.hidden = true; mathEl.setAttribute('data-tex', ''); return; }
    mathEl.hidden = false;
    mathEl.setAttribute('data-tex', tex);
    mathEl.dataset.rendered = '1';
    if (window.katex) {
      try { window.katex.render(tex.replace(/(\d),(\d\d)/g, '$1.$2'), mathEl, { throwOnError: false, displayMode: true, strict: 'ignore' }); }
      catch (e) { mathEl.textContent = tex; }
    } else {
      mathEl.textContent = tex;
    }
  }

  function render() {
    var st = step, w = W[sel], we = esc(w), cw = W[col], ce = esc(cw);
    groups.forEach(function (g, i) {
      var on = stageOf[st] === i;
      g.style.opacity = on ? 1 : 0;
      g.style.visibility = on ? 'visible' : 'hidden';
    });
    ringsA.forEach(function (pair, r) { place(pair[0], proj[r].X, sel); place(pair[1], proj[r].R, sel); });
    place(rQB, qB, sel); place(rSB, sB, sel); place(cKB, kB, null, col); place(cSB, sB, sel, col);
    cKB.style.opacity = st === 2 ? 1 : 0;
    cSB.style.opacity = st === 2 ? 1 : 0;
    rSB.style.opacity = 1;
    bNote.set(st === 2
      ? '$s_{' + tw(w) + ',\\,' + tw(cw) + '} = q \\cdot k = ' + Q[sel].map(function (v, i) { return v + '\\cdot ' + K[col][i]; }).join(' + ') + ' = ' + S[sel][col] + '$'
      : '');
    place(rAC, aC, sel); place(rHC, hC, sel);
    [vC.g, hC.g].forEach(function (g) { g.style.opacity = st === 3 ? 0.15 : 1; });
    buttons.forEach(function (b, j) { b.setAttribute('aria-pressed', String(j === sel)); });
    wordRow.style.visibility = st === 5 ? 'hidden' : 'visible';

    var T = [
      ['Q, K, V in one multiplication',
       'The rows of X are the input vectors of all six tokens. Multiplying X by ' + sb('W', 'Q') + ', ' + sb('W', 'K') + ' and ' + sb('W', 'V') + ', we get all queries, keys, and values at once. The highlighted row is the token “' + we + '”: it holds exactly ' + sb('q', w) + ', ' + sb('k', w) + ' and ' + sb('v', w) + ' from the diagram about projections.',
       'Q = X W_q,\\quad K = X W_k,\\quad V = X W_v,\\quad (6 \\times d) \\cdot (d \\times 4) = 6 \\times 4'],
      ['All scores: ' + inl('QK^{\\top}'),
       'We transpose ' + inl('K') + ', so that the keys become columns, and multiply ' + inl('Q') + ' by ' + inl('K^{\\top}') + '. This gives a square 6 × 6 score matrix. The row “' + we + '” holds the six scores that we earlier computed for this word one at a time.',
       'S = Q K^{\\top},\\quad ' + trow(w) + ' = [\\,' + S[sel].join(' ;\\, ') + '\\,]'],
      ['One cell for one pair',
       'The cell at the intersection of the row “' + we + '” and the column “' + ce + '” is the dot product of ' + sb('q', w) + ' and ' + sb('k', cw) + '. Click any cell of ' + inl('S') + ' or a column of ' + inl('K^{\\top}') + ' to see how it is computed.',
       's_{' + tw(w) + ',\\,' + tw(cw) + '} = q_{' + tw(w) + '} \\cdot k_{' + tw(cw) + '} = \\mathbf{' + S[sel][col] + '}'],
      ['Softmax over rows',
       'We divide the whole matrix by ' + inl('\\sqrt{d_k} = 2') + ' and apply softmax to each row separately. This gives the weight matrix ' + inl('A') + ': the row “' + we + '” is the attention distribution of this word, and the row adds up to 1.',
       'A = \\operatorname{softmax}( S / \\sqrt{4} ),\\quad ' + trow(w) + ' = [\\,' + A[sel].map(ft).join(' ;\\, ') + '\\,]'],
      [inl('AV = O'),
       'We multiply the weights by ' + inl('V') + '. The row “' + we + '” of the matrix ' + inl('O') + ' is the weighted sum of the rows of ' + inl('V') + ' with the weights from the row of ' + inl('A') + ', that is, the output vector ' + sb('o', w) + '. The numbers match the diagram of the full computation.',
       'o_{' + tw(w) + '} = \\sum_{j} a_{' + tw(w) + ',\\,j}\\, v_{j} = [\\,' + H[sel].map(ft).join(' ;\\, ') + '\\,]'],
      ['The whole formula',
       'Three multiplications and a softmax replace the whole element-by-element computation. Sizes: from ' + inl('X') + ' (' + inl('6 \\times d') + ') we get ' + inl('Q,\\ K,\\ V') + ' (6 × 4), the scores and weights are 6 × 6, and the output ' + inl('O') + ' is again 6 × 4. This is why attention runs well on a GPU, but the 6 × 6 matrix grows quadratically with the sequence length.',
       'O = \\operatorname{softmax}\\!\\left( \\frac{Q K^{\\top}}{\\sqrt{d_k}} \\right) V']
    ][st];

    kicker.textContent = KICKERS[st];
    titleEl.innerHTML = T[0];
    textEl.innerHTML = T[1];
    renderInl(titleEl); renderInl(textEl);
    setMath(T[2]);

    ticks.forEach(function (tick, index) { tick.classList.toggle('done', index <= st); });
    counter.textContent = (st + 1) + ' of ' + N;
    prevBtn.disabled = st === 0;
    nextBtn.textContent = st === N - 1 ? 'Restart ↺' : 'Next →';
  }

  function move(delta) {
    var target = step + delta;
    if (target < 0) return;
    if (target >= N) target = 0;
    step = target;
    render();
  }

  buttons.forEach(function (b, j) { b.addEventListener('click', function () { pick(j); }); });
  prevBtn.addEventListener('click', function () { move(-1); });
  nextBtn.addEventListener('click', function () { move(1); });
  stage.addEventListener('keydown', function (event) {
    if (event.altKey || event.ctrlKey || event.metaKey) return;
    if (event.key === 'ArrowRight') { move(1); event.preventDefault(); }
    if (event.key === 'ArrowLeft') { move(-1); event.preventDefault(); }
  });
  // KaTeX is loaded with `defer`, so it may be missing on the first render.
  window.addEventListener('load', function () { render(); });
  if (!window.katex) {
    var tries = 0;
    var waitKatex = setInterval(function () {
      if (window.katex) { clearInterval(waitKatex); render(); }
      else if (++tries > 60) clearInterval(waitKatex);
    }, 100);
  }

  render();
})();
</script>

<p class="stage-hint">Click a word to select a row, or any cell of S to see how it is computed; use the buttons or the ← → keys to change steps.</p><div class="callout-blue">
<strong>Check on the running example:</strong> the row “I” of the matrix S is <code>(1, 4, 2, 2, 2, 1)</code>, the row of A is <code>(0.09, 0.39, 0.14, 0.14, 0.14, 0.09)</code>, and the row of O is <code>(0.23, 0.93, 0.58, 0.61)</code>. These are the same numbers we got element by element in Parts 7 and 8: the matrix form does not change the computation.
</div><div class="callout-red">
<strong>The price of parallelism:</strong> the matrices S and A have size n × n, where n is the sequence length. For 6 tokens this is 36 numbers, for 4096 almost 17 million per head. Memory and time grow quadratically, and this is the main limitation of self-attention on long texts.
</div><div class="callout-yellow">
<strong>What we left out:</strong> there is no causal mask here, so every word sees the whole sentence, as in an encoder. In the decoder of GPT-like models the cells of S above the diagonal are replaced with −∞ before softmax, so that a word cannot look into the future. Real transformers run several heads in parallel, each with its own W matrices.
</div><div class="callout">
<strong>Key point of this part:</strong> the whole of self-attention is written as <span class="math-inline" data-tex="O = \operatorname{softmax}(QK^{\top}/\sqrt{d_k})\,V"></span>: three matrix multiplications and a softmax over the rows, where row <span class="math-inline" data-tex="i"></span> of the matrix <span class="math-inline" data-tex="O"></span> gives the output <span class="math-inline" data-tex="o_i"></span> of word <span class="math-inline" data-tex="i"></span>.
</div>

<hr/>

<h2 id="attention-part-9">Part 10. Attention you can compute by hand</h2>
<p>
  The input is three tokens, each a vector of two numbers (the embeddings are set by hand). Each token is projected three times: into a query q, a key k, and a value v. The score <span class="math-inline" data-tex="s_{ij}"></span> tells how “interested” token <span class="math-inline" data-tex="i"></span> is in token <span class="math-inline" data-tex="j"></span>; softmax over a row turns the scores into attention weights, and the output of a token is the weighted sum of the values. Division by <span class="math-inline" data-tex="\sqrt{d_k}"></span> is already included in the scores here: <span class="math-inline" data-tex="S = QK^{\top}/\sqrt{d_k}"></span> and <span class="math-inline" data-tex="A = \operatorname{softmax}(S)"></span> (in Parts 7–9 the letter <span class="math-inline" data-tex="S"></span> meant the scores before division). For the task we take only the output of the first token &lt;CLS&gt;: a linear layer with two classes, softmax, and cross-entropy.
</p>
<div class="math-display" data-tex="X\in\mathbb{R}^{3\times2}\;\xrightarrow{\;W_q,\,W_k,\,W_v\;}\;Q,K,V\;\xrightarrow{\;QK^{\top}/\sqrt2\;}\;S\in\mathbb{R}^{3\times3}\;\xrightarrow{\;\mathrm{softmax}\;}\;A\;\xrightarrow{\;\cdot\,V\;}\;O\in\mathbb{R}^{3\times2}\;\xrightarrow{\;o_1,\,W_o,\,c\;}\;z\in\mathbb{R}^{2}\;\to\;p,\ L"></div>
<div aria-label="Architecture of one self-attention head" class="stage" id="stageArch" tabindex="0">
<div class="stage-figure">
<svg aria-label="The self-attention chain: input, projections, scores, softmax, mix, linear layer, softmax, loss" class="rnn-svg" id="ar-svg" role="img" viewbox="0 0 960 316">
<style>#ar-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ar-arrow" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"></path></marker></defs>
<text class="v-title" x="30" y="40">Eight blocks, parameters only in the yellow ones</text>
<text class="v-small" x="30" y="62">Blue: data, yellow: trainable operation, green: operations without parameters, red: loss.</text>
<g data-key="ar-x"><rect class="box-blue" height="150" rx="10" width="84" x="24" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 66.0 171)" x="66.0" y="171">Input</text><foreignObject x="26" y="246.82" width="80" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="X"></span> · 3×2</span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="66.0" y="284">3 tokens</text></g>
<g data-key="ar-qkv"><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="96"></rect><foreignObject x="154.5" y="103.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="V = XW_v"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="149"></rect><foreignObject x="154.5" y="156.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="Q = XW_q"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="202"></rect><foreignObject x="154.5" y="209.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="K = XW_k"></div></foreignObject><foreignObject x="134.5" y="246.82" width="109" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="W_q,\ W_k,\ W_v"></div></foreignObject><text class="v-tiny" text-anchor="middle" x="189" y="284">12 parameters</text><path class="edge-green" d="M108 171 L132 171" marker-end="url(#ar-arrow)"></path></g>
<g data-key="ar-s"><rect class="box-green" height="150" rx="10" width="86" x="276" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 319.0 171)" x="319.0" y="171">Scores</text><foreignObject x="279" y="246.82" width="80" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="S"></span> · 3×3</span></div></foreignObject><foreignObject x="283.5" y="266.68" width="71" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="QK^{\top}/\sqrt2"></div></foreignObject><path class="edge-green" d="M244 171 L274 171" marker-end="url(#ar-arrow)"></path><path class="edge-green" d="M244 224 L274 196" marker-end="url(#ar-arrow)"></path><foreignObject x="240" y="143.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="Q"></div></foreignObject><foreignObject x="236" y="222.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="K"></div></foreignObject></g>
<g data-key="ar-a"><rect class="box-green" height="150" rx="10" width="86" x="394" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 437.0 171)" x="437.0" y="171">Softmax</text><foreignObject x="397" y="246.82" width="80" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="A"></span> · 3×3</span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="437.0" y="284">over rows</text><path class="edge-green" d="M362 171 L392 171" marker-end="url(#ar-arrow)"></path><foreignObject x="359" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="S"></div></foreignObject></g>
<g data-key="ar-o"><rect class="box-green" height="150" rx="10" width="86" x="512" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 555.0 171)" x="555.0" y="171">Weighted sum</text><foreignObject x="524.5" y="246.82" width="61" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="O = AV"></div></foreignObject><text class="v-tiny" text-anchor="middle" x="555.0" y="284">0 parameters</text><path class="edge-green" d="M480 171 L510 171" marker-end="url(#ar-arrow)"></path><foreignObject x="477" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="A"></div></foreignObject><path class="edge-green" d="M244 118 L258 118 L258 82 L555 82 L555 94" marker-end="url(#ar-arrow)"></path><foreignObject x="315" y="56.82" width="182" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400"><span><span data-tex="V"></span> bypasses the scores</span></div></foreignObject></g>
<g data-key="ar-f"><rect class="box-yellow" height="150" rx="10" width="96" x="630" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 678.0 171)" x="678.0" y="171">Linear</text><foreignObject x="622.5" y="246.82" width="111" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="W_o"></span> · 2×2, <span data-tex="c"></span></span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="678.0" y="284">6 parameters</text><path class="edge-green" d="M598 171 L628 171" marker-end="url(#ar-arrow)"></path><foreignObject x="591" y="130.82" width="44" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_1"></div></foreignObject></g>
<g data-key="ar-p"><rect class="box-green" height="150" rx="10" width="80" x="758" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 798.0 171)" x="798.0" y="171">Softmax</text><foreignObject x="765.5" y="246.82" width="65" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="p"></span> · 2</span></div></foreignObject><text class="v-tiny" text-anchor="middle" x="798.0" y="284">0 parameters</text><path class="edge-green" d="M726 171 L756 171" marker-end="url(#ar-arrow)"></path><foreignObject x="723" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="ar-l"><rect class="box-red" height="150" rx="10" width="66" x="870" y="96"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 903.0 171)" x="903.0" y="171">Loss</text><foreignObject x="885" y="246.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="L"></div></foreignObject><text class="v-tiny" text-anchor="middle" x="903.0" y="284">positive</text><path class="edge-green" d="M838 171 L868 171" marker-end="url(#ar-arrow)"></path><foreignObject x="835" y="130.82" width="36" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p"></div></foreignObject></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="ar-x" data-on="ar-x"><div class="step-kicker">Step 1 · input</div><h4>Three tokens, two numbers each</h4><p>The rows of <span class="math-inline" data-tex="X"></span> are the embeddings of &lt;CLS&gt;, “film”, and “good”. This is the only data; the network computes everything else from it and from its own weights.</p></div>
<div class="step-panel" data-focus="ar-qkv" data-on="ar-x ar-qkv"><div class="step-kicker">Step 2 · projections</div><h4>Three views of one token</h4><p>Each row of <span class="math-inline" data-tex="X"></span> is multiplied by three 2×2 matrices: query <span class="math-inline" data-tex="Q=XW_q"></span>, key <span class="math-inline" data-tex="K=XW_k"></span>, value <span class="math-inline" data-tex="V=XW_v"></span>. There are 12 parameters here, shared by all tokens.</p></div>
<div class="step-panel" data-focus="ar-s" data-on="ar-qkv ar-s"><div class="step-kicker">Step 3 · scores</div><h4>Every query against every key</h4><p><span class="math-inline" data-tex="S=QK^{\top}/\sqrt2"></span> is a 3×3 matrix: row i is the token that looks, column j is the token being looked at. Division by <span class="math-inline" data-tex="\sqrt{d_k}"></span> keeps the scores from growing with the dimension.</p></div>
<div class="step-panel" data-focus="ar-a" data-on="ar-s ar-a"><div class="step-kicker">Step 4 · softmax</div><h4>Each row becomes a distribution</h4><p>Softmax is applied over rows: the weights <span class="math-inline" data-tex="a_{ij}"></span> are non-negative and add up to one in each row. Softmax has no parameters, but its output will be needed in backward.</p></div>
<div class="step-panel" data-focus="ar-o" data-on="ar-qkv ar-a ar-o"><div class="step-kicker">Step 5 · weighted sum</div><h4>The output of a token is a mix of values</h4><p><span class="math-inline" data-tex="o_i=\sum_j a_{ij}v_j"></span>. The bypass at the top shows that <span class="math-inline" data-tex="V"></span> takes no part in the scores and goes straight into the mix.</p></div>
<div class="step-panel" data-focus="ar-f" data-on="ar-o ar-f"><div class="step-kicker">Step 6 · linear layer</div><h4>CLS output → two logits</h4><p>Of the three rows of <span class="math-inline" data-tex="O"></span> the classifier needs only the first: <span class="math-inline" data-tex="z=o_1W_o+c"></span>. This adds 6 more parameters.</p></div>
<div class="step-panel" data-focus="ar-p" data-on="ar-f ar-p"><div class="step-kicker">Step 7 · softmax</div><h4>Two logits → two probabilities</h4><p>Exponential and normalization. The correct class is “positive”, the second one.</p></div>
<div class="step-panel" data-focus="ar-l" data-on="ar-x ar-qkv ar-s ar-a ar-o ar-f ar-p ar-l"><div class="step-kicker">Step 8 · loss</div><h4>The whole network becomes one number</h4><p>Cross-entropy reduces the distribution to a scalar <span class="math-inline" data-tex="L"></span>. The derivatives of all 18 parameters are taken with respect to it.</p></div>
</div>
</div>
<p class="stage-hint">Focus the scene and use the arrow keys to step through it.</p>
<div class="callout">
<strong>Eighteen parameters, one softmax in the middle.</strong> The projections hold 12 weights, the classifier 6; the scores, softmax, and weighted sum are not trained. Unlike convolution and RNNs, there is no window and no order here: any token can look at any other. Next we pass the sentence through the chain and bring the gradient back.
</div>
<hr/>

<h2 id="attention-part-10">Part 11. Forward in formulas</h2>
<p>
  First, the general form of each operation, without numbers. The projections are three matrix multiplications; the scores are pairwise dot products of queries and keys; softmax normalizes each row; the output is a weighted sum of the values; the classifier, softmax, and cross-entropy close the chain. All vectors here are rows, so the weight matrices stand on the right.
</p>
<div aria-label="Self-attention forward in formulas" class="stage" id="stageFF" tabindex="0">
<div class="stage-figure">
<svg aria-label="The self-attention chain: input, projections, scores, softmax, mix, linear layer, softmax, loss" class="rnn-svg" id="ff-svg" role="img" viewbox="0 0 960 254">
<style>#ff-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="ff-arrow" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"></path></marker></defs>
<text class="v-title" x="30" y="38">Forward: the formula of each block</text>
<g data-key="ff-x"><rect class="box-blue" height="150" rx="10" width="84" x="24" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 66.0 153)" x="66.0" y="153">Input</text></g>
<g data-key="ff-qkv"><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="78"></rect><foreignObject x="154.5" y="85.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="V = XW_v"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="131"></rect><foreignObject x="154.5" y="138.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="Q = XW_q"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="184"></rect><foreignObject x="154.5" y="191.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="K = XW_k"></div></foreignObject><path class="edge-green" d="M108 153 L132 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-s"><rect class="box-green" height="150" rx="10" width="86" x="276" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 319.0 153)" x="319.0" y="153">Scores</text><path class="edge-green" d="M244 153 L274 153" marker-end="url(#ff-arrow)"></path><path class="edge-green" d="M244 206 L274 178" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-a"><rect class="box-green" height="150" rx="10" width="86" x="394" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 437.0 153)" x="437.0" y="153">Softmax</text><path class="edge-green" d="M362 153 L392 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-o"><rect class="box-green" height="150" rx="10" width="86" x="512" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 555.0 153)" x="555.0" y="153">Weighted sum</text><path class="edge-green" d="M480 153 L510 153" marker-end="url(#ff-arrow)"></path><path class="edge-green" d="M244 100 L258 100 L258 64 L555 64 L555 76" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-f"><rect class="box-yellow" height="150" rx="10" width="96" x="630" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 678.0 153)" x="678.0" y="153">Linear</text><path class="edge-green" d="M598 153 L628 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-p"><rect class="box-green" height="150" rx="10" width="80" x="758" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 798.0 153)" x="798.0" y="153">Softmax</text><path class="edge-green" d="M726 153 L756 153" marker-end="url(#ff-arrow)"></path></g>
<g data-key="ff-l"><rect class="box-red" height="150" rx="10" width="66" x="870" y="78"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 903.0 153)" x="903.0" y="153">Loss</text><path class="edge-green" d="M838 153 L868 153" marker-end="url(#ff-arrow)"></path></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="ff-x" data-on="ff-x"><div class="step-kicker">Step 1 · input and parameters</div><h4>What is fixed during one forward</h4><div class="math-display" data-tex="X\in\mathbb{R}^{3\times2},\qquad W_q,\,W_k,\,W_v\in\mathbb{R}^{2\times2},\qquad W_o\in\mathbb{R}^{2\times2},\ c\in\mathbb{R}^{2}"></div><p>The matrix <span class="math-inline" data-tex="X"></span>, the three projections, and the classifier <span class="math-inline" data-tex="W_o,\,c"></span> do not change.</p></div>
<div class="step-panel" data-focus="ff-qkv" data-on="ff-x ff-qkv"><div class="step-kicker">Step 2 · projections</div><h4>Three matrix multiplications</h4><div class="math-display" data-tex="Q=XW_q,\quad K=XW_k,\quad V=XW_v\ \in\mathbb{R}^{3\times2}"></div><p>The same matrix is applied to each row, that is, to each token.</p></div>
<div class="step-panel" data-focus="ff-s" data-on="ff-qkv ff-s"><div class="step-kicker">Step 3 · scores</div><h4>Pairwise dot products</h4><div class="math-display" data-tex="S=\frac{QK^{\top}}{\sqrt{d_k}},\qquad s_{ij}=\frac{q_i\,k_j^{\top}}{\sqrt{d_k}},\qquad d_k=2"></div><p>Each cell is the dot product of one query and one key, divided by <span class="math-inline" data-tex="\sqrt{d_k}"></span>.</p></div>
<div class="step-panel" data-focus="ff-a" data-on="ff-s ff-a"><div class="step-kicker">Step 4 · softmax</div><h4>Normalizing the rows</h4><div class="math-display" data-tex="a_{ij}=\dfrac{e^{s_{ij}}}{\sum_{m}e^{s_{im}}}\quad(\text{over rows})"></div><p>The derivative of softmax is expressed through its own output <span class="math-inline" data-tex="A"></span>, which is why backward needs that matrix.</p></div>
<div class="step-panel" data-focus="ff-o" data-on="ff-qkv ff-a ff-o"><div class="step-kicker">Step 5 · mix</div><h4>Weighted sum of the values</h4><div class="math-display" data-tex="O=AV,\qquad o_i=\sum_{j}a_{ij}\,v_j"></div><p>A row of <span class="math-inline" data-tex="O"></span> is a convex combination of the rows of <span class="math-inline" data-tex="V"></span> with weights from the corresponding row of <span class="math-inline" data-tex="A"></span>.</p></div>
<div class="step-panel" data-focus="ff-f" data-on="ff-o ff-f"><div class="step-kicker">Step 6 · linear layer</div><h4>Take the CLS output</h4><div class="math-display" data-tex="z=o_1W_o+c\in\mathbb{R}^{2}"></div><p>The first row of <span class="math-inline" data-tex="O"></span> becomes the vector <span class="math-inline" data-tex="o_1"></span>, followed by an ordinary fully connected layer.</p></div>
<div class="step-panel" data-focus="ff-p" data-on="ff-f ff-p"><div class="step-kicker">Step 7 · softmax</div><h4>Logits → probabilities</h4><div class="math-display" data-tex="p_k=\dfrac{e^{z_k}}{\sum_j e^{z_j}}"></div><p>We subtract the maximum for stability and normalize the exponentials.</p></div>
<div class="step-panel" data-focus="ff-l" data-on="ff-x ff-qkv ff-s ff-a ff-o ff-f ff-p ff-l"><div class="step-kicker">Step 8 · loss</div><h4>Minus the logarithm of the correct probability</h4><div class="math-display" data-tex="L=-\log p_2,\qquad y=(0,\,1)\ (\text{class positive})"></div><p>The correct class is the second one; the closer <span class="math-inline" data-tex="p_2"></span> is to one, the smaller the loss.</p></div>
</div>
</div>
<p class="stage-hint">The formulas are given in general form; in the next part the same steps are done with concrete numbers.</p>
<div class="callout">
<strong>Six operations make up the whole forward pass.</strong> The projections and the classifier are linear operations with parameters; the scores are a bilinear form without parameters; softmax and cross-entropy are fixed nonlinearities. Backward will go through this chain from right to left, and <span class="math-inline" data-tex="V"></span> will have its own short path.
</div>
<h3>The same forward, element by element</h3>
<p>The same full run, but element by element: <span class="math-inline" data-tex="x_{i,j}"></span> instead of numbers. One matrix row is one token. The current step is shown at the top; “Next” adds the next matrix.</p>
<div aria-label="The same forward, element by element" class="stage" id="stageSF" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention forward element by element" class="rnn-svg" id="sf-svg" role="img" viewbox="0 0 960 510">
<style>#sf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sf-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="24.0" y="16"></rect><foreignObject x="43.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input <span data-tex="X"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="139.0" y="16"></rect><foreignObject x="153" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="Q,\ K,\ V"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="254.0" y="16"></rect><foreignObject x="267" y="18.68" width="81" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>scores <span data-tex="S"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="369.0" y="16"></rect><foreignObject x="375" y="18.68" width="95" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>attention <span data-tex="A"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="484.0" y="16"></rect><foreignObject x="500.5" y="18.68" width="74" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>output <span data-tex="O"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="599.0" y="16"></rect><foreignObject x="624.5" y="18.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="o_1 \to z"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="714.0" y="16"></rect><foreignObject x="723.5" y="18.68" width="88" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>softmax <span data-tex="p"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="829.0" y="16"></rect><foreignObject x="848.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="L"></span></span></div></foreignObject><foreignObject x="30" y="44.68" width="900" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>the whole forward, element by element: <span data-tex="X \to Q, K, V \to S \to A \to O \to o_1 \to z \to p \to L"></span></span></div></foreignObject>
<g data-key="sf-m0" data-only="1"><rect fill="#3576C0" fill-opacity="0.1" height="114" width="96" x="70" y="175"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="118" x2="118" y1="175" y2="289"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="70" x2="166" y1="213" y2="213"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="70" x2="166" y1="251" y2="251"></line><path d="M 69 170 L 63 170 L 63 294 L 69 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><path d="M 167 170 L 173 170 L 173 294 L 167 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><foreignObject x="63" y="179.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{1,1}"></div></foreignObject><foreignObject x="111" y="179.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{1,2}"></div></foreignObject><foreignObject x="63" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{2,1}"></div></foreignObject><foreignObject x="111" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{2,2}"></div></foreignObject><foreignObject x="63" y="255.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{3,1}"></div></foreignObject><foreignObject x="111" y="255.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="x_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="118.0" y="161">3 × 2</text><foreignObject x="75" y="290.46" width="86" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span> · 3×2</span></div></foreignObject><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="198">&lt;CLS&gt;</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="236">film</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="274">good</text></g>
<g data-key="sf-a1" data-only="1"><path d="M176 232 L200 126" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 232" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 338" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m1" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="72" width="96" x="210" y="90"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="258" x2="258" y1="90" y2="162"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="114" y2="114"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="138" y2="138"></line><path d="M 209 85 L 203 85 L 203 167 L 209 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 85 L 313 85 L 313 167 L 307 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="203" y="87.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{1,1}"></div></foreignObject><foreignObject x="251" y="87.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{1,2}"></div></foreignObject><foreignObject x="203" y="111.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{2,1}"></div></foreignObject><foreignObject x="251" y="111.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{2,2}"></div></foreignObject><foreignObject x="203" y="135.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{3,1}"></div></foreignObject><foreignObject x="251" y="135.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="q_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="76"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="184"></text><foreignObject x="202" y="58.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="Q = XW_q"></span> · 3×2</span></div></foreignObject><rect fill="#73B222" fill-opacity="0.1" height="72" width="96" x="210" y="196"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="258" x2="258" y1="196" y2="268"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="220" y2="220"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="244" y2="244"></line><path d="M 209 191 L 203 191 L 203 273 L 209 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 191 L 313 191 L 313 273 L 307 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="203" y="193.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{1,1}"></div></foreignObject><foreignObject x="251" y="193.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{1,2}"></div></foreignObject><foreignObject x="203" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{2,1}"></div></foreignObject><foreignObject x="251" y="217.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{2,2}"></div></foreignObject><foreignObject x="203" y="241.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{3,1}"></div></foreignObject><foreignObject x="251" y="241.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="k_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="182"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="290"></text><foreignObject x="202" y="164.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="K = XW_k"></span> · 3×2</span></div></foreignObject><rect fill="#73B222" fill-opacity="0.1" height="72" width="96" x="210" y="302"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="258" x2="258" y1="302" y2="374"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="326" y2="326"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="210" x2="306" y1="350" y2="350"></line><path d="M 209 297 L 203 297 L 203 379 L 209 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 297 L 313 297 L 313 379 L 307 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="203" y="299.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{1,1}"></div></foreignObject><foreignObject x="251" y="299.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{1,2}"></div></foreignObject><foreignObject x="203" y="323.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{2,1}"></div></foreignObject><foreignObject x="251" y="323.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{2,2}"></div></foreignObject><foreignObject x="203" y="347.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{3,1}"></div></foreignObject><foreignObject x="251" y="347.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="v_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="288"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="396"></text><foreignObject x="202" y="270.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="V = XW_v"></span> · 3×2</span></div></foreignObject></g>
<g data-key="sf-a2" data-only="1"><path d="M316 126 L392 160" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M316 232 L392 200" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m2" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="114" width="144" x="400" y="122"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="448" x2="448" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="496" x2="496" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="400" x2="544" y1="160" y2="160"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="400" x2="544" y1="198" y2="198"></line><path d="M 399 117 L 393 117 L 393 241 L 399 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 545 117 L 551 117 L 551 241 L 545 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="393" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{1,1}"></div></foreignObject><foreignObject x="441" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{1,2}"></div></foreignObject><foreignObject x="489" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{1,3}"></div></foreignObject><foreignObject x="393" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{2,1}"></div></foreignObject><foreignObject x="441" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{2,2}"></div></foreignObject><foreignObject x="489" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{2,3}"></div></foreignObject><foreignObject x="393" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{3,1}"></div></foreignObject><foreignObject x="441" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{3,2}"></div></foreignObject><foreignObject x="489" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="s_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="472.0" y="108">3 × 3</text><foreignObject x="422.5" y="237.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="S = QK^{\top}/\sqrt2"></div></foreignObject></g>
<g data-key="sf-a3" data-only="1"><path d="M552 179 L592 179" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m3" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="114" width="144" x="600" y="122"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="648" x2="648" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="696" x2="696" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="600" x2="744" y1="160" y2="160"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="600" x2="744" y1="198" y2="198"></line><path d="M 599 117 L 593 117 L 593 241 L 599 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 745 117 L 751 117 L 751 241 L 745 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="593" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{1,1}"></div></foreignObject><foreignObject x="641" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{1,2}"></div></foreignObject><foreignObject x="689" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{1,3}"></div></foreignObject><foreignObject x="593" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{2,1}"></div></foreignObject><foreignObject x="641" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{2,2}"></div></foreignObject><foreignObject x="689" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{2,3}"></div></foreignObject><foreignObject x="593" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{3,1}"></div></foreignObject><foreignObject x="641" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{3,2}"></div></foreignObject><foreignObject x="689" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="a_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="672.0" y="108">3 × 3</text><foreignObject x="605" y="237.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="A = \operatorname{softmax}(S)"></div></foreignObject></g>
<g data-key="sf-a4" data-only="1"><path d="M752 179 L792 179" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-vb" data-only="1"><path d="M320 338 L888 338 L888 248" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="470.5" y="312.68" width="259" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#73B222;font-weight:400"><span><span data-tex="V"></span> goes into the mix <span data-tex="O = AV"></span> past the scores</span></div></foreignObject></g>
<g data-key="sf-m4" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="114" width="96" x="800" y="122"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="848" x2="848" y1="122" y2="236"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="800" x2="896" y1="160" y2="160"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="800" x2="896" y1="198" y2="198"></line><path d="M 799 117 L 793 117 L 793 241 L 799 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 897 117 L 903 117 L 903 241 L 897 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="793" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,1}"></div></foreignObject><foreignObject x="841" y="126.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,2}"></div></foreignObject><foreignObject x="793" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{2,1}"></div></foreignObject><foreignObject x="841" y="164.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{2,2}"></div></foreignObject><foreignObject x="793" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{3,1}"></div></foreignObject><foreignObject x="841" y="202.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="848.0" y="108">3 × 2</text><foreignObject x="815.5" y="237.46" width="65" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="O = AV"></div></foreignObject><rect fill="none" height="38" stroke="#73B222" stroke-width="2.2" width="96" x="800" y="122"></rect></g>
<g data-key="sf-c1" data-only="1"><path d="M904 179 L936 179 L936 390 L20 390 L20 439 L50 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m5" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="38" width="96" x="60" y="420"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="108" x2="108" y1="420" y2="458"></line><path d="M 59 415 L 53 415 L 53 463 L 59 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 157 415 L 163 415 L 163 463 L 157 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="53" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,1}"></div></foreignObject><foreignObject x="101" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="o_{1,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="406">1 × 2</text><foreignObject x="21" y="459.46" width="174" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="o_1"></span> = row 1 of <span data-tex="O"></span></span></div></foreignObject></g>
<g data-key="sf-a5" data-only="1"><path d="M164 439 L222 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m6" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="38" width="96" x="230" y="420"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="278" x2="278" y1="420" y2="458"></line><path d="M 229 415 L 223 415 L 223 463 L 229 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 327 415 L 333 415 L 333 463 L 327 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="223" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><foreignObject x="271" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="278.0" y="406">1 × 2</text><foreignObject x="228.5" y="459.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="z = o_1 W_o + c"></div></foreignObject></g>
<g data-key="sf-a6" data-only="1"><path d="M334 439 L392 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m7" data-only="1"><rect fill="#73B222" fill-opacity="0.1" height="38" width="96" x="400" y="420"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="448" x2="448" y1="420" y2="458"></line><path d="M 399 415 L 393 415 L 393 463 L 399 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 497 415 L 503 415 L 503 463 L 497 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><foreignObject x="393" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{1}"></div></foreignObject><foreignObject x="441" y="424.42" width="62" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="p_{2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="448.0" y="406">1 × 2</text><foreignObject x="381" y="459.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="p = \operatorname{softmax}(z)"></div></foreignObject></g>
<g data-key="sf-a7" data-only="1"><path d="M504 439 L562 439" fill="none" marker-end="url(#sf-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="sf-m8" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="38" width="80" x="570" y="420"></rect><path d="M 569 415 L 563 415 L 563 463 L 569 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 651 415 L 657 415 L 657 463 L 651 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="587.5" y="418.98" width="45" height="37" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="L"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="610.0" y="406">loss</text><foreignObject x="569" y="459.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="L = -\log p_2"></div></foreignObject></g>
<g data-key="sf-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="22.0" y="14"></rect></g>
<g data-key="sf-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="137.0" y="14"></rect></g>
<g data-key="sf-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="252.0" y="14"></rect></g>
<g data-key="sf-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="367.0" y="14"></rect></g>
<g data-key="sf-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="482.0" y="14"></rect></g>
<g data-key="sf-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="597.0" y="14"></rect></g>
<g data-key="sf-tab6" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="712.0" y="14"></rect></g>
<g data-key="sf-tab7" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="827.0" y="14"></rect></g>
<g data-key="sf-f0" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="64" y="169"></rect></g>
<g data-key="sf-f1" data-only="1"><rect fill="none" height="320" rx="8" stroke="#D83BB9" stroke-width="2.6" width="132" x="196" y="66"></rect></g>
<g data-key="sf-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="394" y="116"></rect></g>
<g data-key="sf-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="594" y="116"></rect></g>
<g data-key="sf-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="794" y="116"></rect></g>
<g data-key="sf-f5" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="414"></rect><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="224" y="414"></rect></g>
<g data-key="sf-f6" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="394" y="414"></rect></g>
<g data-key="sf-f7" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="92" x="564" y="414"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="sf-f0" data-on="sf-m0 sf-tab0 sf-f0"><div class="step-kicker">Step 1 · input</div><h4>The matrix <span class="math-inline" data-tex="X"></span> (symbolic)</h4><p>Three tokens, two numbers each: <span class="math-inline" data-tex="x_{i,j}"></span> is coordinate j of token i.</p></div>
<div class="step-panel" data-focus="sf-f1" data-on="sf-m0 sf-a1 sf-m1 sf-tab1 sf-f1"><div class="step-kicker">Step 2 · projections</div><h4><span class="math-inline" data-tex="X \to Q,\ K,\ V"></span></h4><p><span class="math-inline" data-tex="q_{i,j}=\sum_m x_{i,m}W^{q}_{m,j}"></span>, and likewise for <span class="math-inline" data-tex="k"></span> and <span class="math-inline" data-tex="v"></span>. Three matrices of the same shape 3×2.</p></div>
<div class="step-panel" data-focus="sf-f2" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-tab2 sf-f2"><div class="step-kicker">Step 3 · scores</div><h4><span class="math-inline" data-tex="Q,\ K \to S"></span></h4><p><span class="math-inline" data-tex="s_{i,j}=\tfrac{1}{\sqrt2}\sum_m q_{i,m}k_{j,m}"></span>: a row of Q times a row of K. The output is 3×3.</p></div>
<div class="step-panel" data-focus="sf-f3" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-tab3 sf-f3"><div class="step-kicker">Step 4 · softmax</div><h4><span class="math-inline" data-tex="S \to A"></span></h4><p><span class="math-inline" data-tex="a_{i,j}=\dfrac{e^{s_{i,j}}}{\sum_m e^{s_{i,m}}}"></span> over rows. The shape does not change.</p></div>
<div class="step-panel" data-focus="sf-f4" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-tab4 sf-f4"><div class="step-kicker">Step 5 · mix</div><h4><span class="math-inline" data-tex="A,\ V \to O"></span></h4><p><span class="math-inline" data-tex="o_{i,m}=\sum_j a_{i,j}v_{j,m}"></span>. The dashed line shows the values that bypassed the scores. The green frame marks the CLS row.</p></div>
<div class="step-panel" data-focus="sf-f5" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-c1 sf-m5 sf-a5 sf-m6 sf-tab5 sf-f5"><div class="step-kicker">Step 6 · classifier</div><h4><span class="math-inline" data-tex="O \to o_1 \to z"></span></h4><p>We take the first row of <span class="math-inline" data-tex="O"></span>; the logit is <span class="math-inline" data-tex="z_k=\sum_m o_{1,m}W^{o}_{m,k}+c_k"></span>.</p></div>
<div class="step-panel" data-focus="sf-f6" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-c1 sf-m5 sf-a5 sf-m6 sf-a6 sf-m7 sf-tab6 sf-f6"><div class="step-kicker">Step 7 · softmax</div><h4><span class="math-inline" data-tex="z \to p"></span></h4><p><span class="math-inline" data-tex="p_k=\dfrac{e^{z_k}}{\sum_j e^{z_j}}"></span>: the logits become probabilities.</p></div>
<div class="step-panel" data-focus="sf-f7" data-on="sf-m0 sf-a1 sf-m1 sf-a2 sf-m2 sf-a3 sf-m3 sf-a4 sf-vb sf-m4 sf-c1 sf-m5 sf-a5 sf-m6 sf-a6 sf-m7 sf-a7 sf-m8 sf-tab7 sf-f7"><div class="step-kicker">Step 8 · loss</div><h4><span class="math-inline" data-tex="p \to L"></span></h4><p><span class="math-inline" data-tex="L=-\log p_2"></span>. The whole network becomes one number.</p></div>
</div>
</div>
<hr/>

<h2 id="attention-part-11">Part 12. Forward in numbers</h2>
<p>
  Now the same operations on our sentence. The parameters are small and set by hand; the model is not trained. Watch the first row of <span class="math-inline" data-tex="A"></span>: it is the attention distribution of the token &lt;CLS&gt;. It looks at itself with weight 0.412, at “film” with weight 0.345, and at “good” with weight 0.243. Only this row reaches the loss, so it is highlighted in green.
</p>
<div aria-label="Forward pass numbers" class="stage numeric-stage" id="stageFN" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention forward pass numbers" class="rnn-svg" id="fn-svg" role="img" viewbox="0 0 960 510">
<style>#fn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="fn-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#73B222"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="24.0" y="16"></rect><foreignObject x="43.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>input <span data-tex="X"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="139.0" y="16"></rect><foreignObject x="153" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="Q,\ K,\ V"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="254.0" y="16"></rect><foreignObject x="267" y="18.68" width="81" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>scores <span data-tex="S"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="369.0" y="16"></rect><foreignObject x="375" y="18.68" width="95" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>attention <span data-tex="A"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="484.0" y="16"></rect><foreignObject x="500.5" y="18.68" width="74" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>output <span data-tex="O"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="599.0" y="16"></rect><foreignObject x="624.5" y="18.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="o_1 \to z"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="714.0" y="16"></rect><foreignObject x="723.5" y="18.68" width="88" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>softmax <span data-tex="p"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="107.0" x="829.0" y="16"></rect><foreignObject x="848.5" y="18.68" width="68" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>loss <span data-tex="L"></span></span></div></foreignObject><foreignObject x="207.5" y="44.68" width="545" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>each step adds a matrix; row: token, dashes: the path of <span data-tex="V"></span> around the scores</span></div></foreignObject>
<g data-key="fn-m0" data-only="1"><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="70" y="175"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="118" y="175"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="70" y="213"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="118" y="213"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="70" y="251"></rect><rect fill="#EAF2FA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="118" y="251"></rect><path d="M 69 170 L 63 170 L 63 294 L 69 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><path d="M 167 170 L 173 170 L 173 294 L 167 294" fill="none" stroke="#3576C0" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="94.0" y="198.1">1.0</text><text fill="#111" font-size="12" text-anchor="middle" x="142.0" y="198.1">0.0</text><text fill="#111" font-size="12" text-anchor="middle" x="94.0" y="236.1">0.0</text><text fill="#111" font-size="12" text-anchor="middle" x="142.0" y="236.1">1.0</text><text fill="#111" font-size="12" text-anchor="middle" x="94.0" y="274.1">1.0</text><text fill="#111" font-size="12" text-anchor="middle" x="142.0" y="274.1">−1.0</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="118.0" y="161">3 × 2</text><foreignObject x="75" y="290.46" width="86" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="X"></span> · 3×2</span></div></foreignObject><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="198">&lt;CLS&gt;</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="236">film</text><text fill="#5E5850" font-size="12" text-anchor="end" x="58" y="274">good</text></g>
<g data-key="fn-a1" data-only="1"><path d="M176 232 L200 126" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 232" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M176 232 L200 338" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m1" data-only="1"><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="90"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="90"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="114"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="114"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="138"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="138"></rect><path d="M 209 85 L 203 85 L 203 167 L 209 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 85 L 313 85 L 313 167 L 307 167" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="106.1">1.000</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="106.1">0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="130.1">−0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="130.1">1.000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="154.1">1.500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="154.1">−0.500</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="76"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="184"></text><foreignObject x="202" y="58.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="Q = XW_q"></span> · 3×2</span></div></foreignObject><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="196"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="196"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="220"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="220"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="244"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="244"></rect><path d="M 209 191 L 203 191 L 203 273 L 209 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 191 L 313 191 L 313 273 L 307 273" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="212.1">0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="212.1">1.000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="236.1">1.000</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="236.1">−0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="260.1">−0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="260.1">1.500</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="182"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="290"></text><foreignObject x="202" y="164.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="K = XW_k"></span> · 3×2</span></div></foreignObject><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="302"></rect><rect fill="#F4F3EF" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="302"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="326"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="326"></rect><rect fill="#E8F3DC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="210" y="350"></rect><rect fill="#FDECEC" height="24" stroke="#C9C2B8" stroke-width="1" width="48" x="258" y="350"></rect><path d="M 209 297 L 203 297 L 203 379 L 209 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 307 297 L 313 297 L 313 379 L 307 379" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="318.1">1.000</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="318.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="342.1">0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="342.1">1.000</text><text fill="#111" font-size="12" text-anchor="middle" x="234.0" y="366.1">0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="282.0" y="366.1">−1.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="258.0" y="288"></text><text fill="#111" font-size="14" font-weight="700" text-anchor="middle" x="258.0" y="396"></text><foreignObject x="202" y="270.82" width="112" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700"><span><span data-tex="V = XW_v"></span> · 3×2</span></div></foreignObject></g>
<g data-key="fn-a2" data-only="1"><path d="M316 126 L392 160" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path><path d="M316 232 L392 200" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m2" data-only="1"><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="496" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="160"></rect><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="496" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="198"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="198"></rect><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="496" y="198"></rect><path d="M 399 117 L 393 117 L 393 241 L 399 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 545 117 L 551 117 L 551 241 L 545 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="145.1">0.707</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="145.1">0.530</text><text fill="#111" font-size="12" text-anchor="middle" x="520.0" y="145.1">0.177</text><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="183.1">0.530</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="183.1">−0.707</text><text fill="#111" font-size="12" text-anchor="middle" x="520.0" y="183.1">1.237</text><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="221.1">0.177</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="221.1">1.237</text><text fill="#111" font-size="12" text-anchor="middle" x="520.0" y="221.1">−1.061</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="472.0" y="108">3 × 3</text><foreignObject x="422.5" y="237.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="S = QK^{\top}/\sqrt2"></div></foreignObject></g>
<g data-key="fn-a3" data-only="1"><path d="M552 179 L592 179" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m3" data-only="1"><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="600" y="122"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="648" y="122"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="696" y="122"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="600" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="648" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="696" y="160"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="600" y="198"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="648" y="198"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="696" y="198"></rect><path d="M 599 117 L 593 117 L 593 241 L 599 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 745 117 L 751 117 L 751 241 L 745 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="624.0" y="145.1">0.412</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="145.1">0.345</text><text fill="#111" font-size="12" text-anchor="middle" x="720.0" y="145.1">0.243</text><text fill="#111" font-size="12" text-anchor="middle" x="624.0" y="183.1">0.301</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="183.1">0.087</text><text fill="#111" font-size="12" text-anchor="middle" x="720.0" y="183.1">0.611</text><text fill="#111" font-size="12" text-anchor="middle" x="624.0" y="221.1">0.239</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="221.1">0.691</text><text fill="#111" font-size="12" text-anchor="middle" x="720.0" y="221.1">0.069</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="672.0" y="108">3 × 3</text><foreignObject x="605" y="237.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="A = \operatorname{softmax}(S)"></div></foreignObject></g>
<g data-key="fn-a4" data-only="1"><path d="M752 179 L792 179" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-vb" data-only="1"><path d="M320 338 L888 338 L888 248" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="470.5" y="312.68" width="259" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#73B222;font-weight:400"><span><span data-tex="V"></span> goes into the mix <span data-tex="O = AV"></span> past the scores</span></div></foreignObject></g>
<g data-key="fn-m4" data-only="1"><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="800" y="122"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="848" y="122"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="800" y="160"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="848" y="160"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="800" y="198"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="848" y="198"></rect><path d="M 799 117 L 793 117 L 793 241 L 799 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 897 117 L 903 117 L 903 241 L 897 241" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="824.0" y="145.1">0.706</text><text fill="#111" font-size="12" text-anchor="middle" x="872.0" y="145.1">0.103</text><text fill="#111" font-size="12" text-anchor="middle" x="824.0" y="183.1">0.651</text><text fill="#111" font-size="12" text-anchor="middle" x="872.0" y="183.1">−0.524</text><text fill="#111" font-size="12" text-anchor="middle" x="824.0" y="221.1">0.620</text><text fill="#111" font-size="12" text-anchor="middle" x="872.0" y="221.1">0.622</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="848.0" y="108">3 × 2</text><foreignObject x="815.5" y="237.46" width="65" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="O = AV"></div></foreignObject></g>
<g data-key="fn-c1" data-only="1"><path d="M904 179 L936 179 L936 390 L20 390 L20 439 L50 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m5" data-only="1"><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="420"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="420"></rect><path d="M 59 415 L 53 415 L 53 463 L 59 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 157 415 L 163 415 L 163 463 L 157 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="443.1">0.706</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="443.1">0.103</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="406">1 × 2</text><foreignObject x="21" y="459.46" width="174" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="o_1"></span> = row 1 of <span data-tex="O"></span></span></div></foreignObject></g>
<g data-key="fn-a5" data-only="1"><path d="M164 439 L222 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m6" data-only="1"><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="230" y="420"></rect><rect fill="#E8F3DC" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="278" y="420"></rect><path d="M 229 415 L 223 415 L 223 463 L 229 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 327 415 L 333 415 L 333 463 L 327 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="254.0" y="443.1">−0.250</text><text fill="#111" font-size="12" text-anchor="middle" x="302.0" y="443.1">0.302</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="278.0" y="406">1 × 2</text><foreignObject x="228.5" y="459.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="z = o_1 W_o + c"></div></foreignObject></g>
<g data-key="fn-a6" data-only="1"><path d="M334 439 L392 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m7" data-only="1"><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="400" y="420"></rect><rect fill="#CDEBAA" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="448" y="420"></rect><path d="M 399 415 L 393 415 L 393 463 L 399 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 497 415 L 503 415 L 503 463 L 497 463" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="424.0" y="443.1">0.365</text><text fill="#111" font-size="12" text-anchor="middle" x="472.0" y="443.1">0.635</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="448.0" y="406">1 × 2</text><foreignObject x="381" y="459.46" width="134" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="p = \operatorname{softmax}(z)"></div></foreignObject></g>
<g data-key="fn-a7" data-only="1"><path d="M504 439 L562 439" fill="none" marker-end="url(#fn-ar)" stroke="#73B222" stroke-width="2.2"></path></g>
<g data-key="fn-m8" data-only="1"><rect fill="#FDECEC" height="38" stroke="#C9C2B8" stroke-width="1" width="80" x="570" y="420"></rect><path d="M 569 415 L 563 415 L 563 463 L 569 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 651 415 L 657 415 L 657 463 L 651 463" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="610.0" y="443.1">0.4548</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="610.0" y="406">loss</text><foreignObject x="569" y="459.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="L = -\log p_2"></div></foreignObject></g>
<g data-key="fn-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="22.0" y="14"></rect></g>
<g data-key="fn-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="137.0" y="14"></rect></g>
<g data-key="fn-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="252.0" y="14"></rect></g>
<g data-key="fn-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="367.0" y="14"></rect></g>
<g data-key="fn-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="482.0" y="14"></rect></g>
<g data-key="fn-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="597.0" y="14"></rect></g>
<g data-key="fn-tab6" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="712.0" y="14"></rect></g>
<g data-key="fn-tab7" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="111.0" x="827.0" y="14"></rect></g>
<g data-key="fn-f0" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="64" y="169"></rect></g>
<g data-key="fn-f1" data-only="1"><rect fill="none" height="320" rx="8" stroke="#D83BB9" stroke-width="2.6" width="132" x="196" y="66"></rect></g>
<g data-key="fn-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="394" y="116"></rect></g>
<g data-key="fn-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="594" y="116"></rect></g>
<g data-key="fn-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="794" y="116"></rect></g>
<g data-key="fn-f5" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="414"></rect><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="224" y="414"></rect></g>
<g data-key="fn-f6" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="394" y="414"></rect></g>
<g data-key="fn-f7" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="92" x="564" y="414"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="fn-f0" data-on="fn-m0 fn-tab0 fn-f0"><div class="step-kicker">Step 1 · input</div><h4>Embeddings and projections</h4><div class="math-display" data-tex="X=\begin{bmatrix}1&0\\0&1\\1&-1\end{bmatrix}\begin{matrix}\leftarrow \langle\text{CLS}\rangle\\ \leftarrow \text{film}\\ \leftarrow \text{good}\end{matrix}"></div><div class="math-display" data-tex="W_q=\begin{bmatrix}1.0&0.5\\-0.5&1.0\end{bmatrix},\quad W_k=\begin{bmatrix}0.5&1.0\\1.0&-0.5\end{bmatrix},\quad W_v=\begin{bmatrix}1.0&0\\0.5&1.0\end{bmatrix}"></div><p>The embeddings are illustrative: the second coordinate of CLS is zero, and we will need this in backward.</p></div>
<div class="step-panel" data-focus="fn-f1" data-on="fn-m0 fn-a1 fn-m1 fn-tab1 fn-f1"><div class="step-kicker">Step 2 · projections</div><h4>Queries, keys, values</h4><div class="math-display" data-tex="Q=\begin{bmatrix}1.0&0.5\\-0.5&1.0\\1.5&-0.5\end{bmatrix},\quad K=\begin{bmatrix}0.5&1.0\\1.0&-0.5\\-0.5&1.5\end{bmatrix},\quad V=\begin{bmatrix}1.0&0\\0.5&1.0\\0.5&-1.0\end{bmatrix}"></div><p>The first row of each matrix equals the first row of <span class="math-inline" data-tex="W"></span>: <span class="math-inline" data-tex="x_1=(1;\,0)"></span> simply selects it.</p></div>
<div class="step-panel" data-focus="fn-f2" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-tab2 fn-f2"><div class="step-kicker">Step 3 · scores</div><h4>Nine dot products</h4><div class="math-display" data-tex="S=\frac{QK^{\top}}{\sqrt{2}}=\begin{bmatrix}0.7071&0.5303&0.1768\\0.5303&-0.7071&1.2374\\0.1768&1.2374&-1.0607\end{bmatrix}"></div><p>The first row shows how well each key matches CLS; the largest score belongs to CLS itself.</p></div>
<div class="step-panel" data-focus="fn-f3" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-tab3 fn-f3"><div class="step-kicker">Step 4 · softmax</div><h4>Attention weights</h4><div class="math-display" data-tex="A=\operatorname{softmax}_{\text{rows}}(S)=\begin{bmatrix}0.4121&0.3454&0.2425\\0.3014&0.0874&0.6112\\0.2393&0.6912&0.0694\end{bmatrix}"></div><p>Each row adds up to 1. The CLS row is fairly flat: 0.412, 0.345, 0.243.</p></div>
<div class="step-panel" data-focus="fn-f4" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-tab4 fn-f4"><div class="step-kicker">Step 5 · mix</div><h4>The CLS output</h4><div class="math-display" data-tex="\begin{gathered}o_1=0.4121\,v_1+0.3454\,v_2+0.2425\,v_3=\left(0.7061;\ 0.1029\right) \\ O=\begin{bmatrix}0.7061&0.1029\\0.6507&-0.5238\\0.6197&0.6218\end{bmatrix}\end{gathered}"></div><p>The CLS output is a mix of all three values. The other two rows are computed as well, but they do not go into the classifier.</p></div>
<div class="step-panel" data-focus="fn-f5" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-c1 fn-m5 fn-a5 fn-m6 fn-tab5 fn-f5"><div class="step-kicker">Step 6 · linear layer</div><h4>Two logits</h4><div class="math-display" data-tex="W_o=\begin{bmatrix}-0.5&0.5\\1.0&-0.5\end{bmatrix},\ c=\left(0;\ 0\right)\ \Rightarrow\ z=\left(-0.2502;\ 0.3016\right)"></div><p>The second logit is higher than the first, so the model already leans toward positive.</p></div>
<div class="step-panel" data-focus="fn-f6" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-c1 fn-m5 fn-a5 fn-m6 fn-a6 fn-m7 fn-tab6 fn-f6"><div class="step-kicker">Step 7 · softmax</div><h4>Class probabilities</h4><div class="math-display" data-tex="p=\operatorname{softmax}(z)=\left(0.3654;\ 0.6346\right)"></div><p>The correct class gets 0.6346.</p></div>
<div class="step-panel" data-focus="fn-f7" data-on="fn-m0 fn-a1 fn-m1 fn-a2 fn-m2 fn-a3 fn-m3 fn-a4 fn-vb fn-m4 fn-c1 fn-m5 fn-a5 fn-m6 fn-a6 fn-m7 fn-a7 fn-m8 fn-tab7 fn-f7"><div class="step-kicker">Step 8 · loss</div><h4>One number</h4><div class="math-display" data-tex="L=-\log 0.6346=0.4548"></div><p>The model leans toward the right answer, but not confidently: the loss is well above zero.</p></div>
</div>
</div>
<div class="callout">
<strong>Only one of the three rows of A reaches the loss.</strong> The answer depends only on the attention distribution of the CLS token; the rows “film” and “good” were computed but did not get into the classifier. The first row still involves the keys and values of all three tokens, and this determines where the gradient will go.
</div>
<hr/>

<h2 id="attention-part-12">Part 13. What forward has to remember</h2>
<p>
  Backward applies the chain rule block by block from right to left. To compute the local derivative of each block, we need quantities computed in forward.
</p>
<table class="shape-table">
<thead><tr><th>What we keep</th><th>Shape</th><th>What backward needs it for</th></tr></thead>
<tbody>
<tr><td><code>X</code></td><td><code>3×2</code></td><td>for <span class="math-inline" data-tex="dW_q,\ dW_k,\ dW_v = X^{\top}(dQ,\ dK,\ dV)"></span></td></tr>
<tr><td><code>Q</code>, <code>K</code></td><td><code>3×2</code></td><td>for each other: <span class="math-inline" data-tex="dQ = dS\,K/\sqrt{d_k}"></span>, <span class="math-inline" data-tex="dK = dS^{\top}Q/\sqrt{d_k}"></span></td></tr>
<tr><td><code>V</code></td><td><code>3×2</code></td><td>for <span class="math-inline" data-tex="dA = dO\,V^{\top}"></span></td></tr>
<tr><td><code>A</code> (softmax)</td><td><code>3×3</code></td><td>for the softmax Jacobian and for <span class="math-inline" data-tex="dV = A^{\top}dO"></span></td></tr>
<tr><td><span class="math-inline" data-tex="o_1"></span></td><td><code>2</code></td><td>for <span class="math-inline" data-tex="dW_o = o_1^{\top}dz"></span></td></tr>
<tr><td><code>p</code> (softmax)</td><td><code>2</code></td><td>for <span class="math-inline" data-tex="dz = p - y"></span></td></tr>
</tbody>
</table>
<div class="math-display" data-tex="\frac{\partial L}{\partial z}=p-y,\qquad \frac{\partial L}{\partial A}=\frac{\partial L}{\partial O}V^{\top},\qquad \frac{\partial L}{\partial s_{ij}}=a_{ij}\Bigl(\frac{\partial L}{\partial a_{ij}}-\sum_m a_{im}\frac{\partial L}{\partial a_{im}}\Bigr)"></div>
<div class="callout-blue">
<strong>Memory grows as T².</strong> For a sentence of T tokens the matrix <span class="math-inline" data-tex="A"></span> takes T×T numbers, and it has to be kept until backward. This limits the context length of transformers and motivates techniques like FlashAttention, which recompute <span class="math-inline" data-tex="A"></span> in backward instead of storing it.
</div>
<hr/>

<h2 id="attention-part-13">Part 14. Backward in formulas</h2>
<p>
  We go from right to left. Softmax with cross-entropy gives “prediction minus truth”; the linear layer hands the gradient to the CLS output. Then comes a fork: <span class="math-inline" data-tex="dO"></span> splits into <span class="math-inline" data-tex="dA"></span> through the scores and <span class="math-inline" data-tex="dV"></span> directly. At the softmax step the Jacobian of a row subtracts the weighted mean.
</p>
<div aria-label="Self-attention backward in formulas" class="stage" id="stageBF" tabindex="0">
<div class="stage-figure">
<svg aria-label="Backward pass through self-attention" class="rnn-svg" id="bf-svg" role="img" viewbox="0 0 960 260">
<style>#bf-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bf-arrow" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#C30B0A"></path></marker></defs>
<text class="v-title" x="30" y="38">Backward: the local derivative of each block</text>
<text class="v-small" x="30" y="58">Red arrows go from right to left; the top one shows the gradient of the values bypassing the scores.</text>
<g data-key="bf-l"><rect class="box-red" height="150" rx="10" width="66" x="870" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 903.0 159)" x="903.0" y="159">Loss</text><path class="edge-red" d="M868 159 L840 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-p"><rect class="box-green" height="150" rx="10" width="80" x="758" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 798.0 159)" x="798.0" y="159">Softmax</text><path class="edge-red" d="M756 159 L728 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-f"><rect class="box-yellow" height="150" rx="10" width="96" x="630" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 678.0 159)" x="678.0" y="159">Linear</text><path class="edge-red" d="M628 159 L600 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-o"><rect class="box-green" height="150" rx="10" width="86" x="512" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 555.0 159)" x="555.0" y="159">Weighted sum</text><path class="edge-red" d="M510 159 L482 159" marker-end="url(#bf-arrow)"></path><path class="edge-red" d="M555 82 L555 70 L258 70 L258 106 L246 106" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-a"><rect class="box-green" height="150" rx="10" width="86" x="394" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 437.0 159)" x="437.0" y="159">Softmax</text><path class="edge-red" d="M392 159 L364 159" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-s"><rect class="box-green" height="150" rx="10" width="86" x="276" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 319.0 159)" x="319.0" y="159">Scores</text><path class="edge-red" d="M274 159 L246 159" marker-end="url(#bf-arrow)"></path><path class="edge-red" d="M274 184 L246 212" marker-end="url(#bf-arrow)"></path></g>
<g data-key="bf-qkv"><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="84"></rect><foreignObject x="154.5" y="91.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="V = XW_v"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="137"></rect><foreignObject x="154.5" y="144.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="Q = XW_q"></div></foreignObject><rect class="box-yellow" height="44" rx="10" width="110" x="134" y="190"></rect><foreignObject x="154.5" y="197.82" width="69" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:700" data-tex="K = XW_k"></div></foreignObject></g>
<g data-key="bf-x"><rect class="box-blue" height="150" rx="10" width="84" x="24" y="84"></rect><text class="layer-name" text-anchor="middle" transform="rotate(-90 66.0 159)" x="66.0" y="159">Input</text><path class="edge-red" d="M132 159 L110 159" marker-end="url(#bf-arrow)"></path></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="bf-p" data-on="bf-l bf-p"><div class="step-kicker">Step 1 · softmax + CE</div><h4>Prediction minus truth</h4><div class="math-display" data-tex="dz=\dfrac{\partial L}{\partial z}=p-y"></div><p>The gradient with respect to the logits is the difference between the distribution and the one-hot label.</p></div>
<div class="step-panel" data-focus="bf-f" data-on="bf-p bf-f"><div class="step-kicker">Step 2 · linear layer</div><h4>The gradient reaches only <span class="math-inline" data-tex="o_1"></span></h4><div class="math-display" data-tex="dW_o=o_1^{\top}dz,\quad dc=dz,\quad do_1=dz\,W_o^{\top},\quad dO=\begin{bmatrix}do_1\\0\\0\end{bmatrix}"></div><p><span class="math-inline" data-tex="dW_o"></span> is an outer product, <span class="math-inline" data-tex="dc"></span> is the vector itself, <span class="math-inline" data-tex="do_1"></span> goes further back. The other rows of <span class="math-inline" data-tex="dO"></span> are zero: their outputs were not used.</p></div>
<div class="step-panel" data-focus="bf-o" data-on="bf-f bf-o"><div class="step-kicker">Step 3 · mix</div><h4>The fork: dA and dV</h4><div class="math-display" data-tex="dA=dO\,V^{\top},\qquad dV=A^{\top}dO"></div><p><span class="math-inline" data-tex="O=AV"></span> is linear both in <span class="math-inline" data-tex="A"></span> and in <span class="math-inline" data-tex="V"></span>, so the gradient splits into two branches. <span class="math-inline" data-tex="dV"></span> goes straight to the projections, bypassing softmax.</p></div>
<div class="step-panel" data-focus="bf-a" data-on="bf-o bf-a"><div class="step-kicker">Step 4 · softmax</div><h4>Subtract the weighted mean</h4><div class="math-display" data-tex="ds_{ij}=a_{ij}\Bigl(da_{ij}-\sum_{m}a_{im}\,da_{im}\Bigr)"></div><p>Within a row each weight depends on all the scores. The result: <span class="math-inline" data-tex="ds_{ij}"></span> is the weight multiplied by the deviation of <span class="math-inline" data-tex="da_{ij}"></span> from the row mean. A row of <span class="math-inline" data-tex="dS"></span> always adds up to zero.</p></div>
<div class="step-panel" data-focus="bf-s" data-on="bf-a bf-s"><div class="step-kicker">Step 5 · scores</div><h4>Queries and keys exchange gradients</h4><div class="math-display" data-tex="dQ=\frac{dS\,K}{\sqrt{d_k}},\qquad dK=\frac{dS^{\top}Q}{\sqrt{d_k}}"></div><p><span class="math-inline" data-tex="dQ"></span> receives the keys, <span class="math-inline" data-tex="dK"></span> receives the queries. <span class="math-inline" data-tex="dQ"></span> uses the rows of <span class="math-inline" data-tex="dS"></span>, <span class="math-inline" data-tex="dK"></span> uses the columns.</p></div>
<div class="step-panel" data-focus="bf-qkv" data-on="bf-s bf-qkv"><div class="step-kicker">Step 6 · projections</div><h4>A shared matrix gets a sum over tokens</h4><div class="math-display" data-tex="dW_q=X^{\top}dQ,\quad dW_k=X^{\top}dK,\quad dW_v=X^{\top}dV"></div><p>Each projection was applied to all three tokens, so its gradient is the sum of three contributions, written as <span class="math-inline" data-tex="X^{\top}dQ"></span>.</p></div>
<div class="step-panel" data-focus="bf-x" data-on="bf-qkv bf-x"><div class="step-kicker">Step 7 · gradient of the input</div><h4>Three flows to the embeddings</h4><div class="math-display" data-tex="dX=dQ\,W_q^{\top}+dK\,W_k^{\top}+dV\,W_v^{\top}"></div><p>This is needed if the embeddings are trained or there are layers before attention. A token receives a gradient as a query, as a key, and as a value.</p></div>
</div>
</div>
<p class="stage-hint">Each step gives one local derivative; below, the same steps are done with the numbers of our example.</p>
<div class="callout">
<strong>Backward goes through the same chain in reverse, but with a fork.</strong> The gradient starts from the difference <span class="math-inline" data-tex="p-y"></span>, softmax over a row turns <span class="math-inline" data-tex="dA"></span> into <span class="math-inline" data-tex="dS"></span> by subtracting the mean, and <span class="math-inline" data-tex="V"></span> gets its gradient directly, bypassing the scores. Three flows meet at the input <span class="math-inline" data-tex="X"></span>: through <span class="math-inline" data-tex="Q"></span>, <span class="math-inline" data-tex="K"></span>, and <span class="math-inline" data-tex="V"></span>.
</div>
<h3>The same gradients, element by element</h3>
<p>The full backward pass element by element. One row is one token; the current step is shown at the top; “Next” adds the next gradient matrix.</p>
<div aria-label="The same gradients, element by element" class="stage" id="stageSB" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention backward element by element" class="rnn-svg" id="sb-svg" role="img" viewbox="0 0 960 520">
<style>#sb-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="sb-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"></path></marker><marker id="sb-arb" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="24.0" y="16"></rect><foreignObject x="57.2" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dz,\ dW_o"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="177.3" y="16"></rect><foreignObject x="229" y="18.68" width="42" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dO"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="330.7" y="16"></rect><foreignObject x="364.8" y="18.68" width="77" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dA"></span> and <span data-tex="dV"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="484.0" y="16"></rect><foreignObject x="502.2" y="18.68" width="109" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dS"></span> (softmax)</span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="637.3" y="16"></rect><foreignObject x="674.5" y="18.68" width="71" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dQ,\ dK"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="790.7" y="16"></rect><foreignObject x="801.8" y="18.68" width="123" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dW_q,\ dW_k,\ dW_v"></div></foreignObject><foreignObject x="30" y="44.68" width="900" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span>the whole backward, element by element: <span data-tex="dz \to dO \to dA \to dS \to dQ, dK"></span>; the branch <span data-tex="dO \to dV"></span> bypasses softmax</span></div></foreignObject>
<g data-key="sb-m0" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="38" width="96" x="40" y="138"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="88" x2="88" y1="138" y2="176"></line><path d="M 39 133 L 33 133 L 33 181 L 39 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 137 133 L 143 133 L 143 181 L 137 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="35" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dz_{1,1}"></div></foreignObject><foreignObject x="83" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dz_{1,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="88.0" y="124">1 × 2</text><foreignObject x="47" y="177.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dz = p - y"></div></foreignObject></g>
<g data-key="sb-a1" data-only="1"><path d="M144 157 L192 157" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-m1" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="200" y="100"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="248" x2="248" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="200" x2="296" y1="138" y2="138"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="200" x2="296" y1="176" y2="176"></line><path d="M 199 95 L 193 95 L 193 219 L 199 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 297 95 L 303 95 L 303 219 L 297 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="195" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{1,1}"></div></foreignObject><foreignObject x="243" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{1,2}"></div></foreignObject><foreignObject x="195" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{2,1}"></div></foreignObject><foreignObject x="243" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{2,2}"></div></foreignObject><foreignObject x="195" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{3,1}"></div></foreignObject><foreignObject x="243" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="do_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="248.0" y="86">3 × 2</text><foreignObject x="161.5" y="215.46" width="173" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dO"></span>: only row 1 is nonzero</span></div></foreignObject></g>
<g data-key="sb-a2" data-only="1"><path d="M304 157 L352 157" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-m2" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="144" x="360" y="100"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="408" x2="408" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="456" x2="456" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="360" x2="504" y1="138" y2="138"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="360" x2="504" y1="176" y2="176"></line><path d="M 359 95 L 353 95 L 353 219 L 359 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 505 95 L 511 95 L 511 219 L 505 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="355" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{1,1}"></div></foreignObject><foreignObject x="403" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{1,2}"></div></foreignObject><foreignObject x="451" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{1,3}"></div></foreignObject><foreignObject x="355" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{2,1}"></div></foreignObject><foreignObject x="403" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{2,2}"></div></foreignObject><foreignObject x="451" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{2,3}"></div></foreignObject><foreignObject x="355" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{3,1}"></div></foreignObject><foreignObject x="403" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{3,2}"></div></foreignObject><foreignObject x="451" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="da_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="432.0" y="86">3 × 3</text><foreignObject x="382.5" y="215.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dA = dO\,V^{\top}"></div></foreignObject></g>
<g data-key="sb-vb" data-only="1"><path d="M280 246 L280 318 L400 318 L400 342" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="304.5" y="292.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#C30B0A;font-weight:400" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="sb-mV" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="320" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="368" x2="368" y1="350" y2="464"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="320" x2="416" y1="388" y2="388"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="320" x2="416" y1="426" y2="426"></line><path d="M 319 345 L 313 345 L 313 469 L 319 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 417 345 L 423 345 L 423 469 L 417 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="315" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{1,1}"></div></foreignObject><foreignObject x="363" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{1,2}"></div></foreignObject><foreignObject x="315" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{2,1}"></div></foreignObject><foreignObject x="363" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{2,2}"></div></foreignObject><foreignObject x="315" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{3,1}"></div></foreignObject><foreignObject x="363" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dv_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="368.0" y="336">3 × 2</text><foreignObject x="322.5" y="465.46" width="91" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="sb-a3" data-only="1"><path d="M512 157 L560 157" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-m3" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="144" x="568" y="100"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="616" x2="616" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="664" x2="664" y1="100" y2="214"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="568" x2="712" y1="138" y2="138"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="568" x2="712" y1="176" y2="176"></line><path d="M 567 95 L 561 95 L 561 219 L 567 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 713 95 L 719 95 L 719 219 L 713 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="563" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{1,1}"></div></foreignObject><foreignObject x="611" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{1,2}"></div></foreignObject><foreignObject x="659" y="106.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{1,3}"></div></foreignObject><foreignObject x="563" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{2,1}"></div></foreignObject><foreignObject x="611" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{2,2}"></div></foreignObject><foreignObject x="659" y="144.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{2,3}"></div></foreignObject><foreignObject x="563" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{3,1}"></div></foreignObject><foreignObject x="611" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{3,2}"></div></foreignObject><foreignObject x="659" y="182.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="ds_{3,3}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="640.0" y="86">3 × 3</text><foreignObject x="534" y="215.46" width="212" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dS"></span> (softmax over rows)</span></div></foreignObject></g>
<g data-key="sb-c1" data-only="1"><path d="M720 157 L930 157 L930 505 L20 505 L20 407 L50 407" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="sb-mQK" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="60" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="108" x2="108" y1="350" y2="464"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="60" x2="156" y1="388" y2="388"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="60" x2="156" y1="426" y2="426"></line><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 157 345 L 163 345 L 163 469 L 157 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="55" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{1,1}"></div></foreignObject><foreignObject x="103" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{1,2}"></div></foreignObject><foreignObject x="55" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{2,1}"></div></foreignObject><foreignObject x="103" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{2,2}"></div></foreignObject><foreignObject x="55" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{3,1}"></div></foreignObject><foreignObject x="103" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dq_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="336">3 × 2</text><foreignObject x="49.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dQ = dS\,K/\sqrt2"></div></foreignObject><rect fill="#C30B0A" fill-opacity="0.12" height="114" width="96" x="190" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="238" x2="238" y1="350" y2="464"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="190" x2="286" y1="388" y2="388"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="190" x2="286" y1="426" y2="426"></line><path d="M 189 345 L 183 345 L 183 469 L 189 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 287 345 L 293 345 L 293 469 L 287 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="185" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{1,1}"></div></foreignObject><foreignObject x="233" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{1,2}"></div></foreignObject><foreignObject x="185" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{2,1}"></div></foreignObject><foreignObject x="233" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{2,2}"></div></foreignObject><foreignObject x="185" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{3,1}"></div></foreignObject><foreignObject x="233" y="432.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dk_{3,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="238.0" y="336">3 × 2</text><foreignObject x="179.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dK = dS^{\top}Q/\sqrt2"></div></foreignObject></g>
<g data-key="sb-a5" data-only="1"><path d="M436 388 L488 388" fill="none" marker-end="url(#sb-ar)" stroke="#C30B0A" stroke-width="2.2"></path><foreignObject x="434" y="360.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\,\cdot"></div></foreignObject></g>
<g data-key="sb-mW" data-only="1"><rect fill="#C30B0A" fill-opacity="0.12" height="76" width="96" x="500" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="548" x2="548" y1="350" y2="426"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="500" x2="596" y1="388" y2="388"></line><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 597 345 L 603 345 L 603 431 L 597 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="495" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="543" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="495" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="543" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="548.0" y="336">2 × 2</text><foreignObject x="498.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_q = X^{\top}dQ"></div></foreignObject><rect fill="#C30B0A" fill-opacity="0.12" height="76" width="96" x="630" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="678" x2="678" y1="350" y2="426"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="630" x2="726" y1="388" y2="388"></line><path d="M 629 345 L 623 345 L 623 431 L 629 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 727 345 L 733 345 L 733 431 L 727 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="625" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="673" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="625" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="673" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="678.0" y="336">2 × 2</text><foreignObject x="628.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_k = X^{\top}dK"></div></foreignObject><rect fill="#C30B0A" fill-opacity="0.12" height="76" width="96" x="760" y="350"></rect><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="808" x2="808" y1="350" y2="426"></line><line stroke="#FFFFFF" stroke-opacity="0.85" stroke-width="1" x1="760" x2="856" y1="388" y2="388"></line><path d="M 759 345 L 753 345 L 753 431 L 759 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 857 345 L 863 345 L 863 431 L 857 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><foreignObject x="755" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,1}"></div></foreignObject><foreignObject x="803" y="356.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{1,2}"></div></foreignObject><foreignObject x="755" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,1}"></div></foreignObject><foreignObject x="803" y="394.28" width="58" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#111111;font-weight:400" data-tex="dW_{2,2}"></div></foreignObject><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="808.0" y="336">2 × 2</text><foreignObject x="758.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_v = X^{\top}dV"></div></foreignObject></g>
<g data-key="sb-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="22.0" y="14"></rect></g>
<g data-key="sb-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="175.3" y="14"></rect></g>
<g data-key="sb-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="328.7" y="14"></rect></g>
<g data-key="sb-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="482.0" y="14"></rect></g>
<g data-key="sb-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="635.3" y="14"></rect></g>
<g data-key="sb-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="788.7" y="14"></rect></g>
<g data-key="sb-f0" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="34" y="132"></rect></g>
<g data-key="sb-f1" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="194" y="94"></rect></g>
<g data-key="sb-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="354" y="94"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="314" y="344"></rect></g>
<g data-key="sb-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="562" y="94"></rect></g>
<g data-key="sb-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="344"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="184" y="344"></rect></g>
<g data-key="sb-f5" data-only="1"><rect fill="none" height="96" rx="8" stroke="#D83BB9" stroke-width="2.6" width="384" x="486" y="340"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="sb-f0" data-on="sb-m0 sb-tab0 sb-f0"><div class="step-kicker">Step 1 · output</div><h4><span class="math-inline" data-tex="dz"></span></h4><p><span class="math-inline" data-tex="dz=p-y"></span>; this also gives <span class="math-inline" data-tex="dW_o=o_1^{\top}dz"></span> and <span class="math-inline" data-tex="dc=dz"></span>.</p></div>
<div class="step-panel" data-focus="sb-f1" data-on="sb-m0 sb-a1 sb-m1 sb-tab1 sb-f1"><div class="step-kicker">Step 2 · linear</div><h4><span class="math-inline" data-tex="dz \to dO"></span></h4><p><span class="math-inline" data-tex="do_{1,m}=\sum_k dz_kW^{o}_{m,k}"></span>; rows 2 and 3 of the matrix <span class="math-inline" data-tex="dO"></span> are zero.</p></div>
<div class="step-panel" data-focus="sb-f2" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-tab2 sb-f2"><div class="step-kicker">Step 3 · mix</div><h4><span class="math-inline" data-tex="dO \to dA"></span> and <span class="math-inline" data-tex="dV"></span></h4><p><span class="math-inline" data-tex="da_{i,j}=\sum_m do_{i,m}v_{j,m}"></span> and <span class="math-inline" data-tex="dv_{j,m}=\sum_i a_{i,j}do_{i,m}"></span>. The dashed line shows the branch of the values that bypasses softmax.</p></div>
<div class="step-panel" data-focus="sb-f3" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-a3 sb-m3 sb-tab3 sb-f3"><div class="step-kicker">Step 4 · softmax</div><h4><span class="math-inline" data-tex="dA \to dS"></span></h4><p><span class="math-inline" data-tex="ds_{i,j}=a_{i,j}\bigl(da_{i,j}-\sum_m a_{i,m}da_{i,m}\bigr)"></span> over rows.</p></div>
<div class="step-panel" data-focus="sb-f4" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-a3 sb-m3 sb-c1 sb-mQK sb-tab4 sb-f4"><div class="step-kicker">Step 5 · scores</div><h4><span class="math-inline" data-tex="dS \to dQ,\ dK"></span></h4><p><span class="math-inline" data-tex="dq_{i,m}=\tfrac{1}{\sqrt2}\sum_j ds_{i,j}k_{j,m}"></span>, <span class="math-inline" data-tex="dk_{j,m}=\tfrac{1}{\sqrt2}\sum_i ds_{i,j}q_{i,m}"></span>.</p></div>
<div class="step-panel" data-focus="sb-f5" data-on="sb-m0 sb-a1 sb-m1 sb-a2 sb-m2 sb-vb sb-mV sb-a3 sb-m3 sb-c1 sb-mQK sb-a5 sb-mW sb-tab5 sb-f5"><div class="step-kicker">Step 6 · projections</div><h4><span class="math-inline" data-tex="dQ,\ dK,\ dV \to dW"></span></h4><p><span class="math-inline" data-tex="dW^{q}_{m,n}=\sum_i x_{i,m}dq_{i,n}"></span>: columns of <span class="math-inline" data-tex="X"></span> times <span class="math-inline" data-tex="dQ"></span>; the same for keys and values.</p></div>
</div>
</div>
<hr/>

<h2 id="attention-part-14">Part 15. Backward in numbers</h2>
<p>
  Now the same chain in numbers. We start with <span class="math-inline" data-tex="dz=\left(0.3654;\ -0.3654\right)"></span>. The classifier looks only at <span class="math-inline" data-tex="o_1"></span>, so <span class="math-inline" data-tex="dO"></span> has one nonzero row, and further on in <span class="math-inline" data-tex="dA"></span> and <span class="math-inline" data-tex="dS"></span> only the CLS row is nonzero. Hence <span class="math-inline" data-tex="dQ"></span> is nonzero only for CLS. But <span class="math-inline" data-tex="dK"></span> and <span class="math-inline" data-tex="dV"></span> are nonzero for all three tokens: CLS looked at each of them.
</p>
<div aria-label="Backward pass numbers" class="stage numeric-stage" id="stageBN" tabindex="0">
<div class="stage-figure">
<svg aria-label="Self-attention backward pass numbers" class="rnn-svg" id="bn-svg" role="img" viewbox="0 0 960 520">
<style>#bn-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="bn-ar" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#C30B0A"></path></marker><marker id="bn-arb" markerheight="9" markerwidth="9" orient="auto" refx="7" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#3576C0"></path></marker></defs><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="24.0" y="16"></rect><foreignObject x="57.2" y="18.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dz,\ dW_o"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="177.3" y="16"></rect><foreignObject x="229" y="18.68" width="42" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dO"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="330.7" y="16"></rect><foreignObject x="364.8" y="18.68" width="77" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dA"></span> and <span data-tex="dV"></span></span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="484.0" y="16"></rect><foreignObject x="502.2" y="18.68" width="109" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400"><span><span data-tex="dS"></span> (softmax)</span></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="637.3" y="16"></rect><foreignObject x="674.5" y="18.68" width="71" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dQ,\ dK"></div></foreignObject><rect fill="#FFFFFF" height="30" rx="6" stroke="#D8D4C8" stroke-width="1.2" width="145.3" x="790.7" y="16"></rect><foreignObject x="801.8" y="18.68" width="123" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="dW_q,\ dW_k,\ dW_v"></div></foreignObject><text fill="#5E5850" font-size="12" text-anchor="middle" x="480" y="62">the gradient goes from right to left through the layers; only the row of the CLS token is nonzero</text>
<g data-key="bn-m0" data-only="1"><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="40" y="138"></rect><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="88" y="138"></rect><path d="M 39 133 L 33 133 L 33 181 L 39 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 137 133 L 143 133 L 143 181 L 137 181" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="64.0" y="161.1">0.365</text><text fill="#111" font-size="12" text-anchor="middle" x="112.0" y="161.1">−0.365</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="88.0" y="124">1 × 2</text><foreignObject x="47" y="177.46" width="82" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dz = p - y"></div></foreignObject></g>
<g data-key="bn-a1" data-only="1"><path d="M144 157 L192 157" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-m1" data-only="1"><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="200" y="100"></rect><rect fill="rgb(255,154,154)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="248" y="100"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="200" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="248" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="200" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="248" y="176"></rect><path d="M 199 95 L 193 95 L 193 219 L 199 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 297 95 L 303 95 L 303 219 L 297 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="224.0" y="123.1">−0.365</text><text fill="#111" font-size="12" text-anchor="middle" x="272.0" y="123.1">0.548</text><text fill="#111" font-size="12" text-anchor="middle" x="224.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="272.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="224.0" y="199.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="272.0" y="199.1">0.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="248.0" y="86">3 × 2</text><foreignObject x="161.5" y="215.46" width="173" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dO"></span>: only row 1 is nonzero</span></div></foreignObject></g>
<g data-key="bn-a2" data-only="1"><path d="M304 157 L352 157" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-m2" data-only="1"><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="360" y="100"></rect><rect fill="rgb(255,184,184)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="408" y="100"></rect><rect fill="rgb(255,145,145)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="456" y="100"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="360" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="408" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="456" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="360" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="408" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="456" y="176"></rect><path d="M 359 95 L 353 95 L 353 219 L 359 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 505 95 L 511 95 L 511 219 L 505 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="384.0" y="123.1">−0.365</text><text fill="#111" font-size="12" text-anchor="middle" x="432.0" y="123.1">0.365</text><text fill="#111" font-size="12" text-anchor="middle" x="480.0" y="123.1">−0.731</text><text fill="#111" font-size="12" text-anchor="middle" x="384.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="432.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="480.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="384.0" y="199.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="432.0" y="199.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="480.0" y="199.1">0.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="432.0" y="86">3 × 3</text><foreignObject x="382.5" y="215.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dA = dO\,V^{\top}"></div></foreignObject></g>
<g data-key="bn-vb" data-only="1"><path d="M280 246 L280 318 L400 318 L400 342" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-dasharray="6 4" stroke-width="2"></path><foreignObject x="304.5" y="292.68" width="79" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#C30B0A;font-weight:400" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="bn-mV" data-only="1"><rect fill="rgb(255,220,220)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="320" y="350"></rect><rect fill="rgb(255,207,207)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="368" y="350"></rect><rect fill="rgb(255,224,224)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="320" y="388"></rect><rect fill="rgb(255,213,213)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="368" y="388"></rect><rect fill="rgb(255,230,230)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="320" y="426"></rect><rect fill="rgb(255,223,223)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="368" y="426"></rect><path d="M 319 345 L 313 345 L 313 469 L 319 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 417 345 L 423 345 L 423 469 L 417 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="344.0" y="373.1">−0.151</text><text fill="#111" font-size="12" text-anchor="middle" x="392.0" y="373.1">0.226</text><text fill="#111" font-size="12" text-anchor="middle" x="344.0" y="411.1">−0.126</text><text fill="#111" font-size="12" text-anchor="middle" x="392.0" y="411.1">0.189</text><text fill="#111" font-size="12" text-anchor="middle" x="344.0" y="449.1">−0.089</text><text fill="#111" font-size="12" text-anchor="middle" x="392.0" y="449.1">0.133</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="368.0" y="336">3 × 2</text><foreignObject x="322.5" y="465.46" width="91" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dV = A^{\top}dO"></div></foreignObject></g>
<g data-key="bn-a3" data-only="1"><path d="M512 157 L560 157" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-m3" data-only="1"><rect fill="rgb(255,222,222)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="568" y="100"></rect><rect fill="rgb(255,180,180)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="616" y="100"></rect><rect fill="rgb(255,202,202)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="664" y="100"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="568" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="616" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="664" y="138"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="568" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="616" y="176"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="664" y="176"></rect><path d="M 567 95 L 561 95 L 561 219 L 567 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 713 95 L 719 95 L 719 219 L 713 219" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="592.0" y="123.1">−0.068</text><text fill="#111" font-size="12" text-anchor="middle" x="640.0" y="123.1">0.196</text><text fill="#111" font-size="12" text-anchor="middle" x="688.0" y="123.1">−0.128</text><text fill="#111" font-size="12" text-anchor="middle" x="592.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="640.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="688.0" y="161.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="592.0" y="199.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="640.0" y="199.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="688.0" y="199.1">0.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="640.0" y="86">3 × 3</text><foreignObject x="534" y="215.46" width="212" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="dS"></span> (softmax over rows)</span></div></foreignObject></g>
<g data-key="bn-c1" data-only="1"><path d="M720 157 L930 157 L930 505 L20 505 L20 407 L50 407" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path></g>
<g data-key="bn-mQK" data-only="1"><rect fill="rgb(255,192,192)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="350"></rect><rect fill="rgb(255,161,161)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="350"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="388"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="388"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="60" y="426"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="108" y="426"></rect><path d="M 59 345 L 53 345 L 53 469 L 59 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 157 345 L 163 345 L 163 469 L 157 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="373.1">0.160</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="373.1">−0.253</text><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="411.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="411.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="84.0" y="449.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="132.0" y="449.1">0.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="108.0" y="336">3 × 2</text><foreignObject x="49.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dQ = dS\,K/\sqrt2"></div></foreignObject><rect fill="rgb(255,229,229)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="190" y="350"></rect><rect fill="rgb(255,237,237)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="238" y="350"></rect><rect fill="rgb(255,199,199)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="190" y="388"></rect><rect fill="rgb(255,222,222)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="238" y="388"></rect><rect fill="rgb(255,215,215)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="190" y="426"></rect><rect fill="rgb(255,230,230)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="238" y="426"></rect><path d="M 189 345 L 183 345 L 183 469 L 189 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 287 345 L 293 345 L 293 469 L 287 469" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="214.0" y="373.1">−0.048</text><text fill="#111" font-size="12" text-anchor="middle" x="262.0" y="373.1">−0.024</text><text fill="#111" font-size="12" text-anchor="middle" x="214.0" y="411.1">0.138</text><text fill="#111" font-size="12" text-anchor="middle" x="262.0" y="411.1">0.069</text><text fill="#111" font-size="12" text-anchor="middle" x="214.0" y="449.1">−0.091</text><text fill="#111" font-size="12" text-anchor="middle" x="262.0" y="449.1">−0.045</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="238.0" y="336">3 × 2</text><foreignObject x="179.5" y="465.46" width="117" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dK = dS^{\top}Q/\sqrt2"></div></foreignObject></g>
<g data-key="bn-a5" data-only="1"><path d="M436 388 L488 388" fill="none" marker-end="url(#bn-ar)" stroke="#C30B0A" stroke-width="2.2"></path><foreignObject x="434" y="360.68" width="56" height="26" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#3576C0;font-weight:400" data-tex="X^{\top}\,\cdot"></div></foreignObject></g>
<g data-key="bn-mW" data-only="1"><rect fill="rgb(255,205,205)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="500" y="350"></rect><rect fill="rgb(255,182,182)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="548" y="350"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="500" y="388"></rect><rect fill="#F4F3EF" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="548" y="388"></rect><path d="M 499 345 L 493 345 L 493 431 L 499 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 597 345 L 603 345 L 603 431 L 597 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="524.0" y="373.1">0.160</text><text fill="#111" font-size="12" text-anchor="middle" x="572.0" y="373.1">−0.253</text><text fill="#111" font-size="12" text-anchor="middle" x="524.0" y="411.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="572.0" y="411.1">0.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="548.0" y="336">2 × 2</text><foreignObject x="498.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_q = X^{\top}dQ"></div></foreignObject><rect fill="rgb(255,210,210)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="630" y="350"></rect><rect fill="rgb(255,228,228)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="678" y="350"></rect><rect fill="rgb(255,188,188)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="630" y="388"></rect><rect fill="rgb(255,216,216)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="678" y="388"></rect><path d="M 629 345 L 623 345 L 623 431 L 629 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 727 345 L 733 345 L 733 431 L 727 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="654.0" y="373.1">−0.138</text><text fill="#111" font-size="12" text-anchor="middle" x="702.0" y="373.1">−0.069</text><text fill="#111" font-size="12" text-anchor="middle" x="654.0" y="411.1">0.229</text><text fill="#111" font-size="12" text-anchor="middle" x="702.0" y="411.1">0.115</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="678.0" y="336">2 × 2</text><foreignObject x="628.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_k = X^{\top}dK"></div></foreignObject><rect fill="rgb(255,185,185)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="760" y="350"></rect><rect fill="rgb(255,155,155)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="808" y="350"></rect><rect fill="rgb(255,236,236)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="760" y="388"></rect><rect fill="rgb(255,231,231)" height="38" stroke="#C9C2B8" stroke-width="1" width="48" x="808" y="388"></rect><path d="M 759 345 L 753 345 L 753 431 L 759 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 857 345 L 863 345 L 863 431 L 857 431" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="784.0" y="373.1">−0.239</text><text fill="#111" font-size="12" text-anchor="middle" x="832.0" y="373.1">0.359</text><text fill="#111" font-size="12" text-anchor="middle" x="784.0" y="411.1">−0.038</text><text fill="#111" font-size="12" text-anchor="middle" x="832.0" y="411.1">0.056</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="808.0" y="336">2 × 2</text><foreignObject x="758.5" y="427.46" width="99" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_v = X^{\top}dV"></div></foreignObject></g>
<g data-key="bn-tab0" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="22.0" y="14"></rect></g>
<g data-key="bn-tab1" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="175.3" y="14"></rect></g>
<g data-key="bn-tab2" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="328.7" y="14"></rect></g>
<g data-key="bn-tab3" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="482.0" y="14"></rect></g>
<g data-key="bn-tab4" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="635.3" y="14"></rect></g>
<g data-key="bn-tab5" data-only="1"><rect fill="none" height="34" rx="8" stroke="#D83BB9" stroke-width="2.4" width="149.3" x="788.7" y="14"></rect></g>
<g data-key="bn-f0" data-only="1"><rect fill="none" height="50" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="34" y="132"></rect></g>
<g data-key="bn-f1" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="194" y="94"></rect></g>
<g data-key="bn-f2" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="354" y="94"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="314" y="344"></rect></g>
<g data-key="bn-f3" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="156" x="562" y="94"></rect></g>
<g data-key="bn-f4" data-only="1"><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="54" y="344"></rect><rect fill="none" height="126" rx="8" stroke="#D83BB9" stroke-width="2.6" width="108" x="184" y="344"></rect></g>
<g data-key="bn-f5" data-only="1"><rect fill="none" height="96" rx="8" stroke="#D83BB9" stroke-width="2.6" width="384" x="486" y="340"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="bn-f0" data-on="bn-m0 bn-tab0 bn-f0"><div class="step-kicker">Step 1 · dz</div><h4>Prediction minus truth</h4><div class="math-display" data-tex="\begin{gathered}dz=p-y=\left(0.3654;\ -0.3654\right) \\ dW_o=o_1^{\top}dz=\begin{bmatrix}0.2580&-0.2580\\0.0376&-0.0376\end{bmatrix} \\ dc=\left(0.3654;\ -0.3654\right)\end{gathered}"></div><p>The model gave the positive class 0.635; the gradient asks to raise this probability and lower the other one.</p></div>
<div class="step-panel" data-focus="bn-f1" data-on="bn-m0 bn-a1 bn-m1 bn-tab1 bn-f1"><div class="step-kicker">Step 2 · dO</div><h4>Only the CLS row is nonzero</h4><div class="math-display" data-tex="do_1=dz\,W_o^{\top}=\left(-0.3654;\ 0.5482\right),\qquad dO=\begin{bmatrix}-0.3654&0.5482\\0&0\\0&0\end{bmatrix}"></div><p>The rows “film” and “good” did not go into the classifier, so their gradient is zero.</p></div>
<div class="step-panel" data-focus="bn-f2" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-tab2 bn-f2"><div class="step-kicker">Step 3 · dA and dV</div><h4>Two branches from one dO</h4><div class="math-display" data-tex="\begin{gathered}dA=dO\,V^{\top}=\begin{bmatrix}-0.3654&0.3654&-0.7309\\0&0&0\\0&0&0\end{bmatrix} \\ dV=A^{\top}dO=\begin{bmatrix}-0.1506&0.2259\\-0.1262&0.1893\\-0.0886&0.1329\end{bmatrix}\end{gathered}"></div><p><span class="math-inline" data-tex="da_{1j}=do_1\,v_j^{\top}"></span>: the most negative value (−0.731) belongs to “good”, so gradient descent will raise this weight. As for <span class="math-inline" data-tex="dv_j=a_{1j}\,do_1"></span>, all three tokens get the same correction, scaled by their own attention weight.</p></div>
<div class="step-panel" data-focus="bn-f3" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-a3 bn-m3 bn-tab3 bn-f3"><div class="step-kicker">Step 4 · dS</div><h4>Softmax subtracts the mean</h4><div class="math-display" data-tex="\sum_m a_{1m}\,da_{1m}=-0.2017,\qquad dS=\begin{bmatrix}-0.0675&0.1959&-0.1283\\0&0&0\\0&0&0\end{bmatrix}"></div><p>From each <span class="math-inline" data-tex="da_{1j}"></span> we subtract the mean −0.202 and multiply the result by <span class="math-inline" data-tex="a_{1j}"></span>. A row of <span class="math-inline" data-tex="dS"></span> adds up to zero. The signs tell where the scores will go: CLS→film will decrease (0.196 &gt; 0), CLS→good and CLS→CLS will increase.</p></div>
<div class="step-panel" data-focus="bn-f4" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-a3 bn-m3 bn-c1 bn-mQK bn-tab4 bn-f4"><div class="step-kicker">Step 5 · dQ and dK</div><h4>The query only for CLS, the keys for all</h4><div class="math-display" data-tex="\begin{gathered}dQ=\frac{dS\,K}{\sqrt{2}}=\begin{bmatrix}0.1600&-0.2531\\0&0\\0&0\end{bmatrix} \\ dK=\frac{dS^{\top}Q}{\sqrt{2}}=\begin{bmatrix}-0.0477&-0.0239\\0.1385&0.0692\\-0.0908&-0.0454\end{bmatrix}\end{gathered}"></div><p><span class="math-inline" data-tex="dQ"></span> is nonzero only in the first row. Each row of <span class="math-inline" data-tex="dK"></span> equals <span class="math-inline" data-tex="ds_{1j}\,q_1/\sqrt2"></span>: all three are parallel to <span class="math-inline" data-tex="q_1"></span> and add up to zero.</p></div>
<div class="step-panel" data-focus="bn-f5" data-on="bn-m0 bn-a1 bn-m1 bn-a2 bn-m2 bn-vb bn-mV bn-a3 bn-m3 bn-c1 bn-mQK bn-a5 bn-mW bn-tab5 bn-f5"><div class="step-kicker">Step 6 · dW</div><h4><span class="math-inline" data-tex="X^{\top}"></span> collects the contributions</h4><div class="math-display" data-tex="\begin{gathered}dW_q=\begin{bmatrix}0.1600&-0.2531\\0&0\end{bmatrix} \\ dW_k=\begin{bmatrix}-0.1385&-0.0692\\0.2292&0.1146\end{bmatrix} \\ dW_v=\begin{bmatrix}-0.2392&0.3589\\-0.0376&0.0564\end{bmatrix}\end{gathered}"></div><p>The second row of <span class="math-inline" data-tex="dW_q"></span> is zero: the only query with a nonzero gradient belongs to CLS, and in <span class="math-inline" data-tex="x_1=(1;\,0)"></span> the second coordinate is zero. <span class="math-inline" data-tex="dW_k"></span> and <span class="math-inline" data-tex="dW_v"></span> receive contributions from all tokens.</p></div>
</div>
</div>
<p class="stage-hint"><span class="math-inline" data-tex="dO,\ dA,\ dS"></span> and <span class="math-inline" data-tex="dQ"></span> have zero rows because the loss sees only the CLS output.</p>
<div class="callout-red">
<strong>Softmax can choke the gradient.</strong> The elements of <span class="math-inline" data-tex="dA"></span> reach 0.73 in absolute value, while <span class="math-inline" data-tex="dS"></span> reaches only 0.20: the softmax Jacobian multiplies by the weights and subtracts the mean. If the scores are large and a row of <span class="math-inline" data-tex="A"></span> is almost one-hot, these factors are close to zero, and the queries and keys stop learning. That is why the scores are divided by <span class="math-inline" data-tex="\sqrt{d_k}"></span>: without scaling, at large <span class="math-inline" data-tex="d_k"></span> the dot products are huge, softmax saturates, and the gradient to <span class="math-inline" data-tex="Q"></span> and <span class="math-inline" data-tex="K"></span> vanishes.
</div>
<hr/>

<h2 id="attention-part-15">Part 16. Gradient check and a training step</h2>
<p>
  The analytic gradient is easy to compare with a numerical one: shift one parameter by a small <span class="math-inline" data-tex="\varepsilon"></span> in both directions and divide the difference of the losses by <span class="math-inline" data-tex="2\varepsilon"></span>. Agreement to the tenth decimal place means there is no mistake in the derivation.
</p>
<div class="worked-example">
<div class="worked-label">Central difference check · ε = 10⁻⁶</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Largest discrepancy over dW_q and dW_k</span>
<div class="math-display worked-math" data-tex="\max|dW-dW_{\text{num}}|\approx1.4\cdot10^{-10}"></div>
</div>
<div class="worked-cell">
<span>Over dW_o and dc</span>
<div class="math-display worked-math" data-tex="\max|d\theta-d\theta_{\text{num}}|\approx2.7\cdot10^{-11}"></div>
</div>
<div class="worked-cell worked-result">
<span>Over dW_v</span>
<div class="math-display worked-math" data-tex="\max|dW_v-dW_{v,\text{num}}|\approx5.1\cdot10^{-11}"></div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> discrepancies of order <span class="math-inline" data-tex="10^{-10}"></span> come from rounding noise. The softmax Jacobian, the fork into <span class="math-inline" data-tex="dA"></span> and <span class="math-inline" data-tex="dV"></span>, and the exchange between <span class="math-inline" data-tex="Q"></span> and <span class="math-inline" data-tex="K"></span> are written correctly.</p>
</div>
<p>
  One gradient descent step is left. We subtract <span class="math-inline" data-tex="\eta\cdot\text{gradient}"></span> from each parameter and compute the loss on the same example again.
</p>
<div class="math-display" data-tex="W_q\leftarrow W_q-\eta\,dW_q,\quad W_k\leftarrow W_k-\eta\,dW_k,\quad W_v\leftarrow W_v-\eta\,dW_v,\quad W_o\leftarrow W_o-\eta\,dW_o,\quad c\leftarrow c-\eta\,dc"></div>
<div class="worked-example">
<div class="worked-label">One step · η = 0.5</div>
<div class="worked-grid">
<div class="worked-cell">
<span>Loss before the step</span>
<div class="math-display worked-math" data-tex="L = 0.4548"></div>
</div>
<div class="worked-cell worked-result">
<span>Loss after the step</span>
<div class="math-display worked-math" data-tex="L = 0.1776"></div>
</div>
</div>
<p class="worked-reading"><strong>How to read this:</strong> one step along the correct gradient reduced the loss on the same example by a factor of 2.6, and the probability of the positive class went up.</p>
</div>
<h3>What one step looks like for W<sub>q</sub></h3>
<p>
  From each weight we subtract the learning rate multiplied by its gradient. Below is the same operation for the query matrix <span class="math-inline" data-tex="W_q"></span> in numbers; the second step highlights the second row: the gradient there is zero, and the weights do not change.
</p>
<div aria-label="One gradient descent step for the query matrix" class="stage numeric-stage" id="stageGD" tabindex="0">
<div class="stage-figure">
<svg aria-label="One gradient descent step for the query matrix" class="rnn-svg" id="gd-svg" role="img" viewbox="0 0 960 400">
<style>#gd-svg text { font-family: Helvetica, Arial, sans-serif; }</style>
<defs><marker id="gd-arrow2" markerheight="8" markerwidth="8" orient="auto" refx="6" refy="4.0"><path d="M0,0 L8,4.0 L0,8 Z" fill="#73B222"></path></marker></defs><foreignObject x="30" y="6.16" width="433" height="42" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:19px;color:#111111;font-weight:700"><span>Gradient descent step: <span data-tex="W_q \leftarrow W_q - \eta\, dW_q"></span></span></div></foreignObject>
<foreignObject x="30" y="36.82" width="704" height="29" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>We subtract the gradient multiplied by <span data-tex="\eta = 0.5"></span>. <span data-tex="W_q"></span> is shown; the other parameters are updated the same way.</span></div></foreignObject>
<g data-key="gd-base"><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="190" y="120"></rect><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="254" y="120"></rect><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="190" y="160"></rect><rect fill="#FFF8D9" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="254" y="160"></rect><path d="M 189 115 L 183 115 L 183 205 L 189 205" fill="none" stroke="#C29E08" stroke-width="1.8"></path><path d="M 319 115 L 325 115 L 325 205 L 319 205" fill="none" stroke="#C29E08" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="222.0" y="144.1">1.00</text><text fill="#111" font-size="12" text-anchor="middle" x="286.0" y="144.1">0.50</text><text fill="#111" font-size="12" text-anchor="middle" x="222.0" y="184.1">−0.50</text><text fill="#111" font-size="12" text-anchor="middle" x="286.0" y="184.1">1.00</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="254.0" y="106">2 × 2</text><foreignObject x="203" y="201.46" width="102" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="W_q"></span> (before)</span></div></foreignObject><text fill="#5E5850" font-size="13" text-anchor="end" x="178" y="145">coord. 1</text><text fill="#5E5850" font-size="13" text-anchor="end" x="178" y="185">coord. 2</text><foreignObject x="307" y="138.52" width="114" height="40" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#111111;font-weight:400" data-tex="-\,0.5\,\times"></div></foreignObject><rect fill="rgb(255,205,205)" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="410" y="120"></rect><rect fill="rgb(255,182,182)" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="474" y="120"></rect><rect fill="#F4F3EF" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="410" y="160"></rect><rect fill="#F4F3EF" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="474" y="160"></rect><path d="M 409 115 L 403 115 L 403 205 L 409 205" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><path d="M 539 115 L 545 115 L 545 205 L 539 205" fill="none" stroke="#C30B0A" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="442.0" y="144.1">0.160</text><text fill="#111" font-size="12" text-anchor="middle" x="506.0" y="144.1">−0.253</text><text fill="#111" font-size="12" text-anchor="middle" x="442.0" y="184.1">0.000</text><text fill="#111" font-size="12" text-anchor="middle" x="506.0" y="184.1">0.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="474.0" y="106">2 × 2</text><foreignObject x="446" y="201.46" width="56" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700" data-tex="dW_q"></div></foreignObject><text fill="#111" font-size="20" text-anchor="middle" x="589.0" y="165">=</text><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="640" y="120"></rect><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="704" y="120"></rect><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="640" y="160"></rect><rect fill="#E8F3DC" height="40" stroke="#C9C2B8" stroke-width="1" width="64" x="704" y="160"></rect><path d="M 639 115 L 633 115 L 633 205 L 639 205" fill="none" stroke="#73B222" stroke-width="1.8"></path><path d="M 769 115 L 775 115 L 775 205 L 769 205" fill="none" stroke="#73B222" stroke-width="1.8"></path><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="144.1">0.920</text><text fill="#111" font-size="12" text-anchor="middle" x="736.0" y="144.1">0.627</text><text fill="#111" font-size="12" text-anchor="middle" x="672.0" y="184.1">−0.500</text><text fill="#111" font-size="12" text-anchor="middle" x="736.0" y="184.1">1.000</text><text fill="#5E5850" font-size="13" font-weight="700" text-anchor="middle" x="704.0" y="106">2 × 2</text><foreignObject x="649" y="201.46" width="110" height="31" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:700"><span><span data-tex="W_q"></span> (after)</span></div></foreignObject><text fill="#5E5850" font-size="13" text-anchor="start" x="782" y="145">coord. 1</text><text fill="#5E5850" font-size="13" text-anchor="start" x="782" y="185">coord. 2</text><rect class="formula-bg" height="90" rx="12" width="360" x="60" y="280"></rect><text class="v-small" text-anchor="middle" x="240" y="312">Loss before the step</text><foreignObject x="170.5" y="312.8" width="139" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#C30B0A;font-weight:400" data-tex="L = 0.4548"></div></foreignObject><path class="edge-green" d="M430 325 L470 325" marker-end="url(#gd-arrow2)"></path><rect class="formula-bg" height="90" rx="12" width="360" x="500" y="280"></rect><text class="v-small" text-anchor="middle" x="680" y="312">Loss after the step (same example)</text><foreignObject x="610.5" y="312.8" width="139" height="44" pointer-events="none"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:20px;color:#73B222;font-weight:400" data-tex="L = 0.1776"></div></foreignObject></g>
<g data-key="gd-hl" data-only="1"><rect fill="#D83BB9" fill-opacity="0.3" height="40" stroke="#D83BB9" stroke-width="2.2" width="128" x="190" y="160"></rect><rect fill="#D83BB9" fill-opacity="0.3" height="40" stroke="#D83BB9" stroke-width="2.2" width="128" x="410" y="160"></rect><rect fill="#D83BB9" fill-opacity="0.3" height="40" stroke="#D83BB9" stroke-width="2.2" width="128" x="640" y="160"></rect></g>
</svg>
</div>
<div class="stage-bar"><button data-nav="prev" type="button">← Back</button><button data-nav="next" type="button">Next →</button><div class="stage-progress"></div><div class="stage-counter"></div></div>
<div class="stage-notes">
<div class="step-panel" data-focus="gd-base" data-on="gd-base"><div class="step-kicker">Step 1 · the whole matrix</div><h4><span class="math-inline" data-tex="W_q \leftarrow W_q - \eta\, dW_q"></span></h4><p>Each of the four cells is updated independently: <span class="math-inline" data-tex="\eta=0.5"></span> of the gradient is subtracted from the old weight. The loss on the same example falls from 0.4548 to 0.1776.</p></div>
<div class="step-panel" data-focus="gd-hl" data-on="gd-base gd-hl"><div class="step-kicker">Step 2 · one row</div><h4>The second row did not move</h4><p><span class="math-inline" data-tex="-0.5-0.5\cdot0=-0.5"></span> and <span class="math-inline" data-tex="1-0.5\cdot0=1"></span>. Row m of the matrix <span class="math-inline" data-tex="W_q"></span> is multiplied by coordinate m of the token, and the only token with a nonzero query gradient, CLS, has a zero second coordinate.</p></div>
</div>
</div>
<p class="stage-hint"><span class="math-inline" data-tex="W_k,\ W_v,\ W_o"></span> and <span class="math-inline" data-tex="c"></span> are updated in exactly the same way: by subtracting <span class="math-inline" data-tex="\eta"></span> times their gradient.</p>
<div class="callout">
<strong>The gradient is correct, and the step works.</strong> We passed the sentence forward to the loss, brought the derivative back through the attention softmax to every projection, compared it with the numerical one, and took a training step. This is the full training cycle of one self-attention head. A transformer has dozens of such heads and thousands of tokens.
</div>
<hr/>

<h2 id="attention-part-16">Part 17. Implementation 1: numpy and functions</h2>
<p>Now the same computation in code. The first version is two functions: the forward pass returns the output and a cache; the backward pass takes the gradient of the output and the cache and returns the gradients of the input and the weights. The cache is exactly the table from Part 13. Each line of the backward pass is one formula from Part 14, in the same order.</p>

```python
import numpy as np

def softmax(S):
    E = np.exp(S - S.max(axis=-1, keepdims=True))   # subtract the row maximum
    return E / E.sum(axis=-1, keepdims=True)

def attention_forward(X, Wq, Wk, Wv):
    Q, K, V = X @ Wq, X @ Wk, X @ Wv                # [T, d_k] each
    S = Q @ K.T / np.sqrt(Q.shape[-1])              # [T, T] scores
    A = softmax(S)                                  # [T, T] rows add up to 1
    O = A @ V                                       # [T, d_v] mix of values
    cache = (X, Q, K, V, A)
    return O, cache

def attention_backward(dO, cache, Wq, Wk, Wv):
    X, Q, K, V, A = cache
    dA = dO @ V.T                                   # branch through the weights
    dV = A.T @ dO                                   # branch of the values, bypasses softmax
    dS = A * (dA - (A * dA).sum(axis=-1, keepdims=True))   # softmax Jacobian per row
    dQ = dS @ K / np.sqrt(Q.shape[-1])
    dK = dS.T @ Q / np.sqrt(Q.shape[-1])
    dWq, dWk, dWv = X.T @ dQ, X.T @ dK, X.T @ dV
    dX = dQ @ Wq.T + dK @ Wk.T + dV @ Wv.T
    return dX, dWq, dWk, dWv

def loss_and_grads(X, y, Wq, Wk, Wv, Wo, c):
    O, cache = attention_forward(X, Wq, Wk, Wv)
    z = O[0] @ Wo + c                               # take only the <CLS> output
    p = softmax(z)
    L = -np.log(p[y])
    dz = p.copy(); dz[y] -= 1                       # p − y
    dWo, dc = np.outer(O[0], dz), dz
    dO = np.zeros_like(O); dO[0] = dz @ Wo.T        # the loss does not see the other rows
    dX, dWq, dWk, dWv = attention_backward(dO, cache, Wq, Wk, Wv)
    return L, cache[-1], dict(Wq=dWq, Wk=dWk, Wv=dWv, Wo=dWo, c=dc)

X  = np.array([[1., 0.], [0., 1.], [1., -1.]])      # <CLS>, film, good
y  = 1                                              # class “positive”
W  = dict(Wq=np.array([[1., .5], [-.5, 1.]]),
          Wk=np.array([[.5, 1.], [1., -.5]]),
          Wv=np.array([[1., 0.], [.5, 1.]]),
          Wo=np.array([[-.5, .5], [1., -.5]]),
          c =np.zeros(2))

L, A, G = loss_and_grads(X, y, **W)
np.set_printoptions(precision=4, suppress=True)
print("L =", round(L, 4))                         # 0.4548
print("A =\n", A)                                  # row <CLS>: 0.4121 0.3454 0.2425
print("dWq =\n", G["Wq"])                         # [[0.16 -0.2531] [0. 0.]]

# central difference check
eps, worst = 1e-6, 0.0
for name, P in W.items():
    for idx in np.ndindex(P.shape):
        old = P[idx]
        P[idx] = old + eps; Lp = loss_and_grads(X, y, **W)[0]
        P[idx] = old - eps; Lm = loss_and_grads(X, y, **W)[0]
        P[idx] = old
        worst = max(worst, abs((Lp - Lm) / (2 * eps) - G[name][idx]))
print(f"largest discrepancy: {worst:.1e}")         # 1.4e-10
```

<div class="callout-blue"><strong>How to read this.</strong> The loss and the row <code>A</code> match the numbers of Part 12, and <code>dWq</code> matches Part 15: the second row is zero because the only query with a nonzero gradient belongs to ⟨CLS⟩, and the second coordinate of its embedding is zero. The check over all 18 parameters gave 1.4·10⁻¹⁰.</div>
<div class="callout"><strong>Key point of this part:</strong> attention forward takes four lines of numpy, backward takes seven; backward needs only Q, K, V, A, and X, which forward saves in the cache.</div>

<hr/>

<h2 id="attention-part-17">Part 18. Implementation 2: numpy and classes</h2>
<p>Functions become inconvenient when there are many layers: every cache and every gradient has to be carried around by hand. So libraries are built from modules with a common contract: <code>forward</code> itself remembers what is needed, <code>backward</code> receives <span class="math-inline" data-tex="\partial L/\partial\text{output}"></span>, accumulates the gradients of its parameters with <code>+=</code>, and returns <span class="math-inline" data-tex="\partial L/\partial\text{input}"></span>. Below are seven classes: <code>Module</code>, <code>Linear</code>, <code>Softmax</code>, <code>SelfAttention</code>, <code>CrossEntropyLoss</code>, <code>CLSClassifier</code>, and <code>SGD</code>. The attention works with a batch <code>[B, T, d]</code> and supports a causal mask.</p>
<table class="shape-table"><thead><tr><th>Module</th><th>forward</th><th>backward</th><th>Remembers</th></tr></thead><tbody>
<tr><td><code>Linear</code></td><td><code>X @ W (+ b)</code></td><td><code>dW += Xᵀ·dY</code>, return <code>dY·Wᵀ</code></td><td><code>X</code></td></tr>
<tr><td><code>Softmax</code></td><td>over the last axis</td><td><code>A ⊙ (dA − Σ A⊙dA)</code></td><td><code>A</code></td></tr>
<tr><td><code>SelfAttention</code></td><td>three <code>Linear</code>, <code>S</code>, the mask, <code>A @ V</code></td><td>the fork into <code>dA</code> and <code>dV</code>, the <code>dQ</code>/<code>dK</code> exchange, the sum of three <code>dX</code></td><td><code>Q, K, V, A</code></td></tr>
<tr><td><code>CrossEntropyLoss</code></td><td>the mean of <code>−log p_y</code></td><td><code>(p − y)/B</code></td><td><code>p, y</code></td></tr>
</tbody></table>

```python
import numpy as np

class Module:
    """Contract: forward remembers what is needed, backward receives dL/d(output),
    accumulates parameter gradients (+=) and returns dL/d(input)."""
    def __init__(self):
        self.params, self.grads = {}, {}
    def zero_grad(self):
        for g in self.grads.values():
            g[...] = 0.0
    def modules(self):
        return [self]

class Linear(Module):
    def __init__(self, W, b=None):
        super().__init__()
        self.params["W"] = np.array(W, float)
        self.grads["W"] = np.zeros_like(self.params["W"])
        if b is not None:
            self.params["b"] = np.array(b, float)
            self.grads["b"] = np.zeros_like(self.params["b"])
    def forward(self, X):                           # X: [..., d_in]
        self.X = X
        out = X @ self.params["W"]
        return out + self.params["b"] if "b" in self.params else out
    def backward(self, dY):                         # dY: [..., d_out]
        X2, dY2 = self.X.reshape(-1, self.X.shape[-1]), dY.reshape(-1, dY.shape[-1])
        self.grads["W"] += X2.T @ dY2               # sum over the batch and tokens
        if "b" in self.params:
            self.grads["b"] += dY2.sum(axis=0)
        return dY @ self.params["W"].T

class Softmax(Module):
    def forward(self, S):
        E = np.exp(S - S.max(axis=-1, keepdims=True))
        self.A = E / E.sum(axis=-1, keepdims=True)
        return self.A
    def backward(self, dA):
        A = self.A
        return A * (dA - (A * dA).sum(axis=-1, keepdims=True))

class SelfAttention(Module):
    def __init__(self, Wq, Wk, Wv, causal=False):
        super().__init__()
        self.q, self.k, self.v = Linear(Wq), Linear(Wk), Linear(Wv)
        self.softmax, self.causal = Softmax(), causal
    def modules(self):
        return [self.q, self.k, self.v]
    def forward(self, X):                           # X: [B, T, d]
        self.Q, self.K, self.V = self.q.forward(X), self.k.forward(X), self.v.forward(X)
        self.scale = 1.0 / np.sqrt(self.Q.shape[-1])
        S = self.Q @ self.K.swapaxes(-1, -2) * self.scale      # [B, T, T]
        if self.causal:
            T = S.shape[-1]
            S = np.where(np.triu(np.ones((T, T), bool), 1), -np.inf, S)
        self.A = self.softmax.forward(S)
        return self.A @ self.V                      # [B, T, d_v]
    def backward(self, dO):
        dA = dO @ self.V.swapaxes(-1, -2)
        dV = self.A.swapaxes(-1, -2) @ dO
        dS = self.softmax.backward(dA)              # under the mask A=0 → dS=0
        dQ = dS @ self.K * self.scale
        dK = dS.swapaxes(-1, -2) @ self.Q * self.scale
        return self.q.backward(dQ) + self.k.backward(dK) + self.v.backward(dV)

class CrossEntropyLoss:
    def forward(self, z, y):                        # z: [B, C], y: [B]
        E = np.exp(z - z.max(axis=-1, keepdims=True))
        self.p, self.y = E / E.sum(axis=-1, keepdims=True), y
        return -np.log(self.p[np.arange(len(y)), y]).mean()
    def backward(self):
        d = self.p.copy()
        d[np.arange(len(self.y)), self.y] -= 1
        return d / len(self.y)                      # (p − y) / B

class CLSClassifier(Module):
    def __init__(self, attn, head):
        super().__init__()
        self.attn, self.head = attn, head
    def modules(self):
        return self.attn.modules() + self.head.modules()
    def forward(self, X):
        self.O = self.attn.forward(X)               # [B, T, d_v]
        return self.head.forward(self.O[:, 0])      # only <CLS>: [B, C]
    def backward(self, dz):
        dO = np.zeros_like(self.O)
        dO[:, 0] = self.head.backward(dz)
        return self.attn.backward(dO)

class SGD:
    def __init__(self, model, lr):
        self.model, self.lr = model, lr
    def step(self):
        for m in self.model.modules():
            for k in m.params:
                m.params[k] -= self.lr * m.grads[k]
    def zero_grad(self):
        for m in self.model.modules():
            m.zero_grad()

# ---------------- run on our example ----------------
X = np.array([[[1., 0.], [0., 1.], [1., -1.]]])       # [B=1, T=3, d=2]
y = np.array([1])
model = CLSClassifier(
    SelfAttention(Wq=[[1, .5], [-.5, 1]], Wk=[[.5, 1], [1, -.5]], Wv=[[1, 0], [.5, 1]]),
    Linear(W=[[-.5, .5], [1, -.5]], b=[0, 0]))
loss_fn, opt = CrossEntropyLoss(), SGD(model, lr=0.5)

def loss_at():
    return loss_fn.forward(model.forward(X), y)

opt.zero_grad()
L = loss_at()
dX = model.backward(loss_fn.backward())
print("shapes:", "X", X.shape, "Q", model.attn.Q.shape, "A", model.attn.A.shape, "z", model.head.forward(model.O[:, 0]).shape)
# shapes: X (1, 3, 2) Q (1, 3, 2) A (1, 3, 3) z (1, 2)
print(f"L = {L:.4f}")                                   # 0.4548
np.set_printoptions(precision=4, suppress=True)
print("dWk =\n", model.attn.k.grads["W"])               # [[-0.1385 -0.0692] [0.2292 0.1146]]
print("dX  =\n", dX[0])                                 # [[-0.1649 -0.2183] [0.0123 0.2301] [-0.1794 0.0206]]

eps, worst = 1e-6, 0.0
for m in model.modules():
    for k, P in m.params.items():
        for idx in np.ndindex(P.shape):
            old = P[idx]
            P[idx] = old + eps; Lp = loss_at()
            P[idx] = old - eps; Lm = loss_at()
            P[idx] = old
            worst = max(worst, abs((Lp - Lm) / (2 * eps) - m.grads[k][idx]))
print(f"parameter check: {worst:.1e}")             # 1.4e-10

opt.step()
print(f"L after a step with η=0.5: {loss_at():.4f}")         # 0.1776

# the same network with a causal mask: <CLS> sees only itself
causal = CLSClassifier(
    SelfAttention(Wq=[[1, .5], [-.5, 1]], Wk=[[.5, 1], [1, -.5]], Wv=[[1, 0], [.5, 1]], causal=True),
    Linear(W=[[-.5, .5], [1, -.5]], b=[0, 0]))
Lc = loss_fn.forward(causal.forward(X), y)
print("with mask: row <CLS> in A =", causal.attn.A[0, 0].round(4), f" L = {Lc:.4f}")
# with mask: row <CLS> in A = [1. 0. 0.]  L = 0.3133
```

<div class="callout-red"><strong>Three places where such classes usually break.</strong> First: <code>=</code> instead of <code>+=</code> in <code>Linear.backward</code>. The projections <code>q</code>, <code>k</code>, <code>v</code> get their gradient once, but if a module is called twice (shared weights), the second call overwrites the first. Second: a forgotten <code>zero_grad</code>; without it the gradients pile up between steps. Third: the mask. Put <code>−∞</code> into <code>S</code>, not zero; then <code>A</code> under the mask is exactly 0, and the softmax formula itself gives zero <code>dS</code> in these cells, so backward needs no separate masking.</div>
<p>The last line shows an unexpected side effect. With a causal mask ⟨CLS⟩ sees only itself, its output is <span class="math-inline" data-tex="v_1=(1;\ 0)"></span>, and with these untrained weights the loss is even lower: 0.3133 versus 0.4548. This is not an argument for the mask: the value of ⟨CLS⟩ itself just happens to point toward “positive”. With such a mask ⟨CLS⟩ does not see a single word of the sentence, so a classifier on the first token uses no mask: the mask is for a decoder, where a token must not see the following ones.</p>
<div class="callout"><strong>Key point of this part:</strong> a module with the forward/backward contract and gradient accumulation turns the derivation of Parts 13–14 into a reusable block; numerically the classes give the same 0.4548, 1.4·10⁻¹⁰, and 0.1776.</div>

<hr/>

<h2 id="attention-part-18">Part 19. Implementation 3: PyTorch</h2>
<p>In PyTorch there is no need to write backward: autograd builds a graph during forward and walks it back on its own. Only the forward pass remains, which is exactly the formula of Part 9. To compare with numpy without losing precision, we compute in <code>float64</code>; the weights are copied unchanged.</p>

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.set_default_dtype(torch.float64)          # float64, to compare with numpy down to 1e-12

class SelfAttention(nn.Module):
    def __init__(self, d, d_k, causal=False):
        super().__init__()
        self.q = nn.Linear(d, d_k, bias=False)
        self.k = nn.Linear(d, d_k, bias=False)
        self.v = nn.Linear(d, d_k, bias=False)
        self.causal = causal

    def forward(self, X):                       # X: [B, T, d]
        Q, K, V = self.q(X), self.k(X), self.v(X)
        S = Q @ K.transpose(-2, -1) / Q.shape[-1] ** 0.5
        if self.causal:
            T = S.shape[-1]
            S = S.masked_fill(torch.triu(torch.ones(T, T, dtype=torch.bool), 1), float("-inf"))
        self.A = S.softmax(dim=-1)
        return self.A @ V

class CLSClassifier(nn.Module):
    def __init__(self, d=2, d_k=2, n_classes=2):
        super().__init__()
        self.attn = SelfAttention(d, d_k)
        self.head = nn.Linear(d_k, n_classes)

    def forward(self, X):
        return self.head(self.attn(X)[:, 0])    # only the <CLS> output

model = CLSClassifier()
with torch.no_grad():                            # nn.Linear stores W as [out, in], hence .T
    model.attn.q.weight.copy_(torch.tensor([[1, .5], [-.5, 1]]).T)
    model.attn.k.weight.copy_(torch.tensor([[.5, 1], [1, -.5]]).T)
    model.attn.v.weight.copy_(torch.tensor([[1, 0], [.5, 1]]).T)
    model.head.weight.copy_(torch.tensor([[-.5, .5], [1, -.5]]).T)
    model.head.bias.zero_()

X = torch.tensor([[[1., 0.], [0., 1.], [1., -1.]]], requires_grad=True)
y = torch.tensor([1])

loss = F.cross_entropy(model(X), y)
loss.backward()                                  # the whole backward of Parts 13–14 in one line

print(f"L = {loss.item():.4f}")                  # 0.4548
print(model.attn.A[0, 0].detach())               # row <CLS>: 0.4121 0.3454 0.2425
print(model.attn.k.weight.grad.T)                # dW_k: [[-0.1385 -0.0692] [0.2292 0.1146]]
print(X.grad[0])                                 # dX:   [[-0.1649 -0.2183] [0.0123 0.2301] [-0.1794 0.0206]]

# the built-in function computes the same thing
Q, K, V = model.attn.q(X), model.attn.k(X), model.attn.v(X)
Z_ref = F.scaled_dot_product_attention(Q, K, V)
print((Z_ref - model.attn(X)).abs().max().item())   # about 1e-16

# and an automatic central difference check
f = lambda X: F.cross_entropy(model(X), y)
print(torch.autograd.gradcheck(f, (X,)))            # True
```

<div class="callout-red"><strong>The main trap: the shape of the weights.</strong> <code>nn.Linear(d_in, d_out)</code> stores <code>weight</code> with shape <code>[d_out, d_in]</code> and computes <code>X @ weight.T</code>. So the matrices from the article are copied with <code>.T</code>, and the gradient <code>weight.grad</code> is also transposed relative to our <code>dW</code>. For square 2 × 2 matrices this mistake raises no exception, it silently gives different numbers.</div>
<p>The built-in <code>F.scaled_dot_product_attention</code> does the same as our line <code>softmax(QKᵀ/√d_k)V</code>, only faster: on a GPU it does not store the whole matrix <span class="math-inline" data-tex="A"></span> but recomputes it in backward (the technique from Part 13). The multi-head version is <code>nn.MultiheadAttention</code>: inside are the same projections, a head axis, and <span class="math-inline" data-tex="W_O"></span>.</p>
<div class="callout"><strong>Key point of this part:</strong> in PyTorch you write only forward, and autograd provides backward; the manual implementation is there to understand what exactly autograd computes and to check it against your own numbers.</div>

<hr/>

<h2 id="attention-part-19">Part 20. What you should be able to reproduce from memory</h2>
<ol class="end-list">
<li>Seq2seq on RNNs is limited by one vector of fixed length: the whole sentence has to pass through <span class="math-inline" data-tex="h_T"></span>.</li>
<li>At each decoder step attention builds its own context: scores → softmax → <span class="math-inline" data-tex="c_t=\sum_i a_{ti}h_i"></span>. Together the rows of weights form an alignment matrix that nobody labeled.</li>
<li>Attention weights are parallel; only recurrence makes the model sequential. Self-attention removes it: the queries and keys are words of the same sentence.</li>
<li>Attention works as a soft lookup: the query is compared with all keys, softmax gives the shares, and the output is a mix of values.</li>
<li><span class="math-inline" data-tex="Q=XW_q,\ K=XW_k,\ V=XW_v"></span>: three linear projections of one embedding, usually into <span class="math-inline" data-tex="d_k&lt;d"></span>.</li>
<li><span class="math-inline" data-tex="O=\operatorname{softmax}(QK^{\top}/\sqrt{d_k})\,V"></span>: one row is one token, and two matrix multiplications process all tokens.</li>
<li>Without <span class="math-inline" data-tex="\sqrt{d_k}"></span> the spread of the scores grows as √d<sub>k</sub>, softmax saturates, and the gradient to Q and K fades.</li>
<li>Heads: h projections of size d/h, concatenation, and <span class="math-inline" data-tex="W_O"></span>; there are still <span class="math-inline" data-tex="4d^2"></span> parameters.</li>
<li>Backward: <span class="math-inline" data-tex="dA=dO\,V^{\top},\ dV=A^{\top}dO,\ dS=A\odot(dA-\textstyle\sum A\odot dA),\ dQ=dS\,K/\sqrt{d_k},\ dK=dS^{\top}Q/\sqrt{d_k}"></span>.</li>
<li>The gradient reaches the query of its own token only, but the keys and values of all tokens it looked at; forward has to store the matrix A of size T × T.</li>
</ol>
<p>The main picture: in forward, a row of weights mixes the values of all words, and in backward it hands the gradient back to them. Masks, heads, and encoder-decoder cross-attention use the same row, repeated and restricted.</p>
