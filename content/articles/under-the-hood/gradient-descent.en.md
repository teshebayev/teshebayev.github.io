<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .prose .step-math-label { display: block; margin-top: 14px; font-size: 12px; font-weight: 700; text-transform: uppercase; letter-spacing: .06em; color: var(--text-muted); }
  .prose .step-math .math-display { margin: 4px 0 8px; }
  .prose .gd-live { border: 1px solid var(--border); border-radius: 16px; padding: 18px 20px; margin: 26px 0; background: var(--bg-elev); }
  .prose .gd-live-head strong { font-size: 17px; }
  .prose .gd-live-head p { margin: 6px 0 0; font-size: 14px; color: var(--text-muted); }
  .prose .gd-live-figure { margin-top: 14px; background: #FFFFFF; border: 1px solid #E0DDD3; border-radius: 10px; }
  .prose .gd-live-figure svg { display: block; width: 100%; height: auto; font-family: Helvetica, Arial, sans-serif; }
  .prose .gd-controls { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px 22px; margin-top: 16px; }
  .prose .gd-control label { display: flex; justify-content: space-between; gap: 10px; font-size: 14px; color: var(--text-muted); margin-bottom: 6px; }
  .prose .gd-control output { font-variant-numeric: tabular-nums; font-weight: 700; color: var(--text); }
  .prose .gd-control input[type=range] { width: 100%; accent-color: #3576C0; }
  .prose .gd-buttons { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; margin-top: 14px; }
  .prose .gd-btn { font: inherit; font-size: 14px; font-weight: 700; color: var(--text); background: var(--bg-elev); border: 1px solid var(--accent); border-radius: 9px; padding: 6px 14px; cursor: pointer; }
  .prose .gd-btn:hover { background: var(--accent); color: var(--bg-elev); }
  .prose .gd-btn[disabled] { opacity: .35; cursor: default; }
  .prose .gd-btn[disabled]:hover { background: var(--bg-elev); color: var(--text); }
  .prose .gd-chip { font: inherit; font-size: 13px; color: var(--text); background: transparent; border: 1px solid var(--border); border-radius: 999px; padding: 4px 11px; cursor: pointer; }
  .prose .gd-chip.is-on { border-color: #3576C0; background: rgba(53, 118, 192, .12); font-weight: 700; }
  .prose .gd-metrics { display: grid; grid-template-columns: repeat(auto-fit, minmax(100px, 1fr)); gap: 10px; margin-top: 14px; }
  .prose .gd-metric { border: 1px solid var(--border); border-radius: 10px; padding: 7px 10px; }
  .prose .gd-metric span { display: block; font-size: 12px; color: var(--text-muted); }
  .prose .gd-metric strong { font-size: 16px; font-variant-numeric: tabular-nums; }
  .prose .gd-calc { margin-top: 12px; padding: 8px 10px; border: 1px solid var(--border); border-radius: 10px; text-align: center; font-size: 15px; overflow-x: auto; min-height: 42px; }
  .prose .gd-status { margin: 10px 0 0; font-size: 14px; color: var(--text-muted); min-height: 21px; }
  .prose .gd-code { margin-top: 14px; padding: 8px 0; border: 1px solid var(--border); border-radius: 10px; font-family: var(--font-mono, ui-monospace, SFMono-Regular, Menlo, monospace); font-size: 13.5px; overflow-x: auto; }
  .prose .gd-code div { padding: 2px 12px; white-space: pre; border-left: 3px solid transparent; }
  .prose .gd-code .is-given { color: var(--text-muted); }
  .prose .gd-code .is-on { background: rgba(194, 158, 8, .16); border-left-color: #C29E08; font-weight: 700; }
  .prose .gd-note { margin-top: 12px; }
  .prose .gd-note h4 { margin: 0 0 4px; font-size: 18px; font-weight: 700; }
  .prose .gd-note p { margin: 6px 0; font-size: 15.5px; }
  .prose .gd-note .math-display, .prose .gd-note-numbers { margin: 4px 0 8px; overflow-x: auto; text-align: center; }
  .prose .gd-metric-wide { grid-column: span 2; }
  .prose .step-math .katex-display, .prose .gd-note .katex-display { margin: .35em 0; }
  .prose .gd-table-wrap { margin-top: 12px; max-height: 196px; overflow-y: auto; }
  .prose .gd-table-wrap .shape-table { margin: 0; }
  .prose .gd-radios { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 14px; }
  .prose .gd-live pre { margin: 0; }
</style>
<p class="lead">
  A model learns like this: we compute the error, see in which direction it grows, and move the parameters slightly the opposite way. That is gradient descent. We will work through it on two points and a line, where every number can be checked on a calculator.
</p>

<p>
<p>
  We start with one variable: the derivative and the tangent. Then we take two, and the gradient and the height map appear. After that come the training loop with SGD and momentum, a descent step for a network with twelve parameters, and NumPy code. Most parts have sliders, so you can move the parameters yourself.
</p>

<div class="semantic-key" aria-label="Color key for the article">
  <span><i style="background:#3576C0"></i>data and model</span> <span><i style="background:#C29E08"></i>parameter and operation</span> <span><i style="background:#73B222"></i>result of a step</span> <span><i style="background:#C30B0A"></i>error, derivative, gradient</span>
</div>


<div class="callout-blue">
  <strong>How to use the interactives:</strong> in the step-by-step scenes press “Next” and look only at the bright part, not at the whole diagram at once. Objects stay where they are, only the place to look at changes. The arrow keys work when the scene is in focus. The formula for each step and the calculation with numbers are below the diagram. In the live blocks, move the sliders and press the buttons.
</div>

## Part 1. What exactly we minimize

<p>
  Any model has numbers you can turn (<strong>parameters</strong>) and numbers you cannot (<strong>data</strong>). Training means fitting the first to the second. To do this without guessing, we need one function that takes the current parameters and returns one number: how bad the model is right now. This is the <strong>loss function</strong>.
</p>

<p>
  Take a very small example: a training set of two objects. Each object has a feature <span class="math-inline" data-tex="x_i"></span> and a correct answer <span class="math-inline" data-tex="y_i"></span>:
</p>

<table class="shape-table">
  <tr><th>object number i</th><th>feature <span class="math-inline" data-tex="x_i"></span></th><th>correct answer <span class="math-inline" data-tex="y_i"></span></th></tr>
  <tr><td>1</td><td>1</td><td>2</td></tr>
  <tr><td>2</td><td>2</td><td>3</td></tr>
</table>

<p>
  There are <span class="math-inline" data-tex="n = 2"></span> objects in total. The model is a line through the origin with a single parameter <span class="math-inline" data-tex="w"></span>; we write its prediction for object <span class="math-inline" data-tex="i"></span> as <span class="math-inline" data-tex="\hat{y}_i"></span>:
</p>

<div class="math-display" data-tex="\hat{y} = w \cdot x"></div>

<p>
  We measure the error on one object as the squared miss <span class="math-inline" data-tex="\bigl(y_i - \hat{y}_i\bigr)^2"></span> and average it over the training set. This is the quadratic loss function, also called MSE. We will write it out index by index, one step at a time. First the general form:
</p>

<div class="math-display" data-tex="L(w) = \frac{1}{n}\sum_{i=1}^{n}\bigl(y_i - \hat{y}_i\bigr)^2 = \frac{1}{n}\sum_{i=1}^{n}\bigl(y_i - w x_i\bigr)^2"></div>

<p>Now we expand the sum: with <span class="math-inline" data-tex="n = 2"></span> it has exactly two terms:</p>

<div class="math-display" data-tex="L(w) = \frac{1}{2}\Bigl[\bigl(y_1 - w x_1\bigr)^2 + \bigl(y_2 - w x_2\bigr)^2\Bigr]"></div>

<p>And we substitute the numbers from the table, <span class="math-inline" data-tex="x_1 = 1,\ y_1 = 2,\ x_2 = 2,\ y_2 = 3"></span>:</p>

<div class="math-display" data-tex="\begin{gathered}L(w) = \frac{1}{2}\Bigl[(2 - w\cdot 1)^2 + (3 - w\cdot 2)^2\Bigr] \\ = \frac{1}{2}\bigl[5w^2 - 16w + 13\bigr] = 2.5\,w^2 - 8w + 6.5\end{gathered}"></div>

<p>
  The data has <em>gone</em> into the coefficients of the formula. What remains is a function of one variable <span class="math-inline" data-tex="w"></span>, an ordinary parabola. Training the model has turned into a school problem: “find the minimum point”.
</p>

<p>Here is how two points turn into this parabola, step by step.</p>

<div class="stage" id="stageData" tabindex="0">
  <div class="stage-figure">
<svg id="ds" viewBox="0 0 960 402" role="img" aria-label="On the left, the data and lines with different slopes; on the right, the graph of the loss function as a parabola">
  <style>
    #ds { font-family: Helvetica, Arial, sans-serif; }
    #ds .ax   { stroke: #5E5850; stroke-width: 1.4; }
    #ds .cap  { font-size: 13px; fill: #5E5850; }
    #ds .tick { font-size: 13px; fill: #8A8378; }
    #ds .pt   { fill: #3576C0; }
    #ds .ln   { stroke: #3576C0; stroke-width: 2.2; fill: none; }
    #ds .er   { stroke: #C30B0A; stroke-width: 2.4; }
    #ds .erl  { font-size: 13px; fill: #C30B0A; }
    #ds .cv   { stroke: #C29E08; stroke-width: 2.4; fill: none; }
    #ds .dot  { fill: #C29E08; }
    #ds .gdot { fill: #73B222; }
    #ds .legend { font-size: 13px; fill: #8A8378; }
  </style>

  <foreignObject x="70" y="16.6" width="293" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>Data and line</span></div></foreignObject>
  <foreignObject x="560" y="16.6" width="455" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>The same error as a function of one number <span data-tex="w"></span></span></div></foreignObject>

  <line x1="70" y1="340" x2="382" y2="340" class="ax"/>
  <line x1="70" y1="340" x2="70" y2="62" class="ax"/>
  <foreignObject x="388" y="324.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="x"></div></foreignObject>
  <foreignObject x="60" y="37.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="y"></div></foreignObject>
  <text x="185" y="358" class="tick" text-anchor="middle">1</text>
  <text x="300" y="358" class="tick" text-anchor="middle">2</text>
  <text x="62" y="270" class="tick" text-anchor="end">1</text>
  <text x="62" y="195" class="tick" text-anchor="end">2</text>
  <text x="62" y="120" class="tick" text-anchor="end">3</text>

  <line x1="550" y1="340" x2="934" y2="340" class="ax"/>
  <line x1="596" y1="340" x2="596" y2="62" class="ax"/>
  <foreignObject x="940" y="324.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="w"></div></foreignObject>
  <foreignObject x="530" y="37.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400;justify-content:flex-end" data-tex="L"></div></foreignObject>
  <text x="686" y="358" class="tick" text-anchor="middle">1</text>
  <text x="776" y="358" class="tick" text-anchor="middle">2</text>
  <text x="866" y="358" class="tick" text-anchor="middle">3</text>
  <text x="590" y="294" class="tick" text-anchor="end">2</text>
  <text x="590" y="191" class="tick" text-anchor="end">6</text>
  <text x="590" y="88" class="tick" text-anchor="end">10</text>

  <g data-key="data">
    <circle cx="185" cy="190" r="6" class="pt"/>
    <circle cx="300" cy="115" r="6" class="pt"/>
    <text x="174" y="184" class="cap" text-anchor="end">(1, 2)</text>
    <text x="311" y="109" class="cap">(2, 3)</text>
  </g>

  <g data-key="line0" data-only="1">
    <line x1="70" y1="340" x2="369" y2="340" class="ln"/>
    <foreignObject x="310" y="311.82" width="352" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span><span data-tex="w = 0"></span>: all predictions are zero</span></div></foreignObject>
  </g>

  <g data-key="err0" data-only="1">
    <line x1="185" y1="340" x2="185" y2="190" class="er"/>
    <line x1="300" y1="340" x2="300" y2="115" class="er"/>
    <text x="192" y="270" class="erl">2</text>
    <text x="307" y="240" class="erl">3</text>
  </g>

  <g data-key="line08" data-only="1">
    <line x1="70" y1="340" x2="369" y2="184" class="ln"/>
    <line x1="185" y1="280" x2="185" y2="190" class="er"/>
    <line x1="300" y1="220" x2="300" y2="115" class="er"/>
    <text x="192" y="245" class="erl">1.2</text>
    <text x="307" y="175" class="erl">1.4</text>
    <foreignObject x="245" y="304.82" width="100" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="w = 0.8"></div></foreignObject>
  </g>

  <g data-key="line16" data-only="1">
    <line x1="70" y1="340" x2="329" y2="70" class="ln"/>
    <line x1="185" y1="220" x2="185" y2="190" class="er"/>
    <line x1="300" y1="100" x2="300" y2="115" class="er"/>
    <text x="176" y="215" class="erl" text-anchor="end">0.4</text>
    <text x="307" y="95" class="erl">−0.2</text>
    <foreignObject x="1" y="79.82" width="249" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end"><span><span data-tex="w = 1.6"></span>: the best line</span></div></foreignObject>
  </g>

  <g data-key="curve">
    <polyline class="cv" points="560.0,80.3 569.0,105.4 578.0,129.1 587.0,151.6 596.0,172.9 605.0,192.8 614.0,211.4 623.0,228.8 632.0,244.9 641.0,259.6 650.0,273.1 659.0,285.4 668.0,296.3 677.0,305.9 686.0,314.3 695.0,321.4 704.0,327.1 713.0,331.6 722.0,334.9 731.0,336.8 740.0,337.4 749.0,336.8 758.0,334.9 767.0,331.6 776.0,327.1 785.0,321.4 794.0,314.3 803.0,305.9 812.0,296.3 821.0,285.4 830.0,273.1 839.0,259.6 848.0,244.9 857.0,228.8 866.0,211.4 875.0,192.8 884.0,172.9 893.0,151.6 902.0,129.1 911.0,105.4 920.0,80.3"/>
  </g>

  <g data-key="pt0">
    <circle cx="596" cy="172.9" r="6" class="dot"/>
    <foreignObject x="606" y="143.96" width="135" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="L(0) = 6.5"></div></foreignObject>
  </g>

  <g data-key="pt08">
    <circle cx="668" cy="296.3" r="6" class="dot"/>
    <foreignObject x="678" y="267.96" width="155" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="L(0.8) = 1.7"></div></foreignObject>
  </g>

  <g data-key="pt16">
    <circle cx="740" cy="337.4" r="7" class="gdot"/>
    <foreignObject x="752" y="299.96" width="296" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>minimum: <span data-tex="w = 1.6,\ L = 0.1"></span></span></div></foreignObject>
  </g>





  <text x="70" y="392" class="legend">blue: data and model · red: misses · yellow: loss value · green: best found</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="data" data-focus="data">
      <div class="step-kicker">Step 1 · what is given</div>
      <h4>Two points: the whole training set</h4>
      <p>The observations <span class="math-inline" data-tex="(1, 2)"></span> and <span class="math-inline" data-tex="(2, 3)"></span> are fixed: we cannot move them. We can only change the slope of the line, that is, one number <span class="math-inline" data-tex="w"></span>.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\hat{y}_i = w\,x_i"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="(x_1,\,y_1) = (1,\,2), \qquad (x_2,\,y_2) = (2,\,3)"></div></div>
    </div>
    <div class="step-panel" data-on="data line0 err0" data-focus="err0">
      <div class="step-kicker">Step 2 · a bad slope</div>
      <h4>With <span class="math-inline" data-tex="w = 0"></span> the model predicts zeros</h4>
      <p>The red segments show the misses: 2 and 3. We square them, take the average and get one number that measures how bad this line is.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L(w) = \tfrac{1}{2}\bigl[(y_1 - w x_1)^2 + (y_2 - w x_2)^2\bigr]"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L(0) = \tfrac{1}{2}\bigl[(2 - 0\cdot 1)^2 + (3 - 0\cdot 2)^2\bigr] = \tfrac{1}{2}\bigl[4 + 9\bigr] = 6.5"></div></div>
    </div>
    <div class="step-panel" data-on="data line08" data-focus="line08">
      <div class="step-kicker">Step 3 · a better slope</div>
      <h4>With <span class="math-inline" data-tex="w = 0.8"></span> the misses are clearly shorter</h4>
      <p>Now the predictions are 0.8 and 1.6, and the misses are 1.2 and 1.4. Their squares are 1.44 and 1.96, the average is 1.7. That is less than with zero slope, so the line has improved.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L(w) = \tfrac{1}{2}\bigl[(y_1 - w x_1)^2 + (y_2 - w x_2)^2\bigr]"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L(0.8) = \tfrac{1}{2}\bigl[(2 - 0.8\cdot 1)^2 + (3 - 0.8\cdot 2)^2\bigr] = \tfrac{1}{2}\bigl[1.44 + 1.96\bigr] = 1.7"></div></div>
    </div>
    <div class="step-panel" data-on="data line08 curve pt0 pt08" data-focus="curve">
      <div class="step-kicker">Step 4 · moving to the right graph</div>
      <h4>Each slope has its own height</h4>
      <p>The right graph does not show the data. The horizontal axis is the parameter <span class="math-inline" data-tex="w"></span>, the vertical axis is the value of <span class="math-inline" data-tex="L"></span> at that <span class="math-inline" data-tex="w"></span>. The points 6.5 and 1.7 come from the same two calculations.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L(w) = \tfrac{1}{n}\sum_{i=1}^{n}\bigl(y_i - w x_i\bigr)^2"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L(0) = 6.5, \qquad L(0.8) = 1.7"></div></div>
    </div>
    <div class="step-panel" data-on="curve pt0 pt08" data-focus="curve">
      <div class="step-kicker">Step 5 · expanding the brackets</div>
      <h4>The data has turned into coefficients</h4>
      <p>After expanding the brackets, three numbers remain from the training set: 2.5, −8 and 6.5. From here on we work with a parabola, an ordinary function of one variable, and not with the points.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L(w) = \tfrac{1}{2}\bigl[(2 - w)^2 + (3 - 2w)^2\bigr]"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\tfrac{1}{2}\bigl[5w^2 - 16w + 13\bigr] = 2.5\,w^2 - 8w + 6.5"></div></div>
    </div>
    <div class="step-panel" data-on="curve pt0 pt08 pt16 data line16" data-focus="pt16">
      <div class="step-kicker">Step 6 · the bottom of the parabola</div>
      <h4>The minimum of the parabola gives the best line</h4>
      <p>The bottom is reached at <span class="math-inline" data-tex="w = 1.6"></span>, and this is exactly the best slope for our two points. The corresponding line is on the left: it passes between the points and misses them by 0.4 and −0.2.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) = 5w - 8 = 0"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="w = \frac{8}{5} = 1.6"></div></div>
    </div>
    <div class="step-panel" data-on="curve pt16 data line16" data-focus="line16">
      <div class="step-kicker">Step 7 · what remains at the minimum</div>
      <h4>The minimum is not zero, and that is normal</h4>
      <p>The value at the minimum is <span class="math-inline" data-tex="L = 0.1"></span>, not 0: a line through the origin cannot pass through both points. The loss function does not measure “right or wrong”. It measures “how close, given what the model can do at all”.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L_{\min} = L(1.6)"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\tfrac{1}{2}\bigl[(2 - 1.6)^2 + (3 - 3.2)^2\bigr] = \tfrac{1}{2}\bigl[0.16 + 0.04\bigr] = 0.1"></div></div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  Now do the same by hand. Move <span class="math-inline" data-tex="w"></span>: on the left the line turns and the red misses change, on the right the point travels along the parabola. Try to find the bottom by eye, without looking at the calculations above.
</p>

<div class="gd-live" id="gdFit">
  <div class="gd-live-head"><strong>Find the slope yourself</strong>
    <p>The red segments show the misses: the label on a segment equals <span class="math-inline" data-tex="y_i - \hat{y}_i"></span>.</p></div>
  <div class="gd-live-figure"><svg id="gdFitSvg" viewBox="0 0 720 290" role="img" aria-label="Two data points and a line on the left, the loss parabola with the current point on the right"></svg></div>
  <div class="gd-controls">
    <div class="gd-control"><label for="gdFitW"><span>Slope <span class="math-inline" data-tex="w"></span></span> <output id="gdFitWOut">0.00</output></label>
      <input id="gdFitW" type="range" min="-0.5" max="3.5" step="0.05" value="0"></div>
  </div>
  <div class="gd-buttons"><button type="button" class="gd-btn" id="gdFitBest">Show the best slope</button></div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>predictions</span><strong id="gdFitPred">—</strong></div>
    <div class="gd-metric"><span>misses</span><strong id="gdFitMiss">—</strong></div>
    <div class="gd-metric"><span>loss L</span><strong id="gdFitLoss">—</strong></div>
  </div>
  <div class="gd-calc" id="gdFitCalc"></div>
  <p class="gd-status" id="gdFitStatus"></p>
</div>


### What if there are many objects, not two?

<p>
  Only one thing changes: the number of terms under the sum sign. For <span class="math-inline" data-tex="n"></span> objects the loss function looks like this:
</p>

<div class="math-display" data-tex="L(w) = \frac{1}{n}\Bigl[\bigl(y_1 - w x_1\bigr)^2 + \bigl(y_2 - w x_2\bigr)^2 + \dots + \bigl(y_n - w x_n\bigr)^2\Bigr]"></div>

<p>
  After expanding the brackets, each term contributes to three coefficients, and they add up to the same three numbers as in our case:
</p>

<div class="math-display" data-tex="L(w) = \underbrace{\Bigl(\tfrac{1}{n}\sum_i x_i^2\Bigr)}_{A}\,w^2 \;-\; \underbrace{\Bigl(\tfrac{2}{n}\sum_i x_i y_i\Bigr)}_{B}\,w \;+\; \underbrace{\Bigl(\tfrac{1}{n}\sum_i y_i^2\Bigr)}_{C}"></div>

<p>
  Check it on our two points: <span class="math-inline" data-tex="A = \tfrac{1}{2}(1 + 4) = 2.5"></span>, <span class="math-inline" data-tex="B = \tfrac{2}{2}(1\cdot 2 + 2\cdot 3) = 8"></span>, <span class="math-inline" data-tex="C = \tfrac{1}{2}(4 + 9) = 6.5"></span>. These are exactly the coefficients from the scene. A million objects do not make the picture more complicated: it is still a parabola in one number <span class="math-inline" data-tex="w"></span>, its coefficients are just collected from a million terms. The shape of the function stays as simple as before, but computing it once costs more.
</p>

<p>
  For a parabola the minimum takes one line to find: the derivative <span class="math-inline" data-tex="L'(w) = 5w - 8"></span> becomes zero at <span class="math-inline" data-tex="w = 1.6"></span>. Then why do we need descent?
</p>

<div class="callout-red">
  <strong>Where the exact method breaks:</strong> it requires <em>solving</em> the equation <span class="math-inline" data-tex="\nabla L = 0"></span>. For a parabola this is a linear equation. For a neural network it is a system of millions of nonlinear equations with sigmoids and maxima inside, and there is no general way to solve it. Even a polynomial in two variables gives a system that is easier to approximate numerically than to solve.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> training comes down to minimizing one function whose arguments are the model parameters, not the data. The data only sets the shape of this function and takes no further part in the optimization.
</div>

---

## Part 2. The derivative: slope and tangent

<p>
  We have to descend blind: we do not see the whole graph, we only have the current point. The only thing we can measure at a point is the <strong>slope</strong>. To measure the slope we need a second point nearby. This gives us two notions: the increment of the argument and the increment of the function.
</p>

<p>
  Move the argument from the point <span class="math-inline" data-tex="w"></span> by a small amount <span class="math-inline" data-tex="\Delta w"></span>. This is the <strong>increment of the argument</strong>. The function responds with its own shift <span class="math-inline" data-tex="\Delta L = L(w + \Delta w) - L(w)"></span>, the <strong>increment of the function</strong>. The two increments form a right triangle whose hypotenuse lies on the <strong>secant</strong>, the line through two points of the graph:
</p>

<div class="math-display" data-tex="\text{slope of the secant} \;=\; \frac{\Delta L}{\Delta w} \;=\; \frac{L(w + \Delta w) - L(w)}{\Delta w}"></div>

<p>
  This is the average rate of change over the interval. To get the rate <em>exactly at the point</em>, we shrink the interval to a point by letting <span class="math-inline" data-tex="\Delta w"></span> go to zero. The limit of this ratio is the <strong>derivative</strong>, and the limiting position of the secant is called the <strong>tangent</strong>.
</p>

<div class="stage" id="stageDiff" tabindex="0">
  <div class="stage-figure">
<svg id="dv" viewBox="0 0 960 410" role="img" aria-label="Increment of the argument, increment of the function, the secant and the transition to the tangent">
  <style>
    #dv { font-family: Helvetica, Arial, sans-serif; }
    #dv .ax   { stroke: #5E5850; stroke-width: 1.4; }
    #dv .ttl  { font-size: 15px; fill: #111111; font-weight: 700; }
    #dv .tick { font-size: 13px; fill: #8A8378; }
    #dv .cv   { stroke: #C29E08; stroke-width: 2.4; fill: none; }
    #dv .dot  { fill: #3576C0; }
    #dv .dotb { fill: #244F81; }
    #dv .leg  { stroke: #3576C0; stroke-width: 2; stroke-dasharray: 6 4; fill: none; }
    #dv .sec  { stroke: #5E5850; stroke-width: 2; fill: none; }
    #dv .sec2 { stroke: #B9B4A9; stroke-width: 1.6; fill: none; }
    #dv .tan  { stroke: #C30B0A; stroke-width: 2.8; fill: none; }
    #dv .bl   { font-size: 13px; fill: #244F81; }
    #dv .gl   { font-size: 13px; fill: #5E5850; }
    #dv .rl   { font-size: 14px; fill: #C30B0A; }
    #dv .pan  { fill: #FFFFFF; stroke: #E0DDD3; stroke-width: 1.4; }
    #dv .td   { font-size: 14px; fill: #111111; }
    #dv .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="dv-ab" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
  </defs>

  <text x="40" y="36" class="ttl">Increments, the secant and the limit that gives the tangent</text>

  <line x1="100" y1="350" x2="546" y2="350" class="ax"/>
  <line x1="109.2" y1="350" x2="109.2" y2="70" class="ax"/>
  <foreignObject x="552" y="334.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="w"></div></foreignObject>
  <foreignObject x="43" y="45.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400;justify-content:flex-end" data-tex="L"></div></foreignObject>
  <text x="294.2" y="368" class="tick" text-anchor="middle">1</text>
  <text x="479.3" y="368" class="tick" text-anchor="middle">2</text>

  <polyline class="cv" points="100.0,87.6 109.2,103.0 118.5,118.0 127.8,132.5 137.0,146.5 146.2,160.0 155.5,173.1 164.8,185.7 174.0,197.8 183.2,209.4 192.5,220.6 201.8,231.2 211.0,241.5 220.2,251.2 229.5,260.5 238.8,269.2 248.0,277.6 257.2,285.4 266.5,292.8 275.8,299.7 285.0,306.1 294.2,312.0 303.5,317.5 312.8,322.4 322.0,327.0 331.2,331.0 340.5,334.6 349.8,337.6 359.0,340.3 368.3,342.4 377.5,344.1 386.8,345.2 396.0,346.0 405.2,346.2 414.5,346.0 423.8,345.2 433.0,344.1 442.2,342.4 451.5,340.3 460.8,337.7 470.0,334.6 479.3,331.0 488.5,327.0 497.8,322.4 507.0,317.5 516.2,312.0"/>

  <g data-key="pa">
    <circle cx="109.2" cy="103" r="6" class="dotb"/>
    <foreignObject x="118" y="75.82" width="156" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:400" data-tex="A = (0,\ 6.5)"></div></foreignObject>
  </g>

  <g data-key="dw">
    <line x1="109.2" y1="103" x2="288" y2="103" class="leg" marker-end="url(#dv-ab)"/>
    <foreignObject x="195" y="71.82" width="90" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#244F81;font-weight:400" data-tex="\Delta w = 1"></div></foreignObject>
  </g>

  <g data-key="dl">
    <line x1="294.2" y1="103" x2="294.2" y2="306" class="leg" marker-end="url(#dv-ab)"/>
    <circle cx="294.2" cy="312" r="6" class="dot"/>
    <foreignObject x="302" y="189.82" width="231" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:400" data-tex="\Delta L = -5.5"></div></foreignObject>
    <foreignObject x="302" y="301.82" width="156" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:400" data-tex="B = (1,\ 1.0)"></div></foreignObject>
  </g>

  <g data-key="sec" data-only="1">
    <line x1="100" y1="92.6" x2="330" y2="352.4" class="sec"/>
    <text x="302" y="262" class="gl">secant: slope −5.5</text>
  </g>

  <g data-key="small" data-only="1">
    <line x1="109.2" y1="103" x2="215" y2="248" class="sec2"/>
    <line x1="109.2" y1="103" x2="160" y2="180" class="sec2"/>
    <line x1="109.2" y1="103" x2="140" y2="148" class="sec2"/>
    <circle cx="201.8" cy="231.2" r="5" class="dot"/>
    <circle cx="146.2" cy="160" r="5" class="dot"/>
    <circle cx="127.8" cy="132.5" r="5" class="dot"/>
    <foreignObject x="212" y="205.82" width="109" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:400" data-tex="\Delta w = 0.5"></div></foreignObject>
    <text x="158" y="156" class="bl">0.2</text>
    <text x="140" y="128" class="bl">0.1</text>
  </g>

  <g data-key="tan" data-only="1">
    <line x1="100" y1="87.8" x2="253.6" y2="340.1" class="tan"/>
    <text x="232" y="238" class="rl">tangent: slope −8</text>
  </g>

  <g data-key="tbl">
    <rect x="600" y="86" width="340" height="240" rx="10" class="pan"/>
    <foreignObject x="624" y="95.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700" data-tex="\Delta w"></div></foreignObject>
    <foreignObject x="816" y="95.82" width="100" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700;justify-content:flex-end" data-tex="\Delta L / \Delta w"></div></foreignObject>
    <line x1="616" y1="128" x2="924" y2="128" class="ax"/>
  </g>

  <g data-key="row1" data-only="1">
    <text x="624" y="158" class="td">1.0</text>
    <text x="916" y="158" class="td" text-anchor="end">−5.50</text>
  </g>

  <g data-key="rows" data-only="1">
    <text x="624" y="192" class="td">0.5</text>
    <text x="916" y="192" class="td" text-anchor="end">−6.75</text>
    <text x="624" y="226" class="td">0.2</text>
    <text x="916" y="226" class="td" text-anchor="end">−7.50</text>
    <text x="624" y="260" class="td">0.1</text>
    <text x="916" y="260" class="td" text-anchor="end">−7.75</text>
  </g>

  <g data-key="rowlim" data-only="1">
    <foreignObject x="624" y="275.96" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="\to 0"></div></foreignObject>
    <text x="916" y="298" class="rl" text-anchor="end">−8.00</text>
  </g>

  <text x="40" y="400" class="legend">yellow: function · blue: increments and trial points · gray: secant · red: tangent and derivative</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="pa dw" data-focus="dw">
      <div class="step-kicker">Step 1 · increment of the argument</div>
      <h4><span class="math-inline" data-tex="\Delta w"></span>: how far we moved the parameter</h4>
      <p>We stand at point <span class="math-inline" data-tex="A"></span> where <span class="math-inline" data-tex="w = 0"></span> and <span class="math-inline" data-tex="L = 6.5"></span>, and make a trial move to the right by <span class="math-inline" data-tex="\Delta w = 1"></span>. This is the horizontal leg: the function itself is not involved yet, we have only chosen where to look.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="w \;\longrightarrow\; w + \Delta w"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="0 \;\longrightarrow\; 0 + 1 = 1"></div></div>
    </div>
    <div class="step-panel" data-on="pa dw dl" data-focus="dl">
      <div class="step-kicker">Step 2 · increment of the function</div>
      <h4><span class="math-inline" data-tex="\Delta L"></span>: how the function responded to this move</h4>
      <p>At the point <span class="math-inline" data-tex="w = 1"></span> the loss is <span class="math-inline" data-tex="2.5\cdot 1 - 8\cdot 1 + 6.5 = 1.0"></span>, so <span class="math-inline" data-tex="\Delta L = 1.0 - 6.5 = -5.5"></span>. The minus sign means that the function went down. This is the vertical leg of the triangle.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\Delta L = L(w + \Delta w) - L(w)"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\Delta L = L(1) - L(0) = 1.0 - 6.5 = -5.5"></div></div>
    </div>
    <div class="step-panel" data-on="pa dw dl sec tbl row1" data-focus="sec">
      <div class="step-kicker">Step 3 · the ratio</div>
      <h4><span class="math-inline" data-tex="\Delta L / \Delta w"></span>: the slope of the secant</h4>
      <p><span class="math-inline" data-tex="-5.5 / 1 = -5.5"></span>: on average over this interval the function drops by 5.5 units per unit of <span class="math-inline" data-tex="w"></span>. The hypotenuse of the triangle lies on the secant, the line through points <span class="math-inline" data-tex="A"></span> and <span class="math-inline" data-tex="B"></span>. But this is an average over the interval: the slope is steeper at the left end and gentler at the right.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\frac{\Delta L}{\Delta w} = \frac{L(w + \Delta w) - L(w)}{\Delta w}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\frac{-5.5}{1} = -5.5"></div></div>
    </div>
    <div class="step-panel" data-on="pa small sec tbl row1 rows" data-focus="small">
      <div class="step-kicker">Step 4 · shrinking the interval</div>
      <h4>The smaller <span class="math-inline" data-tex="\Delta w"></span>, the more accurate the answer</h4>
      <p>Take <span class="math-inline" data-tex="\Delta w = 0.5"></span>: <span class="math-inline" data-tex="(3.125 - 6.5)/0.5 = -6.75"></span>. Then <span class="math-inline" data-tex="0.2"></span> gives <span class="math-inline" data-tex="-7.5"></span>, and <span class="math-inline" data-tex="0.1"></span> gives <span class="math-inline" data-tex="-7.75"></span>. The secants turn and press closer and closer to one line.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\frac{\Delta L}{\Delta w} = \frac{L(w + \Delta w) - L(w)}{\Delta w}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\frac{3.125 - 6.5}{0.5} = -6.75, \quad \frac{5.0 - 6.5}{0.2} = -7.5, \quad \frac{5.725 - 6.5}{0.1} = -7.75"></div></div>
    </div>
    <div class="step-panel" data-on="pa tan tbl row1 rows rowlim" data-focus="tan">
      <div class="step-kicker">Step 5 · the limit</div>
      <h4>The number −8 is the derivative at the point</h4>
      <p>The sequence −5.5, −6.75, −7.5, −7.75 runs into −8. This value is called the derivative <span class="math-inline" data-tex="L'(0)"></span>, and the limiting position of the secant is called the tangent. Check with the rules: <span class="math-inline" data-tex="L'(w) = 5w - 8"></span>, and at <span class="math-inline" data-tex="w = 0"></span> we get −8.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) = \lim_{\Delta w \to 0}\frac{L(w + \Delta w) - L(w)}{\Delta w}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'(0) = 5\cdot 0 - 8 = -8"></div></div>
    </div>
    <div class="step-panel" data-on="pa tan" data-focus="tan">
      <div class="step-kicker">Step 6 · why descent needs this</div>
      <h4>The tangent as a local forecast</h4>
      <p>Near the point the function almost coincides with its tangent: <span class="math-inline" data-tex="L(\Delta w) \approx 6.5 - 8\cdot \Delta w"></span>. Gradient descent uses exactly this approximation when it decides where to step and how far, and the word “near” explains why the step has to be small.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L(w + \Delta w) \approx L(w) + L'(w)\,\Delta w"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L(0 + \Delta w) \approx 6.5 - 8\,\Delta w"></div></div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  The main rule for us follows directly from the definition. The sign of the derivative tells us where the function grows. If <span class="math-inline" data-tex="L'(w) &lt; 0"></span>, the function decreases to the right, and we can reduce it by increasing <span class="math-inline" data-tex="w"></span>. If <span class="math-inline" data-tex="L'(w) &gt; 0"></span>, it is the other way around. So <em>we must step against the sign of the derivative</em>.
</p>

<div class="stage" id="stageTangent" tabindex="0">
  <div class="stage-figure">
<svg id="tg" viewBox="0 0 960 452" role="img" aria-label="Loss parabola with a secant and tangents at the points w=0, w=1.6 and w=2.5">
  <style>
    #tg { font-family: Helvetica, Arial, sans-serif; }
    #tg .ax   { stroke: #5E5850; stroke-width: 1.4; }
    #tg .cap  { font-size: 13px; fill: #5E5850; }
    #tg .tick { font-size: 13px; fill: #8A8378; }
    #tg .cv   { stroke: #C29E08; stroke-width: 2.4; fill: none; }
    #tg .dot  { fill: #3576C0; }
    #tg .gdot { fill: #73B222; }
    #tg .sec  { stroke: #8A8378; stroke-width: 2; stroke-dasharray: 6 4; fill: none; }
    #tg .tan  { stroke: #C30B0A; stroke-width: 2.6; fill: none; }
    #tg .lab  { font-size: 14px; fill: #C30B0A; }
    #tg .arw  { stroke: #73B222; stroke-width: 2.6; fill: none; }
    #tg .pan  { fill: #FFFFFF; stroke: #E0DDD3; stroke-width: 1.4; }
    #tg .th   { font-size: 13px; fill: #244F81; font-weight: 700; }
    #tg .td   { font-size: 14px; fill: #111111; }
    #tg .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="tg-ag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <foreignObject x="70" y="14.6" width="704" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>The loss parabola and its slope at three points</span></div></foreignObject>

  <line x1="70" y1="360" x2="636" y2="360" class="ax"/>
  <line x1="113.4" y1="360" x2="113.4" y2="66" class="ax"/>
  <foreignObject x="642" y="344.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="w"></div></foreignObject>
  <foreignObject x="48" y="41.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400;justify-content:flex-end" data-tex="L"></div></foreignObject>
  <text x="258.2" y="378" class="tick" text-anchor="middle">1</text>
  <text x="402.9" y="378" class="tick" text-anchor="middle">2</text>
  <text x="547.6" y="378" class="tick" text-anchor="middle">3</text>
  <text x="107" y="245" class="tick" text-anchor="end">4</text>
  <text x="107" y="185" class="tick" text-anchor="end">6</text>
  <text x="107" y="125" class="tick" text-anchor="end">8</text>

  <g data-key="curve">
    <polyline class="cv" points="70.0,86.2 77.2,100.3 84.5,114.0 91.7,127.3 98.9,140.2 106.2,152.8 113.4,165.0 120.7,176.8 127.9,188.2 135.1,199.3 142.4,210.0 149.6,220.3 156.8,230.2 164.1,239.8 171.3,249.0 178.6,257.8 185.8,266.2 193.0,274.3 200.3,282.0 207.5,289.3 214.7,296.2 222.0,302.8 229.2,309.0 236.4,314.8 243.7,320.2 250.9,325.3 258.2,330.0 265.4,334.3 272.6,338.2 279.9,341.8 287.1,345.0 294.3,347.8 301.6,350.2 308.8,352.3 316.1,354.0 323.3,355.3 330.5,356.2 337.8,356.8 345.0,357.0 352.2,356.8 359.5,356.2 366.7,355.3 373.9,354.0 381.2,352.3 388.4,350.2 395.7,347.8 402.9,345.0 410.1,341.8 417.4,338.2 424.6,334.3 431.8,330.0 439.1,325.3 446.3,320.2 453.6,314.8 460.8,309.0 468.0,302.8 475.3,296.3 482.5,289.3 489.7,282.0 497.0,274.3 504.2,266.3 511.4,257.8 518.7,249.0 525.9,239.8 533.2,230.3 540.4,220.3 547.6,210.0 554.9,199.3 562.1,188.3 569.3,176.8 576.6,165.0 583.8,152.8 591.1,140.3 598.3,127.3 605.5,114.0 612.8,100.3 620.0,86.3"/>
  </g>

  <g data-key="p0">
    <circle cx="113.4" cy="165" r="6" class="dot"/>
    <foreignObject x="122" y="135.96" width="185" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>we are here: <span data-tex="w = 0"></span></span></div></foreignObject>
  </g>

  <g data-key="sec" data-only="1">
    <line x1="84.5" y1="132" x2="279.9" y2="354.8" class="sec"/>
    <circle cx="258.2" cy="330" r="5" class="dot"/>
    <foreignObject x="266" y="303.82" width="212" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5E5850;font-weight:400"><span>second point: <span data-tex="w = 1"></span></span></div></foreignObject>
    <text x="186" y="235" class="cap">secant, slope −5.5</text>
  </g>

  <g data-key="tan0">
    <line x1="77.2" y1="105" x2="226.3" y2="352.2" class="tan"/>
    <text x="130" y="108" class="lab">tangent, slope −8</text>
  </g>

  <g data-key="dir" data-only="1">
    <line x1="118" y1="400" x2="205" y2="400" class="arw" marker-end="url(#tg-ag)"/>
    <foreignObject x="212" y="384.82" width="446" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5A8C1C;font-weight:400"><span>negative derivative: move <span data-tex="w"></span> right</span></div></foreignObject>
  </g>

  <g data-key="p25">
    <circle cx="475.3" cy="296.2" r="6" class="dot"/>
    <foreignObject x="490" y="281.96" width="105" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="w = 2.5"></div></foreignObject>
  </g>

  <g data-key="tan25">
    <line x1="410.1" y1="357" x2="547.6" y2="228.8" class="tan"/>
    <text x="478" y="222" class="lab" text-anchor="middle">slope +4.5</text>
  </g>

  <g data-key="dir2" data-only="1">
    <line x1="470" y1="400" x2="383" y2="400" class="arw" marker-end="url(#tg-ag)"/>
    <foreignObject x="-60" y="384.82" width="436" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5A8C1C;font-weight:400;justify-content:flex-end"><span>positive derivative: move <span data-tex="w"></span> left</span></div></foreignObject>
  </g>

  <g data-key="p16">
    <circle cx="345" cy="357" r="7" class="gdot"/>
    <line x1="258.2" y1="357" x2="439.1" y2="357" class="tan"/>
    <text x="345" y="336" class="lab" text-anchor="middle">slope 0: bottom</text>
  </g>

  <g data-key="tbl">
    <rect x="650" y="110" width="290" height="200" rx="10" class="pan"/>
    <foreignObject x="672" y="115.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700" data-tex="w"></div></foreignObject>
    <foreignObject x="681" y="115.82" width="81" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700;justify-content:flex-end" data-tex="L'(w)"></div></foreignObject>
    <text x="790" y="136" class="th">where to step</text>
    <line x1="662" y1="148" x2="928" y2="148" class="ax"/>
    <text x="672" y="176" class="td">0</text>
    <text x="762" y="176" class="td" text-anchor="end">−8.0</text>
    <text x="790" y="176" class="td">right</text>
    <text x="672" y="212" class="td">1.0</text>
    <text x="762" y="212" class="td" text-anchor="end">−3.0</text>
    <text x="790" y="212" class="td">right</text>
    <text x="672" y="248" class="td">1.6</text>
    <text x="762" y="248" class="td" text-anchor="end">0.0</text>
    <text x="790" y="248" class="td">nowhere</text>
    <text x="672" y="284" class="td">2.5</text>
    <text x="762" y="284" class="td" text-anchor="end">+4.5</text>
    <text x="790" y="284" class="td">left</text>
  </g>

  <text x="70" y="442" class="legend">yellow: loss function · red: derivative and tangent · green: descent direction</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="curve p0" data-focus="p0">
      <div class="step-kicker">Step 1 · blind</div>
      <h4>We stand at the point <span class="math-inline" data-tex="w = 0"></span> and do not see the graph</h4>
      <p>The whole picture is drawn for us, the readers. The algorithm does not see it: it can only compute <span class="math-inline" data-tex="L"></span> at a specific point and take the derivative. There is exactly one question at this step: increase <span class="math-inline" data-tex="w"></span> or decrease it.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L(w) = 2.5\,w^2 - 8w + 6.5"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L(0) = 6.5"></div></div>
    </div>
    <div class="step-panel" data-on="curve p0 sec" data-focus="sec">
      <div class="step-kicker">Step 2 · the secant</div>
      <h4>The average slope between two points</h4>
      <p>Take a second point at <span class="math-inline" data-tex="w = 1"></span>, where <span class="math-inline" data-tex="L = 1.0"></span>. The slope of the segment is <span class="math-inline" data-tex="(1.0 - 6.5)/1 = -5.5"></span>. This number already answers the question “down or up”, but it describes the whole interval, not our point.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\frac{L(w_2) - L(w_1)}{w_2 - w_1}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\frac{L(1) - L(0)}{1 - 0} = \frac{1.0 - 6.5}{1} = -5.5"></div></div>
    </div>
    <div class="step-panel" data-on="curve p0 sec tan0" data-focus="tan0">
      <div class="step-kicker">Step 3 · the limit</div>
      <h4>Move the second point right up to the first and get the tangent</h4>
      <p>The smaller <span class="math-inline" data-tex="\Delta w"></span>, the closer the secant is to the tangent. In the limit the slope is −8: this is the derivative at the point <span class="math-inline" data-tex="w = 0"></span>. Check with the formula: <span class="math-inline" data-tex="5\cdot 0 - 8 = -8"></span>.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) = \lim_{\Delta w \to 0}\frac{L(w + \Delta w) - L(w)}{\Delta w}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'(w) = 5w - 8, \qquad L'(0) = 5\cdot 0 - 8 = -8"></div></div>
    </div>
    <div class="step-panel" data-on="curve p0 tan0 dir" data-focus="dir">
      <div class="step-kicker">Step 4 · the sign</div>
      <h4>A minus means “down to the right”</h4>
      <p>A negative derivative means that the function decreases as the argument increases. So to reduce the loss we move <span class="math-inline" data-tex="w"></span> in the <em>positive</em> direction. The descent direction is opposite to the sign of the derivative.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) &lt; 0 \;\Longrightarrow\; \text{increase } w"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'(0) = -8 &lt; 0"></div></div>
    </div>
    <div class="step-panel" data-on="curve p25 tan25 dir2" data-focus="tan25">
      <div class="step-kicker">Step 5 · the symmetric case</div>
      <h4>To the right of the minimum the slope is positive</h4>
      <p>At the point <span class="math-inline" data-tex="w = 2.5"></span> the derivative is <span class="math-inline" data-tex="5\cdot 2.5 - 8 = +4.5"></span>: the function grows to the right. The rule is the same: go against the sign, that is, left. One rule covers both cases.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) &gt; 0 \;\Longrightarrow\; \text{decrease } w"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'(2.5) = 5\cdot 2.5 - 8 = +4.5"></div></div>
    </div>
    <div class="step-panel" data-on="curve p16" data-focus="p16">
      <div class="step-kicker">Step 6 · zero</div>
      <h4>At the minimum the tangent is horizontal</h4>
      <p>The derivative at the bottom is zero, and the rule “go against the sign” switches itself off: there is nowhere to step. Descent does not have to be stopped by hand: it dies down when the slope disappears.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) = 0 \;\Longrightarrow\; \text{nowhere to step}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'(1.6) = 5\cdot 1.6 - 8 = 0"></div></div>
    </div>
    <div class="step-panel" data-on="curve p0 p16 p25 tbl" data-focus="tbl">
      <div class="step-kicker">Step 7 · all the information in one formula</div>
      <h4><span class="math-inline" data-tex="L'(w) = 5w - 8"></span> gives the answer at any point</h4>
      <p>Derivatives are not computed from the definition every time, but with the rules of differentiation. One formula gives both the direction (sign) and the steepness (absolute value). We will need both numbers in the next part.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) = 5w - 8"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'(0) = -8, \quad L'(1) = -3, \quad L'(1.6) = 0, \quad L'(2.5) = +4.5"></div></div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  Now do the same by hand. For our parabola the slope of the secant can be computed exactly:
</p>

<div class="math-display" data-tex="\frac{L(w + \Delta w) - L(w)}{\Delta w} = 5w - 8 + 2.5\,\Delta w"></div>

<p>
  The first two terms are the derivative, and the tail <span class="math-inline" data-tex="2.5\,\Delta w"></span> shows how much the secant differs from the tangent. Decrease <span class="math-inline" data-tex="\Delta w"></span> and watch the tail disappear. Then move <span class="math-inline" data-tex="w"></span>: the right graph shows the slope of the function at each point.
</p>

<div class="gd-live" id="gdTan">
  <div class="gd-live-head"><strong>Secant, tangent and slope</strong>
    <p>The gray line passes through two points of the graph, the red one touches it at one point. The green arrow shows where to step so that the loss goes down.</p></div>
  <div class="gd-live-figure"><svg id="gdTanSvg" viewBox="0 0 720 320" role="img" aria-label="Loss parabola with a secant and a tangent on the left, the graph of the derivative on the right"></svg></div>
  <div class="gd-controls">
    <div class="gd-control"><label for="gdTanW"><span>Point <span class="math-inline" data-tex="w"></span></span> <output id="gdTanWOut">0.00</output></label>
      <input id="gdTanW" type="range" min="-0.5" max="3.5" step="0.05" value="0"></div>
    <div class="gd-control"><label for="gdTanD"><span>Increment <span class="math-inline" data-tex="\Delta w"></span></span> <output id="gdTanDOut">1.00</output></label>
      <input id="gdTanD" type="range" min="0.01" max="1.5" step="0.01" value="1"></div>
  </div>
  <div class="gd-radios">
    <button type="button" class="gd-chip" data-w="0">w = 0</button>
    <button type="button" class="gd-chip" data-w="1">w = 1</button>
    <button type="button" class="gd-chip" data-w="1.6">w = 1.6</button>
    <button type="button" class="gd-chip" data-w="2.5">w = 2.5</button>
  </div>
  <div class="gd-buttons">
    <button type="button" class="gd-btn" id="gdTanShrink">Shrink Δw to zero</button>
    <button type="button" class="gd-btn" id="gdTanReset">Reset</button>
  </div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>loss L(w)</span><strong id="gdTanL">—</strong></div>
    <div class="gd-metric"><span>secant slope</span><strong id="gdTanSec">—</strong></div>
    <div class="gd-metric"><span>derivative L′(w)</span><strong id="gdTanDer">—</strong></div>
    <div class="gd-metric"><span>difference</span><strong id="gdTanGap">—</strong></div>
  </div>
  <div class="gd-calc" id="gdTanCalc"></div>
  <p class="gd-status" id="gdTanStatus"></p>
</div>

### A mini-table of derivatives that covers all of training

<p>
  In machine learning, derivatives are almost never computed from the definition. We take ready-made formulas for the basic functions and three rules that combine them into complex expressions.
</p>

<table class="shape-table">
  <tr><th>Function</th><th>Derivative</th><th>Where it appears</th></tr>
  <tr><td><span class="math-inline" data-tex="c"></span></td><td><span class="math-inline" data-tex="0"></span></td><td>constant terms in the loss</td></tr>
  <tr><td><span class="math-inline" data-tex="w^{n}"></span></td><td><span class="math-inline" data-tex="n\,w^{\,n-1}"></span></td><td>squared error: <span class="math-inline" data-tex="(w^2)' = 2w"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="e^{w}"></span></td><td><span class="math-inline" data-tex="e^{w}"></span></td><td>sigmoid, softmax</td></tr>
  <tr><td><span class="math-inline" data-tex="\ln w"></span></td><td><span class="math-inline" data-tex="1/w"></span></td><td>logistic loss</td></tr>
  <tr><td><span class="math-inline" data-tex="\sigma(z) = \dfrac{1}{1+e^{-z}}"></span></td><td><span class="math-inline" data-tex="\sigma(z)\bigl(1-\sigma(z)\bigr)"></span></td><td>neuron activation</td></tr>
  <tr><td><span class="math-inline" data-tex="\tanh z"></span></td><td><span class="math-inline" data-tex="1 - \tanh^2 z"></span></td><td>activation in recurrent networks</td></tr>
  <tr><td><span class="math-inline" data-tex="\max(0, z)"></span></td><td><span class="math-inline" data-tex="1"></span> if <span class="math-inline" data-tex="z&gt;0"></span>, otherwise <span class="math-inline" data-tex="0"></span></td><td>ReLU</td></tr>
</table>

<p>And three rules that glue them together:</p>

<div class="math-display" data-tex="(u+v)' = u' + v', \qquad (uv)' = u'v + uv', \qquad \bigl(u(v)\bigr)' = u'(v)\cdot v'"></div>

<div class="callout-blue">
  <strong>The third rule is the most important.</strong> All of backprop is built on the rule for differentiating a composite function (the chain rule). The derivative of a composition is the product of the derivatives along the chain. In a network, this chain is the path from the error to a particular weight.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the derivative is computed at one point, and we do not need to see the whole graph for that. Its sign sets the direction of the step, and its absolute value shows how steeply the function drops here.
</div>

---

## Part 3. The descent step and the learning rate

<p>
  We have the direction. What remains is to decide how far to go. A natural idea is to make the step length proportional to the steepness. Where the slope is steep we can step boldly, near the bottom we go carefully. Multiply the derivative by a small positive number and subtract the result:
</p>

<div class="math-display" data-tex="w_{\text{new}} = w_{\text{old}} - \eta \cdot L'(w_{\text{old}})"></div>

<p>
  The factor <span class="math-inline" data-tex="\eta"></span> is called the <strong>learning rate</strong>. The minus in the formula is the “go against the sign of the derivative” part: when the derivative is negative, we subtract a negative number, so <span class="math-inline" data-tex="w"></span> grows.
</p>

<p>
  Take <span class="math-inline" data-tex="\eta = 0.1"></span> and the starting point <span class="math-inline" data-tex="w = 0"></span>. The rest is arithmetic, but we will go through it step by step to see what happens to the step length.
</p>

<div class="stage" id="stageRate" tabindex="0">
  <div class="stage-figure">
<svg id="lr" viewBox="0 0 960 452" role="img" aria-label="Gradient descent path along the parabola for different learning rates">
  <style>
    #lr { font-family: Helvetica, Arial, sans-serif; }
    #lr .ax   { stroke: #5E5850; stroke-width: 1.4; }
    #lr .ttl  { font-size: 15px; fill: #111111; font-weight: 700; }
    #lr .tick { font-size: 13px; fill: #8A8378; }
    #lr .cv   { stroke: #C29E08; stroke-width: 2.4; fill: none; }
    #lr .drop { stroke: #B9C9DA; stroke-width: 1.2; stroke-dasharray: 4 3; }
    #lr .gdot { fill: #73B222; }
    #lr .bdot { fill: #3576C0; }
    #lr .mv   { stroke: #73B222; stroke-width: 2.6; fill: none; }
    #lr .gl   { font-size: 14px; fill: #5A8C1C; }
    #lr .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="lr-ag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <foreignObject x="190" y="6" width="500" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>Descent along the loss parabola with <span data-tex="\eta = 0.1"></span></span></div></foreignObject>

  <line x1="80" y1="350" x2="846" y2="350" class="ax"/>
  <line x1="168.1" y1="350" x2="168.1" y2="56" class="ax"/>
  <foreignObject x="852" y="334.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="w"></div></foreignObject>
  <foreignObject x="102" y="31.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400;justify-content:flex-end" data-tex="L"></div></foreignObject>
  <text x="344.3" y="368" class="tick" text-anchor="middle">1</text>
  <text x="520.5" y="368" class="tick" text-anchor="middle">2</text>
  <text x="696.7" y="368" class="tick" text-anchor="middle">3</text>
  <text x="162" y="240" class="tick" text-anchor="end">4</text>
  <text x="162" y="134" class="tick" text-anchor="end">8</text>

  <polyline class="cv" points="80.0,42.9 88.8,57.3 97.6,71.2 106.4,84.9 115.2,98.1 124.0,111.1 132.9,123.7 141.7,135.9 150.5,147.8 159.3,159.4 168.1,170.6 176.9,181.5 185.7,192.0 194.5,202.2 203.3,212.0 212.1,221.5 221.0,230.6 229.8,239.4 238.6,247.9 247.4,256.0 256.2,263.7 265.0,271.2 273.8,278.2 282.6,285.0 291.4,291.3 300.2,297.4 309.1,303.1 317.9,308.4 326.7,313.4 335.5,318.1 344.3,322.4 353.1,326.4 361.9,330.0 370.7,333.3 379.5,336.2 388.3,338.8 397.2,341.0 406.0,342.9 414.8,344.5 423.6,345.7 432.4,346.5 441.2,347.1 450.0,347.2 458.8,347.1 467.6,346.6 476.4,345.7 485.3,344.5 494.1,342.9 502.9,341.0 511.7,338.8 520.5,336.2 529.3,333.3 538.1,330.0 546.9,326.4 555.7,322.4 564.5,318.1 573.4,313.4 582.2,308.4 591.0,303.1 599.8,297.4 608.6,291.4 617.4,285.0 626.2,278.2 635.0,271.2 643.8,263.8 652.6,256.0 661.5,247.9 670.3,239.4 679.1,230.6 687.9,221.5 696.7,212.0 705.5,202.2 714.3,192.0 723.1,181.5 731.9,170.6 740.7,159.4 749.6,147.8 758.4,135.9 767.2,123.7 776.0,111.1 784.8,98.2 793.6,84.9 802.4,71.2 811.2,57.3 820.0,43.0"/>

  <g data-key="t0">
    <circle cx="168.1" cy="170.6" r="6" class="bdot"/>
    <line x1="168.1" y1="170.6" x2="168.1" y2="350" class="drop"/>
    <text x="168.1" y="388" class="tick" text-anchor="middle">0</text>
  </g>

  <g data-key="s1">
    <line x1="176" y1="177" x2="303" y2="297" class="mv" marker-end="url(#lr-ag)"/>
    <circle cx="309.1" cy="303.1" r="6" class="gdot"/>
    <line x1="309.1" y1="303.1" x2="309.1" y2="350" class="drop"/>
    <text x="309.1" y="388" class="tick" text-anchor="middle">0.8</text>
    <foreignObject x="240" y="202.96" width="185" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#5A8C1C;font-weight:400" data-tex="+0.8"></div></foreignObject>
  </g>

  <g data-key="s2">
    <line x1="316" y1="307" x2="374" y2="333" class="mv" marker-end="url(#lr-ag)"/>
    <circle cx="379.5" cy="336.2" r="6" class="gdot"/>
    <line x1="379.5" y1="336.2" x2="379.5" y2="350" class="drop"/>
    <text x="379.5" y="388" class="tick" text-anchor="middle">1.2</text>
    <text x="350" y="305" class="gl">+0.4</text>
  </g>

  <g data-key="s3">
    <circle cx="414.8" cy="344.5" r="6" class="gdot"/>
    <circle cx="432.4" cy="346.6" r="6" class="gdot"/>
    <text x="414.8" y="410" class="tick" text-anchor="middle">1.4</text>
    <text x="400" y="215" class="gl">steps shrink on their own: +0.2, then +0.1</text>
  </g>

  <text x="80" y="442" class="legend">yellow: loss function · green: descent steps</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="t0" data-focus="t0">
      <div class="step-kicker">Step 1 · the rule</div>
      <h4>Subtract the derivative multiplied by <span class="math-inline" data-tex="\eta"></span></h4>
      <p>The formula describes the whole algorithm: the direction comes from the sign of the derivative, the length from its absolute value, and <span class="math-inline" data-tex="\eta"></span> sets the overall scale. We start from <span class="math-inline" data-tex="w = 0"></span>, where <span class="math-inline" data-tex="L = 6.5"></span>.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="w_{\text{new}} = w_{\text{old}} - \eta\,L'(w_{\text{old}})"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'(w) = 5w - 8, \qquad \eta = 0.1, \qquad w_0 = 0, \qquad L(0) = 6.5"></div></div>
    </div>
    <div class="step-panel" data-on="t0 s1" data-focus="s1">
      <div class="step-kicker">Step 2 · the first step</div>
      <h4>A steep slope, a long step</h4>
      <p>The derivative at zero is −8, so the move is <span class="math-inline" data-tex="-0.1 \cdot (-8) = +0.8"></span>. The loss drops from 6.5 to 1.7 in one step: this was the steepest part of the slope.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="w_1 = w_0 - \eta\,L'(w_0)"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="w_1 = 0 - 0.1\cdot(-8) = 0.8, \qquad L:\ 6.5 \to 1.7"></div></div>
    </div>
    <div class="step-panel" data-on="t0 s1 s2" data-focus="s2">
      <div class="step-kicker">Step 3 · the second step</div>
      <h4>The slope is gentler, the step is shorter</h4>
      <p>At the point 0.8 the derivative is <span class="math-inline" data-tex="5\cdot 0.8 - 8 = -4"></span>, and the move is half as long as the first one. We did not set this rule separately: it follows from the step length being proportional to the derivative.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="w_2 = w_1 - \eta\,L'(w_1)"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="w_2 = 0.8 - 0.1\cdot(-4) = 1.2, \qquad L:\ 1.7 \to 0.5"></div></div>
    </div>
    <div class="step-panel" data-on="t0 s1 s2 s3" data-focus="s3">
      <div class="step-kicker">Step 4 · dying down</div>
      <h4>The steps get smaller near the minimum</h4>
      <p>1.4, then 1.5, then 1.55. The exact value 1.6 is reached only in the limit. This is fine for training: we do not need the exact minimum, a point close enough to it will do.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\bigl|w_{t+1} - w_t\bigr| = \eta\,\bigl|L'(w_t)\bigr|"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="w_3 = 1.2 - 0.1\cdot(-2) = 1.4, \qquad w_4 = 1.4 - 0.1\cdot(-1) = 1.5"></div></div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  Everything depends on <span class="math-inline" data-tex="\eta"></span>. Substitute the derivative <span class="math-inline" data-tex="L'(w) = 5w - 8"></span> into the step formula and subtract 1.6 from both sides. At every step, the distance from the minimum is multiplied by the same number:
</p>

<div class="math-display" data-tex="w_{t+1} - 1.6 = (1 - 5\eta)\,(w_t - 1.6)"></div>

<p>
  This gives four regimes. With <span class="math-inline" data-tex="\eta &lt; 0.2"></span> the factor is positive, and descent approaches the bottom from one side. With <span class="math-inline" data-tex="0.2 &lt; \eta &lt; 0.4"></span> the factor is negative, and descent jumps over the bottom, but the misses die down. With <span class="math-inline" data-tex="\eta = 0.4"></span> the factor is −1, and descent jumps between two points forever. With <span class="math-inline" data-tex="\eta &gt; 0.4"></span> the miss grows with every step. The threshold matches the general formula for a parabola: <span class="math-inline" data-tex="\eta = 2/L'' = 2/5 = 0.4"></span>. Check each regime yourself.
</p>

<div class="gd-live" id="gdRate">
  <div class="gd-live-head"><strong>Change the learning rate and the start</strong>
    <p>On the left, the path along the parabola; on the right, the loss at each iteration.</p></div>
  <div class="gd-live-figure"><svg id="gdRateSvg" viewBox="0 0 720 290" role="img" aria-label="Descent path along the parabola on the left and the graph of the loss by iteration on the right"></svg></div>
  <div class="gd-controls">
    <div class="gd-control"><label for="gdRateEta"><span>Learning rate <span class="math-inline" data-tex="\eta"></span></span> <output id="gdRateEtaOut">0.10</output></label>
      <input id="gdRateEta" type="range" min="0.01" max="0.6" step="0.01" value="0.1"></div>
    <div class="gd-control"><label for="gdRateStart"><span>Start <span class="math-inline" data-tex="w_0"></span></span> <output id="gdRateStartOut">0.0</output></label>
      <input id="gdRateStart" type="range" min="-2" max="4" step="0.1" value="0"></div>
  </div>
  <div class="gd-radios">
    <button type="button" class="gd-chip" data-eta="0.02">η = 0.02</button>
    <button type="button" class="gd-chip" data-eta="0.1">η = 0.1</button>
    <button type="button" class="gd-chip" data-eta="0.2">η = 0.2</button>
    <button type="button" class="gd-chip" data-eta="0.3">η = 0.3</button>
    <button type="button" class="gd-chip" data-eta="0.4">η = 0.4</button>
    <button type="button" class="gd-chip" data-eta="0.55">η = 0.55</button>
  </div>
  <div class="gd-buttons">
    <button type="button" class="gd-btn" id="gdRateStep">Step</button>
    <button type="button" class="gd-btn" id="gdRateRun">Run</button>
    <button type="button" class="gd-btn" id="gdRateReset">Reset</button>
  </div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>iteration</span><strong id="gdRateT">0</strong></div>
    <div class="gd-metric"><span>w</span><strong id="gdRateW">—</strong></div>
    <div class="gd-metric"><span>L′(w)</span><strong id="gdRateD">—</strong></div>
    <div class="gd-metric"><span>L(w)</span><strong id="gdRateL">—</strong></div>
    <div class="gd-metric"><span>factor 1 − 5η</span><strong id="gdRateK">—</strong></div>
  </div>
  <div class="gd-calc" id="gdRateCalc"></div>
  <p class="gd-status" id="gdRateStatus"></p>
</div>

<table class="shape-table">
  <tr><th><span class="math-inline" data-tex="\eta"></span></th><th>First values of <span class="math-inline" data-tex="w"></span> from zero</th><th>What happens</th></tr>
  <tr><td>0.02</td><td>0 → 0.16 → 0.30 → 0.43</td><td>the direction is right, but descent takes several times longer to converge, and on real data every step costs a pass over the whole training set</td></tr>
  <tr><td>0.1</td><td>0 → 0.8 → 1.2 → 1.4</td><td>approaches the bottom from one side, the steps shrink on their own</td></tr>
  <tr><td>0.3</td><td>0 → 2.4 → 1.2 → 1.8</td><td>jumps over the bottom, the oscillations die down, but steps are wasted on swinging from side to side</td></tr>
  <tr><td>0.4</td><td>0 → 3.2 → 0 → 3.2</td><td>jumps between two points, the loss does not change</td></tr>
  <tr><td>0.55</td><td>0 → 4.4 → −3.3 → 10.2 → −13.4</td><td>the loss grows from any start, training has fallen apart</td></tr>
</table>

<div class="callout-yellow">
  <strong>Practical detail:</strong> <span class="math-inline" data-tex="\eta"></span> is not a model parameter but a <em>hyperparameter</em>: descent does not fit it, a person or a schedule chooses it. Usual starting values for neural networks range from 0.1 to 0.0001, and it is almost always better to start small and increase than to run into divergence and not understand what happened.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the step length is set by the product <span class="math-inline" data-tex="\eta \cdot L'(w)"></span>. The derivative slows descent down near the bottom automatically, and <span class="math-inline" data-tex="\eta"></span> decides whether we converge slowly, quickly or never.
</div>

---

## Part 4. The gradient: the direction of steepest growth

<p>
  A real model has more than one parameter. Let us add an intercept to our line. Now the model is <span class="math-inline" data-tex="\hat{y} = w_0 + w_1 x"></span>, and the loss has become a function of two variables:
</p>

<div class="math-display" data-tex="L(w_0, w_1) = \tfrac{1}{2}\Bigl[(2 - w_0 - w_1)^2 + (3 - w_0 - 2w_1)^2\Bigr]"></div>

<p>
  Here the “slope” is no longer one number. The <strong>partial derivative</strong> <span class="math-inline" data-tex="\partial L/\partial w_0"></span> gives the slope along the <span class="math-inline" data-tex="w_0"></span> axis while <span class="math-inline" data-tex="w_1"></span> is frozen; the second partial derivative gives the slope along the second axis. At the starting point <span class="math-inline" data-tex="(0, 0)"></span>:
</p>

<div class="math-display" data-tex="\frac{\partial L}{\partial w_0} = \frac{1}{2}\sum -2(y_i - \hat{y}_i) = -5, \qquad \frac{\partial L}{\partial w_1} = \frac{1}{2}\sum -2x_i(y_i - \hat{y}_i) = -8"></div>

<p>
  But we can move in other ways than along the axes: there are infinitely many directions. It is convenient to describe a direction by a vector of unit length <span class="math-inline" data-tex="u = (\Delta w_0, \Delta w_1)"></span>, <span class="math-inline" data-tex="\|u\| = 1"></span>, otherwise we would compare the lengths of the vectors and not the directions. The rate of change of the function along such a vector is called the <strong>directional derivative</strong>, and it is computed like this:
</p>

<div class="math-display" data-tex="L'_u = \Delta w_0 \cdot \frac{\partial L}{\partial w_0} + \Delta w_1 \cdot \frac{\partial L}{\partial w_1}"></div>

<p>
  Each axis contributes in proportion to the move along it. On the right is a familiar construction: the dot product of the vector <span class="math-inline" data-tex="u"></span> and the vector of partial derivatives. This second vector is called the <strong>gradient</strong>:
</p>

<div class="math-display" data-tex="\nabla L = \left(\frac{\partial L}{\partial w_0},\ \frac{\partial L}{\partial w_1}, \dots, \frac{\partial L}{\partial w_n}\right), \qquad L'_u = u \cdot \nabla L"></div>

<div class="stage" id="stageGrad" tabindex="0">
  <div class="stage-figure">
<svg id="gd" viewBox="0 0 960 408" role="img" aria-label="Circle of directions at a point and bars with the values of the directional derivative">
  <style>
    #gd { font-family: Helvetica, Arial, sans-serif; }
    #gd .ax   { stroke: #5E5850; stroke-width: 1.3; }
    #gd .ttl  { font-size: 15px; fill: #111111; font-weight: 700; }
    #gd .cap  { font-size: 13px; fill: #5E5850; }
    #gd .circ { fill: none; stroke: #B9C9DA; stroke-width: 1.4; stroke-dasharray: 5 4; }
    #gd .thin { stroke: #9FBEE0; stroke-width: 1.8; fill: none; }
    #gd .vec  { stroke: #3576C0; stroke-width: 2.6; fill: none; }
    #gd .gvec { stroke: #C30B0A; stroke-width: 3.2; fill: none; }
    #gd .avec { stroke: #73B222; stroke-width: 3.2; fill: none; }
    #gd .rl   { font-size: 14px; fill: #C30B0A; }
    #gd .gl   { font-size: 14px; fill: #5A8C1C; }
    #gd .pan  { fill: #FFFFFF; stroke: #E0DDD3; stroke-width: 1.4; }
    #gd .bar  { fill: #9FBEE0; }
    #gd .barg { fill: #A9D46A; }
    #gd .barr { fill: #E39A99; }
    #gd .td   { font-size: 14px; fill: #111111; }
    #gd .tick { font-size: 13px; fill: #8A8378; }
    #gd .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="gd-ab" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/>
    </marker>
    <marker id="gd-ar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
    <marker id="gd-ag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
  </defs>

  <text x="40" y="36" class="ttl">All directions from the point (0, 0) and the rate of change of the loss along each</text>

  <line x1="110" y1="215" x2="400" y2="215" class="ax"/>
  <line x1="250" y1="350" x2="250" y2="80" class="ax"/>
  <foreignObject x="406" y="199.82" width="62" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="\Delta w_0"></div></foreignObject>
  <foreignObject x="219" y="49.82" width="62" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="\Delta w_1"></div></foreignObject>

  <g data-key="comp">
    <circle cx="250" cy="215" r="110" class="circ"/>
    <circle cx="250" cy="215" r="5" fill="#111111"/>
    <line x1="250" y1="215" x2="327.8" y2="137.2" class="thin"/>
    <line x1="250" y1="215" x2="327.8" y2="292.8" class="thin"/>
    <line x1="250" y1="215" x2="172.2" y2="137.2" class="thin"/>
    <line x1="250" y1="215" x2="172.2" y2="292.8" class="thin"/>
    <text x="128" y="366" class="cap">all vectors of length 1 lie on the circle</text>
  </g>

  <g data-key="pd">
    <line x1="250" y1="215" x2="352" y2="215" class="vec" marker-end="url(#gd-ab)"/>
    <line x1="250" y1="215" x2="250" y2="113" class="vec" marker-end="url(#gd-ab)"/>
    <foreignObject x="231.5" y="186.82" width="137" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#244F81;font-weight:400" data-tex="u = (1,\ 0)"></div></foreignObject>
    <foreignObject x="176" y="109.82" width="137" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:400" data-tex="u = (0,\ 1)"></div></foreignObject>
  </g>

  <g data-key="grad">
    <line x1="250" y1="215" x2="196" y2="301" class="gvec" marker-end="url(#gd-ar)"/>
    <text x="120" y="322" class="rl">gradient (−5, −8)</text>
  </g>

  <g data-key="anti">
    <line x1="250" y1="215" x2="303" y2="128" class="avec" marker-end="url(#gd-ag)"/>
    <text x="312" y="106" class="gl">antigradient</text>
  </g>





  <g data-key="bars">
    <rect x="470" y="80" width="470" height="270" rx="10" class="pan"/>
    <text x="492" y="110" class="td">directional derivative</text>
    <line x1="730" y1="128" x2="730" y2="316" class="ax"/>
    <foreignObject x="551" y="149.82" width="118" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:400;justify-content:flex-end"><span>along axis <span data-tex="w_0"></span></span></div></foreignObject>
    <rect x="675" y="156" width="55" height="18" class="bar"/>
    <text x="738" y="170" class="td">−5.00</text>
    <foreignObject x="518" y="194.82" width="118" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:400;justify-content:flex-end"><span>along axis <span data-tex="w_1"></span></span></div></foreignObject>
    <rect x="642" y="201" width="88" height="18" class="bar"/>
    <text x="738" y="215" class="td">−8.00</text>
    <text x="620" y="260" class="gl" text-anchor="end">antigradient</text>
    <rect x="626" y="246" width="104" height="18" class="barg"/>
    <text x="738" y="260" class="td">−9.43: the record</text>
    <text x="736" y="305" class="rl">gradient</text>
    <rect x="730" y="291" width="104" height="18" class="barr"/>
    <text x="842" y="305" class="td">+9.43</text>
    <text x="626" y="336" class="tick" text-anchor="middle">−9.43</text>
    <text x="730" y="336" class="tick" text-anchor="middle">0</text>
    <text x="834" y="336" class="tick" text-anchor="middle">+9.43</text>
  </g>

  <text x="40" y="398" class="legend">blue: trial directions · red: gradient, growth · green: antigradient, descent</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="comp" data-focus="comp">
      <div class="step-kicker">Step 1 · the choice</div>
      <h4>From a point on a plane we can step anywhere</h4>
      <p>In one dimension there were two options: left or right. Now there are infinitely many, and all of them lie on a circle of unit radius. It only makes sense to compare vectors of the same length, otherwise the longest one simply wins.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\|u\| = 1: \quad \Delta w_0^2 + \Delta w_1^2 = 1"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="u = (1,\,0), \qquad u = (0,\,1), \qquad u = (0.6,\,0.8)"></div></div>
    </div>
    <div class="step-panel" data-on="comp pd" data-focus="pd">
      <div class="step-kicker">Step 2 · what we already know</div>
      <h4>Partial derivatives answer only about two directions</h4>
      <p>Along <span class="math-inline" data-tex="w_0"></span> the function changes at a rate of −5, along <span class="math-inline" data-tex="w_1"></span> at a rate of −8. Both directions lead down, the second is steeper. We know nothing yet about the rest of the circle.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\begin{gathered}\frac{\partial L}{\partial w_0} = \tfrac{1}{2}\sum_i -2\bigl(y_i - \hat{y}_i\bigr), \\ \frac{\partial L}{\partial w_1} = \tfrac{1}{2}\sum_i -2x_i\bigl(y_i - \hat{y}_i\bigr)\end{gathered}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\frac{\partial L}{\partial w_0} = -(2 + 3) = -5, \qquad \frac{\partial L}{\partial w_1} = -(1\cdot 2 + 2\cdot 3) = -8"></div></div>
    </div>
    <div class="step-panel" data-on="comp pd" data-focus="pd">
      <div class="step-kicker">Step 3 · an arbitrary direction</div>
      <h4>A mix of two slopes in proportion to the move</h4>
      <p>For any <span class="math-inline" data-tex="u = (\Delta w_0, \Delta w_1)"></span> the rate is <span class="math-inline" data-tex="\Delta w_0\cdot (-5) + \Delta w_1\cdot (-8)"></span>. No new calculations are needed: two partial derivatives are enough to answer for all directions at once.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'_u = \Delta w_0\cdot\frac{\partial L}{\partial w_0} + \Delta w_1\cdot\frac{\partial L}{\partial w_1}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="u = (0.6,\,0.8): \quad L'_u = 0.6\cdot(-5) + 0.8\cdot(-8) = -9.4"></div></div>
    </div>
    <div class="step-panel" data-on="comp pd grad" data-focus="grad">
      <div class="step-kicker">Step 4 · a vector of derivatives</div>
      <h4>The gradient: a list of partial derivatives</h4>
      <p>If we write <span class="math-inline" data-tex="\nabla L = (-5, -8)"></span>, the formula reads as a dot product <span class="math-inline" data-tex="L'_u = u\cdot\nabla L"></span>. The length of this vector here is <span class="math-inline" data-tex="\sqrt{25+64} = 9.434"></span>.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\nabla L = \Bigl(\frac{\partial L}{\partial w_0},\ \frac{\partial L}{\partial w_1}\Bigr), \qquad L'_u = u\cdot\nabla L"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\nabla L = (-5,\,-8), \qquad \|\nabla L\| = \sqrt{25 + 64} = \sqrt{89} = 9.434"></div></div>
    </div>
    <div class="step-panel" data-on="comp grad bars" data-focus="bars">
      <div class="step-kicker">Step 5 · the role of the cosine</div>
      <h4>We control only the angle</h4>
      <p>By the definition of the dot product, <span class="math-inline" data-tex="L'_u = \|u\|\|\nabla L\|\cos\alpha"></span>. The length of <span class="math-inline" data-tex="u"></span> is 1 by agreement, the length of the gradient is set by the point and the function. What remains is the angle. The maximum is reached at <span class="math-inline" data-tex="\alpha = 0^\circ"></span>: the function grows fastest along the gradient.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L'_u = \|u\|\cdot\|\nabla L\|\cdot\cos\alpha"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L'_u = 9.434\,\cos\alpha, \qquad \alpha = 0^\circ: \ L'_u = +9.434"></div></div>
    </div>
    <div class="step-panel" data-on="comp grad anti bars" data-focus="anti">
      <div class="step-kicker">Step 6 · turning around</div>
      <h4>The cosine is smallest at 180°</h4>
      <p>The fastest decrease is in exactly the opposite direction: <span class="math-inline" data-tex="-\nabla L/\|\nabla L\| = (0.53,\ 0.848)"></span>, at a rate of −9.434. This vector is called the <strong>antigradient</strong>, and gradient descent steps along it.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="u = -\frac{\nabla L}{\|\nabla L\|}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="u = \Bigl(\frac{5}{9.434},\ \frac{8}{9.434}\Bigr) = (0.530,\ 0.848), \qquad L'_u = -9.434"></div></div>
    </div>
    <div class="step-panel" data-on="comp pd grad anti bars" data-focus="bars">
      <div class="step-kicker">Step 7 · comparison</div>
      <h4>The axes are worse than the antigradient</h4>
      <p>−5 and −8 against −9.43: moving along either axis loses. The bars show the whole range, from +9.43 (up the gradient) to −9.43 (down the antigradient), and no direction gives a larger absolute value.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="-\|\nabla L\| \;\le\; L'_u \;\le\; \|\nabla L\|"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="-9.434 \;&lt;\; -8 \;&lt;\; -5"></div></div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<div class="callout-blue">
  <strong>Why this works for any number of parameters:</strong> nothing in the reasoning relied on having exactly two variables. In a network with a million weights the gradient consists of a million partial derivatives, and the antigradient is still the direction of steepest decrease in this million-dimensional space. We cannot draw such a space, but the gradient in it is computed in the same way.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the gradient collects all partial derivatives into one vector, and this vector gives the rate of change along any direction. Descent goes against it.
</div>

---

## Part 5. Descent on a height map

<p>
  It is convenient to draw a function of two variables as terrain: <span class="math-inline" data-tex="w_0"></span> runs horizontally, <span class="math-inline" data-tex="w_1"></span> vertically, and the height shows the value of the loss. The closed curves are called <strong>level lines</strong>: the loss is the same along such a line, like contour lines on a topographic map.
</p>

<p>
  Imagine a blindfolded person on this terrain. Like the algorithm, they do not see the map and can only feel the slope around them and step where it goes down most steeply. The step formula, now in vector form, does the same:
</p>

<div class="math-display" data-tex="\begin{pmatrix} w_0 \\ w_1 \end{pmatrix}_{\text{new}} = \begin{pmatrix} w_0 \\ w_1 \end{pmatrix}_{\text{old}} - \eta \cdot \nabla L\bigl(w_{\text{old}}\bigr)"></div>

<p>
  The whole algorithm fits in three lines: choose a starting point (usually at random), compute the gradient there, move against it and repeat until the steps become negligibly small. Here is the path for our two points.
</p>

<div class="stage" id="stageMap" tabindex="0">
  <div class="stage-figure">
<svg id="mp" viewBox="0 0 960 536" role="img" aria-label="Map of level lines of the loss function and the gradient descent path from zero">
  <style>
    #mp { font-family: Helvetica, Arial, sans-serif; }
    #mp .ax   { stroke: #5E5850; stroke-width: 1.3; }
    #mp .tick { font-size: 13px; fill: #8A8378; }
    #mp .lvl  { fill: none; stroke: #C9BE7A; stroke-width: 1.6; }
    #mp .lvl2 { fill: none; stroke: #C29E08; stroke-width: 2; }
    #mp .mv   { stroke: #73B222; stroke-width: 2.8; fill: none; }
    #mp .gv   { stroke: #C30B0A; stroke-width: 2.6; fill: none; }
    #mp .dot  { fill: #3576C0; }
    #mp .gdot { fill: #73B222; }
    #mp .rl   { font-size: 13px; fill: #C30B0A; }
    #mp .gl   { font-size: 13px; fill: #5A8C1C; }
    #mp .val2 { font-size: 14px; fill: #111111; }
    #mp .pan  { fill: #FFFFFF; stroke: #E0DDD3; stroke-width: 1.4; }
    #mp .th   { font-size: 13px; fill: #244F81; font-weight: 700; }
    #mp .td   { font-size: 14px; fill: #111111; }
    #mp .dash { stroke: #C30B0A; stroke-width: 1.6; stroke-dasharray: 7 5; fill: none; }
    #mp .legend { font-size: 13px; fill: #8A8378; }
  </style>
  <defs>
    <marker id="mp-ag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/>
    </marker>
    <marker id="mp-ar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/>
    </marker>
    <clipPath id="mp-box"><rect x="60" y="60" width="340" height="374"/></clipPath>
  </defs>

  <foreignObject x="40" y="12.6" width="693" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#111111;font-weight:700"><span>Loss map <span data-tex="L(w_0, w_1)"></span>: level lines and the descent path with <span data-tex="\eta = 0.1"></span></span></div></foreignObject>

  <line x1="60" y1="383" x2="410" y2="383" class="ax"/>
  <line x1="111" y1="434" x2="111" y2="60" class="ax"/>
  <foreignObject x="416" y="367.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="w_0"></div></foreignObject>
  <foreignObject x="81" y="31.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#8A8378;font-weight:400" data-tex="w_1"></div></foreignObject>
  <text x="281" y="401" class="tick" text-anchor="middle">1</text>
  <text x="105" y="218" class="tick" text-anchor="end">1</text>

  <g data-key="map" clip-path="url(#mp-box)">
    <ellipse cx="281" cy="213" rx="1605" ry="234" class="lvl" transform="rotate(31.72 281 213)"/>
    <ellipse cx="281" cy="213" rx="1090" ry="159" class="lvl" transform="rotate(31.72 281 213)"/>
    <ellipse cx="281" cy="213" rx="771" ry="112" class="lvl" transform="rotate(31.72 281 213)"/>
    <ellipse cx="281" cy="213" rx="508" ry="74" class="lvl2" transform="rotate(31.72 281 213)"/>
    <ellipse cx="281" cy="213" rx="345" ry="50" class="lvl" transform="rotate(31.72 281 213)"/>
    <ellipse cx="281" cy="213" rx="168" ry="24" class="lvl" transform="rotate(31.72 281 213)"/>
  </g>

  <g data-key="min">
    <circle cx="281" cy="213" r="6" class="gdot"/>
    <text x="292" y="203" class="val2">minimum (1, 1)</text>
    <foreignObject x="292" y="200.96" width="84" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400" data-tex="L = 0"></div></foreignObject>
  </g>

  <g data-key="start">
    <circle cx="111" cy="383" r="6" class="dot"/>
    <foreignObject x="120" y="376.96" width="266" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>start <span data-tex="(0,\ 0),\ L = 6.5"></span></span></div></foreignObject>
  </g>

  <g data-key="g1">
    <line x1="111" y1="383" x2="79" y2="428" class="gv" marker-end="url(#mp-ar)"/>
    <foreignObject x="66" y="425.82" width="165" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#C30B0A;font-weight:400" data-tex="\nabla L = (-5,\ -8)"></div></foreignObject>
  </g>

  <g data-key="s1">
    <line x1="115" y1="377" x2="192" y2="253" class="mv" marker-end="url(#mp-ag)"/>
    <circle cx="196" cy="247" r="6" class="gdot"/>
    <foreignObject x="204" y="241.82" width="352" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#5A8C1C;font-weight:400"><span>after a step: <span data-tex="(0.5,\ 0.8),\ L = 0.65"></span></span></div></foreignObject>
  </g>

  <g data-key="s2">
    <line x1="199" y1="242" x2="220" y2="210" class="mv" marker-end="url(#mp-ag)"/>
    <circle cx="223.2" cy="204.5" r="5" class="gdot"/>
    <circle cx="232.2" cy="191.4" r="4" class="gdot"/>
    <circle cx="235.4" cy="187.6" r="4" class="gdot"/>
    <text x="243" y="180" class="gl">then smaller and smaller</text>
  </g>

  <g data-key="ravine" data-only="1">
    <line x1="60" y1="76.5" x2="399" y2="286" class="dash"/>
    <text x="150" y="95" class="rl">valley floor: along this line</text>
    <text x="150" y="115" class="rl">the loss hardly changes</text>
  </g>

  <g data-key="tbl">
    <rect x="440" y="70" width="500" height="250" rx="10" class="pan"/>
    <text x="462" y="100" class="th">step</text>
    <foreignObject x="520" y="79.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700;justify-content:flex-end" data-tex="w_0"></div></foreignObject>
    <foreignObject x="600" y="79.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700;justify-content:flex-end" data-tex="w_1"></div></foreignObject>
    <foreignObject x="692" y="79.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700;justify-content:flex-end" data-tex="L"></div></foreignObject>
    <foreignObject x="790" y="79.82" width="60" height="31"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13px;color:#244F81;font-weight:700" data-tex="\nabla L"></div></foreignObject>
    <line x1="455" y1="112" x2="925" y2="112" class="ax"/>
    <text x="462" y="140" class="td">0</text>
    <text x="580" y="140" class="td" text-anchor="end">0.000</text>
    <text x="660" y="140" class="td" text-anchor="end">0.000</text>
    <text x="752" y="140" class="td" text-anchor="end">6.5000</text>
    <text x="790" y="140" class="td">(−5.00, −8.00)</text>
    <text x="462" y="175" class="td">1</text>
    <text x="580" y="175" class="td" text-anchor="end">0.500</text>
    <text x="660" y="175" class="td" text-anchor="end">0.800</text>
    <text x="752" y="175" class="td" text-anchor="end">0.6500</text>
    <text x="790" y="175" class="td">(−1.60, −2.50)</text>
    <text x="462" y="210" class="td">2</text>
    <text x="580" y="210" class="td" text-anchor="end">0.660</text>
    <text x="660" y="210" class="td" text-anchor="end">1.050</text>
    <text x="752" y="210" class="td" text-anchor="end">0.0708</text>
    <text x="790" y="210" class="td">(−0.53, −0.77)</text>
    <text x="462" y="245" class="td">3</text>
    <text x="580" y="245" class="td" text-anchor="end">0.713</text>
    <text x="660" y="245" class="td" text-anchor="end">1.127</text>
    <text x="752" y="245" class="td" text-anchor="end">0.0133</text>
    <text x="790" y="245" class="td">(−0.19, −0.23)</text>
    <text x="462" y="280" class="td">4</text>
    <text x="580" y="280" class="td" text-anchor="end">0.732</text>
    <text x="660" y="280" class="td" text-anchor="end">1.150</text>
    <text x="752" y="280" class="td" text-anchor="end">0.0075</text>
    <text x="790" y="280" class="td">(−0.09, −0.06)</text>
  </g>


  <g data-key="slow" data-only="1">
    <text x="440" y="446" class="val2">In 4 steps the loss fell 870-fold, but to reach (1, 1)</text>
    <text x="440" y="470" class="val2">this descent needs about 230 more steps:</text>
    <text x="440" y="494" class="rl">along the valley floor the gradient is almost zero.</text>
  </g>

  <text x="40" y="526" class="legend">yellow: loss level lines · red: gradient and the trouble spot · green: descent steps</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="map min" data-focus="map">
      <div class="step-kicker">Step 1 · the terrain</div>
      <h4>Level lines: the contours of the loss map</h4>
      <p>Each curve connects points with the same value of <span class="math-inline" data-tex="L"></span>. Here they turned out to be very elongated ellipses with a common center at <span class="math-inline" data-tex="(1, 1)"></span>: there the model <span class="math-inline" data-tex="\hat{y} = 1 + x"></span> passes exactly through both observations, and the loss is zero.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="L(w_0, w_1) = \tfrac{1}{2}\Bigl[(y_1 - w_0 - w_1 x_1)^2 + (y_2 - w_0 - w_1 x_2)^2\Bigr]"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L(1, 1) = \tfrac{1}{2}\bigl[(2 - 1 - 1)^2 + (3 - 1 - 2)^2\bigr] = 0"></div></div>
    </div>
    <div class="step-panel" data-on="map min start" data-focus="start">
      <div class="step-kicker">Step 2 · the start</div>
      <h4>We start from zero, knowing nothing about the terrain</h4>
      <p>The algorithm sees neither the center nor the level lines. It only knows the coordinates of the current point and the loss there: <span class="math-inline" data-tex="L(0, 0) = 6.5"></span>.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\hat{y}_i = w_0 + w_1 x_i"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="L(0, 0) = \tfrac{1}{2}\bigl[2^2 + 3^2\bigr] = 6.5"></div></div>
    </div>
    <div class="step-panel" data-on="map min start g1" data-focus="g1">
      <div class="step-kicker">Step 3 · feeling the slope</div>
      <h4>The gradient points uphill</h4>
      <p>At the starting point <span class="math-inline" data-tex="\nabla L = (-5, -8)"></span>: the red arrow leads away from the center, to where the loss grows. A useful property: the gradient is always perpendicular to the level line, because along the line itself the function does not change.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\begin{gathered}\frac{\partial L}{\partial w_0} = \tfrac{1}{2}\sum_i -2\bigl(y_i - \hat{y}_i\bigr), \\ \frac{\partial L}{\partial w_1} = \tfrac{1}{2}\sum_i -2x_i\bigl(y_i - \hat{y}_i\bigr)\end{gathered}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\nabla L(0, 0) = (-5,\ -8)"></div></div>
    </div>
    <div class="step-panel" data-on="map min start s1" data-focus="s1">
      <div class="step-kicker">Step 4 · the first step</div>
      <h4>Turn around and multiply by <span class="math-inline" data-tex="\eta"></span></h4>
      <p>The move is <span class="math-inline" data-tex="-0.1\cdot (-5, -8) = (0.5, 0.8)"></span>. In one step the loss drops tenfold, from 6.5 to 0.65. Both coordinates are updated at the same time and independently: each parameter has its own partial derivative.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\begin{pmatrix} w_0 \\ w_1 \end{pmatrix}_{\text{new}} = \begin{pmatrix} w_0 \\ w_1 \end{pmatrix}_{\text{old}} - \eta\,\nabla L"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\begin{pmatrix} 0.5 \\ 0.8 \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix} - 0.1\begin{pmatrix} -5 \\ -8 \end{pmatrix}, \qquad L = 0.65"></div></div>
    </div>
    <div class="step-panel" data-on="map min start s1 s2 tbl" data-focus="tbl">
      <div class="step-kicker">Step 5 · next steps</div>
      <h4>The steps shrink faster than we would like</h4>
      <p>The second step takes us to <span class="math-inline" data-tex="(0.66, 1.05)"></span>, the third to <span class="math-inline" data-tex="(0.713, 1.127)"></span>. The loss is already 0.0133, but the point is still far from the center of the map: descent has clearly slowed down before reaching the goal.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\begin{pmatrix} w_0 \\ w_1 \end{pmatrix}_{\text{new}} = \begin{pmatrix} w_0 \\ w_1 \end{pmatrix}_{\text{old}} - \eta\,\nabla L"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\begin{pmatrix} 0.66 \\ 1.05 \end{pmatrix} = \begin{pmatrix} 0.5 \\ 0.8 \end{pmatrix} - 0.1\begin{pmatrix} -1.60 \\ -2.50 \end{pmatrix}, \qquad L = 0.0708"></div></div>
    </div>
    <div class="step-panel" data-on="map min s2 ravine" data-focus="ravine">
      <div class="step-kicker">Step 6 · the diagnosis</div>
      <h4>We are in a narrow valley</h4>
      <p>The curvature across the valley is about 47 times larger than along it: this is the ratio of the eigenvalues of the matrix of second derivatives, and the ellipses themselves are stretched by a factor of <span class="math-inline" data-tex="\sqrt{47} \approx 6.9"></span>. Across the valley the slope is steep, along it the ground is almost flat. Descent quickly drops to the floor and then crawls along it in tiny steps: the gradient there is almost zero.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\frac{\lambda_{\max}}{\lambda_{\min}}"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="\frac{6.854}{0.146} \approx 47, \qquad \sqrt{47} \approx 6.9"></div></div>
    </div>
    <div class="step-panel" data-on="map min start s1 s2 slow" data-focus="slow">
      <div class="step-kicker">Step 7 · the price</div>
      <h4>Another 230 steps to get there exactly</h4>
      <p>With <span class="math-inline" data-tex="\eta = 0.1"></span> descent reaches the neighborhood of <span class="math-inline" data-tex="(1, 1)"></span> in about 237 iterations, even though the first 90% of the loss was gone after one step. Valleys like this are the reason momentum and feature normalization were invented. We cover momentum in the next part.</p>
      <div class="step-math"><span class="step-math-label">Formula</span><div class="math-display" data-tex="\bigl\|w_t - (1,\,1)\bigr\| &lt; 0.01"></div>
      <span class="step-math-label">With numbers</span><div class="math-display" data-tex="t \approx 237 \quad \text{for } \eta = 0.1"></div></div>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to navigate.</p>

<p>
  The same map, live. Run the descent and watch both the point on the map and the line on the right: each point of the map defines one line. Click the map to choose another start.
</p>

<div class="gd-live" id="gdMap">
  <div class="gd-live-head"><strong>Descent on the map and the line on the data</strong>
    <p>The green point in the center of the map is the minimum <span class="math-inline" data-tex="(1, 1)"></span>, where the line passes through both points.</p></div>
  <div class="gd-live-figure"><svg id="gdMapSvg" viewBox="0 0 720 330" role="img" aria-label="Map of level lines with the descent path on the left and the corresponding line on the data on the right"></svg></div>
  <div class="gd-controls">
    <div class="gd-control"><label for="gdMapEta"><span>Learning rate <span class="math-inline" data-tex="\eta"></span></span> <output id="gdMapEtaOut">0.10</output></label>
      <input id="gdMapEta" type="range" min="0.02" max="0.32" step="0.01" value="0.1"></div>
  </div>
  <div class="gd-buttons">
    <button type="button" class="gd-btn" id="gdMapStep">Step</button>
    <button type="button" class="gd-btn" id="gdMapRun">Run</button>
    <button type="button" class="gd-btn" id="gdMapReset">Reset</button>
  </div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>iteration</span><strong id="gdMapT">0</strong></div>
    <div class="gd-metric"><span>point on the map</span><strong id="gdMapP">—</strong></div>
    <div class="gd-metric"><span>loss L</span><strong id="gdMapL">—</strong></div>
    <div class="gd-metric"><span>gradient length</span><strong id="gdMapG">—</strong></div>
  </div>
  <p class="gd-status" id="gdMapStatus"></p>
</div>

<p>
  This map has its own rate threshold. It is set by the steepest direction: <span class="math-inline" data-tex="\eta &lt; 2/\lambda_{\max} = 2/6.854 \approx 0.29"></span>. The number of iterations depends strongly on <span class="math-inline" data-tex="\eta"></span>: 476 at 0.05, 237 at 0.1, 118 at 0.2 and 84 at 0.28. At 0.3 descent already diverges.
</p>

<div class="callout-red">
  <strong>What descent does not guarantee:</strong> it finds a <em>local</em> minimum, the pit it rolled into from its random starting point. If the terrain is complex, another initialization gives another answer. Saddle points and plateaus are a separate difficulty: the gradient there is close to zero even though a way down is nearby. For convex losses (MSE of linear regression, log loss of logistic regression) there is no problem: they have only one pit.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> at each point descent knows only the gradient, that is, the direction of steepest ascent. The number of steps depends on the shape of the terrain: a few on round pits, 237 in our elongated valley with the same <span class="math-inline" data-tex="\eta = 0.1"></span>.
</div>

---

## Part 6. The training loop: batch, SGD, momentum

<p>
  Now we put everything together into one loop. It is the same for linear regression and for a network with a billion parameters, only the difficulty of computing the prediction and the gradient changes. In code it is four lines. Below they run one at a time: press the button and watch what each line does to the graphs.
</p>

<div class="gd-live" id="gdLoop">
  <div class="gd-live-head"><strong>Four lines of the loop on the graphs</strong>
    <p>Gray lines: data and setup, the loop does not touch them. Yellow highlight: the line that is running now.</p></div>
  <div class="gd-code" aria-label="Training loop code">
    <div class="is-given">x, y = np.array([1., 2.]), np.array([2., 3.])</div>
    <div class="is-given">w, eta = 0.0, 0.1</div>
    <div data-line="0">y_hat = w * x                            # predict</div>
    <div data-line="1">loss  = np.mean((y - y_hat) ** 2)        # evaluate</div>
    <div data-line="2">grad  = np.mean(-2 * x * (y - y_hat))    # differentiate</div>
    <div data-line="3">w     = w - eta * grad                   # step</div>
  </div>
  <div class="gd-buttons">
    <button type="button" class="gd-btn" id="gdLoopNext">Next line →</button>
    <button type="button" class="gd-btn" id="gdLoopReset">Reset</button>
  </div>
  <div class="gd-live-figure"><svg id="gdLoopSvg" viewBox="0 0 720 280" role="img" aria-label="Data and the model line on the left, the loss parabola with the current point, tangent and step on the right"></svg></div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>iteration</span><strong id="gdLoopIt">0</strong></div>
    <div class="gd-metric"><span>current w</span><strong id="gdLoopW">0.000</strong></div>
  </div>
  <div class="gd-note" data-phase="-1">
    <h4>Before the loop</h4>
    <p>The training set is fixed, we must not touch it. The only thing that changes during training is <span class="math-inline" data-tex="w"></span>. The rate <span class="math-inline" data-tex="\eta"></span> is chosen by a person. Press “Next line”.</p>
  </div>
  <div class="gd-note" data-phase="0" hidden>
    <h4>Line 1 · predict</h4>
    <p>The data turns into predictions: the circles on the line. The shape is preserved: as many predictions come out as objects went in.</p>
    <span class="step-math-label">Formula</span><div class="math-display" data-tex="\hat y_i = w\,x_i"></div>
    <span class="step-math-label">With numbers</span><div class="gd-note-numbers" id="gdLoopNum0"></div>
  </div>
  <div class="gd-note" data-phase="1" hidden>
    <h4>Line 2 · evaluate</h4>
    <p>The misses are squared and averaged. This is the only place in the loop where the dimension drops to a single number. A point at this height appears on the parabola.</p>
    <span class="step-math-label">Formula</span><div class="math-display" data-tex="L = \frac{1}{n}\sum_{i=1}^{n}\bigl(y_i - \hat y_i\bigr)^2"></div>
    <span class="step-math-label">With numbers</span><div class="gd-note-numbers" id="gdLoopNum1"></div>
  </div>
  <div class="gd-note" data-phase="2" hidden>
    <h4>Line 3 · differentiate</h4>
    <p>The derivative of the same sum. Each term gives <span class="math-inline" data-tex="-2x_i(y_i - \hat y_i)"></span>: the feature enters as a factor, so a parameter with a larger feature also gets a larger gradient. On the parabola this is the slope of the tangent.</p>
    <span class="step-math-label">Formula</span><div class="math-display" data-tex="L'(w) = \frac{1}{n}\sum_{i=1}^{n} -2x_i\bigl(y_i - \hat y_i\bigr)"></div>
    <span class="step-math-label">With numbers</span><div class="gd-note-numbers" id="gdLoopNum2"></div>
  </div>
  <div class="gd-note" data-phase="3" hidden>
    <h4>Line 4 · step</h4>
    <p>Only this line changes the model. The data has not changed, and the loss and the gradient were intermediate values. The line turns green, the point slides down the parabola, and the loop starts again.</p>
    <span class="step-math-label">Formula</span><div class="math-display" data-tex="w \leftarrow w - \eta\,L'(w)"></div>
    <span class="step-math-label">With numbers</span><div class="gd-note-numbers" id="gdLoopNum3"></div>
  </div>
  <div class="gd-table-wrap">
    <table class="shape-table">
      <thead><tr><th>Iteration</th><th>w</th><th>L</th><th>L′(w)</th><th>new w</th></tr></thead>
      <tbody id="gdLoopRows"></tbody>
    </table>
  </div>
</div>

<p>
  Four iterations give 0 → 0.8 → 1.2 → 1.4 → 1.5, and the loss goes 6.5 → 1.7 → 0.5 → 0.2 → 0.125. One full pass over the whole training set is called an <strong>epoch</strong>. Here each iteration computes the sum over the whole set, so an iteration and an epoch are the same thing.
</p>

<p>
  The most expensive part of the loop is in the second and third lines: the sum over all objects. Each iteration reads the whole dataset. With millions of objects the sum is computed over a random <strong>mini-batch</strong>: the formulas stay the same, only the set of terms changes.
</p>

### Stochastic descent: a cheaper step, a noisier path

<p>
  <strong>Stochastic gradient descent</strong> (SGD) computes the gradient on one object (or a small batch) instead of the whole training set and steps right away. The cost of an iteration drops from <span class="math-inline" data-tex="O(n)"></span> to <span class="math-inline" data-tex="O(1)"></span>, but the path becomes jerky, because each object has its own loss function with its own minimum. Split our parabola into two terms:
</p>

<div class="math-display" data-tex="\begin{gathered}L_1(w) = (2 - w)^2, \qquad L_2(w) = (3 - 2w)^2, \\ L(w) = \tfrac{1}{2}\bigl[L_1(w) + L_2(w)\bigr]\end{gathered}"></div>

<p>
  The minimum of <span class="math-inline" data-tex="L_1"></span> is at <span class="math-inline" data-tex="w = 2"></span>, the minimum of <span class="math-inline" data-tex="L_2"></span> at <span class="math-inline" data-tex="w = 1.5"></span>, the minimum of their average at <span class="math-inline" data-tex="w = 1.6"></span>. The derivative of a sum is the sum of the derivatives, so the full gradient is obtained by averaging: at <span class="math-inline" data-tex="w = 0"></span> the objects give −4 and −12, −8 on average.
</p>

<div class="gd-live" id="gdTwo">
  <div class="gd-live-head"><strong>Each object pulls toward its own minimum</strong>
    <p>The arrows at the top show where each gradient would move <span class="math-inline" data-tex="w"></span>: blue for object 1, dark for object 2, yellow for their average. The learning rate is <span class="math-inline" data-tex="\eta = 0.1"></span>.</p></div>
  <div class="gd-radios">
    <button type="button" class="gd-chip" data-mode="both">Both objects</button>
    <button type="button" class="gd-chip" data-mode="one">Only object 1</button>
    <button type="button" class="gd-chip" data-mode="two">Only object 2</button>
    <button type="button" class="gd-chip" data-mode="sgd">In turn (SGD)</button>
  </div>
  <div class="gd-live-figure"><svg id="gdTwoSvg" viewBox="0 0 720 290" role="img" aria-label="Loss parabolas of two objects and their average, the current point and the move arrows"></svg></div>
  <div class="gd-controls">
    <div class="gd-control"><label for="gdTwoW"><span>Current <span class="math-inline" data-tex="w"></span></span> <output id="gdTwoWOut">0.000</output></label>
      <input id="gdTwoW" type="range" min="0" max="3" step="0.01" value="0"></div>
  </div>
  <div class="gd-buttons">
    <button type="button" class="gd-btn" id="gdTwoStep">Step</button>
    <button type="button" class="gd-btn" id="gdTwoRun">Run</button>
    <button type="button" class="gd-btn" id="gdTwoReset">Reset</button>
  </div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>who computes the step</span><strong id="gdTwoNow">—</strong></div>
    <div class="gd-metric"><span>gradient of object 1</span><strong id="gdTwoG1">—</strong></div>
    <div class="gd-metric"><span>gradient of object 2</span><strong id="gdTwoG2">—</strong></div>
    <div class="gd-metric"><span>their average</span><strong id="gdTwoGM">—</strong></div>
  </div>
  <div class="gd-calc" id="gdTwoCalc"></div>
  <p class="gd-status" id="gdTwoStatus"></p>
</div>

<p>
  Take our two observations in turn, <span class="math-inline" data-tex="\eta = 0.1"></span>:
</p>

<table class="shape-table">
  <tr><th>Step</th><th>Object</th><th>Gradient on one object</th><th>w after the step</th></tr>
  <tr><td>1</td><td>(1, 2)</td><td><span class="math-inline" data-tex="-2\cdot 1\cdot(2 - 0) = -4"></span></td><td>0.400</td></tr>
  <tr><td>2</td><td>(2, 3)</td><td><span class="math-inline" data-tex="-2\cdot 2\cdot(3 - 0.4\cdot 2) = -8.8"></span></td><td>1.280</td></tr>
  <tr><td>3</td><td>(1, 2)</td><td><span class="math-inline" data-tex="-2\cdot 1\cdot(2 - 1.28) = -1.44"></span></td><td>1.424</td></tr>
  <tr><td>4</td><td>(2, 3)</td><td><span class="math-inline" data-tex="-2\cdot 2\cdot(3 - 2.848) = -0.608"></span></td><td>1.485</td></tr>
</table>

<p>
  In four cheap steps SGD got to 1.485, about as far as full descent got in four expensive ones. But noise has a price: if we continue, we see wandering around the point (1.52, 1.62, 1.52, 1.62 …) instead of convergence to it. The “In turn” mode shows this: the bottom of the average lies between the two minima, and the objects keep pulling <span class="math-inline" data-tex="w"></span> away from each other. This noise does not die down on its own, so the learning rate is decreased over time.
</p>

### Momentum: speeding up in narrow valleys

<p>
  Back to the elongated valley from Part 5. The problem was not the learning rate: the gradient kept pointing across the valley. <strong>Momentum</strong> accumulates velocity, like a ball rolling down a slope. If several steps in a row pull the same way, the motion speeds up, and the oscillations across the valley cancel each other out.
</p>

<div class="math-display" data-tex="v_t = \alpha\,v_{t-1} + \eta\,\nabla L(w_{t-1}), \qquad w_t = w_{t-1} - v_t"></div>

<p>
  On our height map with <span class="math-inline" data-tex="\alpha = 0.9"></span> and the same <span class="math-inline" data-tex="\eta = 0.1"></span>, descent reaches the neighborhood of <span class="math-inline" data-tex="(1, 1)"></span> in about 48 iterations instead of 237, almost five times faster, although the formula changed by one line. Change <span class="math-inline" data-tex="\alpha"></span> and compare.
</p>

<div class="gd-live" id="gdMom">
  <div class="gd-live-head"><strong>Descent with and without momentum</strong>
    <p>The gray line is without momentum, the blue one with momentum. Click the map to choose another start.</p></div>
  <div class="gd-live-figure"><svg id="gdMomSvg" viewBox="0 0 720 330" role="img" aria-label="Two paths on the map of level lines on the left and the loss by iteration on a logarithmic scale on the right"></svg></div>
  <div class="gd-controls">
    <div class="gd-control"><label for="gdMomA"><span>Momentum <span class="math-inline" data-tex="\alpha"></span></span> <output id="gdMomAOut">0.90</output></label>
      <input id="gdMomA" type="range" min="0" max="0.98" step="0.01" value="0.9"></div>
    <div class="gd-control"><label for="gdMomEta"><span>Rate <span class="math-inline" data-tex="\eta"></span></span> <output id="gdMomEtaOut">0.10</output></label>
      <input id="gdMomEta" type="range" min="0.02" max="0.28" step="0.01" value="0.1"></div>
  </div>
  <div class="gd-buttons">
    <button type="button" class="gd-btn" id="gdMomRun">Show the motion</button>
    <button type="button" class="gd-btn" id="gdMomReset">Reset</button>
  </div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>iterations without momentum</span><strong id="gdMomN0">—</strong></div>
    <div class="gd-metric"><span>iterations with momentum</span><strong id="gdMomN1">—</strong></div>
    <div class="gd-metric"><span>speedup</span><strong id="gdMomRatio">—</strong></div>
  </div>
  <p class="gd-status" id="gdMomStatus"></p>
</div>

<table class="shape-table">
  <tr><th>Method</th><th>What the gradient is computed on</th><th>What it adds</th><th>Where it wins</th></tr>
  <tr><td>Full (batch) GD</td><td>the whole training set</td><td>—</td><td>a smooth path, but an expensive step</td></tr>
  <tr><td>SGD / mini-batch</td><td>one object or a batch</td><td>noise</td><td>a cheap step, gets out of shallow pits</td></tr>
  <tr><td>Momentum</td><td>batch</td><td>momentum <span class="math-inline" data-tex="\alpha"></span></td><td>elongated valleys, plateaus</td></tr>
  <tr><td>Nesterov</td><td>batch</td><td>the gradient at the point “after momentum”</td><td>the same acceleration, less overshooting</td></tr>
  <tr><td>RMSprop / Adam</td><td>batch</td><td>its own <span class="math-inline" data-tex="\eta"></span> for each parameter</td><td>parameters of different scale; the usual choice for neural networks</td></tr>
</table>

<p>
  Each row of the table is worked out by hand on these same two points in the article <a href="article.html?slug=optimizers-sgd-to-adam">“From SGD to Adam: how optimizers change one line of descent”</a>.
</p>

<div class="callout-blue">
  <strong>What all rows of the table have in common:</strong> none of them changes the loss function or the way the gradient is computed. Only the rule that turns the gradient into a step changes. So everything you have understood about <span class="math-inline" data-tex="w \leftarrow w - \eta\nabla L"></span> stays true for Adam as well.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> training is a closed loop, “predict → evaluate → differentiate → step”, and the parameters change at exactly one point in it. All modifications of descent change only the line with the step.
</div>

---

## Part 7. A neural network: the same step formula, twelve parameters

<p>
  The regression had one or two parameters. A network has hundreds of thousands, but descent itself does not change by a single symbol: it is the same formula applied to each parameter.
</p>

<p>
  Take a 2-2-2 network with sigmoids. The input is <span class="math-inline" data-tex="(0.5, 0.8)"></span>, the target is <span class="math-inline" data-tex="(1, 0)"></span>, and there are twelve parameters: eight weights and four biases. How to get all twelve derivatives in one pass through the network is covered in the article <a href="article.html?slug=backprop">“Backpropagation: how to read a network from right to left”</a>. Here the gradient is computed inside the interactive, and we look at what descent does with it.
</p>

### What exactly is minimized here


<p>
  In Part 1 we wrote out the whole loss function, substituted the data and saw that three numbers were left of the training set, and a parabola <span class="math-inline" data-tex="L(w) = 2.5\,w^2 - 8w + 6.5"></span> was left of the problem. Before computing the gradients of the network, we do exactly the same: write out the function whose value we are going to reduce, and see what is left of it after substituting the data.
</p>

<p>
  The model consists of two layers with sigmoids, so the prediction fits in one line:
</p>

<div class="math-display" data-tex="\hat{\mathbf y} = \sigma\!\left(\mathbf W^{(2)}\sigma\!\left(\mathbf W^{(1)}\mathbf x + \mathbf b^{(1)}\right) + \mathbf b^{(2)}\right)"></div>

<p>
  The error on one object is half the squared length of the miss vector. The factor <span class="math-inline" data-tex="\tfrac{1}{2}"></span> here is not the one from Part 1: there it was the divisor <span class="math-inline" data-tex="1/n"></span> for two objects, while here there is one object, and the half is needed only so that the two cancels when we differentiate.
</p>

<div class="math-display" data-tex="E(\theta) = \tfrac{1}{2}\bigl\|\hat{\mathbf y} - \mathbf y\bigr\|^2 = \tfrac{1}{2}\Bigl[\bigl(\hat{y}_1 - y_1\bigr)^2 + \bigl(\hat{y}_2 - y_2\bigr)^2\Bigr]"></div>

<p>
  The letter <span class="math-inline" data-tex="\theta"></span> is shorthand for all parameters at once: <span class="math-inline" data-tex="\theta = \bigl(\mathbf W^{(1)}, \mathbf b^{(1)}, \mathbf W^{(2)}, \mathbf b^{(2)}\bigr)"></span>, twelve numbers. We expand the notation by index, layer by layer:
</p>

<div class="math-display" data-tex="h_1 = \sigma\bigl(w^{(1)}_{11}x_1 + w^{(1)}_{12}x_2 + b^{(1)}_1\bigr), \qquad h_2 = \sigma\bigl(w^{(1)}_{21}x_1 + w^{(1)}_{22}x_2 + b^{(1)}_2\bigr)"></div>

<div class="math-display" data-tex="\hat{y}_1 = \sigma\bigl(w^{(2)}_{11}h_1 + w^{(2)}_{12}h_2 + b^{(2)}_1\bigr), \qquad \hat{y}_2 = \sigma\bigl(w^{(2)}_{21}h_1 + w^{(2)}_{22}h_2 + b^{(2)}_2\bigr)"></div>

<p>
  And we substitute our only object: <span class="math-inline" data-tex="\mathbf x = (0.5,\ 0.8)"></span>, <span class="math-inline" data-tex="\mathbf y = (1,\ 0)"></span>. The data goes inside the formula and does not appear anywhere else:
</p>

<div class="math-display" data-tex="\begin{gathered}E(\theta) = \tfrac{1}{2}\Bigl[\Bigl(\sigma\bigl(w^{(2)}_{11}\,\sigma(0.5\,w^{(1)}_{11} + 0.8\,w^{(1)}_{12} + b^{(1)}_1) \\ + w^{(2)}_{12}\,\sigma(0.5\,w^{(1)}_{21} + 0.8\,w^{(1)}_{22} + b^{(1)}_2) + b^{(2)}_1\bigr) - 1\Bigr)^2 \\ + \Bigl(\sigma\bigl(w^{(2)}_{21}\,\sigma(0.5\,w^{(1)}_{11} + 0.8\,w^{(1)}_{12} + b^{(1)}_1) \\ + w^{(2)}_{22}\,\sigma(0.5\,w^{(1)}_{21} + 0.8\,w^{(1)}_{22} + b^{(1)}_2) + b^{(2)}_2\bigr) - 0\Bigr)^2\Bigr]\end{gathered}"></div>

<p>
  The formula is long, but it is built in the same way as the parabola from Part 1: the name of the function on the left, and on the right an expression with nothing in it except twelve parameters and numbers. Substitute any twelve values and you get one number. This is the functional that descent reduces.
</p>

<div class="callout-blue">
  <strong>About the word “functional”.</strong> Strictly speaking, this is an ordinary function of twelve variables, and a functional is a mapping from a space of functions to a number. In the Russian-language machine learning tradition <span class="math-inline" data-tex="E(\theta)"></span> is called the “quality functional”, and this causes no confusion: what matters is that its arguments are the parameters, not the data.
</div>

<p>
  And here is how this function differs from the parabola:
</p>

<table class="shape-table">
  <tr><th></th><th>Part 1: regression</th><th>Part 7: the 2-2-2 network</th></tr>
  <tr><td>Number of arguments</td><td>1 (<span class="math-inline" data-tex="w"></span>)</td><td>12</td></tr>
  <tr><td>What is left after substituting the data</td><td><span class="math-inline" data-tex="2.5\,w^2 - 8w + 6.5"></span></td><td>a sigmoid of a sigmoid, twice</td></tr>
  <tr><td>The equation <span class="math-inline" data-tex="\nabla E = 0"></span></td><td>linear, solved in one line</td><td>12 nonlinear equations, no general solution</td></tr>
  <tr><td>Shape of the graph</td><td>a parabola with a bottom</td><td>plateau → cliff → plateau, the bottom is at infinity</td></tr>
  <tr><td>How to find the minimum</td><td>exactly or by descent</td><td>only by descent</td></tr>
</table>

<p>
  The row about the shape of the graph can be checked on a slice. We cannot draw twelve dimensions, but we can fix eleven parameters and see how <span class="math-inline" data-tex="E"></span> depends on the twelfth. The interactive below draws a slice along any parameter, and you can also take a real descent step there. With the starting weights <span class="math-inline" data-tex="\hat{\mathbf y} = (0.5316, 0.6459)"></span> and <span class="math-inline" data-tex="E(\theta) = 0.3183"></span>.
</p>

<div class="gd-live" id="gdNet">
  <div class="gd-live-head"><strong>A slice along any parameter and a real descent step</strong>
    <p>Click an edge or a bias: the slice of the loss function along this parameter appears on the right, the blue point shows the current value, and the red line shows the slope. The “Descent step” button updates all twelve numbers at once.</p></div>
  <div class="gd-live-figure"><svg id="gdNetSvg" viewBox="0 0 720 440" role="img" aria-label="Graph of the 2-2-2 network with weights on the edges on the left, the slice of the loss function along the selected parameter on the right, the loss by descent step at the bottom"></svg></div>
  <div class="gd-controls">
    <div class="gd-control"><label for="gdNetVal"><span>Parameter <span id="gdNetValName"></span></span> <output id="gdNetValOut">—</output></label>
      <input id="gdNetVal" type="range" min="-10" max="10" step="0.05" value="0.5"></div>
    <div class="gd-control"><label for="gdNetEta"><span>Rate <span class="math-inline" data-tex="\eta"></span></span> <output id="gdNetEtaOut">0.5</output></label>
      <input id="gdNetEta" type="range" min="0.1" max="3" step="0.1" value="0.5"></div>
  </div>
  <div class="gd-buttons">
    <button type="button" class="gd-btn" id="gdNetStep">Descent step</button>
    <button type="button" class="gd-btn" id="gdNetRun">50 steps</button>
    <button type="button" class="gd-btn" id="gdNetReset">Reset</button>
  </div>
  <div class="gd-metrics">
    <div class="gd-metric"><span>step</span><strong id="gdNetT">0</strong></div>
    <div class="gd-metric"><span>loss E</span><strong id="gdNetE">—</strong></div>
    <div class="gd-metric gd-metric-wide"><span>network output</span><strong id="gdNetY">—</strong></div>
    <div class="gd-metric"><span>derivative by parameter</span><strong id="gdNetD">—</strong></div>
  </div>
  <div class="gd-calc" id="gdNetCalc"></div>
</div>

<p>
  What is worth checking by hand here.
</p>

<ul>
  <li><strong>The slice is not a parabola.</strong> Select <span class="math-inline" data-tex="w^{(2)}_{11}"></span>: on the left the curve levels off at 0.7086, on the right at 0.2086, and it never turns back up. There is no minimum at a finite point, and 0.2086 is the contribution of the second output, which this weight does not affect at all.</li>
  <li><strong>The derivative is the slope of the slice.</strong> At the starting point it is −0.0588 for <span class="math-inline" data-tex="w^{(2)}_{11}"></span>. This is the same derivative as <span class="math-inline" data-tex="L'(w)"></span> from Part 2, only taken with respect to one of the twelve arguments.</li>
  <li><strong>The slices are very different.</strong> The slice along <span class="math-inline" data-tex="w^{(1)}_{11}"></span> is almost horizontal: even if you move this weight to infinity, the loss changes by only 0.029, and the slope here is −0.0036, 16 times smaller. Twelve such slopes collected into a vector are <span class="math-inline" data-tex="\nabla E"></span>.</li>
  <li><strong>The step is the same as in Part 3.</strong> With <span class="math-inline" data-tex="\eta = 0.5"></span> the first weight changes like this: <span class="math-inline" data-tex="0.50 - 0.5\cdot(-0.0588) = 0.5294"></span>, and so on for each parameter. After one step <span class="math-inline" data-tex="\hat{\mathbf y} = (0.5554, 0.6177)"></span> and <span class="math-inline" data-tex="E = 0.2896"></span>, after 50 steps <span class="math-inline" data-tex="E = 0.0186"></span>.</li>
</ul>

<div class="callout-red">
  <strong>Why the exact method does not work here.</strong> In Part 1 we solved <span class="math-inline" data-tex="L'(w) = 5w - 8 = 0"></span> in one line. Here <span class="math-inline" data-tex="\nabla E = 0"></span> means a system of twelve equations, each with a sigmoid of a sigmoid inside. There is no general way to solve it, and the bottom of the slices, as the interactive shows, is off at infinity. What remains is to go down the slope, which is descent.
</div>

### What if there are many objects, not one?

<p>
  Only one thing changes: the number of terms, just as in Part 1. The loss function over a training set of <span class="math-inline" data-tex="n"></span> objects averages the error over the objects, and each term depends on the parameters in its own way:
</p>

<div class="math-display" data-tex="E(\theta) = \frac{1}{n}\sum_{i=1}^{n} \tfrac{1}{2}\bigl\|\hat{\mathbf y}(\mathbf x_i;\theta) - \mathbf y_i\bigr\|^2 = \frac{1}{n}\Bigl[E_1(\theta) + E_2(\theta) + \dots + E_n(\theta)\Bigr]"></div>

<p>
  Here <span class="math-inline" data-tex="E_i(\theta)"></span> is that same long formula with twelve parameters, with object <span class="math-inline" data-tex="i"></span> substituted into it. All terms share the same arguments: there is one network, and it still has twelve parameters. The number of terms grows, the dimension does not.
</p>

<p>
  The main property follows directly: the derivative of a sum is the sum of the derivatives, so
</p>

<div class="math-display" data-tex="\nabla E(\theta) = \frac{1}{n}\sum_{i=1}^{n} \nabla E_i(\theta)"></div>

<p>
  The derivatives are computed separately for each object, and the results are averaged over the batch: no separate “batch” formula is needed. This is the same picture as with the two parabolas in Part 6, only there are twelve arguments and each has its own curve. With <span class="math-inline" data-tex="n"></span> objects one full gradient costs <span class="math-inline" data-tex="n"></span> passes through the network, hence mini-batches and SGD: we average over a few random objects instead of the whole training set.
</p>

<div class="callout-yellow">
  <strong>Practical detail.</strong> In code, the forward pass is done at once for the whole matrix of objects <span class="math-inline" data-tex="\mathbf X"></span> of shape <span class="math-inline" data-tex="[n, 2]"></span>, and the gradient is averaged over the rows of the batch. Dividing by <span class="math-inline" data-tex="n"></span> is optional, but without it a suitable learning rate depends on the batch size.
</div>

<p>
  Compare the two problems we solved with the same formula:
</p>

<table class="shape-table">
  <tr><th>Model</th><th>Prediction</th><th>Loss</th><th>Gradient by weight</th><th>Step</th></tr>
  <tr><td>Linear regression</td><td><span class="math-inline" data-tex="\hat{y} = wx"></span></td><td>MSE</td><td><span class="math-inline" data-tex="-2x(y - \hat{y})"></span></td><td rowspan="2"><span class="math-inline" data-tex="w \leftarrow w - \eta\,\nabla L"></span></td></tr>
  <tr><td>2-2-2 network</td><td>two layers with sigmoids</td><td><span class="math-inline" data-tex="\tfrac{1}{2}\|\hat{\mathbf y} - \mathbf y\|^2"></span></td><td>computed by backprop</td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> a neural network does not need a new optimization method. Once the twelve derivatives are computed, training the network is the same arithmetic as the first step in Part 3.
</div>

---

## Part 8. The same thing in NumPy

<p>
  All the code of the article fits on one screen. It uses the same data, so the numbers in the comments match the numbers in the scenes above: four steps with <span class="math-inline" data-tex="\eta = 0.1"></span> lead to 1.5, divergence at <span class="math-inline" data-tex="\eta = 0.55"></span> reaches −13.4, and on the map descent takes 237 iterations without momentum and 48 with it.
</p>

<pre><code>import numpy as np

# The data from Part 1
x = np.array([1.0, 2.0])
y = np.array([2.0, 3.0])

# One parameter: y_hat = w * x (Parts 1-3)
def loss(w):
    return np.mean((y - w * x) ** 2)

def grad(w):
    return np.mean(-2 * x * (y - w * x))

w, eta = 0.0, 0.1
for t in range(4):
    w = w - eta * grad(w)
print(round(w, 3), round(loss(w), 3))  # 1.5 0.125

# Divergence above the threshold eta = 0.4
w = 0.0
for t in range(4):
    w = w - 0.55 * grad(w)
print(round(w, 1))  # -13.4

# Two parameters: y_hat = w0 + w1 * x (Parts 4-5)
X = np.column_stack([np.ones_like(x), x])  # column of ones and the feature
best = np.linalg.solve(X, y)               # minimum (1, 1), for checking

def grad2(theta):
    return np.mean(-2 * X * (y - X @ theta)[:, None], axis=0)

def descend(eta, alpha=0.0, tol=0.01, max_steps=10_000):
    """Number of iterations to reach the neighborhood of the minimum."""
    theta, v = np.zeros(2), np.zeros(2)
    for t in range(1, max_steps + 1):
        v = alpha * v + eta * grad2(theta)
        theta = theta - v
        if np.linalg.norm(theta - best) &lt; tol:
            return t
    return None

print(grad2(np.zeros(2)))       # [-5. -8.]
print(descend(0.1))             # 237
print(descend(0.1, alpha=0.9))  # 48
print(descend(0.28))            # 84

# SGD: one object per step, objects in turn (Part 6)
w, trace = 0.0, []
for t in range(40):
    i = t % 2
    g = -2 * x[i] * (y[i] - w * x[i])
    w = w - 0.1 * g
    trace.append(round(float(w), 3))
print(trace[:4])   # [0.4, 1.28, 1.424, 1.485]
print(trace[-2:])  # [1.619, 1.524]</code></pre>

<p>
  Changing the model changes only the <code>grad</code> function. The loop, the learning rate and momentum know nothing about which model is inside. For real networks <code>grad</code> is computed by backprop, and the loop stays the same.
</p>

---

## Part 9. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>Training comes down to minimization:</strong> the data is fixed, and the arguments of the loss function are the model parameters. To find the minimum of <span class="math-inline" data-tex="L(w)"></span> is to train the model.</li>
  <li><strong>The derivative measures the slope at the current point:</strong> its sign tells us where the function grows, so we step against the sign. Its absolute value tells us how steep it is here.</li>
  <li><strong>Step formula:</strong> <span class="math-inline" data-tex="w \leftarrow w - \eta\,L'(w)"></span>. The steps shrink on their own as we approach the minimum, no separate braking is needed.</li>
  <li><strong>The learning rate decides whether descent converges:</strong> if it is too small, descent crawls; if it is too large, descent oscillates or diverges. For a parabola the threshold can be computed exactly: <span class="math-inline" data-tex="\eta &gt; 2/L''"></span> gives divergence.</li>
  <li><strong>The gradient is made of partial derivatives.</strong> The derivative along any direction equals <span class="math-inline" data-tex="u \cdot \nabla L"></span>, so growth is fastest along the gradient and decrease is fastest against it.</li>
  <li><strong>Descent moves perpendicular to the level lines</strong> and slows down in elongated valleys, where the gradient along the floor is almost zero. This is why momentum, feature normalization and adaptive methods exist.</li>
  <li><strong>Training loop:</strong> predict → compute the loss → take the gradient → step → repeat. The parameters change in exactly one place in the loop.</li>
  <li><strong>Stochasticity lowers the price of a step:</strong> the mini-batch gradient is cheaper and noisier; the noise has to be damped by decreasing <span class="math-inline" data-tex="\eta"></span>.</li>
  <li><strong>Changing the model changes only two formulas:</strong> the prediction and the loss. For linear regression the gradient is <span class="math-inline" data-tex="-2x(y-\hat{y})"></span>; the update rule does not depend on the model.</li>
  <li><strong>For a network the step looks exactly the same</strong> as for one weight, it is just done for all parameters at once.</li>
</ol>

<p>
  A blindfolded person on a slope does not know where the valley is, does not see the map and cannot solve equations. They can feel the ground under their feet and take a small step down. Gradient descent repeats this step many times, and this is how both a linear regression on two points and a network with a billion parameters are trained.
</p>

<p>
  How to make this step smarter without changing the loss or the gradient is covered in the next article: <a href="article.html?slug=optimizers-sgd-to-adam">“From SGD to Adam: how optimizers change one line of descent”</a>. There, momentum, Nesterov, AdaGrad, RMSprop and Adam cross the same valley from Part 5.
</p>

<p class="tiny">
  All numbers in the article are computed on the data <span class="math-inline" data-tex="x = (1, 2)"></span>, <span class="math-inline" data-tex="y = (2, 3)"></span> (regression) and on a 2-2-2 network with input <span class="math-inline" data-tex="(0.5, 0.8)"></span> and target <span class="math-inline" data-tex="(1, 0)"></span>, with the same weights as in the backprop article. The gradients were checked against numerical derivatives (finite differences, discrepancy on the order of <span class="math-inline" data-tex="10^{-11}"></span>). The data is for teaching and was chosen so that all intermediate values fit on the screen.
</p>

<script>
(function () {
  var NS = 'http://www.w3.org/2000/svg';
  var BLUE = '#3576C0', YELLOW = '#C29E08', GREEN = '#73B222', RED = '#C30B0A', GRAY = '#5E5850', MUTED = '#8A8378', LEVEL = '#C9BE7A';
  var X = [1, 2], Y = [2, 3], clipId = 0;

  function $(id) { return document.getElementById(id); }
  function el(n, a, p) {
    var e = document.createElementNS(NS, n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (p) p.appendChild(e);
    return e;
  }
  function txt(p, x, y, t, o) {
    o = o || {};
    var e = el('text', {x: x, y: y, 'font-size': o.s || 13, fill: o.c || GRAY, 'text-anchor': o.a || 'start', 'font-weight': o.w || 400}, p);
    if (o.halo) { e.setAttribute('paint-order', 'stroke'); e.setAttribute('stroke', '#FFFFFF'); e.setAttribute('stroke-width', 3); }
    e.textContent = t;
    return e;
  }
  function clear(n) { while (n.firstChild) n.removeChild(n.firstChild); }
  function num(v, d) {
    if (d === undefined) d = 2;
    var s = Math.abs(v).toFixed(d);
    return (v < 0 && +s !== 0 ? '−' : '') + s;
  }
  function tnum(v, d) { return num(v, d).replace('−', '-'); }
  function paren(v, d) { return v < 0 ? '(' + tnum(v, d) + ')' : tnum(v, d); }
  function tex(node, s, display) {
    if (window.katex) {
      try { window.katex.render(s, node, {throwOnError: false, strict: 'ignore', displayMode: !!display}); return; } catch (e) {}
    }
    node.textContent = s;
  }
  function texLabel(p, x, y, s, o) {
    o = o || {};
    var w = o.w || 60, h = 28;
    var fo = el('foreignObject', {x: o.a === 'end' ? x - w : x, y: y - 19, width: w, height: h}, p);
    var d = document.createElementNS('http://www.w3.org/1999/xhtml', 'div');
    d.setAttribute('class', 'svg-math svg-math-fit');
    d.setAttribute('style', 'font-size:' + (o.s || 13) + 'px;color:' + (o.c || MUTED) + ';' + (o.a === 'end' ? 'justify-content:flex-end;' : ''));
    tex(d, s);
    fo.appendChild(d);
  }
  function plot(P) {
    P.sx = function (v) { return P.l + (v - P.x0) / (P.x1 - P.x0) * (P.r - P.l); };
    P.sy = function (v) { return P.b - (v - P.y0) / (P.y1 - P.y0) * (P.b - P.t); };
    return P;
  }
  function layers(svg, P) {
    var id = 'gdclip' + (++clipId), defs = el('defs', {}, svg), c = el('clipPath', {id: id}, defs);
    el('rect', {x: P.l, y: P.t - 2, width: P.r - P.l + 2, height: P.b - P.t + 4}, c);
    P.base = el('g', {'clip-path': 'url(#' + id + ')'}, svg);
    P.dyn = el('g', {'clip-path': 'url(#' + id + ')'}, svg);
    P.top = el('g', {}, svg);
    P.clip = id;
    return P;
  }
  function axes(p, P, o) {
    var ya = !o.bottom && P.y0 <= 0 && P.y1 >= 0 ? P.sy(0) : P.b;
    var xa = P.x0 <= 0 && P.x1 >= 0 ? P.sx(0) : P.l;
    el('line', {x1: P.l, y1: ya, x2: P.r, y2: ya, stroke: GRAY, 'stroke-width': 1.3}, p);
    el('line', {x1: xa, y1: P.t, x2: xa, y2: P.b, stroke: GRAY, 'stroke-width': 1.3}, p);
    (o.xt || []).forEach(function (v) {
      el('line', {x1: P.sx(v), y1: ya, x2: P.sx(v), y2: ya + 4, stroke: GRAY}, p);
      txt(p, P.sx(v), Math.min(ya + 17, P.b + 17), o.xf ? o.xf(v) : v, {c: MUTED, a: 'middle', s: 12});
    });
    (o.yt || []).forEach(function (v) {
      el('line', {x1: xa - 4, y1: P.sy(v), x2: xa, y2: P.sy(v), stroke: GRAY}, p);
      if (o.ytex) texLabel(p, xa - 6, P.sy(v) + 4, o.ytex(v), {a: 'end', s: 12, w: 44});
      else txt(p, xa - 7, P.sy(v) + 4, o.yf ? o.yf(v) : v, {c: MUTED, a: 'end', s: 12});
    });
    if (o.xl) texLabel(p, P.r + 4, ya + 5, o.xl);
    if (o.yl) texLabel(p, xa + 6, P.t + 8, o.yl);
  }
  function curve(p, P, fn, attrs, a, b) {
    var pts = [], n = 160;
    a = a === undefined ? P.x0 : a; b = b === undefined ? P.x1 : b;
    for (var i = 0; i <= n; i++) { var v = a + (b - a) * i / n; pts.push(P.sx(v).toFixed(1) + ',' + Math.max(-2000, Math.min(4000, P.sy(fn(v)))).toFixed(1)); }
    var A = {points: pts.join(' '), fill: 'none'};
    for (var k in attrs) A[k] = attrs[k];
    return el('polyline', A, p);
  }
  function arrow(p, x1, y1, x2, y2, c, w) {
    var dx = x2 - x1, dy = y2 - y1, L = Math.sqrt(dx * dx + dy * dy);
    if (L < 1) return;
    var ux = dx / L, uy = dy / L, s = 8;
    el('line', {x1: x1, y1: y1, x2: x2 - ux * (s - 1), y2: y2 - uy * (s - 1), stroke: c, 'stroke-width': w || 2.4}, p);
    el('polygon', {points: x2 + ',' + y2 + ' ' + (x2 - ux * s - uy * s * .55) + ',' + (y2 - uy * s + ux * s * .55) + ' ' + (x2 - ux * s + uy * s * .55) + ',' + (y2 - uy * s - ux * s * .55), fill: c}, p);
  }
  function dot(p, x, y, r, c) { return el('circle', {cx: x, cy: y, r: r, fill: c, stroke: '#FFFFFF', 'stroke-width': 1.2}, p); }
  function setText(id, s) { var n = $(id); if (n) n.textContent = s; }
  function timer() {
    var h = null;
    return {
      start: function (fn, ms) { this.stop(); h = setInterval(fn, ms); },
      stop: function () { if (h) clearInterval(h); h = null; },
      on: function () { return h !== null; }
    };
  }

  var L1d = function (w) { return 2.5 * w * w - 8 * w + 6.5; };

  /* ---------- 1. Подбираем w вручную ---------- */
  function fit() {
    var svg = $('gdFitSvg');
    if (!svg) return;
    var A = plot({l: 50, r: 330, t: 30, b: 262, x0: 0, x1: 2.6, y0: -1.5, y1: 4.5});
    var B = plot({l: 410, r: 690, t: 30, b: 262, x0: -0.6, x1: 3.6, y0: 0, y1: 11.5});
    txt(svg, 50, 20, 'Data and line', {c: '#111111', w: 700, s: 14});
    txt(svg, 410, 20, 'Its error as a point on the parabola', {c: '#111111', w: 700, s: 14});
    axes(svg, A, {xt: [1, 2], yt: [1, 2, 3, 4], xl: 'x', yl: 'y'});
    axes(svg, B, {xt: [1, 2, 3], yt: [2, 4, 6, 8, 10], xl: 'w', yl: 'L'});
    layers(svg, A); layers(svg, B);
    curve(B.base, B, L1d, {stroke: YELLOW, 'stroke-width': 2.4});
    var s = $('gdFitW');
    function update() {
      var w = +s.value, g = A.dyn, h = B.dyn;
      clear(g); clear(h); clear(A.top); clear(B.top);
      el('line', {x1: A.sx(0), y1: A.sy(0), x2: A.sx(2.6), y2: A.sy(2.6 * w), stroke: BLUE, 'stroke-width': 2.4}, g);
      var yh = X.map(function (x) { return w * x; });
      X.forEach(function (x, i) {
        el('line', {x1: A.sx(x), y1: A.sy(Y[i]), x2: A.sx(x), y2: A.sy(yh[i]), stroke: RED, 'stroke-width': 2.4}, g);
        dot(g, A.sx(x), A.sy(Y[i]), 6, BLUE);
        var my = Math.max(A.t + 12, Math.min(A.b - 4, A.sy((Y[i] + yh[i]) / 2) + 4));
        txt(A.top, A.sx(x) + 8, my, num(Y[i] - yh[i]), {c: RED, halo: true});
      });
      var L = L1d(w), best = Math.abs(w - 1.6) < 0.026;
      el('line', {x1: B.sx(w), y1: B.sy(L), x2: B.sx(w), y2: B.sy(0), stroke: '#B9C9DA', 'stroke-width': 1.2, 'stroke-dasharray': '4 3'}, h);
      dot(h, B.sx(w), B.sy(L), best ? 7 : 6, best ? GREEN : YELLOW);
      var lx = w > 2.2 ? B.sx(w) - 10 : B.sx(w) + 10;
      txt(B.top, lx, Math.max(B.t + 14, B.sy(L) - 8), 'L = ' + num(L), {c: '#111111', a: w > 2.2 ? 'end' : 'start', halo: true});
      setText('gdFitWOut', num(w));
      setText('gdFitPred', '(' + num(yh[0]) + ', ' + num(yh[1]) + ')');
      setText('gdFitMiss', '(' + num(Y[0] - yh[0]) + ', ' + num(Y[1] - yh[1]) + ')');
      setText('gdFitLoss', num(L, best ? 2 : 2));
      var a = Math.pow(Y[0] - yh[0], 2), b = Math.pow(Y[1] - yh[1], 2);
      tex($('gdFitCalc'), 'L = \\tfrac{1}{2}\\bigl[(2 - ' + paren(w) + '\\cdot 1)^2 + (3 - ' + paren(w) + '\\cdot 2)^2\\bigr] = \\tfrac{1}{2}\\bigl[' + tnum(a) + ' + ' + tnum(b) + '\\bigr] = ' + tnum(L));
      setText('gdFitStatus', best ? 'This is the bottom of the parabola: the best line through the origin. Zero is unreachable here, because such a line does not pass through both points.' : (L1d(w + 0.05) < L ? 'The loss falls to the right: increase w.' : 'The loss grows to the right: decrease w.'));
    }
    s.addEventListener('input', update);
    $('gdFitBest').addEventListener('click', function () { s.value = 1.6; update(); });
    update();
  }

  /* ---------- Производная: секущая, касательная, наклон ---------- */
  function tangent() {
    var svg = $('gdTanSvg');
    if (!svg) return;
    var A = plot({l: 44, r: 420, t: 30, b: 296, x0: -0.7, x1: 4, y0: -2.5, y1: 15});
    var B = plot({l: 500, r: 690, t: 30, b: 296, x0: -0.7, x1: 4, y0: -13, y1: 13});
    txt(svg, 44, 20, 'Loss function', {c: '#111111', w: 700, s: 14});
    txt(svg, 500, 20, 'Slope at each point', {c: '#111111', w: 700, s: 14});
    axes(svg, A, {xt: [1, 2, 3], yt: [5, 10, 15], xl: 'w', yl: 'L'});
    axes(svg, B, {xt: [1, 2, 3], yt: [-10, -5, 5, 10], yf: function (v) { return num(v, 0); }, xl: 'w', yl: "L'"});
    layers(svg, A); layers(svg, B);
    curve(A.base, A, L1d, {stroke: YELLOW, 'stroke-width': 2.4});
    curve(B.base, B, function (w) { return 5 * w - 8; }, {stroke: RED, 'stroke-width': 2.2});
    var sw = $('gdTanW'), sd = $('gdTanD'), run = timer();
    function line(g, P, w, y, k, a, b, attrs) {
      var o = {x1: P.sx(a), y1: P.sy(y + (a - w) * k), x2: P.sx(b), y2: P.sy(y + (b - w) * k)};
      for (var n in attrs) o[n] = attrs[n];
      el('line', o, g);
    }
    function draw() {
      var w = +sw.value, d = +sd.value, L = L1d(w), w2 = w + d, L2v = L1d(w2), sec = (L2v - L) / d, der = 5 * w - 8;
      var g = A.dyn, h = B.dyn, top = A.top; clear(g); clear(h); clear(top); clear(B.top);
      line(g, A, w, L, sec, -0.7, 4, {stroke: MUTED, 'stroke-width': 2});
      line(g, A, w, L, der, w - 1.1, w + 1.1, {stroke: RED, 'stroke-width': 2.8});
      el('line', {x1: A.sx(w), y1: A.sy(L), x2: A.sx(w2), y2: A.sy(L), stroke: BLUE, 'stroke-width': 2, 'stroke-dasharray': '6 4'}, g);
      el('line', {x1: A.sx(w2), y1: A.sy(L), x2: A.sx(w2), y2: A.sy(L2v), stroke: BLUE, 'stroke-width': 2, 'stroke-dasharray': '6 4'}, g);
      dot(g, A.sx(w2), A.sy(L2v), 5, BLUE);
      dot(g, A.sx(w), A.sy(L), 6.5, '#244F81');
      var zero = Math.abs(der) < 1e-9;
      if (zero) dot(g, A.sx(w), A.sy(-1.4), 5, GREEN);
      else arrow(g, A.sx(w), A.sy(-1.4), A.sx(w) - (der > 0 ? 1 : -1) * Math.max(16, Math.min(70, Math.abs(der) * 9)), A.sy(-1.4), GREEN, 2.8);
      if (A.sx(w2) - A.sx(w) > 44) texLabel(top, (A.sx(w) + A.sx(w2)) / 2 - 15, Math.max(A.t + 12, A.sy(L) - 7), '\\Delta w', {c: '#244F81', s: 13});
      if (Math.abs(A.sy(L2v) - A.sy(L)) > 26 && L2v < 15) texLabel(top, A.sx(w2) + 5, Math.max(A.t + 12, (A.sy(L) + A.sy(L2v)) / 2 + 5), '\\Delta L', {c: '#244F81', s: 13});
      el('line', {x1: B.sx(w), y1: B.t, x2: B.sx(w), y2: B.b, stroke: '#B9C9DA', 'stroke-width': 1.2, 'stroke-dasharray': '4 3'}, h);
      dot(h, B.sx(w), B.sy(sec), 5, MUTED);
      dot(h, B.sx(w), B.sy(der), 6, RED);
      setText('gdTanWOut', num(w)); setText('gdTanDOut', num(d));
      setText('gdTanL', num(L)); setText('gdTanSec', num(sec, 3)); setText('gdTanDer', num(der, 3)); setText('gdTanGap', num(sec - der, 3));
      tex($('gdTanCalc'), '\\frac{L(' + tnum(w2) + ') - L(' + tnum(w) + ')}{' + tnum(d) + '} = \\frac{' + tnum(L2v, d < 0.1 ? 5 : 3) + ' - ' + paren(L, d < 0.1 ? 5 : 3) + '}{' + tnum(d) + '} = ' + tnum(sec, 3) + ", \\qquad L'(" + tnum(w) + ') = 5\\cdot ' + paren(w) + ' - 8 = ' + tnum(der));
      setText('gdTanStatus', zero ? 'The bottom of the parabola: the tangent is horizontal, the derivative is zero, there is nowhere to step.' : der < 0 ? 'The derivative is negative: the function decreases to the right, so step right.' : 'The derivative is positive: the function grows to the right, so step left.');
      document.querySelectorAll('#gdTan .gd-chip').forEach(function (b) { b.classList.toggle('is-on', Math.abs(+b.dataset.w - w) < 1e-9); });
    }
    function stop() { run.stop(); $('gdTanShrink').textContent = 'Shrink Δw to zero'; }
    sw.addEventListener('input', draw);
    sd.addEventListener('input', function () { stop(); draw(); });
    document.querySelectorAll('#gdTan .gd-chip').forEach(function (b) {
      b.addEventListener('click', function () { sw.value = b.dataset.w; draw(); });
    });
    $('gdTanShrink').addEventListener('click', function () {
      if (run.on()) { stop(); return; }
      if (+sd.value <= 0.01) sd.value = 1;
      this.textContent = 'Pause';
      run.start(function () {
        var c = +sd.value, v = Math.max(0.01, c - Math.max(0.01, c * 0.07));
        sd.value = v;
        draw();
        if (v <= 0.01) stop();
      }, 60);
    });
    $('gdTanReset').addEventListener('click', function () { stop(); sw.value = 0; sd.value = 1; draw(); });
    draw();
  }

  /* ---------- 2. Скорость обучения на параболе ---------- */
  function rate() {
    var svg = $('gdRateSvg');
    if (!svg) return;
    var A = plot({l: 40, r: 410, t: 30, b: 262, x0: -2.2, x1: 4.8, y0: 0, y1: 24});
    txt(svg, 40, 20, 'Descent along the parabola', {c: '#111111', w: 700, s: 14});
    txt(svg, 460, 20, 'Loss by iteration', {c: '#111111', w: 700, s: 14});
    axes(svg, A, {xt: [-2, -1, 1, 2, 3, 4], xf: function (v) { return num(v, 0); }, yt: [5, 10, 15, 20], xl: 'w', yl: 'L'});
    layers(svg, A);
    curve(A.base, A, L1d, {stroke: YELLOW, 'stroke-width': 2.4});
    el('line', {x1: A.sx(1.6), y1: A.sy(0), x2: A.sx(1.6), y2: A.sy(3), stroke: GREEN, 'stroke-width': 1.5, 'stroke-dasharray': '4 3'}, A.base);
    var right = el('g', {}, svg);
    var eta = $('gdRateEta'), st = $('gdRateStart'), run = timer(), S;
    function reset() {
      run.stop(); $('gdRateRun').textContent = 'Run'; $('gdRateStep').disabled = false; $('gdRateRun').disabled = false;
      S = {w: +st.value, h: [+st.value], calc: ''};
      draw();
    }
    function regime(e) {
      if (Math.abs(e - 0.2) < 1e-9) return 'one';
      if (e < 0.2) return 'mono';
      if (e < 0.4 - 1e-9) return 'zig';
      if (Math.abs(e - 0.4) < 1e-9) return 'edge';
      return 'boom';
    }
    function done() { return Math.abs(S.w - 1.6) < 5e-4 || Math.abs(S.w) > 1e4; }
    function step() {
      if (done()) { run.stop(); $('gdRateRun').textContent = 'Run'; return; }
      var e = +eta.value, g = 5 * S.w - 8, n = S.w - e * g;
      S.calc = 'w_{' + (S.h.length) + '} = ' + tnum(S.w) + ' - ' + tnum(e) + '\\cdot ' + paren(g) + ' = ' + tnum(n);
      S.w = n; S.h.push(n);
      if (S.h.length > 200) run.stop();
      draw();
      if (done()) { run.stop(); $('gdRateRun').textContent = 'Run'; if (Math.abs(S.w) > 1e4) { $('gdRateStep').disabled = true; $('gdRateRun').disabled = true; } }
    }
    function draw() {
      var e = +eta.value, r = regime(e), c = {mono: GREEN, one: GREEN, zig: YELLOW, edge: RED, boom: RED}[r];
      var g = A.dyn; clear(g); clear(right);
      for (var i = 0; i + 1 < S.h.length && i < 40; i++) {
        var a = S.h[i], b = S.h[i + 1];
        if (Math.abs(a) > 200 || Math.abs(b) > 200) break;
        arrow(g, A.sx(a), A.sy(L1d(a)), A.sx(b), A.sy(L1d(b)), c, 2);
      }
      S.h.slice(0, 41).forEach(function (w, i) { if (Math.abs(w) < 200) dot(g, A.sx(w), A.sy(L1d(w)), i === 0 ? 6 : 4, i === 0 ? BLUE : c); });
      var L0 = L1d(S.h[0]), top = Math.max(1, L0 * 1.15);
      var B = plot({l: 500, r: 690, t: 30, b: 262, x0: 0, x1: 30, y0: 0, y1: top});
      var tick = top > 20 ? 10 : top > 10 ? 5 : top > 4 ? 2 : top > 2 ? 1 : 0.5, yt = [];
      for (var v0 = tick; v0 < top; v0 += tick) yt.push(v0);
      axes(right, B, {xt: [10, 20, 30], yt: yt, xl: 't', yl: 'L'});
      var id = 'gdRateClip', defs = el('defs', {}, right), cp = el('clipPath', {id: id}, defs);
      el('rect', {x: B.l, y: B.t - 2, width: B.r - B.l + 2, height: B.b - B.t + 4}, cp);
      var q = el('g', {'clip-path': 'url(#' + id + ')'}, right), pts = [];
      S.h.slice(0, 31).forEach(function (w, t) {
        var v = Math.min(L1d(w), top * 6);
        pts.push(B.sx(t).toFixed(1) + ',' + B.sy(v).toFixed(1));
        dot(q, B.sx(t), B.sy(v), 3, c);
      });
      el('polyline', {points: pts.join(' '), fill: 'none', stroke: c, 'stroke-width': 1.8}, q);
      var w = S.w;
      setText('gdRateEtaOut', num(e)); setText('gdRateStartOut', num(+st.value, 1));
      setText('gdRateT', S.h.length - 1);
      setText('gdRateW', Math.abs(w) > 1e4 ? 'off the graph' : num(w, 3));
      setText('gdRateD', Math.abs(w) > 1e4 ? 'huge' : num(5 * w - 8, 3));
      setText('gdRateL', Math.abs(w) > 1e4 ? 'huge' : num(L1d(w), 3));
      setText('gdRateK', num(1 - 5 * e, 2));
      tex($('gdRateCalc'), S.calc || 'w_0 = ' + tnum(w));
      setText('gdRateStatus', {
        mono: 'Each step multiplies the miss by ' + num(1 - 5 * e) + ': the sign stays the same, and descent approaches the bottom from one side.',
        one: 'The factor 1 − 5η is zero: the very first step lands exactly at the minimum. On real data you cannot know such an η in advance.',
        zig: 'The factor ' + num(1 - 5 * e) + ' is negative with absolute value below one: descent jumps over the bottom, but the swinging dies down.',
        edge: 'The factor is −1: descent jumps between two points and never gets closer to the bottom.',
        boom: 'The factor ' + num(1 - 5 * e) + ' is above one in absolute value: each miss is larger than the previous one, and the loss grows.'
      }[r]);
      document.querySelectorAll('#gdRate .gd-chip').forEach(function (b) { b.classList.toggle('is-on', Math.abs(+b.dataset.eta - e) < 1e-9); });
    }
    eta.addEventListener('input', reset);
    st.addEventListener('input', reset);
    $('gdRateStep').addEventListener('click', function () { run.stop(); $('gdRateRun').textContent = 'Run'; step(); });
    $('gdRateReset').addEventListener('click', reset);
    $('gdRateRun').addEventListener('click', function () {
      if (run.on()) { run.stop(); this.textContent = 'Run'; return; }
      this.textContent = 'Pause'; run.start(step, 450);
    });
    document.querySelectorAll('#gdRate .gd-chip').forEach(function (b) {
      b.addEventListener('click', function () { eta.value = b.dataset.eta; reset(); });
    });
    reset();
  }

  /* ---------- Карта высот: общая для частей 5 и 6 ---------- */
  var HL1 = 0.5 * (7 + Math.sqrt(45)), HL2 = 0.5 * (7 - Math.sqrt(45));
  function L2(a, b) { return 0.5 * (Math.pow(2 - a - b, 2) + Math.pow(3 - a - 2 * b, 2)); }
  function G2(a, b) { var r1 = 2 - a - b, r2 = 3 - a - 2 * b; return [-(r1 + r2), -(r1 + 2 * r2)]; }
  function drawMap(svg, P) {
    axes(svg, P, {xt: [1, 2], yt: [1, 2], xl: 'w_0', yl: 'w_1'});
    layers(svg, P);
    var n = Math.sqrt(9 + Math.pow(HL1 - 2, 2)), v1 = [3 / n, (HL1 - 2) / n], v2 = [-v1[1], v1[0]];
    [0.05, 0.25, 0.75, 1.5, 3, 6.5, 12, 20, 32].forEach(function (c) {
      var pts = [], r1 = Math.sqrt(2 * c / HL1), r2 = Math.sqrt(2 * c / HL2);
      for (var i = 0; i <= 120; i++) {
        var t = i / 120 * 2 * Math.PI, a = 1 + r1 * Math.cos(t) * v1[0] + r2 * Math.sin(t) * v2[0], b = 1 + r1 * Math.cos(t) * v1[1] + r2 * Math.sin(t) * v2[1];
        pts.push(P.sx(a).toFixed(1) + ',' + P.sy(b).toFixed(1));
      }
      el('polyline', {points: pts.join(' '), fill: 'none', stroke: c === 6.5 ? YELLOW : LEVEL, 'stroke-width': c === 6.5 ? 2 : 1.4}, P.base);
    });
    dot(P.base, P.sx(1), P.sy(1), 6, GREEN);
    el('rect', {x: P.l, y: P.t, width: P.r - P.l, height: P.b - P.t, fill: 'transparent', style: 'cursor:crosshair'}, svg).dataset.map = '1';
  }
  function mapClick(svg, P, fn) {
    svg.addEventListener('click', function (e) {
      var p = svg.createSVGPoint(); p.x = e.clientX; p.y = e.clientY;
      var q = p.matrixTransform(svg.getScreenCTM().inverse());
      if (q.x < P.l || q.x > P.r || q.y < P.t || q.y > P.b) return;
      var a = P.x0 + (q.x - P.l) / (P.r - P.l) * (P.x1 - P.x0), b = P.y0 + (P.b - q.y) / (P.b - P.t) * (P.y1 - P.y0);
      fn(Math.round(a * 20) / 20, Math.round(b * 20) / 20);
    });
  }
  function pathOn(g, P, pts, c, w, maxDots) {
    var s = [], lim = 40;
    for (var i = 0; i < pts.length; i++) {
      if (Math.abs(pts[i][0]) > lim || Math.abs(pts[i][1]) > lim) break;
      s.push(P.sx(pts[i][0]).toFixed(1) + ',' + P.sy(pts[i][1]).toFixed(1));
    }
    el('polyline', {points: s.join(' '), fill: 'none', stroke: c, 'stroke-width': w}, g);
    for (var j = 1; j < s.length && j <= maxDots; j++) dot(g, P.sx(pts[j][0]), P.sy(pts[j][1]), 3.4, c);
  }

  /* ---------- 3. Карта высот и прямая ---------- */
  function map() {
    var svg = $('gdMapSvg');
    if (!svg) return;
    var P = plot({l: 44, r: 314, t: 30, b: 300, x0: -1, x1: 3, y0: -1, y1: 3});
    var D = plot({l: 420, r: 690, t: 30, b: 300, x0: 0, x1: 2.6, y0: -1, y1: 5});
    txt(svg, 44, 20, 'Loss map', {c: '#111111', w: 700, s: 14});
    txt(svg, 420, 20, 'The same point as a line on the data', {c: '#111111', w: 700, s: 14});
    drawMap(svg, P);
    axes(svg, D, {xt: [1, 2], yt: [1, 2, 3, 4], xl: 'x', yl: 'y'});
    layers(svg, D);
    var eta = $('gdMapEta'), run = timer(), S, start = [0, 0];
    function reset() {
      run.stop(); $('gdMapRun').textContent = 'Run'; $('gdMapStep').disabled = false; $('gdMapRun').disabled = false;
      S = {p: start.slice(), h: [start.slice()], reached: start[0] === 1 && start[1] === 1 ? 0 : null};
      draw();
    }
    function finished() { return S.reached !== null || Math.abs(S.p[0]) > 1e4 || S.h.length > 5000; }
    function step() {
      if (finished()) { stopRun(); return; }
      var e = +eta.value, g = G2(S.p[0], S.p[1]);
      S.p = [S.p[0] - e * g[0], S.p[1] - e * g[1]];
      S.h.push(S.p.slice());
      if (Math.hypot(S.p[0] - 1, S.p[1] - 1) < 0.01) S.reached = S.h.length - 1;
    }
    function stopRun() {
      run.stop(); $('gdMapRun').textContent = 'Run';
      if (finished()) { $('gdMapStep').disabled = true; $('gdMapRun').disabled = true; }
    }
    function draw() {
      var g = P.dyn, d = D.dyn; clear(g); clear(d);
      var div = Math.abs(S.p[0]) > 1e4 || Math.abs(S.p[1]) > 1e4;
      pathOn(g, P, S.h, div ? RED : GREEN, 2.2, 12);
      dot(g, P.sx(S.h[0][0]), P.sy(S.h[0][1]), 6, BLUE);
      if (!div) dot(g, P.sx(S.p[0]), P.sy(S.p[1]), 5, GREEN);
      var a = div ? start[0] : S.p[0], b = div ? start[1] : S.p[1];
      el('line', {x1: D.sx(0), y1: D.sy(a), x2: D.sx(2.6), y2: D.sy(a + 2.6 * b), stroke: BLUE, 'stroke-width': 2.4}, d);
      X.forEach(function (x, i) {
        el('line', {x1: D.sx(x), y1: D.sy(Y[i]), x2: D.sx(x), y2: D.sy(a + b * x), stroke: RED, 'stroke-width': 2.2}, d);
        dot(d, D.sx(x), D.sy(Y[i]), 6, BLUE);
      });
      setText('gdMapEtaOut', num(+eta.value));
      setText('gdMapT', S.h.length - 1);
      setText('gdMapP', div ? 'off the map' : '(' + num(S.p[0], 3) + ', ' + num(S.p[1], 3) + ')');
      setText('gdMapL', div ? 'huge' : num(L2(S.p[0], S.p[1]), 4));
      var G = G2(S.p[0], S.p[1]);
      setText('gdMapG', div ? 'huge' : num(Math.hypot(G[0], G[1]), 4));
      var msg;
      if (div) msg = 'At this rate descent diverges: the threshold for this map is about 0.29.';
      else if (S.reached !== null) msg = 'Descent reached the neighborhood of the minimum (1, 1) with radius 0.01 in ' + S.reached + ' iterations.';
      else if (S.h.length > 5000) msg = 'Descent did not reach the neighborhood of the minimum in 5000 iterations.';
      else if (+eta.value > 0.2918) msg = 'The rate is above the threshold 0.29: watch what happens after a few steps.';
      else msg = 'At first descent drops quickly across the valley, then it moves slowly along its floor. Click the map to choose another start.';
      setText('gdMapStatus', msg);
    }
    eta.addEventListener('input', reset);
    mapClick(svg, P, function (a, b) { start = [a, b]; reset(); });
    $('gdMapStep').addEventListener('click', function () { run.stop(); $('gdMapRun').textContent = 'Run'; step(); draw(); if (finished()) stopRun(); });
    $('gdMapReset').addEventListener('click', function () { start = [0, 0]; reset(); });
    $('gdMapRun').addEventListener('click', function () {
      if (run.on()) { run.stop(); this.textContent = 'Run'; return; }
      this.textContent = 'Pause';
      run.start(function () {
        var k = S.h.length < 12 ? 1 : 4;
        for (var i = 0; i < k; i++) step();
        draw();
        if (finished()) stopRun();
      }, 70);
    });
    reset();
  }

  /* ---------- 4. Цикл обучения рядом с кодом ---------- */
  function loop() {
    var svg = $('gdLoopSvg');
    if (!svg) return;
    var A = plot({l: 44, r: 324, t: 30, b: 250, x0: 0, x1: 2.6, y0: -0.6, y1: 4.2});
    var B = plot({l: 410, r: 690, t: 30, b: 250, x0: -0.3, x1: 2.6, y0: 0, y1: 8});
    txt(svg, 44, 20, 'Data and model', {c: '#111111', w: 700, s: 14});
    txt(svg, 410, 20, 'Loss parabola', {c: '#111111', w: 700, s: 14});
    axes(svg, A, {xt: [1, 2], yt: [1, 2, 3, 4], xl: 'x', yl: 'y'});
    axes(svg, B, {xt: [1, 2], yt: [2, 4, 6, 8], xl: 'w', yl: 'L'});
    layers(svg, A); layers(svg, B);
    curve(B.base, B, L1d, {stroke: YELLOW, 'stroke-width': 2.4});
    var ETA = 0.1, S;
    var LINES = document.querySelectorAll('#gdLoop .gd-code [data-line]');
    var NOTES = document.querySelectorAll('#gdLoop .gd-note');
    function reset() { S = {w: 0, old: null, phase: -1, it: 0, rows: []}; $('gdLoopRows').innerHTML = ''; draw(); }
    function vals(w) {
      var yh = X.map(function (x) { return w * x; });
      return {yh: yh, L: L1d(w), g: 5 * w - 8};
    }
    function next() {
      S.phase++;
      if (S.phase === 4) { S.phase = 0; S.it++; }
      if (S.phase === 3) {
        var v = vals(S.w), n = S.w - ETA * v.g;
        S.rows.push([S.it, S.w, v.L, v.g, n]);
        var tr = document.createElement('tr');
        [S.it, num(S.w, 3), num(v.L, 3), num(v.g, 3), num(n, 3)].forEach(function (c) { var td = document.createElement('td'); td.textContent = c; tr.appendChild(td); });
        $('gdLoopRows').appendChild(tr);
        var wrap = $('gdLoopRows').closest('.gd-table-wrap'); wrap.scrollTop = wrap.scrollHeight;
        S.old = S.w; S.w = n;
      }
      draw();
    }
    function draw() {
      var g = A.dyn, h = B.dyn, ph = S.phase; clear(g); clear(h); clear(A.top); clear(B.top);
      var w = ph === 3 ? S.old : S.w, v = vals(w);
      el('line', {x1: A.sx(0), y1: A.sy(0), x2: A.sx(2.6), y2: A.sy(2.6 * w), stroke: BLUE, 'stroke-width': ph === 3 ? 1.4 : 2.4, opacity: ph === 3 ? 0.4 : 1}, g);
      if (ph === 3) el('line', {x1: A.sx(0), y1: A.sy(0), x2: A.sx(2.6), y2: A.sy(2.6 * S.w), stroke: GREEN, 'stroke-width': 2.6}, g);
      X.forEach(function (x, i) {
        if (ph >= 1) el('line', {x1: A.sx(x), y1: A.sy(Y[i]), x2: A.sx(x), y2: A.sy(v.yh[i]), stroke: RED, 'stroke-width': 2.4, opacity: ph === 3 ? 0.35 : 1}, g);
        dot(g, A.sx(x), A.sy(Y[i]), 6, BLUE);
        if (ph >= 0) el('circle', {cx: A.sx(x), cy: A.sy(v.yh[i]), r: 5, fill: '#FFFFFF', stroke: BLUE, 'stroke-width': 2}, g);
      });
      var px = B.sx(w), py = B.sy(v.L);
      if (ph >= 2) {
        var d = 0.6;
        el('line', {x1: B.sx(w - d), y1: B.sy(v.L - d * v.g), x2: B.sx(w + d), y2: B.sy(v.L + d * v.g), stroke: RED, 'stroke-width': 2.4, opacity: ph === 3 ? 0.4 : 1}, h);
        txt(B.top, Math.min(px + 12, 600), Math.max(B.t + 14, py - 28), 'slope ' + num(v.g), {c: RED, halo: true});
      }
      if (ph === 3) { arrow(h, px, py, B.sx(S.w), B.sy(L1d(S.w)), GREEN, 2.6); dot(h, B.sx(S.w), B.sy(L1d(S.w)), 6, GREEN); }
      if (ph >= 1 || ph === -1) dot(h, px, py, 6, ph === 3 ? MUTED : YELLOW);
      if (ph >= 1) txt(B.top, px + 12, py - 6, 'L = ' + num(v.L, 3), {c: '#111111', halo: true});
      LINES.forEach(function (n) { n.classList.toggle('is-on', +n.dataset.line === ph); });
      NOTES.forEach(function (n) { n.hidden = +n.dataset.phase !== ph; });
      setText('gdLoopW', num(S.w, 3)); setText('gdLoopIt', S.it);
      var tx = '';
      if (ph === 0) tx = '\\hat y = (' + tnum(w) + '\\cdot 1,\\ ' + tnum(w) + '\\cdot 2) = (' + tnum(v.yh[0]) + ',\\ ' + tnum(v.yh[1]) + ')';
      if (ph === 1) tx = 'L = \\tfrac{1}{2}\\bigl[(2 - ' + paren(v.yh[0]) + ')^2 + (3 - ' + paren(v.yh[1]) + ')^2\\bigr] = ' + tnum(v.L, 3);
      if (ph === 2) tx = "L'(w) = \\tfrac{1}{2}\\bigl[-2\\cdot 1\\cdot " + paren(Y[0] - v.yh[0]) + ' - 2\\cdot 2\\cdot ' + paren(Y[1] - v.yh[1]) + '\\bigr] = ' + tnum(v.g, 3);
      if (ph === 3) tx = 'w = ' + tnum(w, 3) + ' - 0.1\\cdot ' + paren(v.g, 3) + ' = ' + tnum(S.w, 3);
      if (ph >= 0) tex($('gdLoopNum' + ph), tx, true);
    }
    $('gdLoopNext').addEventListener('click', next);
    $('gdLoopReset').addEventListener('click', reset);
    reset();
  }

  /* ---------- 5. Каждый объект тянет к своему минимуму ---------- */
  function two() {
    var svg = $('gdTwoSvg');
    if (!svg) return;
    var P = plot({l: 44, r: 690, t: 36, b: 262, x0: -0.15, x1: 3.05, y0: 0, y1: 10});
    var ETA = 0.1, S, run = timer(), mode = 'both';
    var f1 = function (w) { return Math.pow(2 - w, 2); }, f2 = function (w) { return Math.pow(3 - 2 * w, 2); };
    var g1 = function (w) { return -2 * (2 - w); }, g2 = function (w) { return -4 * (3 - 2 * w); };
    txt(svg, 44, 20, 'Loss of each object and their average', {c: '#111111', w: 700, s: 14});
    el('line', {x1: 372, y1: 16, x2: 396, y2: 16, stroke: BLUE, 'stroke-width': 2}, svg); txt(svg, 402, 20, 'object 1', {s: 12});
    el('line', {x1: 466, y1: 16, x2: 490, y2: 16, stroke: '#244F81', 'stroke-width': 2, 'stroke-dasharray': '6 4'}, svg); txt(svg, 496, 20, 'object 2', {s: 12});
    el('line', {x1: 560, y1: 16, x2: 584, y2: 16, stroke: YELLOW, 'stroke-width': 3.2}, svg); txt(svg, 590, 20, 'average', {s: 12});
    axes(svg, P, {xt: [1, 2, 3], yt: [2, 4, 6, 8, 10], xl: 'w', yl: 'L'});
    layers(svg, P);
    var c1 = curve(P.base, P, f1, {stroke: BLUE, 'stroke-width': 2});
    var c2 = curve(P.base, P, f2, {stroke: '#244F81', 'stroke-width': 2, 'stroke-dasharray': '6 4'});
    var c3 = curve(P.base, P, L1d, {stroke: YELLOW, 'stroke-width': 3.2});
    [[2, BLUE, 'minimum of object 1'], [1.5, '#244F81', 'object 2'], [1.6, YELLOW, 'average']].forEach(function (m, i) {
      el('line', {x1: P.sx(m[0]), y1: P.sy(0), x2: P.sx(m[0]), y2: P.sy(0) - 9, stroke: m[1], 'stroke-width': 2.4}, P.base);
    });
    var s = $('gdTwoW');
    function reset(w) { run.stop(); $('gdTwoRun').textContent = 'Run'; S = {w: w === undefined ? 0 : w, turn: 0, h: [], calc: ''}; s.value = S.w; draw(); }
    function current() { return mode === 'both' ? 'both' : mode === 'one' ? 0 : mode === 'two' ? 1 : S.turn % 2; }
    function step() {
      var c = current(), w = S.w, g = c === 'both' ? (g1(w) + g2(w)) / 2 : c === 0 ? g1(w) : g2(w), n = w - ETA * g;
      S.calc = 'w = ' + tnum(w, 3) + ' - 0.1\\cdot ' + paren(g, 3) + ' = ' + tnum(n, 3);
      S.h.push(w); if (S.h.length > 14) S.h.shift();
      S.w = n; S.turn++; s.value = n;
      draw();
    }
    function draw() {
      var g = P.dyn, w = S.w, c = current(); clear(g); clear(P.top);
      c1.setAttribute('opacity', c === 'both' || c === 0 ? 1 : 0.3);
      c2.setAttribute('opacity', c === 'both' || c === 1 ? 1 : 0.3);
      c3.setAttribute('opacity', c === 'both' ? 1 : 0.35);
      S.h.forEach(function (v, i) { el('circle', {cx: P.sx(v), cy: P.sy(L1d(v)), r: 3, fill: MUTED, opacity: 0.25 + 0.05 * i}, g); });
      el('line', {x1: P.sx(w), y1: P.t, x2: P.sx(w), y2: P.b, stroke: '#B9C9DA', 'stroke-width': 1.2, 'stroke-dasharray': '4 3'}, g);
      dot(g, P.sx(w), P.sy(f1(w)), 5, BLUE); dot(g, P.sx(w), P.sy(f2(w)), 5, '#244F81'); dot(g, P.sx(w), P.sy(L1d(w)), 6, YELLOW);
      var A = g1(w), B = g2(w), M = (A + B) / 2, sc = 24, cl = function (v) { return Math.max(-110, Math.min(110, -v * sc)); };
      if (c === 'both' || c === 0) arrow(P.top, P.sx(w), 50, P.sx(w) + cl(A), 50, BLUE, 2.6);
      if (c === 'both' || c === 1) arrow(P.top, P.sx(w), 64, P.sx(w) + cl(B), 64, '#244F81', 2.6);
      if (c === 'both') arrow(P.top, P.sx(w), 78, P.sx(w) + cl(M), 78, YELLOW, 3);
      setText('gdTwoWOut', num(w, 3));
      setText('gdTwoG1', num(A)); setText('gdTwoG2', num(B)); setText('gdTwoGM', num(M));
      setText('gdTwoNow', c === 'both' ? 'both objects' : c === 0 ? 'object 1' : 'object 2');
      tex($('gdTwoCalc'), S.calc || '\\tfrac{1}{2}\\bigl[' + tnum(A) + ' + ' + paren(B) + '\\bigr] = ' + tnum(M));
      var msg = '';
      if (mode === 'both') msg = 'Full gradient: the steps lead to 1.6 and die down on their own.';
      if (mode === 'one') msg = 'The first object alone leads to w = 2.';
      if (mode === 'two') msg = 'The second object alone leads to w = 1.5.';
      if (mode === 'sgd') msg = S.turn > 30 ? 'Descent is already swinging between 1.524 and 1.619: with a constant η the noise does not die down.' : 'The objects take turns pulling w toward their own minimum. Press “Step” or “Run”.';
      setText('gdTwoStatus', msg);
      document.querySelectorAll('#gdTwo .gd-chip').forEach(function (b) { b.classList.toggle('is-on', b.dataset.mode === mode); });
    }
    s.addEventListener('input', function () { run.stop(); $('gdTwoRun').textContent = 'Run'; S.w = +s.value; S.turn = 0; S.h = []; S.calc = ''; draw(); });
    $('gdTwoStep').addEventListener('click', function () { run.stop(); $('gdTwoRun').textContent = 'Run'; step(); });
    $('gdTwoReset').addEventListener('click', function () { reset(0); });
    $('gdTwoRun').addEventListener('click', function () {
      if (run.on()) { run.stop(); this.textContent = 'Run'; return; }
      this.textContent = 'Pause'; run.start(function () { step(); if (S.turn > 60) { run.stop(); $('gdTwoRun').textContent = 'Run'; } }, 350);
    });
    document.querySelectorAll('#gdTwo .gd-chip').forEach(function (b) {
      b.addEventListener('click', function () { mode = b.dataset.mode; reset(0); });
    });
    reset(0);
  }

  /* ---------- 6. Инерция на той же карте ---------- */
  function momentum() {
    var svg = $('gdMomSvg');
    if (!svg) return;
    var P = plot({l: 44, r: 314, t: 30, b: 300, x0: -1, x1: 3, y0: -1, y1: 3});
    txt(svg, 44, 20, 'Two paths on one map', {c: '#111111', w: 700, s: 14});
    txt(svg, 420, 20, 'Loss, logarithmic scale', {c: '#111111', w: 700, s: 14});
    drawMap(svg, P);
    var right = el('g', {}, svg), start = [0, 0], al = $('gdMomA'), et = $('gdMomEta'), run = timer(), T = null, K = null;
    function traj(alpha, eta) {
      var a = start[0], b = start[1], va = 0, vb = 0, pts = [[a, b]], reach = null;
      for (var t = 1; t <= 3000; t++) {
        var g = G2(a, b);
        va = alpha * va + eta * g[0]; vb = alpha * vb + eta * g[1]; a -= va; b -= vb;
        pts.push([a, b]);
        if (Math.hypot(a - 1, b - 1) < 0.01) { reach = t; break; }
        if (Math.abs(a) > 1e5) break;
      }
      return {pts: pts, reach: reach};
    }
    function compute() {
      run.stop(); K = null; $('gdMomRun').textContent = 'Show the motion';
      T = {plain: traj(0, +et.value), mom: traj(+al.value, +et.value)};
      draw();
    }
    function draw() {
      var g = P.dyn; clear(g); clear(right);
      var n = K === null ? Infinity : K;
      var a = T.plain.pts.slice(0, n), b = T.mom.pts.slice(0, n);
      pathOn(g, P, a, MUTED, 2, 0); pathOn(g, P, b, BLUE, 2.4, 0);
      dot(g, P.sx(start[0]), P.sy(start[1]), 6, BLUE);
      var last = function (x) { return x[x.length - 1]; };
      dot(g, P.sx(last(a)[0]), P.sy(last(a)[1]), 4.5, MUTED); dot(g, P.sx(last(b)[0]), P.sy(last(b)[1]), 4.5, BLUE);
      var mx = Math.max(T.plain.pts.length, T.mom.pts.length, 20), C = plot({l: 460, r: 690, t: 30, b: 300, x0: 0, x1: mx, y0: -5, y1: 2});
      var tk = mx > 400 ? [200, 400, 600, 800] : mx > 120 ? [50, 100, 150, 200, 250].filter(function (v) { return v < mx; }) : [20, 40, 60, 80, 100].filter(function (v) { return v < mx; });
      axes(right, C, {bottom: true, xt: tk, yt: [-4, -2, 0, 2], ytex: function (v) { return '10^{' + v + '}'; }, xl: 't', yl: 'L'});
      var id = 'gdMomClip', defs = el('defs', {}, right), cp = el('clipPath', {id: id}, defs);
      el('rect', {x: C.l, y: C.t, width: C.r - C.l, height: C.b - C.t}, cp);
      var q = el('g', {'clip-path': 'url(#' + id + ')'}, right);
      [[a, MUTED, 2], [b, BLUE, 2.4]].forEach(function (o) {
        var s = o[0].map(function (p, i) { return C.sx(i).toFixed(1) + ',' + C.sy(Math.log10(Math.max(L2(p[0], p[1]), 1e-6))).toFixed(1); });
        el('polyline', {points: s.join(' '), fill: 'none', stroke: o[1], 'stroke-width': o[2]}, q);
      });
      setText('gdMomAOut', num(+al.value)); setText('gdMomEtaOut', num(+et.value));
      var r0 = T.plain.reach, r1 = T.mom.reach;
      setText('gdMomN0', r0 === null ? 'not reached' : r0); setText('gdMomN1', r1 === null ? 'not reached' : r1);
      setText('gdMomRatio', r0 && r1 ? 'about ' + (r0 / r1).toFixed(1).replace(/\.0$/, '') + ' times' : '—');
      setText('gdMomStatus', +al.value === 0 ? 'With zero momentum the two paths coincide.' : r1 && r0 && r1 > r0 ? 'The momentum here is too large: the path swings around the minimum for a long time and loses to plain descent.' : 'The gray line crawls along the valley floor, the blue one speeds up along it: steps in the same direction add up.');
    }
    al.addEventListener('input', compute); et.addEventListener('input', compute);
    mapClick(svg, P, function (a, b) { start = [a, b]; compute(); });
    $('gdMomReset').addEventListener('click', function () { start = [0, 0]; al.value = 0.9; et.value = 0.1; compute(); });
    $('gdMomRun').addEventListener('click', function () {
      if (run.on()) { run.stop(); K = null; this.textContent = 'Show the motion'; draw(); return; }
      this.textContent = 'Show everything'; K = 1;
      var me = this;
      run.start(function () {
        K += 2; draw();
        if (K > Math.max(T.plain.pts.length, T.mom.pts.length)) { run.stop(); K = null; me.textContent = 'Show the motion'; draw(); }
      }, 50);
    });
    compute();
  }

  /* ---------- 7. Сеть 2-2-2 ---------- */
  function net() {
    var svg = $('gdNetSvg');
    if (!svg) return;
    var x = [0.5, 0.8], y = [1, 0];
    var sig = function (z) { return 1 / (1 + Math.exp(-z)); };
    var INIT = {W1: [[0.15, -0.2], [0.4, 0.3]], b1: [0.1, -0.1], W2: [[0.5, -0.3], [0.2, 0.6]], b2: [0.05, 0.15]};
    function copy(p) { return JSON.parse(JSON.stringify(p)); }
    function forward(p) {
      var h = [0, 1].map(function (i) { return sig(p.W1[i][0] * x[0] + p.W1[i][1] * x[1] + p.b1[i]); });
      var o = [0, 1].map(function (i) { return sig(p.W2[i][0] * h[0] + p.W2[i][1] * h[1] + p.b2[i]); });
      return {h: h, o: o, E: 0.5 * (Math.pow(o[0] - y[0], 2) + Math.pow(o[1] - y[1], 2))};
    }
    function gradient(p) {
      var f = forward(p), d2 = [0, 1].map(function (i) { return (f.o[i] - y[i]) * f.o[i] * (1 - f.o[i]); });
      var d1 = [0, 1].map(function (j) { return (p.W2[0][j] * d2[0] + p.W2[1][j] * d2[1]) * f.h[j] * (1 - f.h[j]); });
      return {
        W1: d1.map(function (d) { return [d * x[0], d * x[1]]; }), b1: d1,
        W2: d2.map(function (d) { return [d * f.h[0], d * f.h[1]]; }), b2: d2
      };
    }
    function get(o, s) { return s.j === undefined ? o[s.k][s.i] : o[s.k][s.i][s.j]; }
    function put(o, s, v) { if (s.j === undefined) o[s.k][s.i] = v; else o[s.k][s.i][s.j] = v; }
    function nameOf(s) {
      if (s.k === 'W1') return 'w^{(1)}_{' + (s.i + 1) + (s.j + 1) + '}';
      if (s.k === 'W2') return 'w^{(2)}_{' + (s.i + 1) + (s.j + 1) + '}';
      return 'b^{(' + s.k.charAt(1) + ')}_' + (s.i + 1);
    }
    var YP = [84, 214], XN = [44, 172, 300];
    var P = plot({l: 400, r: 690, t: 30, b: 280, x0: -10, x1: 10, y0: 0, y1: 1.05});
    var H = plot({l: 400, r: 690, t: 320, b: 400, x0: 0, x1: 50, y0: 0, y1: 0.4});
    txt(svg, 20, 20, 'Network: click a weight or a bias', {c: '#111111', w: 700, s: 14});
    var graph = el('g', {}, svg);
    axes(svg, P, {xt: [-10, -5, 5, 10], xf: function (v) { return num(v, 0); }, yt: [0.25, 0.5, 0.75, 1], xl: '', yl: 'E'});
    layers(svg, P);
    var titleBox = el('foreignObject', {x: 400, y: 2, width: 310, height: 26}, svg);
    var titleDiv = document.createElementNS('http://www.w3.org/1999/xhtml', 'div');
    titleDiv.setAttribute('class', 'svg-math svg-math-fit');
    titleDiv.setAttribute('style', 'font-size:14px;color:#111111;font-weight:700');
    titleBox.appendChild(titleDiv);
    txt(svg, 20, 330, 'Loss by descent step', {c: '#111111', w: 700, s: 14});
    var hist = el('g', {}, svg);
    var S, sel = {k: 'W2', i: 0, j: 0}, slider = $('gdNetVal'), eta = $('gdNetEta');
    function reset() { S = {p: copy(INIT), t: 0, h: [forward(INIT).E]}; draw(); }
    function stepOnce() {
      var e = +eta.value, g = gradient(S.p), p = S.p;
      ['W1', 'W2'].forEach(function (k) { [0, 1].forEach(function (i) { [0, 1].forEach(function (j) { p[k][i][j] -= e * g[k][i][j]; }); }); });
      ['b1', 'b2'].forEach(function (k) { [0, 1].forEach(function (i) { p[k][i] -= e * g[k][i]; }); });
      S.t++; S.h.push(forward(p).E);
    }
    function sameSel(s) { return s.k === sel.k && s.i === sel.i && s.j === sel.j; }
    function edge(s, x1, y1, x2, y2, tp) {
      var v = get(S.p, s), on = sameSel(s);
      el('line', {x1: x1, y1: y1, x2: x2, y2: y2, stroke: on ? RED : YELLOW, 'stroke-width': on ? 3.4 : Math.min(3, 0.8 + Math.abs(v) * 1.1), opacity: on ? 1 : 0.8}, graph);
      var hit = el('line', {x1: x1, y1: y1, x2: x2, y2: y2, stroke: 'transparent', 'stroke-width': 18, style: 'cursor:pointer'}, graph);
      hit.addEventListener('click', function () { sel = s; draw(); });
      txt(graph, x1 + (x2 - x1) * tp, y1 + (y2 - y1) * tp + 4, num(v), {s: 12, c: on ? RED : '#8C7106', a: 'middle', halo: true, w: on ? 700 : 400}).setAttribute('pointer-events', 'none');
    }
    function node(cx, cy, label, fill) {
      el('circle', {cx: cx, cy: cy, r: 21, fill: fill, stroke: '#3576C0', 'stroke-width': 1.6}, graph);
      txt(graph, cx, cy + 4, label, {s: 12, c: '#111111', a: 'middle'});
    }
    function biasChip(s, cx, cy) {
      var on = sameSel(s), g = el('g', {style: 'cursor:pointer'}, graph);
      var top = s.i === 0 ? cy - 43 : cy + 25;
      el('rect', {x: cx - 27, y: top, width: 54, height: 18, rx: 5, fill: on ? RED : '#FAFAF8', stroke: on ? RED : '#E0DDD3'}, g);
      txt(g, cx, top + 13, 'b ' + num(get(S.p, s)), {s: 11.5, c: on ? '#FFFFFF' : '#8C7106', a: 'middle'});
      g.addEventListener('click', function () { sel = s; draw(); });
    }
    function draw() {
      var f = forward(S.p), g = gradient(S.p), v = get(S.p, sel), d = get(g, sel), e = +eta.value;
      clear(graph); clear(P.dyn); clear(hist);
      [0, 1].forEach(function (i) { [0, 1].forEach(function (j) { edge({k: 'W1', i: i, j: j}, XN[0], YP[j], XN[1], YP[i], i === j ? 0.5 : 0.28); }); });
      [0, 1].forEach(function (i) { [0, 1].forEach(function (j) { edge({k: 'W2', i: i, j: j}, XN[1], YP[j], XN[2], YP[i], i === j ? 0.5 : 0.72); }); });
      [0, 1].forEach(function (i) {
        node(XN[0], YP[i], x[i].toFixed(1), '#EAF1F9');
        node(XN[1], YP[i], f.h[i].toFixed(2), '#FFFFFF');
        node(XN[2], YP[i], f.o[i].toFixed(2), '#F1F7E6');
        biasChip({k: 'b1', i: i}, XN[1], YP[i]);
        biasChip({k: 'b2', i: i}, XN[2], YP[i]);
        txt(graph, XN[2] + 28, YP[i] + 4, 'target ' + y[i], {s: 12, c: GRAY});
      });
      tex(titleDiv, '\\text{Slice of } E \\text{ along } ' + nameOf(sel));
      curve(P.dyn, P, function (t) { var q = copy(S.p); put(q, sel, t); return forward(q).E; }, {stroke: YELLOW, 'stroke-width': 2.4});
      if (Math.abs(v) <= 10) {
        var scale = 2.2;
        el('line', {x1: P.sx(v - scale), y1: P.sy(f.E - scale * d), x2: P.sx(v + scale), y2: P.sy(f.E + scale * d), stroke: RED, 'stroke-width': 2.2}, P.dyn);
        dot(P.dyn, P.sx(v), P.sy(f.E), 6, BLUE);
      }
      var mx = Math.max(50, S.h.length - 1), top = Math.max(0.1, Math.max.apply(null, S.h) * 1.15);
      H = plot({l: 60, r: 690, t: 342, b: 412, x0: 0, x1: mx, y0: 0, y1: top});
      axes(hist, H, {xt: [Math.round(mx / 2), mx], yt: [+(top / 2).toFixed(2), +top.toFixed(2)], xl: '', yl: ''});
      var pts = S.h.map(function (E, t) { return H.sx(t).toFixed(1) + ',' + H.sy(E).toFixed(1); });
      el('polyline', {points: pts.join(' '), fill: 'none', stroke: GREEN, 'stroke-width': 2.2}, hist);
      dot(hist, H.sx(S.h.length - 1), H.sy(S.h[S.h.length - 1]), 4.5, GREEN);
      slider.value = Math.max(-10, Math.min(10, v));
      tex($('gdNetValName'), nameOf(sel));
      setText('gdNetValOut', num(v, 3)); setText('gdNetEtaOut', num(e, 1));
      setText('gdNetT', S.t); setText('gdNetE', f.E.toFixed(4));
      setText('gdNetY', '(' + f.o[0].toFixed(4) + ', ' + f.o[1].toFixed(4) + ')');
      setText('gdNetD', num(d, 4));
      tex($('gdNetCalc'), nameOf(sel) + ' \\leftarrow ' + tnum(v, 4) + ' - ' + tnum(e, 1) + '\\cdot ' + paren(d, 4) + ' = ' + tnum(v - e * d, 4));
    }
    slider.addEventListener('input', function () { put(S.p, sel, +slider.value); S.t = 0; S.h = [forward(S.p).E]; draw(); });
    eta.addEventListener('input', draw);
    $('gdNetStep').addEventListener('click', function () { stepOnce(); draw(); });
    $('gdNetRun').addEventListener('click', function () { for (var i = 0; i < 50; i++) stepOnce(); draw(); });
    $('gdNetReset').addEventListener('click', function () { eta.value = 0.5; sel = {k: 'W2', i: 0, j: 0}; reset(); });
    reset();
  }

  [fit, tangent, rate, map, loop, two, momentum, net].forEach(function (fn) {
    try { fn(); } catch (e) { if (window.console) console.error('gd widget', fn.name, e); }
  });
})();
</script>
