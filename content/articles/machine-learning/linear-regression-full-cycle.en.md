<style>
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .lr-live-stage { border: 1px solid #E0DDD3; border-radius: 16px; padding: 20px 22px; margin: 26px 0; background: #FFFFFF; }
  .lr-live-head strong { font-size: 17px; }
  .lr-live-head p { margin: 6px 0 0; font-size: 14px; color: #5E5850; }
  .lr-live-grid { display: grid; grid-template-columns: minmax(0, 1.6fr) minmax(210px, 1fr); gap: 22px; margin-top: 16px; align-items: start; }
  .lr-live-figure { overflow-x: auto; }
  .lr-live-figure svg, .stage-figure #lineFitSvg { width: 100%; display: block; }
  .lr-controls { display: flex; flex-direction: column; gap: 14px; }
  .lr-control label { display: flex; justify-content: space-between; font-size: 13px; color: #5E5850; margin-bottom: 6px; }
  .lr-control output { font-variant-numeric: tabular-nums; font-weight: 700; color: #111111; }
  .lr-control input[type=range] { width: 100%; accent-color: #3576C0; }
  .lr-live-metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .lr-metric { border: 1px solid #E0DDD3; border-radius: 10px; padding: 8px 10px; }
  .lr-metric span { display: block; font-size: 12px; color: #5E5850; }
  .lr-metric strong { font-size: 17px; font-variant-numeric: tabular-nums; }
  .lr-live-formula { border: 1px solid #E0DDD3; border-radius: 10px; padding: 10px; text-align: center;
                     font-size: 15px; }
  .lr-live-note { font-size: 13px; color: #5E5850; margin-top: 4px; }
  @media (max-width: 820px) { .lr-live-grid { grid-template-columns: 1fr; } }
</style>




<p class="lead">
  All machine learning models, from linear regression to large language models, are trained by the same template. We will go through all of it on the simplest model, where every number can be computed on a calculator.
</p>

<p>
  The article is self-contained: all formulas are derived right here, from the definition of the derivative and the chain rule, and none is taken ready-made. The only math you need is the derivative of a composite function and matrix multiplication. Everything else is arithmetic, shown in full, including the terms each number was added up from.
</p>

<p>
  The order is this. First the problem and the data on a plane, then a line you can move by hand. Next the model as a single neuron, and the same model in matrix notation. After that the forward pass in shapes and in numbers, and the backward pass on a graph, in matrices and in numbers. At the end, the descent step, the whole loop in NumPy and PyTorch code, and the anatomy of training that all models share.
</p>

<div class="semantic-key">
  <span>data: features and prices</span> <span>parameters and operations</span> <span>what the model computed</span> <span>error and gradients</span>
</div>

<div class="callout-blue">
  <strong>There is one more rule inside the diagrams:</strong> a dark fill marks what is trained (weights and bias), a light fill marks what is recomputed on every pass and thrown away. In the first three parts, the main thing is to get comfortable with this split into two groups.
</div>


<div class="callout-blue">
  <strong>How to use the interactives:</strong> press “Next” and look only at the bright part, not at the whole diagram at once. The blocks stay in place from step to step; what changes is the highlighting. Each step is explained in the panel below the diagram. The ← → keys work when the scene is in focus.
</div>

---

## Part 1. What problem we are solving

<p>
  The problem is this: we have a set of houses, and for each one we know the area, the age, and the price it was sold for. We want to learn the relationship so that these two numbers let us predict the price of new houses.
</p>

<p>
  This is a typical regression problem: predict a continuous value. Features go into the model, and the target comes out. The answer lies on the number line, so a miss is measured by distance: being off by 0.1 million and by 3 million are very different things. This is what separates regression from classification, where an answer can only be right or wrong.
</p>

<p>
  Here is what the data looks like. The features are scaled to convenient units in advance: area in tens of square meters, age in tens of years, price in millions.
</p>

<table class="shape-table">
  <tr><th>#</th><th>Area, tens of m²</th><th>Age, tens of years</th><th>Price, millions</th></tr>
  <tr><td>1</td><td>4.0</td><td>2.0</td><td>4.14</td></tr>
  <tr><td>2</td><td>8.0</td><td>1.0</td><td>7.85</td></tr>
  <tr><td>3</td><td>6.0</td><td>4.0</td><td>4.90</td></tr>
  <tr><td>4</td><td>10.0</td><td>2.0</td><td>9.55</td></tr>
</table>

<div class="callout-blue">
  <strong>Why the features are divided by ten:</strong> so that the numbers are of the same order. Area in square meters gives values around 75, age in years around 25, so the features differ by a factor of three. The largest stable learning rate drops from 0.0185 to 0.00019, and a step of <span class="math-inline" data-tex="\eta = 0.001"></span> blows the model up within fifteen steps.
</div>

<p>Let’s see step by step what the problem looks like on a plane.</p>


<div class="stage" id="stageTK" tabindex="0">
  <div class="stage-figure">
<svg id="tk" viewBox="0 0 960 592" role="img" aria-label="Problem setup: data, points, a constant, residuals, MSE and the best line">
  <style>
    #tk { font-family: Helvetica, Arial, sans-serif; }
    #tk .lbl { font-size: 16px; fill: #111111; }
    #tk .cap { font-size: 13px; fill: #5E5850; }
    #tk .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #tk .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #tk .val { font-size: 14px; fill: #111111; }
    #tk .mm  { font-size: 12px; fill: #5E5850; }
    #tk .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="tk-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="tk-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="tk-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">left: what is happening · right: the same houses on a plane</text>
<g data-key="c1" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">The problem</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">We have a set of houses.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">For each one we know:</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">   • area (in tens of m²)</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">   • price (in millions)</text>
<text x="68" y="290" font-size="16" fill="#111111" text-anchor="start" font-weight="700">We want to learn the relationship:</text>
<foreignObject x="68" y="289.48" width="261" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\text{price}\approx f(\text{area})"></div></foreignObject>
<foreignObject x="68" y="334.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#2A5E9B;font-weight:700" ><span>FEATURE <span data-tex="X"></span>: what we feed in</span></div></foreignObject>
<foreignObject x="68" y="360.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#5F9420;font-weight:700" ><span>TARGET <span data-tex="y"></span>: what we predict</span></div></foreignObject>
</g>
<g data-key="c2" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Looking at the data</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">One point is one house:</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">area on the horizontal axis, price vertical.</text>
<text x="68" y="238" font-size="16" fill="#111111" text-anchor="start">There is a visible pattern:</text>
<text x="68" y="264" font-size="17" fill="#2A5E9B" text-anchor="start" font-weight="700">the larger the area, the higher the price.</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">This is the “relationship” that we want</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">to describe with a formula.</text>
<text x="68" y="370" font-size="14" fill="#2A5E9B" text-anchor="start">But which formula? And how do we tell</text>
<text x="68" y="396" font-size="14" fill="#2A5E9B" text-anchor="start">that one is better than another?</text>
</g>
<g data-key="c3" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">The simplest model</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">What if we predict the same number</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">for every house, the average price?</text>
<foreignObject x="68" y="211.48" width="339" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\hat y = 0\cdot\text{area} + 6.378"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">The area is completely</text>
<text x="68" y="304" font-size="16" fill="#9C0908" text-anchor="start" font-weight="700">ignored here.</text>
<text x="68" y="344" font-size="14" fill="#5E5850" text-anchor="start">This is clearly bad.</text>
<text x="68" y="370" font-size="14" fill="#5E5850" text-anchor="start">But how do we say how bad?</text>
</g>
<g data-key="c4" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Model errors</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">For each point, look at how far</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">the model missed.</text>
<foreignObject x="68" y="213.04" width="547" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:700" data-tex="\text{residual} = \text{prediction} - \text{actual price}"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">The red segments show the distance from</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">the actual price to what the model</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">predicted.</text>
<text x="68" y="370" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">The longer the segments, the worse the model.</text>
</g>
<g data-key="c5" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Loss function: MSE</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Turn all errors into one number,</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">the mean square:</text>
<foreignObject x="68" y="211.48" width="352" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\text{MSE} = \text{mean}\,(\text{residual})^2"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">We square so that pluses and minuses do</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">not cancel out, and so that large</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">misses cost more than small ones.</text>
<text x="68" y="370" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">Goal of training: find the parameters</text>
<text x="68" y="396" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">that make MSE as small as possible.</text>
</g>
<g data-key="c6" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">The best line</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">We choose the slope and the height so</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">that MSE is as small as possible.</text>
<foreignObject x="68" y="211.48" width="391" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\hat y = 0.782\cdot\text{area} + 1.048"></div></foreignObject>
<text x="68" y="278" font-size="16" fill="#111111" text-anchor="start">The points are not exactly on the line,</text>
<text x="68" y="304" font-size="16" fill="#111111" text-anchor="start">but overall the red segments are as</text>
<text x="68" y="330" font-size="16" fill="#111111" text-anchor="start">short as they can be.</text>
<text x="68" y="370" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">This is what “training” linear regression is.</text>
</g>
<g data-key="c7" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">What is missing</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">The scatter around the line is not random.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">Two houses of the same area cost</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">different money if one is new and the</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">other is old.</text>
<text x="68" y="290" font-size="16" fill="#111111" text-anchor="start" font-weight="700">Add a second feature: the age of the house.</text>
<text x="68" y="330" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">area only:  MSE 0.4213</text>
<text x="68" y="356" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">area and age:  MSE 0.1049</text>
<text x="68" y="396" font-size="14" fill="#5E5850" text-anchor="start">From here on, the model has two features.</text>
</g>
<g data-key="c8" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">What the parameters are called</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">In statistics, slope and intercept</text>
<foreignObject x="68" y="173.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>are written as <span data-tex="\hat\beta_1"></span> and <span data-tex="\hat\beta_0"></span>.</span></div></foreignObject>
<text x="68" y="238" font-size="16" fill="#111111" text-anchor="start">Machine learning uses a different</text>
<foreignObject x="68" y="239.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>notation: weights are <span data-tex="w"></span>, and the bias</span></div></foreignObject>
<foreignObject x="68" y="265.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>is <span data-tex="b"></span>.</span></div></foreignObject>
<foreignObject x="68" y="301.92" width="209" height="43.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:18px;color:#111111;font-weight:700" data-tex="\hat y = w \cdot  x + b"></div></foreignObject>
<text x="68" y="370" font-size="16" fill="#111111" text-anchor="start">This helps with many parameters: each</text>
<foreignObject x="68" y="371.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>feature has its own weight <span data-tex="w_1,\  w_2"></span>, …, and <span data-tex="b"></span></span></div></foreignObject>
<text x="68" y="422" font-size="16" fill="#111111" text-anchor="start">is still a single number.</text>
</g>
<g data-key="tab" data-only="1">
<text x="720" y="106" font-size="13" fill="#5E5850" text-anchor="middle">part of the table</text>
<rect x="530" y="118" width="190" height="30" rx="8" fill="#3576C0"/>
<foreignObject x="415" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>area: feature <span data-tex="X"></span></span></div></foreignObject>
<rect x="726" y="118" width="190" height="30" rx="8" fill="#73B222"/>
<foreignObject x="611" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>price: target <span data-tex="y"></span></span></div></foreignObject>
<rect x="530" y="154" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="173" font-size="15" fill="#111111" text-anchor="middle">3.0</text>
<text x="821" y="173" font-size="15" fill="#111111" text-anchor="middle">2.92</text>
<rect x="530" y="184" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="203" font-size="15" fill="#111111" text-anchor="middle">3.5</text>
<text x="821" y="203" font-size="15" fill="#111111" text-anchor="middle">4.24</text>
<rect x="530" y="214" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="233" font-size="15" fill="#111111" text-anchor="middle">4.0</text>
<text x="821" y="233" font-size="15" fill="#111111" text-anchor="middle">3.66</text>
<rect x="530" y="244" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="263" font-size="15" fill="#111111" text-anchor="middle">4.0</text>
<text x="821" y="263" font-size="15" fill="#111111" text-anchor="middle">4.90</text>
<rect x="530" y="274" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="293" font-size="15" fill="#111111" text-anchor="middle">4.5</text>
<text x="821" y="293" font-size="15" fill="#111111" text-anchor="middle">5.68</text>
<rect x="530" y="304" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="323" font-size="15" fill="#111111" text-anchor="middle">5.5</text>
<text x="821" y="323" font-size="15" fill="#111111" text-anchor="middle">4.60</text>
<rect x="530" y="334" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="353" font-size="15" fill="#111111" text-anchor="middle">5.5</text>
<text x="821" y="353" font-size="15" fill="#111111" text-anchor="middle">4.93</text>
<text x="720" y="386" font-size="13" fill="#5E5850" text-anchor="middle">… 150 rows in the training set in total</text>
</g>
<g data-key="pts" data-only="1">
<line x1="546" y1="420" x2="924" y2="420" stroke="#5E5850" stroke-width="1.2"/>
<line x1="546" y1="112" x2="546" y2="420" stroke="#5E5850" stroke-width="1.2"/>
<text x="735" y="458" text-anchor="middle" font-size="12" fill="#5E5850">area, tens of m²</text>
<text x="540" y="100" font-size="12" fill="#5E5850">price, millions</text>
<text x="573.7" y="438" text-anchor="middle" font-size="12" fill="#5E5850">3</text>
<text x="665.9" y="438" text-anchor="middle" font-size="12" fill="#5E5850">5</text>
<text x="758.0" y="438" text-anchor="middle" font-size="12" fill="#5E5850">7</text>
<text x="850.2" y="438" text-anchor="middle" font-size="12" fill="#5E5850">9</text>
<text x="538" y="390.7" text-anchor="end" font-size="12" fill="#5E5850">3</text>
<text x="538" y="307.5" text-anchor="end" font-size="12" fill="#5E5850">5</text>
<text x="538" y="224.2" text-anchor="end" font-size="12" fill="#5E5850">7</text>
<text x="538" y="141.0" text-anchor="end" font-size="12" fill="#5E5850">9</text>
<circle cx="573.7" cy="390.0" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="596.7" cy="335.1" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="619.8" cy="359.2" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="619.8" cy="307.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="642.8" cy="275.2" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="688.9" cy="320.1" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="688.9" cy="306.4" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="688.9" cy="306.0" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="712.0" cy="279.7" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="735.0" cy="286.4" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="758.0" cy="201.9" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="781.1" cy="212.7" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="781.1" cy="210.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="804.1" cy="214.8" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="804.1" cy="207.3" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="827.2" cy="228.1" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="827.2" cy="200.2" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="827.2" cy="189.4" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="850.2" cy="148.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="873.3" cy="138.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="896.3" cy="152.8" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="896.3" cy="143.6" r="6" fill="#C29E08" fill-opacity="0.85" stroke="#FFFFFF" stroke-width="1.2"/>
</g>
<g data-key="cst" data-only="1">
<line x1="546.0" y1="246.1" x2="924.0" y2="246.1" stroke="#C29E08" stroke-width="2.8"/>
<foreignObject x="759" y="215.825" width="157" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#8F7406;font-weight:700;justify-content:flex-end" data-tex="\hat y = 6.378"></div></foreignObject>
</g>
<g data-key="rc" data-only="1">
<line x1="573.7" y1="390.0" x2="573.7" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="596.7" y1="335.1" x2="596.7" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="619.8" y1="359.2" x2="619.8" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="619.8" y1="307.6" x2="619.8" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="642.8" y1="275.2" x2="642.8" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="688.9" y1="320.1" x2="688.9" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="688.9" y1="306.4" x2="688.9" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="688.9" y1="306.0" x2="688.9" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="712.0" y1="279.7" x2="712.0" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="735.0" y1="286.4" x2="735.0" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="758.0" y1="201.9" x2="758.0" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="781.1" y1="212.7" x2="781.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="781.1" y1="210.6" x2="781.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="804.1" y1="214.8" x2="804.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="804.1" y1="207.3" x2="804.1" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="827.2" y1="228.1" x2="827.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="827.2" y1="200.2" x2="827.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="827.2" y1="189.4" x2="827.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="850.2" y1="148.6" x2="850.2" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="873.3" y1="138.6" x2="873.3" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="896.3" y1="152.8" x2="896.3" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="896.3" y1="143.6" x2="896.3" y2="246.1" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
</g>
<g data-key="mb" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">MSE = 2.9968</text>
<text x="735" y="518" font-size="13" fill="#5E5850" text-anchor="middle">bad model: large misses</text>
</g>
<g data-key="fit" data-only="1">
<line x1="546.0" y1="389.8" x2="924.0" y2="122.9" stroke="#73B222" stroke-width="3"/>
<foreignObject x="629" y="103.677" width="287" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5F9420;font-weight:700;justify-content:flex-end" data-tex="\hat y = 0.782\,x + 1.048"></div></foreignObject>
</g>
<g data-key="rf" data-only="1">
<line x1="573.7" y1="390.0" x2="573.7" y2="370.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="596.7" y1="335.1" x2="596.7" y2="354.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="619.8" y1="359.2" x2="619.8" y2="337.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="619.8" y1="307.6" x2="619.8" y2="337.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="642.8" y1="275.2" x2="642.8" y2="321.5" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="688.9" y1="320.1" x2="688.9" y2="288.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="688.9" y1="306.4" x2="688.9" y2="288.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="688.9" y1="306.0" x2="688.9" y2="288.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="712.0" y1="279.7" x2="712.0" y2="272.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="735.0" y1="286.4" x2="735.0" y2="256.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="758.0" y1="201.9" x2="758.0" y2="240.1" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="781.1" y1="212.7" x2="781.1" y2="223.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="781.1" y1="210.6" x2="781.1" y2="223.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="804.1" y1="214.8" x2="804.1" y2="207.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="804.1" y1="207.3" x2="804.1" y2="207.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="827.2" y1="228.1" x2="827.2" y2="191.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="827.2" y1="200.2" x2="827.2" y2="191.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="827.2" y1="189.4" x2="827.2" y2="191.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="850.2" y1="148.6" x2="850.2" y2="175.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="873.3" y1="138.6" x2="873.3" y2="158.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="896.3" y1="152.8" x2="896.3" y2="142.5" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="896.3" y1="143.6" x2="896.3" y2="142.5" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
</g>
<g data-key="ms" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">MSE = 0.2949</text>
<text x="735" y="518" font-size="13" fill="#5E5850" text-anchor="middle">ten times less than the constant</text>
</g>
<g data-key="nt" data-only="1">
<rect x="520" y="470" width="420" height="70" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<foreignObject x="625.5" y="472.6" width="209" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\hat y = w \cdot  x + b"></div></foreignObject>
<foreignObject x="520" y="497.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="w"></span>: feature weight, <span data-tex="b"></span>: bias</span></div></foreignObject>
</g>
<text x="40" y="572" class="legend" text-anchor="start">yellow points: houses · yellow line: constant · green: trained model · red segments: residuals</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="c1 tab mm0" data-focus="c1">
      <div class="step-kicker">Step 1 · data: features and target</div>
      <h4>What we feed in and what we want to predict</h4>
<p>We know several numbers about each house, and we declare one of them to be the answer. Area will be the feature, price the target.</p>
<p>The training set has 150 such rows.</p>
    </div>
    <div class="step-panel" data-on="c2 pts" data-focus="pts">
      <div class="step-kicker">Step 2 · looking at the points</div>
      <h4>Is there a relationship between area and price</h4>
<p>Each house is drawn as a point. The cloud stretches from bottom left to top right: the larger the area, the higher the price.</p>
<p>The picture shows 22 of the 150 houses so that the points do not merge into one blob.</p>
    </div>
    <div class="step-panel" data-on="c3 pts cst" data-focus="cst">
      <div class="step-kicker">Step 3 · the simplest model</div>
      <h4>Predict the mean and ignore the area</h4>
<p>Take a model that names the same price for every house: the training set average, 6.378 million.</p>
<p>Formally this is also a linear model, just with zero slope. We know it is bad, and that is handy: we will have something to compare with.</p>
    </div>
    <div class="step-panel" data-on="c4 pts cst rc" data-focus="rc">
      <div class="step-kicker">Step 4 · how far off the model is</div>
      <h4>Residuals: vertical distances to the prediction</h4>
<p>For small houses the constant overestimates the price, for large ones it underestimates. The length of each red segment is the miss on that house.</p>
<p>We cannot add up the residuals as they are: overestimates and underestimates cancel out, and the model would score zero with clearly bad predictions.</p>
    </div>
    <div class="step-panel" data-on="c5 pts cst rc mb" data-focus="mb">
      <div class="step-kicker">Step 5 · turning the errors into one number</div>
      <h4>MSE: the mean of the squared residuals</h4>
<p><div class="math-display" data-tex="L = \frac{1}{N}\sum_{n=1}^{N}(\hat y_n - y_n)^2"></div></p>
<p>For the constant model it is 2.9968. On its own this number means nothing, but now two models can be compared.</p>
    </div>
    <div class="step-panel" data-on="c6 pts fit rf ms" data-focus="fit ms">
      <div class="step-kicker">Step 6 · finding the best line</div>
      <h4>Minimize MSE over the slope and the bias</h4>
<p>A slope of 0.782 means that every ten square meters add 0.782 million to the price. The bias 1.048 sets the base part of the price.</p>
<p>MSE dropped from 2.9968 to 0.2949, a factor of ten. The red segments got shorter, and that is what “the model has been trained” means.</p>
    </div>
    <div class="step-panel" data-on="c7 pts fit" data-focus="c7">
      <div class="step-kicker">Step 7 · what is missing</div>
      <h4>Area alone does not explain everything</h4>
<p>The points still do not lie on the line. Part of the scatter is explained by a second feature that is not in the picture: the age of the house.</p>
<p>On all 150 houses, area alone gives an MSE of 0.4213, and area together with age gives 0.1049. That is why the model will have two features from here on.</p>
    </div>
    <div class="step-panel" data-on="c8 pts fit nt" data-focus="c8 nt">
      <div class="step-kicker">Step 8 · the usual notation</div>
      <h4>In machine learning these are <span class="math-inline" data-tex="w"></span> and <span class="math-inline" data-tex="b"></span></h4>
<p>Statistics textbooks write the slope and the intercept as <span class="math-inline" data-tex="\hat\beta_1"></span> and <span class="math-inline" data-tex="\hat\beta_0"></span>. Machine learning uses a different convention: the parameters attached to features are called weights and written <span class="math-inline" data-tex="w"></span>, and the intercept is called the bias <span class="math-inline" data-tex="b"></span>.</p>
<p>The reason is practical: there can be many features, and it is convenient for each to have its own numbered weight <span class="math-inline" data-tex="(w_1,\  w_2,\  w_3)"></span>, while there is still only one bias. The rest of the article uses this notation.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> training means choosing the model parameters so that one number, the loss, becomes as small as possible. The data does not change along the way: it fully determines what the model is able to learn.
</div>

---

## Part 2. The line, the residuals and MSE

<p>
  With one feature, the model defines a line. The weight controls its slope, and the bias its vertical position. Data points usually do not lie exactly on the line, so vertical gaps remain between the actual price and the prediction. They are called residuals.
</p>

<p>
  Before deriving any formulas, it helps to try this out by hand. Move the sliders and watch what happens to the segments and to the number below.
</p>



<div class="lr-live-stage" id="lineFitInteractive">
  <div class="lr-live-head"><strong>Interactive: move the line and watch MSE</strong>
    <p>The red dashed segments show the residuals. The longer they are on average, the larger the loss.</p></div>
  <div class="lr-live-grid">
    <div class="lr-live-figure"><svg id="lineFitSvg" viewBox="0 0 700 420" role="img" aria-label="Data points, the line and the residuals"><style>#lineFitSvg { font-family: Helvetica, Arial, sans-serif; }</style></svg></div>
    <div class="lr-controls">
      <div class="lr-control"><label for="lineW"><span>Weight <span class="math-inline" data-tex="w"></span></span> <output id="lineWOut">0.50</output></label>
        <input id="lineW" type="range" min="0" max="1.6" value="0.5" step="0.02"></div>
      <div class="lr-control"><label for="lineB"><span>Bias <span class="math-inline" data-tex="b"></span></span> <output id="lineBOut">2.00</output></label>
        <input id="lineB" type="range" min="-1" max="4" value="2" step="0.05"></div>
      <div class="lr-live-metrics">
        <div class="lr-metric"><span>MSE</span><strong id="lineLoss">—</strong></div>
        <div class="lr-metric"><span>mean residual</span><strong id="lineMeanR">—</strong></div>
      </div>
      <div class="lr-live-formula" id="lineFormula"></div>
      <p class="lr-live-note">The best you can get on these 22 houses: <span class="math-inline" data-tex="w = 0.78"></span>, <span class="math-inline" data-tex="b = 1.05"></span>, MSE = 0.2949.</p>
    </div>
  </div>
</div>



<script>
(function () {
  var pts = [[3.0, 2.92], [3.5, 4.24], [4.0, 3.66], [4.0, 4.9], [4.5, 5.68], [5.5, 4.6], [5.5, 4.93], [5.5, 4.94], [6.0, 5.57], [6.5, 5.41], [7.0, 7.44], [7.5, 7.18], [7.5, 7.23], [8.0, 7.13], [8.0, 7.31], [8.5, 6.81], [8.5, 7.48], [8.5, 7.74], [9.0, 8.72], [9.5, 8.96], [10.0, 8.62], [10.0, 8.84]];
  var svg = document.getElementById('lineFitSvg');
  if (!svg) return;
  var P = {l: 64, r: 668, t: 28, b: 366, xmin: 2.4, xmax: 10.6, ymin: 2.2, ymax: 9.8};
  function sx(v) { return P.l + (v - P.xmin) / (P.xmax - P.xmin) * (P.r - P.l); }
  function sy(v) { return P.b - (v - P.ymin) / (P.ymax - P.ymin) * (P.b - P.t); }
  function el(n, a) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    return e;
  }
  function label(x, y, t, anchor) {
    var e = el('text', {x: x, y: y, 'font-size': 12, fill: '#5E5850'});
    if (anchor) e.setAttribute('text-anchor', anchor);
    e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function draw(w, b) {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 700, height: 420, fill: '#ffffff'}));
    for (var i = 3; i <= 10; i++) {
      svg.appendChild(el('line', {x1: sx(i), y1: P.t, x2: sx(i), y2: P.b, stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(sx(i), P.b + 20, i, 'middle'));
    }
    for (var j = 3; j <= 9; j++) {
      svg.appendChild(el('line', {x1: P.l, y1: sy(j), x2: P.r, y2: sy(j), stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(P.l - 10, sy(j) + 4, j, 'end'));
    }
    svg.appendChild(el('line', {x1: P.l, y1: P.b, x2: P.r, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(el('line', {x1: P.l, y1: P.t, x2: P.l, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(label(P.r, P.b + 40, 'area, tens of m²', 'end'));
    svg.appendChild(label(P.l - 6, P.t - 10, 'price, millions'));
    svg.appendChild(el('line', {x1: sx(P.xmin), y1: sy(w * P.xmin + b), x2: sx(P.xmax), y2: sy(w * P.xmax + b),
                                stroke: '#73B222', 'stroke-width': 3}));
    pts.forEach(function (p) {
      var pred = w * p[0] + b;
      svg.appendChild(el('line', {x1: sx(p[0]), y1: sy(p[1]), x2: sx(p[0]), y2: sy(pred),
                                  stroke: '#C30B0A', 'stroke-width': 1.7, 'stroke-dasharray': '3 3', opacity: 0.85}));
      svg.appendChild(el('circle', {cx: sx(p[0]), cy: sy(p[1]), r: 5.5, fill: '#C29E08',
                                    stroke: '#ffffff', 'stroke-width': 1.2}));
    });
  }
  function update() {
    var w = +document.getElementById('lineW').value;
    var b = +document.getElementById('lineB').value;
    var sum = 0, mean = 0;
    pts.forEach(function (p) { var r = w * p[0] + b - p[1]; sum += r * r; mean += r; });
    sum /= pts.length; mean /= pts.length;
    document.getElementById('lineWOut').textContent = fmt(w, 2);
    document.getElementById('lineBOut').textContent = fmt(b, 2);
    document.getElementById('lineLoss').textContent = fmt(sum, 4);
    document.getElementById('lineMeanR').textContent = fmt(mean, 3);
    var fNode = document.getElementById('lineFormula');
    var fTex = '\\hat y = ' + fmt(w, 2).replace(',', '.') + '\\cdot x ' + (b >= 0 ? '+ ' : '- ') + fmt(Math.abs(b), 2).replace(',', '.');
    if (window.katex) { window.katex.render(fTex, fNode, {throwOnError: false}); }
    else { fNode.textContent = 'ŷ = ' + fmt(w, 2) + ' · x ' + (b >= 0 ? '+ ' : '− ') + fmt(Math.abs(b), 2); }
    draw(w, b);
  }
  document.getElementById('lineW').addEventListener('input', update);
  document.getElementById('lineB').addEventListener('input', update);
  update();
})();
</script>


<p>
  The second metric, the mean residual, can be driven to zero even by a bad line: it is enough for the overestimates to balance the underestimates. MSE cannot be fooled this way: it sees every miss separately.
</p>

### Why the error is squared

<table class="shape-table">
  <tr><th>Step</th><th>What it does</th></tr>
  <tr><td>Residual</td><td>keeps the sign: the model is above or below the actual price</td></tr>
  <tr><td>Square</td><td>makes the contribution non-negative and penalizes large misses more</td></tr>
  <tr><td>Mean</td><td>returns one scalar that is comparable between batches of different sizes</td></tr>
</table>

<div class="math-display" data-tex="\ell = (\hat y - y)^2"></div>

<div class="callout-blue">
  <strong>Why the square and not the absolute value:</strong> because of the shape of the penalty. The derivative of the absolute value is <span class="math-inline" data-tex="\pm 1"></span> for any residual, so a large miss and a small one pull the parameters with equal force. The derivative of the square is <span class="math-inline" data-tex="2(\hat y - y)"></span>: it adapts to the size of the error, and near the minimum it becomes small and lets the descent settle. The price is sensitivity to outliers: one house with a typo in its price will pull the line toward itself.
</div>

<div class="callout-yellow">
  <strong>MSE and RMSE are not the same.</strong> RMSE is the square root of MSE and is measured in the same units as the target: with an MSE of 0.2949 the typical miss is 0.54 million. RMSE is easier to interpret, and MSE is easier for deriving gradients, because the root would only complicate the derivative.
</div>

### The usual notation for parameters

<p>
  Statistics textbooks write the slope and the intercept as <span class="math-inline" data-tex="\hat\beta_1"></span> and <span class="math-inline" data-tex="\hat\beta_0"></span>. Machine learning uses a different convention: the parameters attached to features are called weights and written <span class="math-inline" data-tex="w"></span>, and the intercept is called the bias <span class="math-inline" data-tex="b"></span>.
</p>

<div class="math-display" data-tex="\hat y = \hat\beta_1 x + \hat\beta_0 \qquad\Longleftrightarrow\qquad \hat y = wx + b"></div>

<p>
  The reason is practical. There can be many features, and it is convenient for each to have its own numbered weight <span class="math-inline" data-tex="w_1, w_2, \dots, w_P"></span>, while there is one bias for the whole model. Written this way, the weights naturally form a column <span class="math-inline" data-tex="\mathbf{w}"></span>, and the whole expression becomes a matrix one. From here on the article uses only <span class="math-inline" data-tex="w"></span> and <span class="math-inline" data-tex="b"></span>.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> training means choosing two numbers so that the sum of the squared vertical segments is as small as possible. The rest of the article explains how to find these numbers without doing it by hand, and for any number of parameters, not just two.
</div>

---

## Part 3. The model as a single neuron

<p>
  The simplest model is linear: assume that the price is made up of a contribution from the area, a contribution from the age, and some base value. Such a model has three parameters, and training means choosing them so that the predictions match the actual prices as closely as possible.
</p>

<p>
  It is convenient to draw it as a single neuron: two inputs, each with its own weight, everything meets in the summing node, the bias is added from below, and the prediction comes out on the right. The same picture will appear again in a neural network: there will be thousands of such neurons, but each one is built the same way.
</p>

<div class="callout-blue">
  <strong>What the sign of a weight means:</strong> a positive weight says that the feature raises the price, a negative one says that it lowers it. The weight of age will be negative: we do not set the sign, the model will find it from the data.
</div>

<p>Let’s see step by step what happens to one house inside the model.</p>


<div class="stage" id="stageNN" tabindex="0">
  <div class="stage-figure">
<svg id="nn" viewBox="0 0 960 442" role="img" aria-label="The model as a single neuron: two inputs, two weights, a bias and an output">
  <style>
    #nn { font-family: Helvetica, Arial, sans-serif; }
    #nn .lbl { font-size: 16px; fill: #111111; }
    #nn .cap { font-size: 13px; fill: #5E5850; }
    #nn .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #nn .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #nn .val { font-size: 14px; fill: #111111; }
    #nn .mm  { font-size: 12px; fill: #5E5850; }
    #nn .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="nn-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="nn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="nn-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="nn-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker>
    <marker id="nn-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">one house goes through the model from left to right</text>
<g data-key="inp"><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>area</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>age</span></div></foreignObject></g>
<g data-key="wts"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject></g>
<g data-key="bias"><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>bias</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject></g>
<g data-key="z"><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>sum</span></div></foreignObject></g>
<g data-key="yh"><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="440" y="207" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>prediction</span></div></foreignObject></g>
<g data-key="cmp" data-only="1"><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="620" y="202" width="120" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="(\,\cdot - y)^2"></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>actual price</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#nn-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>loss</span></div></foreignObject></g>
<text x="40" y="428" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">blue: data · yellow: trained numbers · green: what the model computed · red: loss</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="inp mm0" data-focus="inp">
      <div class="step-kicker">Step 1 · input</div>
      <h4>A house comes down to two numbers</h4>
<p><b>1) <span class="math-inline" data-tex="x_1,\  x_2"></span>: the input.</b> The area in tens of square meters and the age of the house in tens of years. The model knows nothing else about the house.</p>
<p>These two numbers come from outside and do not change during training.</p>
    </div>
    <div class="step-panel" data-on="inp wts mm1" data-focus="wts">
      <div class="step-kicker">Step 2 · weights</div>
      <h4>Each input has its own multiplier</h4>
<p><b>2) <span class="math-inline" data-tex="w_1,\  w_2"></span>: the weights.</b> One per feature: how many millions ten square meters add, and how many ten years of age take away.</p>
<p>These are the first two of the numbers the model will be choosing.</p>
    </div>
    <div class="step-panel" data-on="inp wts z mm1" data-focus="z">
      <div class="step-kicker">Step 3 · weighted sum</div>
      <h4>Adding up the products</h4>
<p><b>3) <span class="math-inline" data-tex="z = x_1\cdot w_1 + x_2\cdot w_2"></span>.</b> Each feature is multiplied by its own weight, and the results are added. There are no cross products: the weight of the area only ever meets the area.</p>
<p><div class="math-display" data-tex="z = x_1 w_1 + x_2 w_2"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias mm1" data-focus="bias">
      <div class="step-kicker">Step 4 · bias</div>
      <h4>One number not tied to any feature</h4>
<p><b>3) … + <span class="math-inline" data-tex="b"></span>.</b> The bias shifts the whole prediction up or down. Without it the line would have to pass through zero: a house with zero area would cost zero.</p>
<p><div class="math-display" data-tex="z = x_1 w_1 + x_2 w_2 + b"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias yh mm2" data-focus="yh">
      <div class="step-kicker">Step 5 · output</div>
      <h4>In linear regression the output equals the sum</h4>
<p><b>4) <span class="math-inline" data-tex="z \rightarrow  \hat y"></span>.</b> Logistic regression would have a sigmoid here, and a ReLU neuron would have ReLU. Linear regression has nothing: the prediction is <span class="math-inline" data-tex="z"></span> itself.</p>
<p><div class="math-display" data-tex="\hat y = z = x_1 w_1 + x_2 w_2 + b"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias yh cmp mm3 mm4" data-focus="cmp">
      <div class="step-kicker">Step 6 · the miss</div>
      <h4>Comparing with the actual price</h4>
<p>During training the actual price is known. The difference between the prediction and the truth is squared: this way the sign of the miss no longer matters, and large errors cost more than small ones.</p>
<p><div class="math-display" data-tex="\ell = (\hat y - y)^2"></div></p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the model is defined by two weights, a bias, and a rule for applying them to the features. The data comes from outside and does not change, the prediction is recomputed on every pass, and training chooses three numbers: the two weights and the bias.
</div>

---

## Part 4. Switching to matrix notation

<p>
  The expression <span class="math-inline" data-tex="z = x_1w_1 + x_2w_2 + b"></span> is correct, but it has its limits: it works while there are two or three features. With thirty you can no longer write such a line, and with a thousand the formula stops telling you anything.
</p>

<p>
  Matrix notation solves exactly this problem. The features go into a row, the weights into a column, and instead of a sum with indices we get a single product that looks the same for two features and for a thousand.
</p>

<div class="callout-blue">
  <strong>What “dimensions cancel” means:</strong> in the product <span class="math-inline" data-tex="[1\times P]\cdot[P\times 1]"></span> the inner numbers must match, and the outer ones give the shape of the result: <span class="math-inline" data-tex="[1\times 1]"></span>. In our example <span class="math-inline" data-tex="P = 2"></span>, so <span class="math-inline" data-tex="[1\times 2]\cdot[2\times 1] = [1\times 1]"></span>: the two disappears, and after the multiplication one number is left of the house.
</div>

<p>Let’s see step by step how a sum over indices turns into a matrix product.</p>


<div class="stage" id="stageMX" tabindex="0">
  <div class="stage-figure">
<svg id="mx" viewBox="0 0 960 520" role="img" aria-label="From index notation to matrix notation">
  <style>
    #mx { font-family: Helvetica, Arial, sans-serif; }
    #mx .lbl { font-size: 16px; fill: #111111; }
    #mx .cap { font-size: 13px; fill: #5E5850; }
    #mx .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #mx .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #mx .val { font-size: 14px; fill: #111111; }
    #mx .mm  { font-size: 12px; fill: #5E5850; }
    #mx .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="mx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="mx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="mx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the same sum, written so that it does not get longer as the number of features grows</text>
<g data-key="nrn"><line x1="94.1" y1="127.3" x2="238.0" y2="187.9" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="96.0" y1="198.0" x2="236.0" y2="198.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="94.1" y1="268.7" x2="238.0" y2="208.1" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><circle cx="72" cy="118" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="95" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="72" cy="198" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="72" cy="278" r="23" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="49" y="255" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><circle cx="262" cy="198" r="23" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="239" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="146.545" y="138.019" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="141.5" y="173" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><foreignObject x="166.933" y="234.903" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><text x="168" y="338" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">index notation</text></g>
<g data-key="row">
<rect x="400" y="112" width="120" height="44" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="460.0" y1="112" x2="460.0" y2="156" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="375" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="425" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<text x="460" y="202" class="cap" text-anchor="middle">features in a row</text>
<foreignObject x="400.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="460.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="col">
<rect x="580" y="100" width="46" height="88" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="580" y1="144.0" x2="626" y2="144.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="518" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="568" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="580.00" y="100.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="580.00" y="144.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="mul" data-only="1">
<foreignObject x="522" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="624" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="676" y="112" width="44" height="44" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="663" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="716" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="768" y="112" width="44" height="44" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="705" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="755" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<foreignObject x="390" y="211.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>: the inner <span data-tex="P"></span> cancel out</span></div></foreignObject>
<foreignObject x="676.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="768.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="bat" data-only="1">
<rect x="400" y="300" width="120" height="96" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="460.0" y1="300" x2="460.0" y2="396" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="400" y1="324.0" x2="520" y2="324.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="400" y1="348.0" x2="520" y2="348.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="400" y1="372.0" x2="520" y2="372.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="375" y="271.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P=4\times 2"></div></foreignObject>
<foreignObject x="425" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="508" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="556" y="322" width="44" height="52" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="556" y1="348.0" x2="600" y2="348.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="493" y="293.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="543" y="371.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="590" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="638" y="336" width="44" height="26" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="625" y="359.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="672" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="722" y="300" width="44" height="96" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="722" y1="324.0" x2="766" y2="324.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="722" y1="348.0" x2="766" y2="348.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="722" y1="372.0" x2="766" y2="372.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="659" y="271.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="709" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<text x="838" y="340" class="cap" text-anchor="middle">whole batch</text>
<text x="838" y="364" class="cap" text-anchor="middle">in one line</text>
<foreignObject x="400.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="460.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="400.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="460.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="400.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="460.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="400.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="460.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject><foreignObject x="556.00" y="322.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="556.00" y="348.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="638.00" y="336.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="722.00" y="300.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="722.00" y="324.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="722.00" y="348.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="722.00" y="372.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
<text x="40" y="496" class="legend" text-anchor="start">blue: data · dark yellow: trained numbers · green: result</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="nrn mm1" data-focus="nrn">
      <div class="step-kicker">Step 1 · what is wrong with index notation</div>
      <h4>It grows with the number of features</h4>
<p>With two features you can see the whole sum. With thirty you have to cut it off with an ellipsis, and with a thousand the formula stops telling you anything.</p>
<p><div class="math-display" data-tex="z = x_1w_1 + x_2w_2 + \dots + x_Pw_P + b"></div></p>
    </div>
    <div class="step-panel" data-on="nrn row mm1" data-focus="row">
      <div class="step-kicker">Step 2 · features in a row</div>
      <h4>One object: a row of <span class="math-inline" data-tex="P"></span> numbers</h4>
<p><b>1) x = [<span class="math-inline" data-tex="x_1"></span> <span class="math-inline" data-tex="x_2"></span>].</b> The order is fixed once and for all: the first number is always the area, the second is always the age.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="nrn row col mm1" data-focus="col">
      <div class="step-kicker">Step 3 · weights in a column</div>
      <h4>The same order as the features</h4>
<p><b>2) w = [<span class="math-inline" data-tex="w_1"></span>; <span class="math-inline" data-tex="w_2"></span>].</b> The first row of the column holds the weight of the area, the second the weight of the age. This match is what turns the sum into a single operation.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="row col mul mm1 mm2" data-focus="mul">
      <div class="step-kicker">Step 4 · row times column</div>
      <h4>The inner sizes match</h4>
<p><b>3) <span class="math-inline" data-tex="z = \mathbf{x}\cdot \mathbf{w} + b"></span>.</b> The row runs along the column: elements with the same index are multiplied, and the results are added. This is exactly the same sum as in step 1.</p>
<p><div class="math-display" data-tex="\mathbf{x}\mathbf{w} + b = \sum_{p=1}^{P} x_p w_p + b \qquad [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]"></div></p>
<p>The result has shape <span class="math-inline" data-tex="1 \times  1"></span>, which means it is an ordinary number. The expression will not change with ten features or with a thousand: only the number in the dimension changes.</p>
    </div>
    <div class="step-panel" data-on="mul bat mm2" data-focus="bat">
      <div class="step-kicker">Step 5 · the whole batch at once</div>
      <h4>The rows are stacked on top of each other</h4>
<p>If we put the houses as rows into a matrix <span class="math-inline" data-tex="X"></span>, the same operation makes all the predictions at once. There is still only one column of weights: the model is shared by all the houses.</p>
<p><div class="math-display" data-tex="\begin{gathered}\hat{\mathbf{y}} = X\mathbf{w} + b\\[4pt] [N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="bat mm2" data-focus="bat">
      <div class="step-kicker">Step 6 · why we need this</div>
      <h4>One line of code instead of a loop</h4>
<p>In code this is literally <code>X @ w + b</code>, with no loop over objects and no indices. Linear algebra libraries perform this multiplication orders of magnitude faster than a Python loop.</p>
<p>From here on, all the formulas of the forward and backward pass are written in this form. We will not need the indices anymore.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> matrix notation introduces a convention about shapes, not new math. It computes the same sum, but it does not get longer as features are added, and it processes the whole batch without a single loop. All the formulas in the rest of the article are written this way.
</div>

---

## Part 5. The forward pass for one object

<p>
  The next two parts contain no numbers at all. This is deliberate: while the cells hold symbols, you see how the operation is built rather than the arithmetic. We will plug in the numbers in part 7, using the same diagram and the same order.
</p>

<p>
  Let’s start with one house. The input is a row of two numbers and a column of the same length, the output is one cell. The whole operation fits into the rule “the row runs along the column”.
</p>

<p>Let’s see step by step how a row of features turns into one number.</p>


<div class="stage" id="stageF1" tabindex="0">
  <div class="stage-figure">
<svg id="f1" viewBox="0 0 960 470" role="img" aria-label="The forward pass for one object, in shapes">
  <style>
    #f1 { font-family: Helvetica, Arial, sans-serif; }
    #f1 .lbl { font-size: 16px; fill: #111111; }
    #f1 .cap { font-size: 13px; fill: #5E5850; }
    #f1 .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #f1 .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #f1 .val { font-size: 14px; fill: #111111; }
    #f1 .mm  { font-size: 12px; fill: #5E5850; }
    #f1 .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="f1-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="f1-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="f1-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">shapes and formulas · no values here, they come in part 7</text>
<g data-key="x">
<rect x="60" y="130" width="130" height="46" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="125.0" y1="130" x2="125.0" y2="176" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="40" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="90" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<foreignObject x="60.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="125.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="182" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="234" y="108" width="46" height="90" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="234" y1="153.0" x2="280" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="172" y="79.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="222" y="195.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="234.00" y="108.00" width="46.00" height="45.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="234.00" y="153.00" width="46.00" height="45.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="bb">
<foreignObject x="276" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="328" y="130" width="46" height="46" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="316" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="328.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject></g>
<g data-key="z">
<foreignObject x="370" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="422" y="130" width="46" height="46" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="360" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="410" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat y"></div></foreignObject>
<foreignObject x="422.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject></g>
<g data-key="cell" data-only="1">
<rect x="60" y="130.0" width="130" height="46.0" fill="#C30B0A" opacity="0.12"/>
<rect x="60" y="130.0" width="130" height="46.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="234.0" y="108" width="46.0" height="90" fill="#C30B0A" opacity="0.12"/>
<rect x="234.0" y="108" width="46.0" height="90" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="422.0" y="130.0" width="46.0" height="46.0" fill="#C30B0A" opacity="0.14"/>
<rect x="422.0" y="130.0" width="46.0" height="46.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<text x="264" y="232" class="cap" text-anchor="middle">crimson: the row, the column, and the cell they produce</text>
</g>
<g data-key="cmp" data-only="1">
<foreignObject x="470" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<rect x="522" y="130" width="46" height="46" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="460" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="510" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="y"></div></foreignObject>
<foreignObject x="570" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="622" y="130" width="46" height="46" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="560" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="610" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="r"></div></foreignObject>
<line x1="676" y1="153" x2="716" y2="153" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#f1-arr)"/>
<rect x="730" y="128" width="170" height="62" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="756" y="132.48" width="118" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="\ell = r^2"></div></foreignObject>
<text x="815" y="181" class="cap" text-anchor="middle">one number</text>
<foreignObject x="522.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="622.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r"></div></foreignObject></g>
<g data-key="shp" data-only="1">
<rect x="60" y="280" width="840" height="128" rx="12" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/>
<text x="78" y="306" class="cap" text-anchor="start">SHAPE RULE</text>
<text x="78" y="336" class="val" text-anchor="start">the inner sizes must match and cancel out, the outer ones give the shape of the result</text>
<foreignObject x="78" y="342.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>, with <span data-tex="P = 2"></span>: <span data-tex="[1 \times  2] \cdot  [2 \times  1] = [1 \times  1]"></span></span></div></foreignObject>
<text x="78" y="392" class="val" text-anchor="start">addition and subtraction keep the shape</text>
</g>
<text x="40" y="456" class="legend" text-anchor="start">blue: data · dark yellow: trained numbers · green: result · red: error</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="x mm0" data-focus="x">
      <div class="step-kicker">Step 1 · one object</div>
      <h4>A row of two numbers</h4>
<p>One house is stored as a row: first the area, then the age. Its shape is <span class="math-inline" data-tex="1 \times  P"></span>, in our example <span class="math-inline" data-tex="1 \times  2"></span>.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="x w mm1" data-focus="w">
      <div class="step-kicker">Step 2 · weights</div>
      <h4>A column of the same length</h4>
<p>The weights live separately from the data: they are the same for all houses and change only during training. This is exactly what the dark fill in the diagrams means.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="x w z cell mm2" data-focus="cell">
      <div class="step-kicker">Step 3 · row times column</div>
      <h4>Two products add up into one cell</h4>
<p>The inner sizes <span class="math-inline" data-tex="P = 2"></span> meet and cancel out, leaving <span class="math-inline" data-tex="[1 \times  1]"></span>: after the multiplication one number is left of the house.</p>
<p><div class="math-display" data-tex="\begin{gathered}\mathbf{x}\mathbf{w} = x_1w_1 + x_2w_2\\[4pt] [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]\qquad [1\times 2]\cdot[2\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="x w bb z mm2" data-focus="bb z">
      <div class="step-kicker">Step 4 · bias and the answer</div>
      <h4>The bias is added to the finished number</h4>
<p>The bias is not tied to any feature: it shifts the whole prediction up or down. This is where the forward pass of linear regression ends.</p>
<p><div class="math-display" data-tex="\hat y = \mathbf{x}\mathbf{w} + b"></div></p>
    </div>
    <div class="step-panel" data-on="z cmp mm3 mm4" data-focus="cmp">
      <div class="step-kicker">Step 5 · the miss</div>
      <h4>Subtracting and squaring keep the shape</h4>
<p>The actual price is also a single number, so the subtraction goes cell by cell. The square removes the sign: overestimates and underestimates are penalized equally.</p>
<p><div class="math-display" data-tex="r = \hat y - y, \qquad \ell = r^2"></div></p>
    </div>
    <div class="step-panel" data-on="x w z shp" data-focus="shp">
      <div class="step-kicker">Step 6 · what follows from this</div>
      <h4>The shape of the answer does not depend on the number of features</h4>
<p>However many columns the table has, the product of a row and a column gives one cell. That is why the same line of code works for two features and for two hundred.</p>
<p>Checking shapes is cheaper than any other diagnostic: almost all bugs in linear model code are mixed-up dimensions, and you can catch them on paper in a minute.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<table class="shape-table">
  <tr><th>Symbol</th><th>What it is</th><th>Shape</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{x}"></span></td><td>features of one house</td><td><span class="math-inline" data-tex="1\times P"></span></td><td><span class="math-inline" data-tex="1 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>one weight per feature</td><td><span class="math-inline" data-tex="P\times 1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>bias</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat y = \mathbf{x}\mathbf{w} + b"></span></td><td>prediction</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> the shape of the answer does not depend on the number of features. However many columns the table has, the product of a row and a column gives one cell, so the same line of code works for two features and for two hundred.
</div>

---

## Part 6. The forward pass for a batch

<p>
  There is no need to process houses one at a time: the same operation runs for all rows at once. The matrix <span class="math-inline" data-tex="X"></span> simply stacks the objects on top of each other, the weights stay the same, and the output is a column of predictions as tall as the batch.
</p>

<p>
  We will also take the chain to its end: subtract the actual prices and collapse the residuals into one number. The loss is part of the forward pass, not a separate procedure.
</p>

<div class="callout-blue">
  <strong>Where the shapes do not match literally:</strong> the bias is one number, but we add it to a column <span class="math-inline" data-tex="N\times 1"></span>, in the example <span class="math-inline" data-tex="4\times 1"></span>. It is copied to every row, and in numpy this is done by broadcasting. We will need this spot in the backward pass: there the copying turns into summation. The derivation has no other non-obvious details.
</div>

<p>Let’s see step by step how a batch turns into a loss.</p>


<div class="stage" id="stageFB" tabindex="0">
  <div class="stage-figure">
<svg id="fb" viewBox="0 0 960 490" role="img" aria-label="The forward pass for a batch, in shapes">
  <style>
    #fb { font-family: Helvetica, Arial, sans-serif; }
    #fb .lbl { font-size: 16px; fill: #111111; }
    #fb .cap { font-size: 13px; fill: #5E5850; }
    #fb .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #fb .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #fb .val { font-size: 14px; fill: #111111; }
    #fb .mm  { font-size: 12px; fill: #5E5850; }
    #fb .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fb-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="fb-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="fb-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the same operation for all four houses at once</text>
<g data-key="X">
<rect x="40" y="120" width="110" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="95.0" y1="120" x2="95.0" y2="260" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="155.0" x2="150" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="190.0" x2="150" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="225.0" x2="150" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="35" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P"></div></foreignObject><foreignObject x="35" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject>
<foreignObject x="60" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="40.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="95.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="40.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="95.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="40.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="95.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="40.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="95.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="138" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="188" y="155" width="46" height="70" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="188" y1="190.0" x2="234" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="151" y="112.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1"></div></foreignObject><foreignObject x="151" y="128.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject>
<foreignObject x="176" y="222.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="188.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="188.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="bb">
<foreignObject x="226" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="276" y="173" width="46" height="34" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="264" y="204.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="276.00" y="173.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject></g>
<g data-key="yh">
<foreignObject x="314" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="364" y="120" width="46" height="140" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="364" y1="155.0" x2="410" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="190.0" x2="410" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="225.0" x2="410" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="327" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="327" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="352" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="364.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="364.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="364.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="364.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
<g data-key="y">
<foreignObject x="402" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<rect x="452" y="120" width="46" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="452" y1="155.0" x2="498" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="452" y1="190.0" x2="498" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="452" y1="225.0" x2="498" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="415" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="415" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="440" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
<foreignObject x="452.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject><foreignObject x="452.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject><foreignObject x="452.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject><foreignObject x="452.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
<g data-key="r">
<foreignObject x="490" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="540" y="120" width="46" height="140" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<line x1="540" y1="155.0" x2="586" y2="155.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="540" y1="190.0" x2="586" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="540" y1="225.0" x2="586" y2="225.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="503" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="503" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="528" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\mathbf{r}"></div></foreignObject>
<foreignObject x="540.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{1}"></div></foreignObject><foreignObject x="540.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{2}"></div></foreignObject><foreignObject x="540.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{3}"></div></foreignObject><foreignObject x="540.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="r_{4}"></div></foreignObject></g>
<g data-key="L">
<line x1="594" y1="190" x2="646" y2="190" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fb-arr)"/>
<rect x="660" y="158" width="190" height="66" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="720" y="164.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject>
<text x="755" y="213" class="cap" text-anchor="middle">mean of squares</text>
</g>
<g data-key="row" data-only="1">
<rect x="40" y="155.0" width="110" height="35.0" fill="#C30B0A" opacity="0.12"/>
<rect x="40" y="155.0" width="110" height="35.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="188.0" y="155" width="46.0" height="70" fill="#C30B0A" opacity="0.12"/>
<rect x="188.0" y="155" width="46.0" height="70" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="364.0" y="155.0" width="46.0" height="35.0" fill="#C30B0A" opacity="0.14"/>
<rect x="364.0" y="155.0" width="46.0" height="35.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<foreignObject x="10" y="279.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>the second row of <span data-tex="X"></span> meets the same column <span data-tex="\mathbf{w}"></span></span></div></foreignObject>
</g>
<g data-key="note" data-only="1">
<rect x="60" y="330" width="840" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="78" y="356" class="cap" text-anchor="start">WHERE THE SHAPES DO NOT MATCH LITERALLY</text>
<foreignObject x="78" y="362.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="b"></span> is one number, but it is added to a <span data-tex="4 \times  1"></span> column: it is copied to every row</span></div></foreignObject>
<text x="78" y="410" class="val" text-anchor="start">in the backward pass this copying turns into summation</text>
</g>
<text x="40" y="470" class="legend" text-anchor="start">blue: data · dark yellow: trained numbers · green: predictions · red: error</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="X mm0" data-focus="X">
      <div class="step-kicker">Step 1 · the batch</div>
      <h4>The houses are stacked on top of each other</h4>
<p>There are as many rows as houses and as many columns as features. The order of the columns is the same as it was for one object.</p>
<p><div class="math-display" data-tex="X \in \mathbb{R}^{N\times P}\quad(4\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="X w mm1" data-focus="w">
      <div class="step-kicker">Step 2 · the same weights</div>
      <h4>One model for the whole batch</h4>
<p>The weights are not copied across rows: there is exactly one column <span class="math-inline" data-tex="\mathbf{w}"></span>. That is why training on a batch looks for a shared pattern and does not fit each house separately.</p>
    </div>
    <div class="step-panel" data-on="X w yh row mm2" data-focus="row">
      <div class="step-kicker">Step 3 · row by row</div>
      <h4>Each row of <span class="math-inline" data-tex="X"></span> gives its own cell of <span class="math-inline" data-tex="\hat{\mathbf{y}}"></span></h4>
<p>This is the same forward pass for one object, repeated four times. The inner sizes <span class="math-inline" data-tex="P = 2"></span> match, so the result is a column of height <span class="math-inline" data-tex="N = 4"></span>.</p>
<p><div class="math-display" data-tex="[N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb yh note mm2" data-focus="bb note">
      <div class="step-kicker">Step 4 · bias</div>
      <h4>One number is added to all the rows</h4>
<p>Formally this is <span class="math-inline" data-tex="b\mathbf{1}_N"></span>, a column of <span class="math-inline" data-tex="N"></span> identical values. In code, broadcasting does the same thing, and this is the only place in the whole forward pass where the shapes do not match literally.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b\mathbf{1}_N"></div></p>
    </div>
    <div class="step-panel" data-on="yh y r mm3" data-focus="r">
      <div class="step-kicker">Step 5 · residuals</div>
      <h4>Subtraction cell by cell</h4>
<p>The shapes match literally, so the subtraction is elementwise. The sign reads directly: minus means the model underestimated the price, plus means it overestimated it.</p>
<p><div class="math-display" data-tex="\mathbf{r} = \hat{\mathbf{y}} - \mathbf{y} \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="r L mm4" data-focus="L">
      <div class="step-kicker">Step 6 · loss</div>
      <h4>The column collapses into a scalar</h4>
<p>The square removes the sign and punishes large misses more, and dividing by <span class="math-inline" data-tex="N"></span> makes the loss comparable between batches of different sizes.</p>
<p><div class="math-display" data-tex="\begin{gathered}L = \frac{1}{N}\mathbf{r}^\top\mathbf{r}\\[4pt] [1\times N]\cdot[N\times 1] \rightarrow [1\times 1]\qquad [1\times 4]\cdot[4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


<table class="shape-table">
  <tr><th>Symbol</th><th>What it is</th><th>Shape</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="X"></span></td><td>features of the batch</td><td><span class="math-inline" data-tex="N \times  P"></span></td><td><span class="math-inline" data-tex="4 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>weights, one per feature</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>bias, copied to every row</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}},\  \mathbf{y},\  \mathbf{r}"></span></td><td>predictions, prices, residuals</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="L"></span></td><td>loss</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> a batch adds no new operations. It only adds the object axis, which runs through the whole chain: <span class="math-inline" data-tex="N = 4"></span> rows at the input, <span class="math-inline" data-tex="N = 4"></span> residuals at the output, and only the last step collapses them into a scalar. The feature axis <span class="math-inline" data-tex="P = 2"></span> disappears at the very first multiplication by <span class="math-inline" data-tex="\mathbf{w}"></span>.
</div>

---

## Part 7. Plugging in the numbers

<p>
  The diagram is the same as in part 6, and so are the cells. One thing changes: instead of symbols we see the numbers of our four houses, and every step can be checked on a calculator.
</p>

<pre><code>def forward(X, w, b, y):
    yhat = X @ w + b          # [4,2]·[2,1] → [4,1]
    r    = yhat - y           # elementwise
    L    = (r ** 2).mean()    # one number
    return yhat, r, L</code></pre>

<p>Let’s see step by step what numbers come out of the forward pass.</p>


<div class="stage" id="stageFX" tabindex="0">
  <div class="stage-figure">
<svg id="fx" viewBox="0 0 960 410" role="img" aria-label="The forward pass for a batch with the numbers plugged in">
  <style>
    #fx { font-family: Helvetica, Arial, sans-serif; }
    #fx .lbl { font-size: 16px; fill: #111111; }
    #fx .cap { font-size: 13px; fill: #5E5850; }
    #fx .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #fx .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #fx .val { font-size: 14px; fill: #111111; }
    #fx .mm  { font-size: 12px; fill: #5E5850; }
    #fx .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="fx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="fx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="fx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the same diagram as in part 6 · the red frame marks what we compute by hand</text>
<g data-key="X">
<rect x="64" y="104" width="130" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="129.0" y1="104" x2="129.0" y2="236" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="64" y1="137.0" x2="194" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="64" y1="170.0" x2="194" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="64" y1="203.0" x2="194" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="96.5" y="125.5" text-anchor="middle" font-size="14" fill="#111111">4.0</text>
<text x="161.5" y="125.5" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<text x="96.5" y="158.5" text-anchor="middle" font-size="14" fill="#111111">8.0</text>
<text x="161.5" y="158.5" text-anchor="middle" font-size="14" fill="#111111">1.0</text>
<text x="96.5" y="191.5" text-anchor="middle" font-size="14" fill="#111111">6.0</text>
<text x="161.5" y="191.5" text-anchor="middle" font-size="14" fill="#111111">4.0</text>
<text x="96.5" y="224.5" text-anchor="middle" font-size="14" fill="#111111">10.0</text>
<text x="161.5" y="224.5" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<foreignObject x="44" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P=4\times 2"></div></foreignObject>
<foreignObject x="94" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
</g>
<g data-key="w">
<foreignObject x="200" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="256" y="126" width="62" height="88" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="256" y1="170.0" x2="318" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="287.0" y="153.0" text-anchor="middle" font-size="14" fill="#111111">0.7</text>
<text x="287.0" y="197.0" text-anchor="middle" font-size="14" fill="#111111">−0.2</text>
<foreignObject x="202" y="97.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="252" y="211.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="bb">
<foreignObject x="324" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="380" y="156" width="56" height="34" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<text x="408.0" y="178.0" text-anchor="middle" font-size="14" fill="#111111">1.0</text>
<foreignObject x="373" y="187.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
</g>
<g data-key="yh">
<foreignObject x="442" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="500" y="104" width="62" height="132" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="500" y1="137.0" x2="562" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="500" y1="170.0" x2="562" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="500" y1="203.0" x2="562" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="531.0" y="125.5" text-anchor="middle" font-size="14" fill="#111111">3.4</text>
<text x="531.0" y="158.5" text-anchor="middle" font-size="14" fill="#111111">6.4</text>
<text x="531.0" y="191.5" text-anchor="middle" font-size="14" fill="#111111">4.4</text>
<text x="531.0" y="224.5" text-anchor="middle" font-size="14" fill="#111111">7.6</text>
<foreignObject x="446" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="496" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="y">
<foreignObject x="566" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<rect x="624" y="104" width="68" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="624" y1="137.0" x2="692" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="624" y1="170.0" x2="692" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="624" y1="203.0" x2="692" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="658.0" y="125.5" text-anchor="middle" font-size="14" fill="#111111">4.14</text>
<text x="658.0" y="158.5" text-anchor="middle" font-size="14" fill="#111111">7.85</text>
<text x="658.0" y="191.5" text-anchor="middle" font-size="14" fill="#111111">4.90</text>
<text x="658.0" y="224.5" text-anchor="middle" font-size="14" fill="#111111">9.55</text>
<foreignObject x="573" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="623" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
</g>
<g data-key="r">
<foreignObject x="698" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="756" y="104" width="74" height="132" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="756" y1="137.0" x2="830" y2="137.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="756" y1="170.0" x2="830" y2="170.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="756" y1="203.0" x2="830" y2="203.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="793.0" y="125.5" text-anchor="middle" font-size="14" fill="#111111">−0.74</text>
<text x="793.0" y="158.5" text-anchor="middle" font-size="14" fill="#111111">−1.45</text>
<text x="793.0" y="191.5" text-anchor="middle" font-size="14" fill="#111111">−0.50</text>
<text x="793.0" y="224.5" text-anchor="middle" font-size="14" fill="#111111">−1.95</text>
<foreignObject x="708" y="75.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="758" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\mathbf{r}"></div></foreignObject>
</g>
<g data-key="hl" data-only="1">
<rect x="64" y="104.0" width="130" height="33.0" fill="#C30B0A" opacity="0.12"/>
<rect x="64" y="104.0" width="130" height="33.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="256.0" y="126" width="62.0" height="88" fill="#C30B0A" opacity="0.12"/>
<rect x="256.0" y="126" width="62.0" height="88" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="500.0" y="104.0" width="62.0" height="33.0" fill="#C30B0A" opacity="0.14"/>
<rect x="500.0" y="104.0" width="62.0" height="33.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="L" data-only="1">
<line x1="560" y1="300" x2="616" y2="300" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fx-arr)"/>
<rect x="630" y="270" width="190" height="62" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<text x="725" y="301" text-anchor="middle" font-size="17" fill="#111111" font-weight="700">1.6757</text>
<text x="725" y="323" class="cap" text-anchor="middle">batch loss</text>
<text x="300" y="300" class="cap" text-anchor="middle">the sum of four squares divided by four</text>
</g>
<text x="40" y="396" class="legend" text-anchor="start">all numbers are exact: the features have one decimal place, the prices have two</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="X mm0" data-focus="X">
      <div class="step-kicker">Step 1 · data</div>
      <h4>Four houses and two features</h4>
<p><b>Given.</b> Four houses: 40 m² and 20 years old, 80 m² and 10 years old, 60 m² and 40 years old, 100 m² and 20 years old.</p>
<p><div class="math-display" data-tex="X = \begin{bmatrix}4.0 &amp; 2.0\\8.0 &amp; 1.0\\6.0 &amp; 4.0\\10.0 &amp; 2.0\end{bmatrix} \in \mathbb{R}^{4\times 2}"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb mm1" data-focus="w bb">
      <div class="step-kicker">Step 2 · weights</div>
      <h4>The weights are a guess, not fitted yet</h4>
<p><b>Current weights.</b> For now this is just a reasonable guess: 0.7 million per ten square meters and minus 0.2 million per ten years of age, plus a base price of one million.</p>
<p><div class="math-display" data-tex="\mathbf{w} = (0.7;\ -0.2)^\top \in \mathbb{R}^{2\times 1}, \qquad b = 1.0"></div></p>
    </div>
    <div class="step-panel" data-on="X w hl mm2" data-focus="hl">
      <div class="step-kicker">Step 3 · row times column</div>
      <h4>Two products for the first house</h4>
<p><b>First row.</b> Crimson marks exactly what takes part: the first row of <span class="math-inline" data-tex="X"></span>, the whole column <span class="math-inline" data-tex="\mathbf{w}"></span>, and the cell where the result goes.</p>
<p><div class="math-display" data-tex="4.0\cdot 0.7 + 2.0\cdot(-0.2) = 2.8 - 0.4 = 2.4"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb yh mm2" data-focus="yh">
      <div class="step-kicker">Step 4 · bias</div>
      <h4>The first house is valued at 3.4 million</h4>
<p><b>Plus the bias.</b> The same value, one, is added to all four rows.</p>
<p><div class="math-display" data-tex="\hat y_1 = 2.4 + 1.0 = 3.4"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb yh mm2" data-focus="yh">
      <div class="step-kicker">Step 5 · the other rows</div>
      <h4>The same two operations three more times</h4>
<p><b>The other three rows.</b> They are computed in exactly the same way: the same two multiplications and the same bias added.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} = (3.4;\ 6.4;\ 4.4;\ 7.6)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="yh y r mm3" data-focus="r">
      <div class="step-kicker">Step 6 · residuals</div>
      <h4>All four predictions are too low</h4>
<p><b>Comparing with the truth.</b> The actual prices are 4.14; 7.85; 4.90 and 9.55 million. The model underestimated all four houses: the starting weight of the area, 0.7, is below 0.875, the value that training will reach.</p>
<p><div class="math-display" data-tex="\mathbf{r} = (-0.74;\ -1.45;\ -0.50;\ -1.95)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="r L mm4" data-focus="L">
      <div class="step-kicker">Step 7 · loss</div>
      <h4>One number instead of four</h4>
<p><b>Loss.</b> The squared residuals: 0.5476; 2.1025; 0.2500 and 3.8025.</p>
<p><div class="math-display" data-tex="L = \tfrac{1}{4}(0.5476 + 2.1025 + 0.2500 + 3.8025) = 1.6757"></div></p>
<p>On its own, 1.6757 says nothing. It will make sense in part 11, when this number becomes 0.1704 after a single training step.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout-red">
  <strong>Careful with “the model almost got it”:</strong> a prediction of 3.4 for an actual price of 4.14 does not look that bad, but the impression is misleading. A miss of 0.74 million on a house worth 4.14 is an error of 18 %. You cannot judge by one row at all: that is what the loss is for, it turns all four misses into one number.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the forward pass has no operation harder than multiplication and addition. All four predictions come from the same two weights and bias, and they differ only because the rows of <span class="math-inline" data-tex="X"></span> differ.
</div>

---

## Part 8. The backward pass on a graph: the chain rule

<p>
  The forward pass told us what the model predicts. The backward pass answers a different question: if we increase one of the three parameters by a tiny amount, will the loss go up or down, and how fast? The derivative gives the answer, and we take it link by link.
</p>

<p>
  It is convenient to view the computation as a graph: circles are quantities, arrows are operations. The forward pass follows the arrows from left to right, the backward pass goes against them and picks up a local derivative on each one.
</p>

<div class="callout-blue">
  <strong>What a local derivative is:</strong> it depends only on the operation sitting on the arrow and knows nothing about the rest of the graph. For addition the derivative is one, for multiplying a weight by <span class="math-inline" data-tex="x_1"></span> it is <span class="math-inline" data-tex="x_1"></span>, and for the squared difference <span class="math-inline" data-tex="(\hat y - y)^2"></span> it is twice the difference, <span class="math-inline" data-tex="2(\hat y - y)"></span>. This is why the backward pass can be assembled from ready-made pieces without deriving everything again each time.
</div>

<p>Let’s see step by step how the gradient travels from the loss to the weights.</p>


<div class="stage" id="stageBG" tabindex="0">
  <div class="stage-figure">
<svg id="bg" viewBox="0 0 960 628" role="img" aria-label="The backward pass on a graph: the error signal flows from right to left">
  <style>
    #bg { font-family: Helvetica, Arial, sans-serif; }
    #bg .lbl { font-size: 16px; fill: #111111; }
    #bg .cap { font-size: 13px; fill: #5E5850; }
    #bg .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #bg .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bg .val { font-size: 14px; fill: #111111; }
    #bg .mm  { font-size: 12px; fill: #5E5850; }
    #bg .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bg-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="bg-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bg-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="bg-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker>
    <marker id="bg-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>

<text x="480" y="62" class="cap" text-anchor="middle">numbers are computed forward, derivatives backward</text>
<g data-key="fw"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>bias</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>area</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>age</span></div></foreignObject><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>sum</span></div></foreignObject><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="440" y="207" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>prediction</span></div></foreignObject><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="620" y="202" width="120" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="(\,\cdot - y)^2"></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>actual price</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#bg-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>loss</span></div></foreignObject></g>
<g data-key="loc" data-only="1"><foreignObject x="82.3702" y="156.403" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="90" y="240" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="76.4359" y="274.917" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="430" y="251" width="60" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="595" y="252" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="2(\hat y - y)"></div></foreignObject></g>
<g data-key="val" data-only="1"><foreignObject x="80" y="401" width="800" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\text{first house:}\quad x_1 = 4.0,\quad x_2 = 2.0,\quad \hat y = 3.4,\quad y = 4.14"></div></foreignObject></g>
<g data-key="b1" data-only="1"><line x1="750.0" y1="246.0" x2="610.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="587" y="273" width="186" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="587" y="273" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="2(\hat y - y) = -1.48"></div></foreignObject></g>
<g data-key="b2" data-only="1"><line x1="530.0" y1="246.0" x2="390.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="367" y="273" width="186" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="367" y="273" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="2(\hat y - y)\cdot 1 = -1.48"></div></foreignObject></g>
<g data-key="b3" data-only="1"><line x1="309.1" y1="228.0" x2="210.3" y2="181.8" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><line x1="310.0" y1="246.0" x2="215.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = 2(\hat y - y)\,x_1 = -1.48\cdot 4.0 = -5.92"></div></foreignObject><rect x="60" y="492" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="484" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_2} = 2(\hat y - y)\,x_2 = -1.48\cdot 2.0 = -2.96"></div></foreignObject></g>
<g data-key="b4" data-only="1"><line x1="309.1" y1="242.0" x2="131.6" y2="325.1" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="546" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="538" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial b} = 2(\hat y - y)\cdot 1 = -1.48"></div></foreignObject></g>
<g data-key="ch" data-only="1"><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = \dfrac{\partial\ell}{\partial\hat y}\cdot\dfrac{\partial\hat y}{\partial z}\cdot\dfrac{\partial z}{\partial w_1} = 2(\hat y - y)\cdot 1\cdot x_1"></div></foreignObject></g>
<text x="40" y="614" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">gray arrows: forward pass · red arrows and labels: backward pass, with derivatives on them</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="fw" data-focus="fw">
      <div class="step-kicker">Step 1 · the computation graph</div>
      <h4>First, write down what depends on what</h4>
<p>The circles on the left hold the features and the bias, and the arrows from the features are labeled with weights. Each arrow is one operation: a feature is multiplied by its weight, everything is added in the summing node, that gives the prediction, and the prediction and the actual price give the loss.</p>
<p>The features and the price come from the data and are not trained. Three numbers are trained: <span class="math-inline" data-tex="w_1"></span> and <span class="math-inline" data-tex="w_2"></span> on the arrows and <span class="math-inline" data-tex="b"></span> in a circle, and these are the ones we need derivatives for.</p>
    </div>
    <div class="step-panel" data-on="fw" data-focus="fw">
      <div class="step-kicker">Step 2 · what we are asking</div>
      <h4>How sensitive the loss is to each weight</h4>
<p>The derivative <span class="math-inline" data-tex="\partial \ell/\partial w_1"></span> tells us this: if we increase <span class="math-inline" data-tex="w_1"></span> slightly, will the loss go up or down, and how fast.</p>
<p>There is no need to differentiate the whole chain at once: we take it apart link by link.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial w_1} = \;?"></div></p>
    </div>
    <div class="step-panel" data-on="fw loc" data-focus="loc">
      <div class="step-kicker">Step 3 · local derivatives</div>
      <h4>Each arrow has its own, and they are all simple</h4>
<p>A local derivative depends only on the operation sitting on the arrow. Its values are shown in red under the arrows. The loss is the squared difference, so its derivative with respect to the prediction is twice the difference.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial \hat y} = \frac{\partial}{\partial \hat y}(\hat y - y)^2 = 2(\hat y - y), \qquad \frac{\partial \hat y}{\partial z} = 1, \qquad \frac{\partial z}{\partial w_p} = x_p, \qquad \frac{\partial z}{\partial b} = 1"></div></p>
    </div>
    <div class="step-panel" data-on="fw loc val b1" data-focus="b1">
      <div class="step-kicker">Step 4 · the flow starts</div>
      <h4>From the loss, <span class="math-inline" data-tex="2(\hat y - y)"></span> arrives at the prediction</h4>
<p>The backward pass starts at the rightmost node and goes against the arrows. The first thing it carries is the derivative of the loss with respect to the prediction.</p>
<p>For the first house the prediction is 3.4 and the price is 4.14: the model underestimated the price by 0.74 million, and what arrives here is 2(3.4 − 4.14) = −1.48. The sign is kept along the rest of the chain.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2" data-focus="b2">
      <div class="step-kicker">Step 5 · through the summing node</div>
      <h4>The factor is one, the value does not change</h4>
<p>In linear regression the prediction is the same as the sum, so the signal passes this stretch without loss: <span class="math-inline" data-tex="2(\hat y - y) \cdot  1 = 2(\hat y - y)"></span>.</p>
<p>Logistic regression would have the derivative of the sigmoid here, and a neuron would have the ReLU mask, so the signal would weaken or become zero. That is why the linear model has the shortest backward pass of all.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3" data-focus="b3">
      <div class="step-kicker">Step 6 · into the weights</div>
      <h4>Multiply by the feature and arrive at <span class="math-inline" data-tex="w_1"></span> and <span class="math-inline" data-tex="w_2"></span></h4>
<p>Here the paths split. The signal reaches the weight of the area multiplied by the area, and the weight of the age multiplied by the age. The common factor <span class="math-inline" data-tex="2(\hat y - y)"></span> is the same for both.</p>
<p>This shows why it helps to bring features to the same scale: if one of them is thirty times larger, its gradient will be thirty times larger too, even if it matters just as much.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3 b4" data-focus="b4">
      <div class="step-kicker">Step 7 · into the bias</div>
      <h4>The last factor is one</h4>
<p>The bias has no feature of its own: it enters the sum with a coefficient of 1. So its derivative is the error signal itself.</p>
    </div>
    <div class="step-panel" data-on="fw loc ch" data-focus="ch">
      <div class="step-kicker">Step 8 · the whole chain</div>
      <h4>Three factors along one path</h4>
<p>There is exactly one path from the loss to <span class="math-inline" data-tex="w_1"></span>, so there is only one term. Multiply what was on each arrow and you get the finished formula.</p>
<p>If there are several paths, as in a network with hidden layers, the derivatives along them are added. Backpropagation has no other rules.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the chain rule is the only tool of the backward pass. What remains is to carefully multiply the local derivatives along the path and, if there are several paths, add up the results.
</div>

---

## Part 9. The backward pass in matrix form

<p>
  The formulas in part 8 are written for one house and one weight. For a batch we do not need to derive them again: it is enough to collect the same derivatives into matrices while keeping an eye on the shapes.
</p>

<p>
  The weight <span class="math-inline" data-tex="w_1"></span> affects all <span class="math-inline" data-tex="N"></span> predictions at once, so the contributions add up over the objects. This is the chain rule for a function of several variables:
</p>

<div class="math-display" data-tex="\frac{\partial L}{\partial w_p} = \sum_{n=1}^{N} \frac{\partial L}{\partial \hat y_n}\cdot\frac{\partial \hat y_n}{\partial w_p} = \sum_{n=1}^{N} \frac{2}{N}(\hat y_n - y_n)\,x_{np}"></div>

<p>
  The sum of products over the object index is exactly one cell of a matrix product in which the object axis is on the inside. This gives both final formulas:
</p>

<div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{P\times 1}\quad(2\times 1)\\[6pt] \frac{\partial L}{\partial b} = \frac{2}{N}\sum_{n=1}^{N} (\hat y_n - y_n) \in \mathbb{R}^{1\times 1}\end{gathered}"></div>

<div class="callout-blue">
  <strong>Where the sum in the bias gradient came from:</strong> in the forward pass <span class="math-inline" data-tex="b"></span> was copied to every row of the batch. Each copy received its own derivative, and since the number itself is one, all the copies have to be added up. The rule is general: copying forward turns into summation backward, and in networks with broadcasting you meet it in every layer.
</div>

<p>Let’s see step by step what this rule looks like on the matrices themselves.</p>


<div class="stage" id="stageBM" tabindex="0">
  <div class="stage-figure">
<svg id="bm" viewBox="0 0 960 450" role="img" aria-label="Batch gradients in matrix form">
  <style>
    #bm { font-family: Helvetica, Arial, sans-serif; }
    #bm .lbl { font-size: 16px; fill: #111111; }
    #bm .cap { font-size: 13px; fill: #5E5850; }
    #bm .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #bm .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bm .val { font-size: 14px; fill: #111111; }
    #bm .mm  { font-size: 12px; fill: #5E5850; }
    #bm .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bm-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="bm-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bm-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the same derivatives collected into matrices</text>
<g data-key="r">
<rect x="60" y="100" width="46" height="120" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<line x1="60" y1="130.0" x2="106" y2="130.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="160.0" x2="106" y2="160.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="190.0" x2="106" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="-2" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="23" y="223.88" width="120" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="110" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="132.5" y="134.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{2}{N}"></div></foreignObject>
<foreignObject x="176" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<foreignObject x="60.00" y="100.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{1} - y_{1}"></div></foreignObject><foreignObject x="60.00" y="130.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{2} - y_{2}"></div></foreignObject><foreignObject x="60.00" y="160.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{3} - y_{3}"></div></foreignObject><foreignObject x="60.00" y="190.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{4} - y_{4}"></div></foreignObject></g>
<g data-key="sig">
<rect x="230" y="100" width="46" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="230" y1="130.0" x2="276" y2="130.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="230" y1="160.0" x2="276" y2="160.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="230" y1="190.0" x2="276" y2="190.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="168" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="200.5" y="217.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="230.00" y="100.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{1}}"></div></foreignObject><foreignObject x="230.00" y="130.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{2}}"></div></foreignObject><foreignObject x="230.00" y="160.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{3}}"></div></foreignObject><foreignObject x="230.00" y="190.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{4}}"></div></foreignObject></g>
<g data-key="XT" transform="translate(40 0)">
<path d="M 213 252 C 218 285 250 300 285 300" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bm-arw)"/>

<rect x="60" y="288" width="180" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="105.0" y1="288" x2="105.0" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="150.0" y1="288" x2="150.0" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="195.0" y1="288" x2="195.0" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="322.0" x2="240" y2="322.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="65" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="115" y="353.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
<foreignObject x="60.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="105.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="150.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="195.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="60.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="105.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="150.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="195.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="sig2" transform="translate(40 0)">
<foreignObject x="236" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="292" y="262" width="46" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="292" y1="292.0" x2="338" y2="292.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="322.0" x2="338" y2="322.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="352.0" x2="338" y2="352.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="230" y="233.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="262.5" y="379.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="292.00" y="262.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{1}}"></div></foreignObject><foreignObject x="292.00" y="292.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{2}}"></div></foreignObject><foreignObject x="292.00" y="322.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{3}}"></div></foreignObject><foreignObject x="292.00" y="352.00" width="46.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial \hat y_{4}}"></div></foreignObject></g>
<g data-key="nab" transform="translate(40 0)">
<foreignObject x="340" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="396" y="288" width="46" height="68" rx="2" fill="#D83BB9" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="396" y1="322.0" x2="442" y2="322.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="334" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="379.5" y="353.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
<foreignObject x="396.00" y="288.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{1}}"></div></foreignObject><foreignObject x="396.00" y="322.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{2}}"></div></foreignObject></g>
<g data-key="bias" data-only="1">
<rect x="520" y="262" width="400" height="120" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="538" y="288" class="cap" text-anchor="start">BIAS GRADIENT</text>
<foreignObject x="538" y="298.16" width="402" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="\partial L/\partial b"></span> = the sum of all cells of <span data-tex="\partial L/\partial \hat{\mathbf{y}}"></span></span></div></foreignObject>
<text x="538" y="350" class="cap" text-anchor="start">copying forward → summation backward</text>
</g>
<g data-key="rule" data-only="1">
<rect x="520" y="100" width="400" height="120" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="538" y="126" class="cap" text-anchor="start">CHECKING RULE</text>
<foreignObject x="538" y="134.16" width="391" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\mathbf{w}:\ P\times 1=2\times 1\ \rightarrow\ \nabla_{\mathbf{w}}L:\ P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="538" y="162.16" width="417" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b:\ 1\times 1\ \rightarrow\ \partial L/\partial b:\ 1\times 1"></div></foreignObject>
<text x="538" y="208" class="cap" text-anchor="start">if the shapes do not agree, the derivation is wrong</text>
</g>
<text x="40" y="436" class="legend" text-anchor="start">red: everything related to the error and the gradient · blue: data</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r mm3" data-focus="r">
      <div class="step-kicker">Step 1 · where the backward pass starts</div>
      <h4>All we need is the column of residuals</h4>
<p>The forward pass has already computed the difference between the predictions and the actual prices, so nothing has to be computed again.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">Step 2 · the error signal</div>
      <h4>The derivative of the loss with respect to each prediction</h4>
<p>The square gives a factor of 2, and the averaging gives division by <span class="math-inline" data-tex="N"></span>. The shape does not change: there are as many derivatives as there were predictions.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \hat{\mathbf{y}}} = \frac{2}{N}(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">Step 3 · where the transpose comes from</div>
      <h4>We need to collapse the object axis, not the feature axis</h4>
<p>The error signal has height <span class="math-inline" data-tex="N"></span>, the number of houses. The weight gradient must have height <span class="math-inline" data-tex="P"></span>, the number of features. Only a matrix with <span class="math-inline" data-tex="N"></span> in its columns can collapse <span class="math-inline" data-tex="N"></span>, and that is <span class="math-inline" data-tex="X^\top"></span>.</p>
<p>A row of <span class="math-inline" data-tex="X^\top"></span> has a direct meaning: it is one feature for all the houses at once.</p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">Step 4 · the weight gradient</div>
      <h4>The shapes agree, and the result is a <span class="math-inline" data-tex="2 \times  1"></span> column</h4>
<p>Each cell of the result is a sum over all the houses: the feature times the error signal of that house. This is exactly what we got on the graph, but for the whole batch at once.</p>
<p><div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})\\[4pt] [P\times N]\cdot[N\times 1] \rightarrow [P\times 1]\qquad [2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">Step 5 · the bias gradient</div>
      <h4>The bias enters every row with a coefficient of one</h4>
<p>So there are no features to weight by, and what remains is just the sum of the error signals. In the forward pass <span class="math-inline" data-tex="b"></span> was copied to every row, here that copying turned into summation, and it always works this way.</p>
<p><div class="math-display" data-tex="\begin{gathered}\frac{\partial L}{\partial b} = \frac{2}{N}\sum_{n=1}^{N} (\hat y_n - y_n)\\[4pt] [1\times N]\cdot[N\times 1] \rightarrow [1\times 1]\qquad [1\times 4]\cdot[4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="nab bias rule" data-focus="rule">
      <div class="step-kicker">Step 6 · how to check yourself</div>
      <h4>The gradient has the same shape as the parameter</h4>
<p>There are two checks. First: the inner sizes match in every product. Second: the shape of the gradient equals the shape of the parameter, which is <span class="math-inline" data-tex="P \times  1"></span> <span class="math-inline" data-tex="(2 \times  1)"></span> for the weights and <span class="math-inline" data-tex="1 \times  1"></span> for the bias. If the weight gradient came out with shape <span class="math-inline" data-tex="N \times  1"></span> <span class="math-inline" data-tex="(4 \times  1)"></span> or <span class="math-inline" data-tex="1 \times  P"></span> <span class="math-inline" data-tex="(1 \times  2)"></span>, you cannot subtract it from <span class="math-inline" data-tex="\mathbf{w}"></span>, and the mistake is in the derivative.</p>
<p>The whole backward pass of linear regression is one multiplication of a matrix by a column and one summation of that same column.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>


<table class="shape-table">
  <tr><th>Symbol</th><th>What it is</th><th>Shape</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></td><td>difference between predictions and prices</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial \hat{\mathbf{y}}"></span></td><td>error signal, the shape does not change</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="X^\top"></span></td><td>features turned on their side</td><td><span class="math-inline" data-tex="P \times  N"></span></td><td><span class="math-inline" data-tex="2 \times  4"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}}L"></span></td><td>weight gradient</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial b"></span></td><td>bias gradient</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> a gradient always has the shape of what we differentiated with respect to. <span class="math-inline" data-tex="\mathbf{w}"></span> has shape <span class="math-inline" data-tex="P\times 1"></span> (in the example <span class="math-inline" data-tex="2\times 1"></span>), and so does its gradient; <span class="math-inline" data-tex="b"></span> is a number, and its derivative is a number too. If the shapes do not agree, the mistake is in the derivation, not in the data.
</div>

---

## Part 10. Plugging numbers into the backward pass

<p>
  All the quantities were already computed in part 7. The column of differences <span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span> is ready, the feature matrix has not changed, and there is nothing to compute again: the backward pass reuses all the results of the forward pass.
</p>

<pre><code>def backward(X, yhat, y):
    g  = 2 / len(y) * (yhat - y)   # error signal, [4,1]
    dw = X.T @ g                   # [2,4]·[4,1] → [2,1]
    db = g.sum()                   # one number
    return dw, db</code></pre>

<p>Let’s see step by step what numbers come out on the way back.</p>


<div class="stage" id="stageBX" tabindex="0">
  <div class="stage-figure">
<svg id="bx" viewBox="0 0 960 430" role="img" aria-label="The backward pass in numbers and the gradient check">
  <style>
    #bx { font-family: Helvetica, Arial, sans-serif; }
    #bx .lbl { font-size: 16px; fill: #111111; }
    #bx .cap { font-size: 13px; fill: #5E5850; }
    #bx .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #bx .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #bx .val { font-size: 14px; fill: #111111; }
    #bx .mm  { font-size: 12px; fill: #5E5850; }
    #bx .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="bx-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="bx-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="bx-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the backward pass starts with the same column the forward pass ended with</text>
<g data-key="r">
<rect x="70" y="96" width="74" height="104" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="70" y1="122.0" x2="144" y2="122.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="148.0" x2="144" y2="148.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="174.0" x2="144" y2="174.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="107.0" y="114.0" text-anchor="middle" font-size="14" fill="#111111">−0.74</text>
<text x="107.0" y="140.0" text-anchor="middle" font-size="14" fill="#111111">−1.45</text>
<text x="107.0" y="166.0" text-anchor="middle" font-size="14" fill="#111111">−0.50</text>
<text x="107.0" y="192.0" text-anchor="middle" font-size="14" fill="#111111">−1.95</text>
<foreignObject x="22" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="47" y="203.88" width="120" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="156" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="176.5" y="118.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{2}{4}"></div></foreignObject>
<foreignObject x="220" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
</g>
<g data-key="sig">
<rect x="280" y="96" width="84" height="104" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="280" y1="122.0" x2="364" y2="122.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="148.0" x2="364" y2="148.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="174.0" x2="364" y2="174.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="322.0" y="114.0" text-anchor="middle" font-size="14" fill="#111111">−0.37</text>
<text x="322.0" y="140.0" text-anchor="middle" font-size="14" fill="#111111">−0.725</text>
<text x="322.0" y="166.0" text-anchor="middle" font-size="14" fill="#111111">−0.25</text>
<text x="322.0" y="192.0" text-anchor="middle" font-size="14" fill="#111111">−0.975</text>
<foreignObject x="237" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="269.5" y="197.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="XT">
<path d="M 320 218 C 320 246 340 240 372 262" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bx-arw)"/>
<text x="400" y="232" class="cap" text-anchor="start">the same column</text>
<rect x="70" y="280" width="200" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="120.0" y1="280" x2="120.0" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="170.0" y1="280" x2="170.0" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="220.0" y1="280" x2="220.0" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="314.0" x2="270" y2="314.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="95.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">4.0</text>
<text x="145.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">8.0</text>
<text x="195.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">6.0</text>
<text x="245.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">10.0</text>
<text x="95.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<text x="145.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">1.0</text>
<text x="195.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">4.0</text>
<text x="245.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<foreignObject x="85" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="135" y="345.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
</g>
<g data-key="sig2">
<foreignObject x="270" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="336" y="258" width="84" height="112" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="336" y1="286.0" x2="420" y2="286.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="314.0" x2="420" y2="314.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="342.0" x2="420" y2="342.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="378.0" y="277.0" text-anchor="middle" font-size="14" fill="#111111">−0.37</text>
<text x="378.0" y="305.0" text-anchor="middle" font-size="14" fill="#111111">−0.725</text>
<text x="378.0" y="333.0" text-anchor="middle" font-size="14" fill="#111111">−0.25</text>
<text x="378.0" y="361.0" text-anchor="middle" font-size="14" fill="#111111">−0.975</text>
<foreignObject x="325.5" y="367.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="nab">
<foreignObject x="426" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="492" y="280" width="94" height="68" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="492" y1="314.0" x2="586" y2="314.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="539.0" y="302.0" text-anchor="middle" font-size="14" fill="#111111">−18.53</text>
<text x="539.0" y="336.0" text-anchor="middle" font-size="14" fill="#111111">−4.415</text>
<foreignObject x="454" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="499.5" y="345.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="hl" data-only="1">
<rect x="70" y="280.0" width="200" height="34.0" fill="#C30B0A" opacity="0.12"/>
<rect x="70" y="280.0" width="200" height="34.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="336.0" y="258" width="84.0" height="112" fill="#C30B0A" opacity="0.12"/>
<rect x="336.0" y="258" width="84.0" height="112" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="492.0" y="280.0" width="94.0" height="34.0" fill="#C30B0A" opacity="0.14"/>
<rect x="492.0" y="280.0" width="94.0" height="34.0" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="bias" data-only="1">
<rect x="646" y="258" width="274" height="112" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="664" y="284" class="cap" text-anchor="start">BIAS GRADIENT</text>
<foreignObject x="664" y="292.16" width="404" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="-0.37 - 0.725 - 0.25 - 0.975"></div></foreignObject>
<foreignObject x="664" y="324.16" width="209" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:700" data-tex="\partial L/\partial b = -2.32"></div></foreignObject>
</g>
<g data-key="chk" data-only="1">
<rect x="646" y="96" width="274" height="104" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="664" y="122" class="cap" text-anchor="start">NUMERICAL CHECK</text>
<foreignObject x="664" y="112.96" width="326" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\dfrac{L(\mathbf{w}+\varepsilon) - L(\mathbf{w}-\varepsilon)}{2\varepsilon}"></div></foreignObject>
<text x="664" y="178" class="val" text-anchor="start">matches the analytic one</text>
</g>
<text x="40" y="416" class="legend" text-anchor="start">crimson: the row, the column, and the cell they give · right: the check</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="r mm3" data-focus="r">
      <div class="step-kicker">Step 1 · prediction minus price</div>
      <h4>Nothing needs to be recomputed</h4>
<p><b>The difference from the forward pass.</b> We take the ready column <span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span> without recomputing anything. Its loss was 1.6757, and this is what we are going to reduce.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} = (-0.74;\ -1.45;\ -0.50;\ -1.95)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">Step 2 · the error signal</div>
      <h4>Multiply by <span class="math-inline" data-tex="2/N"></span></h4>
<p><b>The error signal.</b> Multiply by <span class="math-inline" data-tex="2/N = 2/4 = 0.5"></span>. The signs are kept: the model underestimated all four houses, so the whole column is negative.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \hat{\mathbf{y}}} = 0.5\cdot(\hat{\mathbf{y}} - \mathbf{y}) = (-0.37;\ -0.725;\ -0.25;\ -0.975)^\top"></div></p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">Step <span class="math-inline" data-tex="3 \cdot  X^\top"></span></div>
      <h4>The same matrix turned on its side</h4>
<p><b>The same table on its side.</b> The first row of <span class="math-inline" data-tex="X^\top"></span> holds the areas of all four houses, the second their ages. No number has changed, only the order of the axes.</p>
<p><div class="math-display" data-tex="X^\top = \begin{bmatrix}4.0 &amp; 8.0 &amp; 6.0 &amp; 10.0\\2.0 &amp; 1.0 &amp; 4.0 &amp; 2.0\end{bmatrix} \in \mathbb{R}^{2\times 4}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab hl mm5" data-focus="hl">
      <div class="step-kicker">Step 4 · the area weight</div>
      <h4>Four products and their sum</h4>
<p><b>The first cell of the gradient.</b> Crimson marks what produces it: the row of areas, the whole column of the error signal, and the result cell.</p>
<p><div class="math-display" data-tex="\begin{gathered}[2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\\[4pt] 4.0(-0.37) + 8.0(-0.725) + 6.0(-0.25) + 10.0(-0.975) = -18.53\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">Step 5 · the age weight</div>
      <h4>The row of ages times the same column</h4>
<p><b>The second cell.</b> The same operation with the row of ages.</p>
<p><div class="math-display" data-tex="2.0(-0.37) + 1.0(-0.725) + 4.0(-0.25) + 2.0(-0.975) = -4.415"></div></p>
<p>The gradient for area is four times larger not because area matters more, but because its numbers are larger: 4–10 versus 1–4.</p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">Step 6 · the bias</div>
      <h4>The sum of the error signals</h4>
<p><b>The bias gradient.</b> Just the sum of the same column: there is nothing to weight by.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial b} = -0.37 - 0.725 - 0.25 - 0.975 = -2.32"></div></p>
<p>All three derivatives are negative: increasing any of the three numbers will reduce the loss. The descent step will raise each of them.</p>
    </div>
    <div class="step-panel" data-on="nab bias chk" data-focus="chk">
      <div class="step-kicker">Step 7 · the check</div>
      <h4>Nudge a weight and look at the loss</h4>
<p><b>A check without formulas.</b> The derivative can be estimated directly: change one weight by <span class="math-inline" data-tex="10^{-6}"></span> in both directions, compute the loss twice, and divide the difference by twice the increment. No formulas are used at all.</p>
<p>All three numbers match the analytic ones. It is worth doing this check for any backward pass derived by hand: it catches typos that the eye misses.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout-blue">
  <strong>The signs can be read literally:</strong> all three derivatives are negative, so increasing any of the three numbers will reduce the loss, and the descent step will increase each of them. This is exactly what the numbers show: the model underestimated all four houses.
</div>

<div class="callout-yellow">
  <strong>Where the numerical check stops working:</strong> it relies on the function being smooth. Linear regression with MSE has no problem here: the loss is smooth everywhere. But once ReLU or an absolute value appears, the numerical derivative at the kink will be wrong if <span class="math-inline" data-tex="\varepsilon"></span> is too large, and if it is too small, machine precision will swallow it. A reasonable range is from <span class="math-inline" data-tex="10^{-6}"></span> to <span class="math-inline" data-tex="10^{-4}"></span>.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the backward pass of linear regression is one multiplication of <span class="math-inline" data-tex="X^\top"></span> by a column and one summation of that same column. Two lines of code, both derived here from the definition of the derivative.
</div>

---

## Part 11. We have the gradient, now we need the descent

<p>
  We have three numbers: −18.53, −4.415 and −2.32. What do we do with them? The sign tells us in which direction the loss grows, so we need to move the opposite way. What is left to decide is how far.
</p>

<p>
  The derivative describes how the loss behaves only for an infinitely small shift. It does not know where the linear approximation stops working, so we multiply the gradient by a small factor. It is called the learning rate, and it is the only number in the whole loop that has to be chosen by hand.
</p>

<div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div>

<p>Let’s see step by step what a single step gives from the point where we are now.</p>


<div class="stage" id="stageGD" tabindex="0">
  <div class="stage-figure">
<svg id="gd" viewBox="0 0 960 410" role="img" aria-label="A gradient descent step and how the loss depends on the step length">
  <style>
    #gd { font-family: Helvetica, Arial, sans-serif; }
    #gd .lbl { font-size: 16px; fill: #111111; }
    #gd .cap { font-size: 13px; fill: #5E5850; }
    #gd .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #gd .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #gd .val { font-size: 14px; fill: #111111; }
    #gd .mm  { font-size: 12px; fill: #5E5850; }
    #gd .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="gd-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="gd-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="gd-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<rect x="35" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>houses → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>predictions <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>residuals <span data-tex="\hat y - y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<foreignObject x="270" y="41.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>the gradient gives the direction, <span data-tex="\eta"></span> sets the step length</span></div></foreignObject>
<g data-key="w0">
<rect x="78" y="118" width="72" height="70" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="78" y1="153.0" x2="150" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="114.0" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0.7</text>
<text x="114.0" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0.2</text>
<foreignObject x="29" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="79" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="gr">
<foreignObject x="156" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<foreignObject x="180.5" y="137.04" width="79" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\eta\,\cdot"></div></foreignObject>
<rect x="262" y="118" width="96" height="70" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="262" y1="153.0" x2="358" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="310.0" y="140.5" text-anchor="middle" font-size="14" fill="#111111">−18.53</text>
<text x="310.0" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−4.415</text>
<foreignObject x="225" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="270.5" y="185.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="w1">
<foreignObject x="370" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="434" y="118" width="100" height="70" rx="2" fill="#C29E08" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="434" y1="153.0" x2="534" y2="153.0" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="484.0" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0.8853</text>
<text x="484.0" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0.1558</text>
<foreignObject x="399" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="274" y="185.48" width="420" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" ><span><span data-tex="\mathbf{w}"></span> after the step</span></div></foreignObject>
</g>
<g data-key="bs" data-only="1">
<rect x="60" y="250" width="490" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
<text x="78" y="276" class="cap" text-anchor="start">THE BIAS IS UPDATED BY THE SAME RULE</text>
<foreignObject x="78" y="284.16" width="469" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b \leftarrow 1.0 - 0.01\cdot(-2.32) = 1.0232"></div></foreignObject>
<foreignObject x="78" y="311.72" width="862" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>there is no separate formula for <span data-tex="b"></span>: it is a parameter like any other</span></div></foreignObject>
</g>
<g data-key="pl" data-only="1">
<rect x="586" y="96" width="340" height="266" rx="12" fill="#FFFFFF" stroke="#E4E1D7" stroke-width="1.3"/>
<text x="602" y="116" class="cap" text-anchor="start">batch loss after one step</text>
<line x1="620" y1="320" x2="920" y2="320" stroke="#8A847B" stroke-width="1.4"/>
<line x1="620" y1="120" x2="620" y2="320" stroke="#8A847B" stroke-width="1.4"/>
<polyline points="620.0,215.3 641.4,255.9 662.9,285.6 684.3,304.4 705.7,312.3 727.1,309.4 748.6,295.5 770.0,270.8 791.4,235.2 812.9,188.7 834.3,131.3" fill="none" stroke="#3576C0" stroke-width="2.4"/>
<line x1="620" y1="215.3" x2="920" y2="215.3" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="626" y="209.269" class="cap" text-anchor="start">was 1.6757</text>
<foreignObject x="620" y="317.72" width="105" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0"></div></foreignObject>
<text x="920" y="338" class="cap" text-anchor="end">0.028</text>
<circle cx="727.1" cy="309.4" r="5" fill="#73B222"/>
<foreignObject x="745" y="293.72" width="261" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0.01 \rightarrow  0.1704"></div></foreignObject>
</g>
<g data-key="bad" data-only="1">
<circle cx="834.3" cy="131.3" r="6" fill="#C30B0A"/>
<foreignObject x="563.286" y="131.014" width="261" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="\eta = 0.02 \rightarrow  3.0193"></div></foreignObject>
</g>
<text x="40" y="396" class="legend" text-anchor="start">green: the result of the step · red: the gradient and a step that makes things worse</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="w0 gr mm5" data-focus="w0 gr">
      <div class="step-kicker">Step 1 · what we have</div>
      <h4>The weights and the gradient have the same shape</h4>
<p>After the backward pass we have two columns of shape <span class="math-inline" data-tex="P \times  1"></span>, in the example <span class="math-inline" data-tex="2 \times  1"></span>: the weights themselves and their derivatives. From here it is only arithmetic.</p>
<p><div class="math-display" data-tex="[P\times 1] - \eta\,[P\times 1] = [P\times 1]\qquad [2\times 1] - \eta\,[2\times 1] = [2\times 1]"></div></p>
<p>If the gradient had shape <span class="math-inline" data-tex="1 \times  P"></span> <span class="math-inline" data-tex="(1 \times  2)"></span>, this line simply would not run. The transpose in the gradient is there precisely to make the shapes match.</p>
    </div>
    <div class="step-panel" data-on="w0 gr mm5" data-focus="gr">
      <div class="step-kicker">Step 2 · why the minus</div>
      <h4>The gradient shows where the loss grows</h4>
<p>The derivative −18.53 means that increasing <span class="math-inline" data-tex="w_1"></span> reduces the loss. So we have to move against the gradient, that is, subtract it.</p>
<p><div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div></p>
    </div>
    <div class="step-panel" data-on="w0 gr w1 mm5" data-focus="w1">
      <div class="step-kicker">Step 3 · the new weights</div>
      <h4>Each cell changes independently</h4>
<p><div class="math-display" data-tex="0.7 - 0.01\cdot(-18.53) = 0.8853, \qquad -0.2 - 0.01\cdot(-4.415) = -0.1558"></div></p>
<p>The area weight gained 0.185 and immediately came close to 0.875, the value where the descent will stop. The age weight moved by only 0.044: its gradient was four times smaller.</p>
    </div>
    <div class="step-panel" data-on="w1 bs mm5" data-focus="bs">
      <div class="step-kicker">Step 4 · bias</div>
      <h4><span class="math-inline" data-tex="b"></span> is updated by the same line</h4>
<p>There is no special rule for the bias, and in code it is usually not even kept in a separate variable.</p>
    </div>
    <div class="step-panel" data-on="w1 bs pl" data-focus="pl">
      <div class="step-kicker">Step 5 · how long the step should be</div>
      <h4>The loss after the step does not depend on <span class="math-inline" data-tex="\eta"></span> monotonically</h4>
<p>With <span class="math-inline" data-tex="\eta = 0.01"></span> the batch loss drops from 1.6757 to 0.1704, almost ten times in one step. After that the curve goes up.</p>
<p>The best single step here is about 0.0085, but there is no need to chase it: the next step will start from a different point anyway.</p>
    </div>
    <div class="step-panel" data-on="pl bad" data-focus="bad">
      <div class="step-kicker">Step 6 · when the step breaks everything</div>
      <h4>Past the threshold the loss starts to grow</h4>
<p>With <span class="math-inline" data-tex="\eta = 0.02"></span> the loss after the step is 3.0193, twice as bad as before it. The direction was right, the length was not.</p>
<p>The threshold can be computed exactly: it is two divided by the largest eigenvalue of the matrix of second derivatives. On the whole training set it is 0.0185: with <span class="math-inline" data-tex="\eta = 0.01"></span> the descent converges to a loss of 0.1049, and with <span class="math-inline" data-tex="\eta = 0.02"></span> the weights blow up at step 214.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout-red">
  <strong>Why not take the best step from the curve:</strong> at <span class="math-inline" data-tex="\eta \approx 0.0085"></span> the loss drops the most, but the curve in the diagram is drawn for one step from one particular point. At the next step the point is different, the curve is different, and the “optimal” step is different too. You do not look for the best step, you look for one that is safe along the whole way, and it is always noticeably smaller.
</div>

<p>
  Then the loop repeats: a new forward pass, a new loss, a new gradient. On all 150 houses with <span class="math-inline" data-tex="\eta = 0.01"></span> the first step takes the loss from 1.6718 to 0.2149, by step thirty it reaches 0.1196, and by step three thousand 0.1049. The parameters end up at <span class="math-inline" data-tex="\mathbf{w} = (0.8751;\ -0.36)^\top"></span> and <span class="math-inline" data-tex="b = 1.3869"></span>.
</p>

<p>
  Between step thirty and step three thousand the loss improves by only 0.015, so the long tail of the learning curve costs a lot and gives little.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> the backward pass gives the direction, you choose the length. A wrong direction leads the model astray, too long a step makes the loss blow up, too short a step just costs time. Of these three mistakes only the second one breaks training beyond repair.
</div>

---

## Part 12. From table to code: three versions of the same thing

<p>
  Let’s put all the math into code. In real projects the data is read from CSV, exported from a database, or fetched through an API. Here we keep a small set right in the code so that you can follow every step from the table to the trained model.
</p>

### Data: list → pandas → NumPy

<p>
  It is convenient to keep the data as a table in pandas and convert to NumPy only the columns the model needs: the features <span class="math-inline" data-tex="X"></span> and the target <span class="math-inline" data-tex="\mathbf{y}"></span>.
</p>

<pre><code>import numpy as np
import pandas as pd

# Step 1. Raw data: an export of sale listings.
# Each house is a dict; in practice, rows from a CSV or a database would go here.
listings = [
    {"address": "12 Maple",      "area_m2": 40,  "age_years": 20, "price_mln": 4.14},
    {"address": "5 Oak",         "area_m2": 80,  "age_years": 10, "price_mln": 7.85},
    {"address": "71 Pine",       "area_m2": 60,  "age_years": 40, "price_mln": 4.90},
    {"address": "9 Cedar",       "area_m2": 100, "age_years": 20, "price_mln": 9.55},
    # ... 150 rows in the training set in total
]

# Step 2. Load it into pandas: now it is a familiar table.
df = pd.DataFrame(listings)
print(df.head())
print(df[["area_m2", "age_years", "price_mln"]].describe())   # a look at the spread

# Step 3. Pull only the needed columns into NumPy: features X and target y.
# The model works with numeric arrays, not with a DataFrame.
X = df[["area_m2", "age_years"]].to_numpy(dtype=float)   # (n, 2)
y = df["price_mln"].to_numpy(dtype=float)                # (n,)</code></pre>

<div class="callout-blue">
  <strong>Why the features are divided by ten:</strong> area is measured in tens and hundreds, age in units and tens. If we leave them as they are, the gradient of one feature will be an order of magnitude larger just because of the units, and the largest allowed descent step will drop by a factor of thousands. Of everything you can do for stability, bringing the features to the same scale is the cheapest.
</div>

<pre><code># Scaling: area in tens of m², age in tens of years.
# Exactly what the article writes as x1 and x2.
X = X / np.array([10.0, 10.0])

# A more general technique: standardize to mean 0 and spread 1:
# X = (X - X.mean(axis=0)) / X.std(axis=0)</code></pre>

### Version 1. Plain NumPy functions

<p>
  This is the math from parts 6–11: the model is a matrix multiplication, and training is the loop forward → loss → backward → update. Every line here has already been derived by hand above.
</p>

<pre><code>def forward(X, w, b):                  # FORWARD: ŷ = X · w + b
    return X @ w + b                   # [n,2]·[2,1] → [n,1]

def mse(yhat, y):                      # LOSS: mean squared error
    return np.mean((yhat - y) ** 2)

def gradients(X, y, yhat):             # BACKWARD: derived in part 9
    g = 2 / len(y) * (yhat - y)        # error signal, [n]
    return X.T @ g, g.sum()            # ∂L/∂w: [2], ∂L/∂b: a number

w = np.array([0.7, -0.2])              # the starting guess from part 7
b = 1.0
eta = 0.01                             # learning rate, the step length

for step in range(3000):               # the same loop of four actions
    yhat = forward(X, w, b)
    dw, db = gradients(X, y, yhat)
    w -= eta * dw                      # UPDATE: θ ← θ − η · ∂L/∂θ
    b -= eta * db

print(np.round(w, 4), round(b, 4))     # [0.8751 -0.36 ] 1.3869
print(round(mse(forward(X, w, b), y), 4))   # 0.1049</code></pre>

### Checking the gradient without formulas

<p>
  Before trusting a backward pass derived by hand, compare it with the numerical derivative. The technique is universal and works for any model.
</p>

<pre><code>def numeric_grad(X, y, w, b, eps=1e-6):
    g = np.zeros_like(w)
    for p in range(len(w)):
        e = np.zeros_like(w); e[p] = eps
        g[p] = (mse(forward(X, w + e, b), y) -
                mse(forward(X, w - e, b), y)) / (2 * eps)
    gb = (mse(forward(X, w, b + eps), y) -
          mse(forward(X, w, b - eps), y)) / (2 * eps)
    return g, gb
</code></pre>

### The analytic solution without gradient descent

<p>
  For linear regression the minimum of MSE can be found directly, with the least squares method. This is an exception, not the rule: no such formula exists for a neural network.
</p>

<pre><code># w = (XᵀX)⁻¹ Xᵀy, the column of ones takes care of the bias b.
Xb = np.hstack([X, np.ones((len(y), 1))])
theta = np.linalg.solve(Xb.T @ Xb, Xb.T @ y)

print(np.round(theta, 4))   # [ 0.8747 -0.3602  1.3901 ]
# almost the same numbers: after 3000 steps the descent has not quite reached the minimum</code></pre>

### Version 2. The same code as a class

<p>
  The math does not change: the same forward, loss, gradients and step are packed into a class. This is a step toward how models are organized in libraries.
</p>

<pre><code>class LinearRegression:
    def __init__(self, n_features):
        self.w = np.zeros(n_features)      # feature weights
        self.b = 0.0                       # bias

    def forward(self, X):                  # FORWARD
        return X @ self.w + self.b

    def loss(self, yhat, y):               # LOSS
        return np.mean((yhat - y) ** 2)

    def backward(self, X, y, yhat):        # BACKWARD
        g = 2 / len(y) * (yhat - y)
        self.dw = X.T @ g
        self.db = g.sum()

    def step(self, eta):                   # UPDATE
        self.w -= eta * self.dw
        self.b -= eta * self.db

    def fit(self, X, y, eta=0.01, epochs=3000):
        for _ in range(epochs):
            yhat = self.forward(X)
            self.backward(X, y, yhat)
            self.step(eta)

model = LinearRegression(n_features=2)
model.fit(X, y)
print(np.round(model.w, 4), round(model.b, 4))</code></pre>

### Version 3. PyTorch and autograd

<p>
  The loop stays the same, but deriving the gradients by hand is replaced by a call to <code>loss.backward()</code>. PyTorch builds exactly the graph we drew in part 8 and walks through it in reverse, multiplying the same local derivatives.
</p>

<pre><code>import torch
import torch.nn as nn

Xt = torch.tensor(X, dtype=torch.float32)
yt = torch.tensor(y, dtype=torch.float32).unsqueeze(1)

model = nn.Linear(2, 1)                    # MODEL: ŷ = X·w + b
loss_fn = nn.MSELoss()                     # LOSS
opt = torch.optim.SGD(model.parameters(), lr=0.01)   # UPDATE

for step in range(3000):
    yhat = model(Xt)                       # FORWARD
    loss = loss_fn(yhat, yt)               # LOSS
    opt.zero_grad()                        # reset the old gradients
    loss.backward()                        # BACKWARD instead of our formulas
    opt.step()                             # UPDATE

print(model.weight.detach().numpy().round(4),
      model.bias.detach().numpy().round(4))</code></pre>

<div class="callout-yellow">
  <strong>Why <code>zero_grad</code>:</strong> PyTorch accumulates gradients instead of overwriting them. If you do not reset them before <code>backward()</code>, the old gradient is added to the new one, and the step goes the wrong way. This is the most common mistake in the first training loop people write on their own.
</div>

### Summary of one training step

<table class="shape-table">
  <tr><th>Action</th><th>Formula</th><th>NumPy</th><th>PyTorch</th></tr>
  <tr><td>forward</td><td><span class="math-inline" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b"></span></td><td><code>X @ w + b</code></td><td><code>model(Xt)</code></td></tr>
  <tr><td>loss</td><td><span class="math-inline" data-tex="L = \frac{1}{N}\sum_{n=1}^{N}(\hat y_n - y_n)^2"></span></td><td><code>((yhat - y) ** 2).mean()</code></td><td><code>loss_fn(yhat, yt)</code></td></tr>
  <tr><td>backward</td><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}} L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})"></span></td><td><code>X.T @ g</code></td><td><code>loss.backward()</code></td></tr>
  <tr><td>update</td><td><span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span></td><td><code>w -= eta * dw</code></td><td><code>opt.step()</code></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> PyTorch computes the same thing we computed by hand. The library just does it faster and does not require you to derive the derivatives again for every new model.
</div>


---

## Part 13. The anatomy of training: how all models work

<p>
  Nothing we have covered is specific to linear regression. It is the skeleton of training any model with gradient descent. The contents of the blocks change, but their order does not, and now that every link has been computed by hand, we can look at the whole skeleton.
</p>

<p>Let’s see step by step which blocks make up the training of any model.</p>


<div class="stage" id="stageCY" tabindex="0">
  <div class="stage-figure">
<svg id="cy" viewBox="0 0 960 522" role="img" aria-label="The anatomy of training: Task, Data, Model, Loss and the loop between them">
  <style>
    #cy { font-family: Helvetica, Arial, sans-serif; }
    #cy .lbl { font-size: 16px; fill: #111111; }
    #cy .cap { font-size: 13px; fill: #5E5850; }
    #cy .dim { font-size: 13px; fill: #5E5850; font-weight: 700; }
    #cy .nm  { font-size: 14px; fill: #111111; font-weight: 700; }
    #cy .val { font-size: 14px; fill: #111111; }
    #cy .mm  { font-size: 12px; fill: #5E5850; }
    #cy .legend { font-size: 13px; fill: #5E5850; }
  </style>
  <defs>
    <marker id="cy-arw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#5E5850"/></marker>
    <marker id="cy-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#C30B0A"/></marker>
    <marker id="cy-arb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#3576C0"/></marker>
    <marker id="cy-ary" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#8F7406"/></marker>
    <marker id="cy-arg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#73B222"/></marker>
  </defs>
<text x="480" y="34" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">Task · Data · Model · Loss: the same frame for all models</text>
<rect x="30" y="54" width="376" height="432" rx="14" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/>
<text x="54" y="92" font-size="20" fill="#111111" font-weight="800" text-anchor="start">The anatomy of training</text>
<text x="54" y="124" font-size="15" fill="#111111" font-weight="400" text-anchor="start">For any model, from linear regression</text>
<text x="54" y="146" font-size="15" fill="#111111" font-weight="400" text-anchor="start">to GPT, training works the same way.</text>
<text x="54" y="186" font-size="15" fill="#111111" font-weight="700" text-anchor="start">Four blocks</text>
<text x="54" y="214" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Task</text>
<foreignObject x="122" y="191" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>what we are doing at all</span></div></foreignObject>
<text x="54" y="242" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Data</text>
<foreignObject x="122" y="219" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>examples <span data-tex="(x,\  y)"></span></span></div></foreignObject>
<text x="54" y="270" font-size="15" fill="#3576C0" font-weight="700" text-anchor="start">Model</text>
<foreignObject x="122" y="247" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>what we train</span></div></foreignObject>
<text x="54" y="298" font-size="15" fill="#C30B0A" font-weight="700" text-anchor="start">Loss</text>
<foreignObject x="122" y="275" width="270" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" ><span>how wrong it is</span></div></foreignObject>
<text x="54" y="346" font-size="15" fill="#111111" font-weight="700" text-anchor="start">One loop, thousands of repeats</text>
<foreignObject x="54" y="361" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject>
<text x="192" y="381" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">the model predicts</text>
<foreignObject x="54" y="393" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject>
<text x="192" y="413" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">the loss measures the error</text>
<foreignObject x="54" y="425" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject>
<text x="192" y="445" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">the model is updated</text>
<g data-key="task"><rect x="620" y="54" width="240" height="62" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="80" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Task</text><text x="740" y="102" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">determines the loss</text><line x1="740" y1="118" x2="740" y2="146" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/></g>
<g data-key="loss"><rect x="620" y="150" width="240" height="92" rx="14" fill="#FFF7F7" stroke="#C30B0A" stroke-width="1.6"/><text x="740" y="176" font-size="17" fill="#C30B0A" font-weight="700" text-anchor="middle">Loss</text><foreignObject x="630" y="186" width="220" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="L(\hat y,\ y)"></div></foreignObject><text x="740" y="228" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">the model’s miss as one number</text></g>
<g data-key="data"><rect x="424" y="264" width="122" height="110" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="485" y="294" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Data</text><foreignObject x="430" y="306" width="110" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="(x,\ y)"></div></foreignObject><text x="485" y="348" font-size="12.5" fill="#5E5850" font-weight="400" text-anchor="middle">input and truth</text><line x1="548" y1="290" x2="616" y2="212" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><line x1="548" y1="348" x2="616" y2="426" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/><foreignObject x="551" y="224" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="551" y="390" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#3576C0;font-weight:400" data-tex="x"></div></foreignObject></g>
<g data-key="model"><rect x="620" y="396" width="240" height="80" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="424" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Model</text><foreignObject x="630" y="436" width="220" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\hat y = f_\theta(x)"></div></foreignObject></g>
<g data-key="cycle" data-only="1"><path d="M 680 394 C 628 358 628 280 680 244" fill="none" stroke="#8F7406" stroke-width="2.8" marker-end="url(#cy-ary)"/><path d="M 800 244 C 852 280 852 358 800 394" fill="none" stroke="#C30B0A" stroke-width="2.8" stroke-dasharray="7 5" marker-end="url(#cy-arr)"/><rect x="658" y="292" width="164" height="54" rx="27" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><text x="740" y="311" font-size="12" fill="#5E5850" font-weight="400" text-anchor="middle">one training step</text><foreignObject x="660" y="317" width="160" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject><foreignObject x="576" y="293" width="50" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#8F7406;font-weight:400;justify-content:flex-end" data-tex="\hat y"></div></foreignObject><text x="626" y="338" font-size="12.5" fill="#8F7406" font-weight="700" text-anchor="end">forward</text><foreignObject x="854" y="293" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#9C0908;font-weight:400" data-tex="\nabla_\theta L"></div></foreignObject><text x="854" y="338" font-size="12.5" fill="#9C0908" font-weight="700" text-anchor="start">backward</text></g>
<text x="40" y="508" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">blue blocks: what the task sets · red: what measures the miss and produces the gradients</text>
</svg>
  </div>

  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>

  <div class="stage-notes">
    <div class="step-panel" data-on="task loss data model" data-focus="task loss data model">
      <div class="step-kicker">Step 1 · four blocks</div>
      <h4>A frame that does not change</h4>
<p>Any machine learning problem has a Task, Data, a Model and a Loss. Everything else is implementation detail: which model is inside and how the gradient is computed.</p>
<p>This part comes at the end of the article because each of the four words now has concrete content that you computed by hand.</p>
    </div>
    <div class="step-panel" data-on="task" data-focus="task">
      <div class="step-kicker">Step 2 · Task</div>
      <h4>The task determines everything else</h4>
<p>We predict a price, which is a continuous number. The choice of loss function follows from this: for regression it is the squared error, for classification it is cross-entropy.</p>
<p>Of the four blocks, only the Task is not chosen: it is given from outside.</p>
    </div>
    <div class="step-panel" data-on="data" data-focus="data">
      <div class="step-kicker">Step 3 · Data</div>
      <h4>Pairs “input → correct answer”</h4>
<p>For us these are 150 houses: two matrices of the same height, <span class="math-inline" data-tex="X"></span> and <span class="math-inline" data-tex="y"></span>. The data does not change during training and fully determines what the model is able to learn.</p>
<p>Part 1 showed that this limit is real: with area alone the loss is 0.4213, with two features it is 0.1049.</p>
    </div>
    <div class="step-panel" data-on="model" data-focus="model">
      <div class="step-kicker">Step 4 · Model</div>
      <h4>What we train</h4>
<p>Here it is three numbers and the rule <span class="math-inline" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b"></span>. Logistic regression adds a sigmoid, a neural network adds several layers, and a transformer has billions of weights.</p>
<p>The model takes <span class="math-inline" data-tex="x"></span> and returns <span class="math-inline" data-tex="\hat y"></span>. Nothing else is required of it.</p>
    </div>
    <div class="step-panel" data-on="loss" data-focus="loss">
      <div class="step-kicker">Step 5 · Loss</div>
      <h4>One number that can be reduced</h4>
<p>The loss compares <span class="math-inline" data-tex="\hat y"></span> with the actual answer and returns a scalar. It has to be a scalar: a column of residuals cannot tell you which model is better, but one number can.</p>
<p>This number has a derivative with respect to every parameter, and that is what the parameters are updated with.</p>
    </div>
    <div class="step-panel" data-on="task loss data model cycle" data-focus="cycle">
      <div class="step-kicker">Step 6 · the loop</div>
      <h4>Prediction forward, gradients backward</h4>
<p>The model passes <span class="math-inline" data-tex="\hat y"></span> to the Loss, the Loss returns gradients to the Model, and the parameters move one step against the gradient. One turn is one training step, and there are thousands of such turns.</p>
<p>This is the circle we went through part by part: forward in parts 6 and 7, the loss in the same place, backward in parts 8–10, the step in part 11. Nothing beyond this happens in training, neither in linear regression nor in a language model.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  Only the contents of the blocks change. Here is the same table for three different models.
</p>

<table class="shape-table">
  <tr><th>Block</th><th>Linear regression</th><th>Logistic regression</th><th>Fully connected network</th></tr>
  <tr><td>Forward pass</td><td><span class="math-inline" data-tex="X\mathbf{w}+b"></span></td><td><span class="math-inline" data-tex="\sigma(X\mathbf{w}+b)"></span></td><td>several layers <span class="math-inline" data-tex="AW+\mathbf{b}"></span> with activations</td></tr>
  <tr><td>Loss</td><td>MSE</td><td>cross-entropy</td><td>cross-entropy or MSE</td></tr>
  <tr><td>Error signal</td><td><span class="math-inline" data-tex="\frac{2}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td><span class="math-inline" data-tex="\frac{1}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td>the same, then back through the layers</td></tr>
  <tr><td>Weight gradient</td><td><span class="math-inline" data-tex="X^\top\cdot\text{signal}"></span></td><td><span class="math-inline" data-tex="X^\top\cdot\text{signal}"></span></td><td><span class="math-inline" data-tex="A^\top\cdot\text{signal}"></span> in every layer</td></tr>
  <tr><td>Step</td><td colspan="3"><span class="math-inline" data-tex="\theta\leftarrow\theta-\eta\nabla_\theta L"></span>, the same everywhere</td></tr>
</table>

<p>
  The weight gradient row is the same for all three models. The transposed input matrix multiplied by the error signal is not a linear regression formula but a general rule for a linear layer, wherever the signal comes from.
</p>

<p>The whole training loop in numpy fits into five lines, and we have already covered each one:</p>

<pre><code>for step in range(3000):
    yhat = X @ w + b          # forward, part 6
    g    = 2 / len(y) * (yhat - y)   # error signal, part 9
    w   -= eta * (X.T @ g)    # weight gradient
    b   -= eta * g.sum()      # bias gradient
</code></pre>

<p>
  In PyTorch the line with <code>g</code> becomes <code>loss.backward()</code>, and the last two become <code>opt.step()</code>, but the same thing is computed there: the library builds the same graph from part 8 and walks through it in reverse, multiplying the same local derivatives.
</p>

### What you should be able to reproduce from memory

<div class="end-list">
  <ol>
    <li>The data is two matrices of the same height: <span class="math-inline" data-tex="X\in\mathbb{R}^{N\times P}"></span> and <span class="math-inline" data-tex="\mathbf{y}\in\mathbb{R}^{N\times 1}"></span>. A row is an object, a column is a feature.</li>
    <li>The model consists of <span class="math-inline" data-tex="P+1"></span> numbers: <span class="math-inline" data-tex="\hat{\mathbf{y}} = X\mathbf{w} + b"></span>. Matrix notation computes the same sum over indices but does not get longer.</li>
    <li>The loss: <span class="math-inline" data-tex="L = \frac{1}{N}\sum_{n=1}^{N}(\hat y_n - y_n)^2"></span>. Its square root brings back the units of the answer.</li>
    <li>Local derivatives: <span class="math-inline" data-tex="\partial\ell/\partial\hat y = 2(\hat y - y)"></span>, <span class="math-inline" data-tex="\partial\hat y/\partial w_p = x_p"></span>, <span class="math-inline" data-tex="\partial\hat y/\partial b = 1"></span>.</li>
    <li>The chain rule multiplies them along the path and sums over the objects, which gives <span class="math-inline" data-tex="\nabla_{\mathbf{w}}L = \frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})"></span>.</li>
    <li><span class="math-inline" data-tex="X^\top"></span> appears in order to collapse the object axis and keep the feature axis.</li>
    <li>Copying the bias forward turns into summation backward: <span class="math-inline" data-tex="\partial L/\partial b = \frac{2}{N}\sum_n (\hat y_n - y_n)"></span>.</li>
    <li>The shape of a gradient always equals the shape of the parameter. This is the first check of any derivation.</li>
    <li>The analytic gradient is checked numerically: <span class="math-inline" data-tex="(L(\theta+\varepsilon)-L(\theta-\varepsilon))/2\varepsilon"></span> with <span class="math-inline" data-tex="\varepsilon=10^{-6}"></span>.</li>
    <li>The step: <span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span>. The gradient gives the direction, you choose the length; the stability threshold is <span class="math-inline" data-tex="2/\lambda_{\max}"></span>.</li>
  </ol>
</div>

<p>
  You have worked through linear regression, so you already know the training skeleton of modern models. What follows are variations: other architectures, other loss functions, other optimizers. The training loop stays the same: forward, loss, backward, step, millions of times.
</p>

