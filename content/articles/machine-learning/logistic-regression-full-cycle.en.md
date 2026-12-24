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
  Logistic regression is built like linear regression with one extra function added on top. We will go through the whole training cycle: where the sigmoid comes from, why its derivative disappears from the formulas, and why the gradient ends up looking simpler than in the linear model.
</p>

<p>
  The article is self-contained: every formula is derived right here, from the definition of the derivative and the chain rule, and none is taken ready-made. The only math you need is the derivative of a composite function and matrix multiplication. Everything else is arithmetic, shown in full, including the terms that add up to each number.
</p>

<p>
  Here is the order. First the task and the data on a plane, then the sigmoid, which you can move with sliders. Next, the model as a single neuron and the same model in matrix notation. Then the forward pass in shapes and in numbers, and the backward pass on a graph, in matrices and in numbers. At the end, the descent step, the whole loop as NumPy and PyTorch code, and the anatomy of training that all models share.
</p>

<div class="semantic-key">
  <span>data: features and labels</span> <span>parameters and operations</span> <span>what the model computed</span> <span>error and gradients</span>
</div>

<div class="callout-blue">
  <strong>The diagrams follow one more rule:</strong> dark fill marks what is trained (the weights and the bias), light fill marks what is recomputed on every pass and thrown away. Try to remember this split into two groups during the first three parts.
</div>


<div class="callout-blue">
  <strong>How to use the interactives:</strong> press “Next” and look only at the bright part of the diagram. The blocks stay in place from step to step, only the highlighting changes. Each step is explained in the panel below the diagram. The ← → keys work when the scene is in focus.
</div>

---

## Part 1. What the task is

<p>
  We have a group of students. For each one we know how many hours they studied, how many classes they missed, and whether they passed the exam. We want to learn the relationship, so that these two numbers let us estimate the chances of new students.
</p>

<p>
  This is a classification task: we have to predict a label, not a number. You cannot “miss by a little” here: a student either passed or did not, and the data has nothing in between. The model still answers with a number, a probability. That makes the task trainable: a probability is continuous, it can be moved little by little, and so we can take a derivative with respect to it.
</p>

<p>
  Here is what the data looks like. The features are already on a convenient scale: study hours are counted in tens of hours, and absences in tens of classes.
</p>

<table class="shape-table">
  <tr><th>#</th><th>Hours, tens</th><th>Absences, tens</th><th>Passed</th></tr>
  <tr><td>1</td><td>2.0</td><td>0.5</td><td>0</td></tr>
  <tr><td>2</td><td>4.0</td><td>0.2</td><td>1</td></tr>
  <tr><td>3</td><td>3.0</td><td>1.0</td><td>0</td></tr>
  <tr><td>4</td><td>2.0</td><td>0.9</td><td>1</td></tr>
</table>

<div class="callout-blue">
  <strong>Why the features are divided by ten:</strong> to keep the numbers in the same order of magnitude. In the original units hours are around 35 and absences around 7, so the features differ by a factor of five. The threshold for a stable learning rate drops from 0.7340 to 0.0078, and the step <span class="math-inline" data-tex="\eta = 0.5"></span> gives a loss of 2.8852 instead of 0.2709.
</div>

<p>Let us see step by step what the task looks like on a plane.</p>

<div class="stage" id="stageTK" tabindex="0">
  <div class="stage-figure">
<svg id="tk" viewBox="0 0 960 592" role="img" aria-label="The task: students, points, a constant, misses, log loss and the best curve">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">left: what is going on · right: the same students on a plane</text>
<g data-key="c1" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">The task</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">We have a group of students.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">For each one we know:</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">   • how many hours they studied</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">   • whether they passed the exam</text>
<text x="68" y="294" font-size="16" fill="#111111" text-anchor="start" font-weight="700">We want to learn the relationship:</text>
<foreignObject x="68" y="293.48" width="391" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\text{probability of passing}\approx f(\text{hours})"></div></foreignObject>
<foreignObject x="68" y="342.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#2A5E9B;font-weight:700" ><span>FEATURE <span data-tex="X"></span>: what we feed in</span></div></foreignObject>
<foreignObject x="68" y="368.16" width="872" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#5F9420;font-weight:700" ><span>TARGET <span data-tex="y"></span>: 0 or 1, no middle</span></div></foreignObject>
</g>
<g data-key="c2" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Looking at the data</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Each point is one student.</text>
<foreignObject x="68" y="173.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>At the bottom, those who failed <span data-tex="(y = 0)"></span>,</span></div></foreignObject>
<foreignObject x="68" y="199.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>at the top, those who passed <span data-tex="(y = 1)"></span>.</span></div></foreignObject>
<text x="68" y="268" font-size="16" fill="#111111" text-anchor="start">A pattern is visible:</text>
<text x="68" y="294" font-size="17" fill="#2A5E9B" text-anchor="start" font-weight="700">more hours, more often a pass.</text>
<text x="68" y="338" font-size="14" fill="#5E5850" text-anchor="start">But the points do not split cleanly:</text>
<text x="68" y="364" font-size="14" fill="#5E5850" text-anchor="start">some passed with few hours, some failed.</text>
</g>
<g data-key="c3" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">The simplest model</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">What if we give everyone the same</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">probability, the share who passed?</text>
<foreignObject x="68" y="215.48" width="872" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" ><span><span data-tex="\hat y = 0.50"></span> for any student</span></div></foreignObject>
<text x="68" y="286" font-size="16" fill="#111111" text-anchor="start">Study hours are then</text>
<text x="68" y="312" font-size="16" fill="#9C0908" text-anchor="start" font-weight="700">ignored completely.</text>
<text x="68" y="356" font-size="14" fill="#5E5850" text-anchor="start">Bad, but we need a baseline.</text>
</g>
<g data-key="c4" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">The model’s misses</text>
<foreignObject x="68" y="147.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>The answer <span data-tex="y"></span> is 0 or 1, the model</span></div></foreignObject>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">gives a number in between.</text>
<foreignObject x="68" y="217.04" width="222" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:700" data-tex="\text{miss} = \hat y - y"></div></foreignObject>
<text x="68" y="286" font-size="16" fill="#111111" text-anchor="start">Red segments: distances from a</text>
<text x="68" y="312" font-size="16" fill="#111111" text-anchor="start">student’s label to the prediction line.</text>
<text x="68" y="356" font-size="15" fill="#9C0908" text-anchor="start" font-weight="700">Longer segments mean a worse model.</text>
</g>
<g data-key="c5" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">Loss function: log loss</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">We turn the misses into one number.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">But we pay for confidence in a wrong</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">answer, not for segment length:</text>
<foreignObject x="68" y="243.04" width="508" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:700" data-tex="L = \text{mean}\,(-\ln\text{probability of the truth})"></div></foreignObject>
<text x="68" y="312" font-size="16" fill="#111111" text-anchor="start">Saying “passes with probability 0.99”</text>
<text x="68" y="338" font-size="16" fill="#111111" text-anchor="start">about a student who failed costs a lot.</text>
<foreignObject x="68" y="340.6" width="872" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#2A5E9B;font-weight:700" ><span>The goal of training: make <span data-tex="L"></span> smaller.</span></div></foreignObject>
</g>
<g data-key="c6" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">The best curve</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">A straight line does not fit here: it</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">goes above one and below zero.</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">We fit an S-shaped curve:</text>
<foreignObject x="68" y="241.48" width="365" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:17px;color:#111111;font-weight:700" data-tex="\hat y = \sigma(1.45\cdot\text{hours} - 4.79)"></div></foreignObject>
<text x="68" y="312" font-size="16" fill="#111111" text-anchor="start">It always stays between 0 and 1 and</text>
<text x="68" y="338" font-size="16" fill="#111111" text-anchor="start">answers with a probability, not yes/no.</text>
<text x="68" y="364" font-size="15" fill="#5F9420" text-anchor="start" font-weight="700">This is logistic regression.</text>
</g>
<g data-key="c7" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">What is missing</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">The curve explains some points badly.</text>
<text x="68" y="198" font-size="16" fill="#111111" text-anchor="start">Two students with the same hours get</text>
<text x="68" y="224" font-size="16" fill="#111111" text-anchor="start">different results if one attended</text>
<text x="68" y="250" font-size="16" fill="#111111" text-anchor="start">classes and the other skipped them.</text>
<text x="68" y="294" font-size="16" fill="#111111" text-anchor="start" font-weight="700">Add a second feature: absences.</text>
<foreignObject x="68" y="296.6" width="872" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#9C0908;font-weight:700" ><span>hours only:  <span data-tex="L"></span> 0.3517 · correct 85.3%</span></div></foreignObject>
<foreignObject x="68" y="322.6" width="872" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#5F9420;font-weight:700" ><span>hours and absences:  <span data-tex="L"></span> 0.2709 · 90.0%</span></div></foreignObject>
<text x="68" y="372" font-size="14" fill="#5E5850" text-anchor="start">From here on the model has two features.</text>
</g>
<g data-key="c8" data-only="1">
<rect x="40" y="88" width="446" height="392" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<text x="68" y="130" font-size="19" fill="#111111" text-anchor="start" font-weight="800">What the parameters are called</text>
<text x="68" y="172" font-size="16" fill="#111111" text-anchor="start">Statistics writes the coefficients of</text>
<foreignObject x="68" y="173.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>logistic regression as <span data-tex="\hat\beta_1"></span> and <span data-tex="\hat\beta_0"></span>.</span></div></foreignObject>
<text x="68" y="242" font-size="16" fill="#111111" text-anchor="start">Machine learning uses a different</text>
<foreignObject x="68" y="243.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>notation: weights are written <span data-tex="w"></span>,</span></div></foreignObject>
<foreignObject x="68" y="269.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>and the bias is written <span data-tex="b"></span>.</span></div></foreignObject>
<foreignObject x="68" y="309.92" width="248" height="43.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:18px;color:#111111;font-weight:700" data-tex="\hat y = \sigma(w \cdot  x + b)"></div></foreignObject>
<foreignObject x="68" y="339.04" width="872" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:16px;color:#111111;font-weight:400" ><span>One weight per feature, a single <span data-tex="b"></span>.</span></div></foreignObject>
</g>
<g data-key="tab" data-only="1">
<text x="720" y="106" font-size="13" fill="#5E5850" text-anchor="middle">part of the table</text>
<rect x="530" y="118" width="190" height="30" rx="8" fill="#3576C0"/>
<foreignObject x="415" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>hours: feature <span data-tex="X"></span></span></div></foreignObject>
<rect x="726" y="118" width="190" height="30" rx="8" fill="#73B222"/>
<foreignObject x="611" y="116.16" width="420" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#FFFFFF;font-weight:700" ><span>passed: target <span data-tex="y"></span></span></div></foreignObject>
<rect x="530" y="154" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="173" font-size="15" fill="#111111" text-anchor="middle">2.0</text>
<text x="821" y="173" font-size="15" fill="#111111" text-anchor="middle">0</text>
<rect x="530" y="184" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="203" font-size="15" fill="#111111" text-anchor="middle">3.5</text>
<text x="821" y="203" font-size="15" fill="#111111" text-anchor="middle">0</text>
<rect x="530" y="214" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="233" font-size="15" fill="#111111" text-anchor="middle">4.0</text>
<text x="821" y="233" font-size="15" fill="#111111" text-anchor="middle">1</text>
<rect x="530" y="244" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="263" font-size="15" fill="#111111" text-anchor="middle">4.0</text>
<text x="821" y="263" font-size="15" fill="#111111" text-anchor="middle">0</text>
<rect x="530" y="274" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="293" font-size="15" fill="#111111" text-anchor="middle">5.0</text>
<text x="821" y="293" font-size="15" fill="#111111" text-anchor="middle">1</text>
<rect x="530" y="304" width="386" height="28" fill="#FFFFFF" stroke="#E1E5EA"/>
<text x="625" y="323" font-size="15" fill="#111111" text-anchor="middle">5.5</text>
<text x="821" y="323" font-size="15" fill="#111111" text-anchor="middle">1</text>
<rect x="530" y="334" width="386" height="28" fill="#F5F8FC" stroke="#E1E5EA"/>
<text x="625" y="353" font-size="15" fill="#111111" text-anchor="middle">6.0</text>
<text x="821" y="353" font-size="15" fill="#111111" text-anchor="middle">1</text>
<text x="720" y="386" font-size="13" fill="#5E5850" text-anchor="middle">… 150 rows in the training set</text>
</g>
<g data-key="pts" data-only="1">
<line x1="546.0" y1="420.0" x2="924.0" y2="420.0" stroke="#5E5850" stroke-width="1.2"/>
<line x1="546.0" y1="112.0" x2="546.0" y2="420.0" stroke="#5E5850" stroke-width="1.2"/>
<text x="735" y="458" text-anchor="middle" font-size="12" fill="#5E5850">study hours, tens of hours</text>
<text x="540" y="102.0" font-size="12" fill="#5E5850">probability of passing</text>
<text x="604.2" y="438" text-anchor="middle" font-size="12" fill="#5E5850">1</text>
<text x="662.3" y="438" text-anchor="middle" font-size="12" fill="#5E5850">2</text>
<text x="720.5" y="438" text-anchor="middle" font-size="12" fill="#5E5850">3</text>
<text x="778.6" y="438" text-anchor="middle" font-size="12" fill="#5E5850">4</text>
<text x="836.8" y="438" text-anchor="middle" font-size="12" fill="#5E5850">5</text>
<text x="894.9" y="438" text-anchor="middle" font-size="12" fill="#5E5850">6</text>
<text x="538" y="403.3" text-anchor="end" font-size="12" fill="#5E5850">0</text>
<line x1="546.0" y1="399.3" x2="924.0" y2="399.3" stroke="#ECECEC" stroke-width="1"/>
<text x="538" y="274.0" text-anchor="end" font-size="12" fill="#5E5850">0.5</text>
<line x1="546.0" y1="270.0" x2="924.0" y2="270.0" stroke="#ECECEC" stroke-width="1"/>
<text x="538" y="144.7" text-anchor="end" font-size="12" fill="#5E5850">1</text>
<line x1="546.0" y1="140.7" x2="924.0" y2="140.7" stroke="#ECECEC" stroke-width="1"/>
<circle cx="778.6" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="575.1" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="662.3" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="749.5" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="865.8" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="807.7" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="633.2" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="836.8" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="749.5" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="778.6" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="894.9" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="874.3" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="691.4" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="720.5" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="583.6" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="604.2" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="758.0" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="633.2" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="699.9" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="670.8" cy="399.3" r="6" fill="#C30B0A" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="882.8" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<circle cx="816.2" cy="140.7" r="6" fill="#73B222" fill-opacity="0.75" stroke="#FFFFFF" stroke-width="1.2"/>
<text x="930" y="124.7" text-anchor="end" font-size="12" fill="#5F9420">passed</text>
<text x="930" y="392" text-anchor="end" font-size="12" fill="#9C0908">failed</text>
</g>
<g data-key="cst" data-only="1">
<line x1="546.0" y1="270.0" x2="924.0" y2="270.0" stroke="#C29E08" stroke-width="2.8"/>
<foreignObject x="640" y="239.72" width="300" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#8F7406;font-weight:700" ><span><span data-tex="\hat y = 0.50"></span> for all</span></div></foreignObject>
</g>
<g data-key="rc" data-only="1">
<line x1="778.6" y1="140.7" x2="778.6" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="575.1" y1="399.3" x2="575.1" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="662.3" y1="399.3" x2="662.3" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="749.5" y1="399.3" x2="749.5" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="865.8" y1="140.7" x2="865.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="807.7" y1="140.7" x2="807.7" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="633.2" y1="399.3" x2="633.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="836.8" y1="140.7" x2="836.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="749.5" y1="140.7" x2="749.5" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="778.6" y1="399.3" x2="778.6" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="894.9" y1="140.7" x2="894.9" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="874.3" y1="140.7" x2="874.3" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="691.4" y1="399.3" x2="691.4" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="720.5" y1="399.3" x2="720.5" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="583.6" y1="399.3" x2="583.6" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="604.2" y1="399.3" x2="604.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="758.0" y1="140.7" x2="758.0" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="633.2" y1="140.7" x2="633.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="699.9" y1="399.3" x2="699.9" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="670.8" y1="399.3" x2="670.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="882.8" y1="140.7" x2="882.8" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
<line x1="816.2" y1="140.7" x2="816.2" y2="270.0" stroke="#C30B0A" stroke-width="1.8" opacity="0.8"/>
</g>
<g data-key="mb" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">log loss = 0.6931</text>
<foreignObject x="525" y="497.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>exactly <span data-tex="\ln 2"></span>: the model knows nothing</span></div></foreignObject>
</g>
<g data-key="fit" data-only="1">
<polyline points="546.0,397.2 553.3,396.7 560.5,396.2 567.8,395.6 575.1,394.9 582.3,394.1 589.6,393.1 596.9,391.9 604.2,390.4 611.4,388.7 618.7,386.7 626.0,384.4 633.2,381.6 640.5,378.4 647.8,374.6 655.0,370.3 662.3,365.3 669.6,359.6 676.8,353.1 684.1,345.8 691.4,337.7 698.7,328.8 705.9,319.1 713.2,308.8 720.5,297.9 727.7,286.5 735.0,274.9 742.3,263.2 749.5,251.6 756.8,240.3 764.1,229.4 771.3,219.2 778.6,209.7 785.9,200.9 793.2,192.9 800.4,185.8 807.7,179.4 815.0,173.8 822.2,168.9 829.5,164.7 836.8,161.0 844.0,157.9 851.3,155.2 858.6,152.9 865.8,151.0 873.1,149.3 880.4,147.9 887.7,146.8 894.9,145.8 902.2,144.9 909.5,144.2 916.7,143.7 924.0,143.2" fill="none" stroke="#73B222" stroke-width="3"/>
<foreignObject x="616" y="348.02" width="300" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5F9420;font-weight:700;justify-content:flex-end" data-tex="\hat y = \sigma(1.45\,x - 4.79)"></div></foreignObject>
</g>
<g data-key="rf" data-only="1">
<line x1="778.6" y1="140.7" x2="778.6" y2="209.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="575.1" y1="399.3" x2="575.1" y2="394.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="662.3" y1="399.3" x2="662.3" y2="365.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="749.5" y1="399.3" x2="749.5" y2="251.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="865.8" y1="140.7" x2="865.8" y2="151.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="807.7" y1="140.7" x2="807.7" y2="179.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="633.2" y1="399.3" x2="633.2" y2="381.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="836.8" y1="140.7" x2="836.8" y2="161.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="749.5" y1="140.7" x2="749.5" y2="251.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="778.6" y1="399.3" x2="778.6" y2="209.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="894.9" y1="140.7" x2="894.9" y2="145.8" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="874.3" y1="140.7" x2="874.3" y2="151.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="691.4" y1="399.3" x2="691.4" y2="337.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="720.5" y1="399.3" x2="720.5" y2="297.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="583.6" y1="399.3" x2="583.6" y2="394.9" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="604.2" y1="399.3" x2="604.2" y2="390.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="758.0" y1="140.7" x2="758.0" y2="251.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="633.2" y1="140.7" x2="633.2" y2="381.6" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="699.9" y1="399.3" x2="699.9" y2="337.7" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="670.8" y1="399.3" x2="670.8" y2="365.3" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="882.8" y1="140.7" x2="882.8" y2="151.0" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
<line x1="816.2" y1="140.7" x2="816.2" y2="179.4" stroke="#C30B0A" stroke-width="1.6" opacity="0.7"/>
</g>
<g data-key="ms" data-only="1">
<rect x="560" y="470" width="350" height="70" rx="14" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/>
<text x="735" y="496" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">log loss = 0.3770</text>
<text x="735" y="518" font-size="13" fill="#5E5850" text-anchor="middle">almost half of the constant’s loss</text>
</g>
<g data-key="nt" data-only="1">
<rect x="520" y="470" width="420" height="70" rx="14" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/>
<foreignObject x="606" y="472.6" width="248" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:700" data-tex="\hat y = \sigma(w \cdot  x + b)"></div></foreignObject>
<foreignObject x="520" y="497.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="w"></span>: feature weight, <span data-tex="b"></span>: bias, <span data-tex="\sigma"></span>: sigmoid</span></div></foreignObject>
</g>
<text x="40" y="572" class="legend" text-anchor="start">green points: passed · red: failed · yellow line: constant · green curve: trained model</text>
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
      <div class="step-kicker">Step 1 · the data: features and target</div>
      <h4>What we feed in and what we want to predict</h4>
<p>We know several numbers about each student and declare one of them to be the answer. Study hours are the feature, “passed or not” is the target.</p>
<p>There is one difference from regression: the target takes only two values, 0 and 1. The data contains no answers in between.</p>
    </div>
    <div class="step-panel" data-on="c2 pts" data-focus="pts">
      <div class="step-kicker">Step 2 · looking at the points</div>
      <h4>Labels lie on two levels, not on a curve</h4>
<p>Each student is drawn as a point. The horizontal axis is study hours, the vertical axis is the label: those who failed are at the bottom, those who passed are at the top.</p>
<p>The picture shows 22 students out of 150. On the left almost everyone is at the bottom, on the right almost everyone is at the top, and in the middle the classes are mixed. The outcome itself is uncertain there; measurement error has nothing to do with it.</p>
    </div>
    <div class="step-panel" data-on="c3 pts cst" data-focus="cst">
      <div class="step-kicker">Step 3 · the simplest model</div>
      <h4>Predict the same probability for everyone</h4>
<p>Take a model that gives every student the same probability: the share of those who passed. For these 22 students it is exactly 0.50.</p>
<p>Study hours are ignored completely. The model is clearly bad, and that is convenient: we have something to compare with.</p>
    </div>
    <div class="step-panel" data-on="c4 pts cst rc" data-focus="rc">
      <div class="step-kicker">Step 4 · how far off the model is</div>
      <h4>A miss: the distance from the label to the prediction</h4>
<p>For those who passed, the model underestimates the probability; for those who failed, it overestimates it. The length of each red segment is the miss on that student.</p>
<p>But adding up segment lengths is a poor choice. An error of 0.49 and an error of 0.99 differ by more than a factor of two: in the second case the model was confident and turned out to be wrong.</p>
    </div>
    <div class="step-panel" data-on="c5 pts cst rc mb" data-focus="mb">
      <div class="step-kicker">Step 5 · turning the misses into one number</div>
      <h4>Log loss penalizes confidence in a wrong answer</h4>
<p>For each student we pay minus the logarithm of the probability the model gave to the correct answer, and then take the mean.</p>
<p><div class="math-display" data-tex="L = -\frac{1}{N}\sum_{n=1}^{N}\bigl[y_n\ln\hat y_n + (1-y_n)\ln(1-\hat y_n)\bigr]"></div></p><p>The constant 0.50 gives exactly <span class="math-inline" data-tex="\ln 2 = 0.6931"></span>: that is the price of an honest “I don’t know”.</p>
    </div>
    <div class="step-panel" data-on="c6 pts fit rf ms" data-focus="fit ms">
      <div class="step-kicker">Step 6 · finding the best curve</div>
      <h4>A sigmoid instead of a straight line</h4>
<p>A straight line does not work for a probability: extend it to the right and you get a value above one. So the linear part is passed through a sigmoid, which squeezes any number into the interval from 0 to 1.</p>
<p>The fitted curve gives a log loss of 0.3770 against 0.6931 for the constant and gets 19 students out of 22 right.</p>
    </div>
    <div class="step-panel" data-on="c7 pts fit" data-focus="c7">
      <div class="step-kicker">Step 7 · what is missing</div>
      <h4>Hours alone do not explain everything</h4>
<p>In the middle of the picture the classes are still mixed. Part of this mixing is explained by a second feature that the plot does not show: missed classes.</p>
<p>On all 150 students, hours alone give a loss of 0.3517 and 85.3% correct answers, while hours together with absences give 0.2709 and 90.0%. So from here on the model has two features.</p>
    </div>
    <div class="step-panel" data-on="c8 pts fit nt" data-focus="c8 nt">
      <div class="step-kicker">Step 8 · the usual notation</div>
      <h4>In machine learning these are <span class="math-inline" data-tex="w"></span> and <span class="math-inline" data-tex="b"></span></h4>
<p>Statistics textbooks write the coefficients of logistic regression as <span class="math-inline" data-tex="\hat\beta_1"></span> and <span class="math-inline" data-tex="\hat\beta_0"></span>. Machine learning has a different convention: the parameters attached to features are called weights and written <span class="math-inline" data-tex="w"></span>, and the constant term is called the bias, <span class="math-inline" data-tex="b"></span>.</p>
<p>The reason is practical: there can be many features, and it is convenient when each has its own numbered weight <span class="math-inline" data-tex="(w_1,\  w_2,\  w_3)"></span> while there is still only one bias. The rest of the article uses this notation.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> in classification the answer is discrete, but the quantity we train is continuous. The model predicts a probability, the loss measures how confidently that probability missed, and the loss is what we will reduce. The “pass or fail” decision appears only at the very end, by comparison with a threshold.
</div>

---

## Part 2. The sigmoid, probability and log loss

<p>
  With one feature the model defines a curve. The weight controls its steepness, the bias its horizontal position: it says at how many study hours the chances become even. The data points lie on two levels, 0 and 1, and the curve runs between them.
</p>

<p>
  Before deriving any formulas, move the sliders and watch what happens to the curve and to the numbers below it.
</p>

<div class="lr-live-stage" id="lineFitInteractive">
  <div class="lr-live-head"><strong>Interactive: move the sigmoid and watch the log loss</strong>
    <p>The red dashed segments show the misses: the distances from each student’s label to the curve.</p></div>
  <div class="lr-live-grid">
    <div class="lr-live-figure"><svg id="lineFitSvg" viewBox="0 0 700 420" role="img" aria-label="Data points, the sigmoid and the misses"><style>#lineFitSvg { font-family: Helvetica, Arial, sans-serif; }</style></svg></div>
    <div class="lr-controls">
      <div class="lr-control"><label for="lineW"><span>Weight <span class="math-inline" data-tex="w"></span></span> <output id="lineWOut">1.00</output></label>
        <input id="lineW" type="range" min="0" max="4" value="1" step="0.05"></div>
      <div class="lr-control"><label for="lineB"><span>Bias <span class="math-inline" data-tex="b"></span></span> <output id="lineBOut">−3.00</output></label>
        <input id="lineB" type="range" min="-12" max="2" value="-3" step="0.1"></div>
      <div class="lr-live-metrics">
        <div class="lr-metric"><span>log loss</span><strong id="lineLoss">—</strong></div>
        <div class="lr-metric"><span>correct answers</span><strong id="lineAcc">—</strong></div>
      </div>
      <div class="lr-live-formula" id="lineFormula"></div>
      <p class="lr-live-note">The best possible result on these 22 students: <span class="math-inline" data-tex="w = 1.45"></span>, <span class="math-inline" data-tex="b = -4.79"></span>, log loss = 0.3770 with 19 correct out of 22.</p>
    </div>
  </div>
</div>

<script>
(function () {
  var pts = [[4,1],[0.5,0],[2,0],[3.5,0],[5.5,1],[4.5,1],[1.5,0],[5,1],[3.5,1],[4,0],[6,1],[5.5,1],[2.5,0],[3,0],[0.5,0],[1,0],[3.5,1],[1.5,1],[2.5,0],[2,0],[5.5,1],[4.5,1]];
  var svg = document.getElementById('lineFitSvg');
  if (!svg) return;
  var P = {l: 64, r: 668, t: 40, b: 350, xmin: 0, xmax: 6.6};
  function sx(v) { return P.l + (v - P.xmin) / (P.xmax - P.xmin) * (P.r - P.l); }
  function sy(v) { return P.b - v * (P.b - P.t); }
  function sig(z) { return 1 / (1 + Math.exp(-z)); }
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
    for (var i = 1; i <= 6; i++) {
      svg.appendChild(el('line', {x1: sx(i), y1: P.t, x2: sx(i), y2: P.b, stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(sx(i), P.b + 20, i, 'middle'));
    }
    [0, 0.5, 1].forEach(function (v) {
      svg.appendChild(el('line', {x1: P.l, y1: sy(v), x2: P.r, y2: sy(v), stroke: '#ECECEC', 'stroke-width': 1}));
      svg.appendChild(label(P.l - 10, sy(v) + 4, fmt(v, 1), 'end'));
    });
    svg.appendChild(el('line', {x1: P.l, y1: P.b, x2: P.r, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(el('line', {x1: P.l, y1: P.t, x2: P.l, y2: P.b, stroke: '#5E5850', 'stroke-width': 1.2}));
    svg.appendChild(label(P.r, P.b + 44, 'study hours, tens of hours', 'end'));
    svg.appendChild(label(P.l - 6, P.t - 14, 'probability of passing'));
    var d = [];
    for (var t = 0; t <= 132; t++) {
      var xv = P.xmin + (P.xmax - P.xmin) * t / 132;
      d.push((t ? 'L' : 'M') + sx(xv) + ' ' + sy(sig(w * xv + b)));
    }
    svg.appendChild(el('path', {d: d.join(' '), fill: 'none', stroke: '#73B222', 'stroke-width': 3}));
    var seen = {};
    pts.forEach(function (p) {
      var key = p[0] + '_' + p[1];
      var n = seen[key] || 0;
      seen[key] = n + 1;
      var px = sx(p[0]) + n * 9;
      var pred = sig(w * p[0] + b);
      svg.appendChild(el('line', {x1: px, y1: sy(p[1]), x2: px, y2: sy(pred),
                                  stroke: '#C30B0A', 'stroke-width': 1.7, 'stroke-dasharray': '3 3', opacity: 0.85}));
      svg.appendChild(el('circle', {cx: px, cy: sy(p[1]), r: 5.5, fill: p[1] ? '#73B222' : '#C30B0A',
                                    'fill-opacity': 0.8, stroke: '#ffffff', 'stroke-width': 1.2}));
    });
  }
  function update() {
    var w = +document.getElementById('lineW').value;
    var b = +document.getElementById('lineB').value;
    var sum = 0, right = 0;
    pts.forEach(function (p) {
      var q = sig(w * p[0] + b);
      q = Math.min(Math.max(q, 1e-12), 1 - 1e-12);
      sum += -(p[1] * Math.log(q) + (1 - p[1]) * Math.log(1 - q));
      if ((q > 0.5 ? 1 : 0) === p[1]) right += 1;
    });
    sum /= pts.length;
    document.getElementById('lineWOut').textContent = fmt(w, 2);
    document.getElementById('lineBOut').textContent = fmt(b, 2).replace('-', '−');
    document.getElementById('lineLoss').textContent = fmt(sum, 4);
    document.getElementById('lineAcc').textContent = right + ' of 22';
    var fNode = document.getElementById('lineFormula');
    var fTex = '\\hat y = \\sigma(' + fmt(w, 2).replace(',', '.') + '\\cdot x ' + (b >= 0 ? '+ ' : '- ') + fmt(Math.abs(b), 2).replace(',', '.') + ')';
    if (window.katex) { window.katex.render(fTex, fNode, {throwOnError: false}); }
    else { fNode.textContent = 'ŷ = σ(' + fmt(w, 2) + ' · x ' + (b >= 0 ? '+ ' : '− ') + fmt(Math.abs(b), 2) + ')'; }
    draw(w, b);
  }
  document.getElementById('lineW').addEventListener('input', update);
  document.getElementById('lineB').addEventListener('input', update);
  update();
})();
</script>

<p>
  There are two metrics here. Accuracy counts only the hits and does not tell “barely right” from “confidently right”: you can change the curve a lot without moving accuracy at all. Log loss sees each probability separately, which is why it is the one we minimize.
</p>

### Why not a straight line

<p>
  The first idea that comes to mind is to train ordinary linear regression on the labels 0 and 1. It fails for two reasons at once. A straight line has no bounds: at sixty study hours it outputs 1.4, and that is not a probability. And it does not saturate: a student who studied twice as long as everyone else pulls the line toward themselves, although their case is already clear.
</p>

<p>
  So the linear part is left as it is, and a function that squeezes any number into the interval from zero to one is placed on top:
</p>

<p><div class="math-display" data-tex="\hat y = \sigma(z) = \frac{1}{1 + e^{-z}}, \qquad z = wx + b"></div></p>

<p>
  The quantity <span class="math-inline" data-tex="z"></span> is called the logit. The sigmoid has an inverse function, and it explains the name: the logit equals the logarithm of the odds.
</p>

<p><div class="math-display" data-tex="z = \ln\frac{\hat y}{1 - \hat y}"></div></p>

<p>
  This tells us what the weights mean. A weight of 0.8 on hours means that every ten hours of study raise the logit by 0.8, that is, multiply the odds of passing by <span class="math-inline" data-tex="e^{0.8} \approx 2.2"></span>. This is about the odds, the ratio of “pass” to “fail”, and not about the probability.
</p>

### Where log loss comes from

<p>
  The loss function here is derived. The model states a probability for each outcome; the probability that it predicted the whole training set correctly equals the product over all students:
</p>

<p><div class="math-display" data-tex="\prod_{n=1}^{N} \hat y_n^{\,y_n}\,(1-\hat y_n)^{1-y_n}"></div></p>

<p>
  The exponents work as a switch: when <span class="math-inline" data-tex="y_n = 1"></span>, <span class="math-inline" data-tex="\hat y_n"></span> remains; when <span class="math-inline" data-tex="y_n = 0"></span>, <span class="math-inline" data-tex="1-\hat y_n"></span> remains. A product of hundreds of small numbers is awkward and numerically dangerous, so we take the logarithm, which turns the product into a sum. Maximizing the sum of logarithms is the same as minimizing it with a minus sign, and dividing by <span class="math-inline" data-tex="N"></span> makes the result comparable between batches:
</p>

<p><div class="math-display" data-tex="L = -\frac{1}{N}\sum_{n=1}^{N}\bigl[y_n\ln\hat y_n + (1-y_n)\ln(1-\hat y_n)\bigr]"></div></p>

<table class="shape-table">
  <tr><th>Step</th><th>What it does</th></tr>
  <tr><td>Probability of the truth</td><td>picks the one of the two numbers <span class="math-inline" data-tex="\hat y"></span> and <span class="math-inline" data-tex="1 - \hat y"></span> that matches the label</td></tr>
  <tr><td>Logarithm with a minus</td><td>turns the product into a sum and penalizes a confident error without limit</td></tr>
  <tr><td>Mean</td><td>returns a single scalar, comparable between batches of different sizes</td></tr>
</table>

<div class="callout-blue">
  <strong>Why not squared error:</strong> you can compute it here too, but training will go badly. On the backward pass MSE gets the factor <span class="math-inline" data-tex="\hat y(1-\hat y)"></span>, which is close to zero where the model is confident. If the model is confidently wrong, for example it said 0.99 about a student who failed, the MSE error signal is 50.5 times weaker than that of log loss, and the model corrects itself painfully slowly. On our batch of four students the gradient for the hours weight is −0.2516 with log loss and −0.0570 with MSE. On top of that, MSE over a sigmoid is not convex: for a single object with <span class="math-inline" data-tex="x = 1,\ y = 1"></span> the second derivative becomes negative when <span class="math-inline" data-tex="w &lt; -\ln 2"></span>.
</div>

<div class="callout-yellow">
  <strong>Exact zero and one are not allowed as predictions.</strong> Log loss takes a logarithm, so <span class="math-inline" data-tex="\hat y = 0"></span> for a student who passed gives infinity. Mathematically the sigmoid never outputs exactly zero or one, but in float64 it does: at <span class="math-inline" data-tex="z \ge 37"></span> you get exactly one, at <span class="math-inline" data-tex="z \le -710"></span> exactly zero. So in practice the loss is computed not through <code>log(sigmoid(z))</code> but directly from the logits, with a stable formula that we will cover in Part 12.
</div>

### How parameters are usually written

<p>
  Statistics textbooks write the coefficients of logistic regression as <span class="math-inline" data-tex="\hat\beta_1"></span> and <span class="math-inline" data-tex="\hat\beta_0"></span>. Machine learning has a different convention: the parameters attached to features are called weights and written <span class="math-inline" data-tex="w"></span>, and the constant term is called the bias, <span class="math-inline" data-tex="b"></span>.
</p>

<p><div class="math-display" data-tex="\hat y = \sigma(\hat\beta_1 x + \hat\beta_0) \qquad\Longleftrightarrow\qquad \hat y = \sigma(wx + b)"></div></p>

<p>
  The reason is practical. There can be many features, and it is convenient when each has its own numbered weight, <span class="math-inline" data-tex="w_1, w_2, \dots, w_P"></span>, while there is a single bias for the whole model. In this form the weights naturally stack into a column <span class="math-inline" data-tex="\mathbf{w}"></span>, and the whole notation becomes matrix notation.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> the sigmoid turns the answer into a probability, and log loss makes a confident error cost more than a cautious one. The first bounds the output, the second is derived from the likelihood, and on the backward pass together they give the simple difference <span class="math-inline" data-tex="\hat y - y"></span>.
</div>

---

## Part 3. The model as a single neuron

<p>
  The model assumes that the chances of passing add up from the contribution of hours, the contribution of absences and some base value. Such a model has three parameters, and the job of training is to choose them so that the predicted probabilities agree with the real outcomes as well as possible.
</p>

<p>
  It is convenient to draw it as a single neuron: two inputs, each with its own weight, everything meets in a summation node, the bias is added from below, then comes the sigmoid, and the probability comes out on the right. The same picture will appear again in a neural network: there will be thousands of such neurons, but each one is built the same way.
</p>

<div class="callout-blue">
  <strong>What the sign of a weight means:</strong> a positive weight says that the feature raises the chances, a negative one that it lowers them. The weight of absences will be negative: the model will find this out by itself.
</div>

<p>Let us see step by step what happens to one student inside the model.</p>

<div class="stage" id="stageNN" tabindex="0">
  <div class="stage-figure">
<svg id="nn" viewBox="0 0 960 442" role="img" aria-label="The model as a single neuron: two inputs, two weights, the bias, the sigmoid and the probability">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">one student goes through the model from left to right</text>
<g data-key="inp"><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>hours</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>absences</span></div></foreignObject></g>
<g data-key="wts"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject></g>
<g data-key="bias"><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>bias</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject></g>
<g data-key="z"><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>logit</span></div></foreignObject></g>
<g data-key="sg"><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="420" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\sigma(\cdot)"></div></foreignObject><line x1="405" y1="348" x2="515" y2="348" stroke="#8A847B" stroke-width="1.2"/><line x1="405" y1="282" x2="515" y2="282" stroke="#8A847B" stroke-width="1.2" stroke-dasharray="3 3"/><polyline points="405.0,347.8 407.8,347.8 410.5,347.7 413.2,347.6 416.0,347.5 418.8,347.3 421.5,347.0 424.2,346.7 427.0,346.2 429.8,345.7 432.5,344.9 435.2,343.8 438.0,342.5 440.8,340.8 443.5,338.6 446.2,336.0 449.0,332.7 451.8,328.9 454.5,324.6 457.2,319.9 460.0,315.0 462.8,310.1 465.5,305.4 468.2,301.1 471.0,297.3 473.8,294.0 476.5,291.4 479.2,289.2 482.0,287.5 484.8,286.2 487.5,285.1 490.2,284.3 493.0,283.8 495.8,283.3 498.5,283.0 501.2,282.7 504.0,282.5 506.8,282.4 509.5,282.3 512.2,282.2 515.0,282.2" fill="none" stroke="#8F7406" stroke-width="2.4"/><foreignObject x="350" y="350" width="220" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\sigma(z) = \dfrac{1}{1 + e^{-z}}"></div></foreignObject></g>
<g data-key="yh"><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>probability</span></div></foreignObject></g>
<g data-key="cmp" data-only="1"><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#nn-arw)"/><foreignObject x="620" y="207" width="120" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" ><span>log loss</span></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>true label</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#nn-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>loss</span></div></foreignObject><foreignObject x="550" y="287" width="340" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="\ell = -\bigl[y\ln\hat y + (1-y)\ln(1-\hat y)\bigr]"></div></foreignObject></g>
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
      <div class="step-kicker">Step 1 · the input</div>
      <h4>A student is two numbers</h4>
<p><b>1) <span class="math-inline" data-tex="x_1,\  x_2"></span>: the input.</b> Study hours in tens of hours and missed classes in tens. The model knows nothing else about the student.</p>
<p>These two numbers come from outside and do not change during training.</p>
    </div>
    <div class="step-panel" data-on="inp wts mm1" data-focus="wts">
      <div class="step-kicker">Step 2 · the weights</div>
      <h4>Each input has its own multiplier</h4>
<p><b>2) <span class="math-inline" data-tex="w_1,\  w_2"></span>: the weights.</b> One per feature: how much ten hours of study raise the chances and how much ten absences lower them.</p>
<p>These are the first two of the numbers the model will tune.</p>
    </div>
    <div class="step-panel" data-on="inp wts z mm1 mm2" data-focus="z">
      <div class="step-kicker">Step 3 · the weighted sum</div>
      <h4>Adding up the products</h4>
<p><b>3) <span class="math-inline" data-tex="z = x_1\cdot w_1 + x_2\cdot w_2 + b"></span>.</b> Exactly the same linear combination as in linear regression. It has a name: the logit.</p>
<p><div class="math-display" data-tex="z = x_1 w_1 + x_2 w_2 + b"></div></p>
    </div>
    <div class="step-panel" data-on="inp wts z bias mm1 mm2" data-focus="bias">
      <div class="step-kicker">Step 4 · the bias</div>
      <h4>One number that is not tied to any feature</h4>
<p><b>3) … + <span class="math-inline" data-tex="b"></span>.</b> The bias moves the whole curve right or left: it sets how many hours are needed “on average” for the chances to become even.</p>
<p>Without it the boundary would have to pass through zero: a student who did not study at all and missed nothing would get exactly 0.5.</p>
    </div>
    <div class="step-panel" data-on="inp wts z bias sg mm2 mm3" data-focus="sg">
      <div class="step-kicker">Step 5 · the sigmoid</div>
      <h4>Turns any number into a probability</h4>
<p><b>4) <span class="math-inline" data-tex="\hat y = \sigma(z)"></span>.</b> The logit can be any number from minus to plus infinity, while a probability has to lie between zero and one. The sigmoid converts the first into the second.</p>
<p><div class="math-display" data-tex="\sigma(z) = \frac{1}{1 + e^{-z}}"></div></p><p>This is where logistic regression differs from linear regression. The rest of the neuron is built the same way.</p>
    </div>
    <div class="step-panel" data-on="inp wts z bias sg yh mm3" data-focus="yh">
      <div class="step-kicker">Step 6 · the output</div>
      <h4>The answer is a probability, not yes/no</h4>
<p>At <span class="math-inline" data-tex="z = 0"></span> the sigmoid gives 0.5, for large positive <span class="math-inline" data-tex="z"></span> almost one, for large negative values almost zero. Very confident answers appear far from the boundary, where the sigmoid saturates.</p>
<p>To get a “pass or fail” decision, the probability is then compared with a threshold, usually 0.5. But the model is trained on probabilities, not on decisions.</p>
    </div>
    <div class="step-panel" data-on="z sg yh cmp mm4" data-focus="cmp">
      <div class="step-kicker">Step 7 · the miss</div>
      <h4>Comparing with the true label</h4>
<p>During training the real outcome is known. The model pays minus the logarithm of the probability it gave to the correct answer.</p>
<p><div class="math-display" data-tex="\ell = -\bigl[y\ln \hat y + (1-y)\ln(1-\hat y)\bigr]"></div></p><p>The formula looks like two formulas, but it is one expression: when <span class="math-inline" data-tex="y = 1"></span> the second term disappears, when <span class="math-inline" data-tex="y = 0"></span> the first one does.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> logistic regression differs from linear regression by one block in the diagram. To the left of the sigmoid is the same weighted sum; to the right, a probability instead of a number and a logarithm instead of a square. The three trained numbers stay the same.
</div>

---

## Part 4. Moving to matrix notation

<p>
  The expression <span class="math-inline" data-tex="z = x_1w_1 + x_2w_2 + b"></span> is correct, but convenient only while there are two or three features. With thirty you can no longer write such a line out, and with a thousand the formula stops telling you anything.
</p>

<p>
  Matrix notation solves this problem. The features go into a row, the weights into a column, and instead of a sum over indices there is one product that looks the same for two features and for a thousand. The sigmoid adds no complication: it is applied to each cell separately.
</p>

<div class="callout-blue">
  <strong>What “dimensions cancel” means:</strong> in the product <span class="math-inline" data-tex="[1\times P]\cdot[P\times 1]"></span> the inner numbers have to match, and the outer ones give the shape of the result: <span class="math-inline" data-tex="[1\times 1]"></span>. In our example <span class="math-inline" data-tex="P = 2"></span>, so <span class="math-inline" data-tex="[1\times 2]\cdot[2\times 1] = [1\times 1]"></span>: the two disappears, and after the multiplication one number is left of the student.
</div>

<p>Let us see step by step how a sum over indices turns into a matrix product.</p>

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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the same sum, written so that it does not grow with the number of features</text>
<g data-key="nrn"><line x1="94.1" y1="127.3" x2="238.0" y2="187.9" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="96.0" y1="198.0" x2="236.0" y2="198.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><line x1="94.1" y1="268.7" x2="238.0" y2="208.1" stroke="#5E5850" stroke-width="1.8" marker-end="url(#mx-arw)"/><circle cx="72" cy="118" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="95" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><circle cx="72" cy="198" r="23" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="49" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><circle cx="72" cy="278" r="23" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="49" y="255" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><circle cx="262" cy="198" r="23" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="239" y="175" width="46" height="46"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="146.545" y="138.019" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="141.5" y="173" width="70" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><foreignObject x="166.933" y="234.903" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><text x="168" y="338" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">index notation</text></g>
<g data-key="row">
<rect x="360" y="112" width="120" height="44" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="420" y1="112" x2="420" y2="156" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="335" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="385" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<text x="420" y="202" class="cap" text-anchor="middle">features in a row</text>
<foreignObject x="360.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="420.00" y="112.00" width="60.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="col">
<foreignObject x="466" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="512" y="100" width="46" height="88" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="512" y1="144" x2="558" y2="144" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="450" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="500" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="512.00" y="100.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="512.00" y="144.00" width="46.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="mul" data-only="1">
<foreignObject x="544" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="590" y="112" width="44" height="44" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="577" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="620" y="115.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="666" y="112" width="44" height="44" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="603" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="653" y="153.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<foreignObject x="390" y="211.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>: the inner <span data-tex="P"></span> cancel</span></div></foreignObject>
<foreignObject x="590.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="666.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="sg" data-only="1">
<line x1="716" y1="134" x2="748" y2="134" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#mx-arw)"/>
<foreignObject x="702" y="91.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="760" y="112" width="44" height="44" rx="2" fill="#C29E08" opacity="0.25" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="697" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="736" y="153.48" width="92" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\sigma(z)"></div></foreignObject>
<line x1="812" y1="134" x2="844" y2="134" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#mx-arw)"/>
<rect x="856" y="112" width="44" height="44" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="793" y="83.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="848" y="160" width="60" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat y"></div></foreignObject>
<text x="790" y="246" class="cap" text-anchor="middle">the sigmoid is applied to each cell separately</text>
<foreignObject x="760.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\sigma(z)"></div></foreignObject><foreignObject x="856.00" y="112.00" width="44.00" height="44.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject></g>
<g data-key="bat" data-only="1">
<rect x="360" y="300" width="120" height="96" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="420" y1="300" x2="420" y2="396" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="360" y1="324" x2="480" y2="324" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="360" y1="348" x2="480" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="360" y1="372" x2="480" y2="372" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="335" y="271.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P=4\times 2"></div></foreignObject>
<foreignObject x="385" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="466" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="512" y="322" width="46" height="52" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="512" y1="348" x2="558" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="450" y="293.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="500" y="371.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="544" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="590" y="336" width="44" height="26" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="577" y="359.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="620" y="329.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="666" y="300" width="44" height="96" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="666" y1="324" x2="710" y2="324" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="666" y1="348" x2="710" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="666" y1="372" x2="710" y2="372" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="628" y="257.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="628" y="273.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="653" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<line x1="716" y1="348" x2="748" y2="348" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#mx-arw)"/>
<foreignObject x="702" y="305.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="760" y="300" width="44" height="96" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="760" y1="324" x2="804" y2="324" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="760" y1="348" x2="804" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="760" y1="372" x2="804" y2="372" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="722" y="257.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="722" y="273.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="747" y="393.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<text x="860" y="340" class="cap" text-anchor="middle">whole batch</text>
<text x="860" y="364" class="cap" text-anchor="middle">in one line</text>
<foreignObject x="360.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="420.00" y="300.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="360.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="420.00" y="324.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="360.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="420.00" y="348.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="360.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="420.00" y="372.00" width="60.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject><foreignObject x="512.00" y="322.00" width="46.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="512.00" y="348.00" width="46.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject><foreignObject x="590.00" y="336.00" width="44.00" height="26.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.9px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="666.00" y="300.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><foreignObject x="666.00" y="324.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><foreignObject x="666.00" y="348.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{3}"></div></foreignObject><foreignObject x="666.00" y="372.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="z_{4}"></div></foreignObject><foreignObject x="760.00" y="300.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="760.00" y="324.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="760.00" y="348.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="760.00" y="372.00" width="44.00" height="24.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.1px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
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
<p><b>1) <span class="math-inline" data-tex="\mathbf{x} = [x_1\ \ x_2]"></span>.</b> The order is fixed once and for all: the first number is always hours, the second is always absences.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="nrn row col mm1" data-focus="col">
      <div class="step-kicker">Step 3 · weights in a column</div>
      <h4>The same order as the features</h4>
<p><b>2) <span class="math-inline" data-tex="\mathbf{w} = [w_1;\ w_2]"></span>.</b> The first row of the column holds the weight of hours, the second the weight of absences. This correspondence turns the sum into a single operation.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="row col mul mm1 mm2" data-focus="mul">
      <div class="step-kicker">Step 4 · row times column</div>
      <h4>The inner dimensions match</h4>
<p><b>3) <span class="math-inline" data-tex="z = \mathbf{x}\cdot \mathbf{w} + b"></span>.</b> The row runs along the column: elements with the same index are multiplied, and the results are added. This is exactly the sum from step 1.</p>
<p><div class="math-display" data-tex="\mathbf{x}\mathbf{w} + b = \sum_{p=1}^{P} x_p w_p + b \qquad [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]"></div></p><p>The result has shape <span class="math-inline" data-tex="1 \times  1"></span>, so it is an ordinary number. So far everything is exactly as in linear regression.</p>
    </div>
    <div class="step-panel" data-on="mul sg mm3" data-focus="sg">
      <div class="step-kicker">Step 5 · the sigmoid</div>
      <h4>It keeps the shape because it works cell by cell</h4>
<p><b>4) <span class="math-inline" data-tex="\hat y = \sigma(z)"></span>.</b> The sigmoid works on one number. It is applied to a matrix elementwise: the number of cells stays the same, and each one is processed independently of its neighbors.</p>
<p><div class="math-display" data-tex="\sigma\bigl(X\mathbf{w} + b\bigr)_n = \sigma(z_n)"></div></p><p>We will need this on the backward pass: since the cells do not mix, the derivative of the sigmoid is also taken cell by cell.</p>
    </div>
    <div class="step-panel" data-on="sg bat mm3" data-focus="bat">
      <div class="step-kicker">Step 6 · the whole batch at once</div>
      <h4>Rows are stacked on top of each other</h4>
<p>If you put the students as rows into a matrix <span class="math-inline" data-tex="X"></span>, the same operation makes all the predictions in one go. There is still only one column of weights: the model is shared by everyone.</p>
<p><div class="math-display" data-tex="\begin{gathered}\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)\\[4pt] [N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="bat mm3" data-focus="bat">
      <div class="step-kicker">Step 7 · why this is useful</div>
      <h4>One line of code instead of a loop</h4>
<p>In code this is <code>sigmoid(X @ w + b)</code>, with no loop over objects and no indices. Linear algebra libraries perform this multiplication orders of magnitude faster than a Python loop.</p>
<p>From here on, all the forward and backward pass formulas in the article are written in this form. We will not need indices again.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> matrix notation introduces a convention about shapes, not new math. It computes the same sum, does not get longer as features are added, and lets you process the whole batch without a single loop. The elementwise sigmoid fits into this notation unchanged.
</div>

---

## Part 5. The forward pass for one object

<p>
  The next two parts contain no numbers at all. This is deliberate: while the cells hold symbols, you can see how the operation is built. We will plug in the numbers in Part 7, on the same diagram and in the same order.
</p>

<p>
  We start with one student. The input is a row of two numbers and a column of the same length; the output is one cell, which the sigmoid turns into a probability. The whole operation comes down to the rule “the row runs along the column” plus one function.
</p>

<p>Let us see step by step how a row of features turns into a probability.</p>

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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">shapes and formulas · there are no values here, they come in Part 7</text>
<g data-key="x">
<rect x="60" y="130" width="130" height="46" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="125" y1="130" x2="125" y2="176" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="40" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times P=1\times 2"></div></foreignObject>
<foreignObject x="90" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{x}"></div></foreignObject>
<foreignObject x="60.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1}"></div></foreignObject><foreignObject x="125.00" y="130.00" width="65.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="182" y="135.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="234" y="108" width="46" height="90" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="234" y1="153" x2="280" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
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
<foreignObject x="410" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="z"></div></foreignObject>
<foreignObject x="422.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject></g>
<g data-key="sg">
<line x1="476" y1="153" x2="508" y2="153" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#f1-arw)"/>
<foreignObject x="462" y="110.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="520" y="130" width="46" height="46" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="458" y="101.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<foreignObject x="508" y="173.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat y"></div></foreignObject>
<foreignObject x="520.00" y="130.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject></g>
<g data-key="cmp" data-only="1">
<rect x="520" y="250" width="46" height="46" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="508" y="293.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="y"></div></foreignObject>
<foreignObject x="574" y="261.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#111111;font-weight:400" data-tex="1\times 1"></div></foreignObject>
<line x1="557" y1="248" x2="557" y2="184" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#f1-arw)"/>
<line x1="576" y1="153" x2="612" y2="153" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#f1-arr)"/>
<rect x="626" y="122" width="290" height="70" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="536.5" y="126.6" width="469" height="36"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\ell = -[y\ln\hat y + (1-y)\ln(1-\hat y)]"></div></foreignObject>
<text x="771" y="176" class="cap" text-anchor="middle">one number, just like the prediction</text>
<foreignObject x="520.00" y="250.00" width="46.00" height="46.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject></g>
<g data-key="cell" data-only="1">
<rect x="60" y="130" width="130" height="46" fill="#C30B0A" opacity="0.12"/>
<rect x="60" y="130" width="130" height="46" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="234" y="108" width="46" height="90" fill="#C30B0A" opacity="0.12"/>
<rect x="234" y="108" width="46" height="90" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="422" y="130" width="46" height="46" fill="#C30B0A" opacity="0.14"/>
<rect x="422" y="130" width="46" height="46" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<text x="264" y="256" class="cap" text-anchor="middle">crimson marks the row, the column and the cell they produce</text>
</g>
<g data-key="shp" data-only="1">
<rect x="60" y="316" width="840" height="128" rx="12" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/>
<text x="78" y="342" class="cap" text-anchor="start">THE SHAPE RULE</text>
<text x="78" y="372" class="val" text-anchor="start">the inner dimensions have to match and cancel, the outer ones give the shape of the result</text>
<foreignObject x="78" y="378.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="[1 \times  P] \cdot  [P \times  1] = [1 \times  1]"></span>, with <span data-tex="P = 2"></span>: <span data-tex="[1 \times  2] \cdot  [2 \times  1] = [1 \times  1]"></span></span></div></foreignObject>
<text x="78" y="428" class="val" text-anchor="start">the sigmoid, addition and subtraction keep the shape</text>
</g>
<text x="40" y="456" class="legend" text-anchor="start">blue: data · dark yellow: trained numbers · green: result · red: loss</text>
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
<p>One student is a row: first hours, then absences. Its shape is <span class="math-inline" data-tex="1 \times  P"></span>, in our example <span class="math-inline" data-tex="1 \times  2"></span>.</p>
<p><div class="math-display" data-tex="\mathbf{x} \in \mathbb{R}^{1\times P}\quad(1\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="x w mm1" data-focus="w">
      <div class="step-kicker">Step 2 · the weights</div>
      <h4>A column of the same length</h4>
<p>The weights live separately from the data: they are the same for all students and change only during training. This is what the dark fill in the diagrams means.</p>
<p><div class="math-display" data-tex="\mathbf{w} \in \mathbb{R}^{P\times 1}\quad(2\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="x w z cell mm2" data-focus="cell">
      <div class="step-kicker">Step 3 · row times column</div>
      <h4>Two products add up into one cell</h4>
<p>The inner dimensions <span class="math-inline" data-tex="P = 2"></span> meet and cancel, leaving <span class="math-inline" data-tex="[1 \times  1]"></span>: after the multiplication one number is left of the student.</p>
<p><div class="math-display" data-tex="\begin{gathered}\mathbf{x}\mathbf{w} = x_1w_1 + x_2w_2\\[4pt] [1\times P]\cdot[P\times 1] \rightarrow [1\times 1]\qquad [1\times 2]\cdot[2\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="x w bb z mm2" data-focus="bb z">
      <div class="step-kicker">Step 4 · the bias and the logit</div>
      <h4>The bias is added to the finished number</h4>
<p>The bias is not tied to any feature. The result is called the logit: it is not a probability yet, just an arbitrary real number.</p>
<p><div class="math-display" data-tex="z = \mathbf{x}\mathbf{w} + b"></div></p>
    </div>
    <div class="step-panel" data-on="z sg mm3" data-focus="sg">
      <div class="step-kicker">Step 5 · the sigmoid</div>
      <h4>The logit becomes a probability</h4>
<p>One cell in, one cell out: the shape does not change. The range does: any <span class="math-inline" data-tex="z"></span> turns into a number strictly between zero and one.</p>
<p><div class="math-display" data-tex="\hat y = \sigma(z) = \frac{1}{1 + e^{-z}}"></div></p>
    </div>
    <div class="step-panel" data-on="sg cmp mm4" data-focus="cmp">
      <div class="step-kicker">Step 6 · the loss</div>
      <h4>Comparing with the label gives a scalar</h4>
<p>The true label is also one number, but it can take only two values. The loss looks at the probability the model gave to the correct option and takes minus the logarithm.</p>
<p><div class="math-display" data-tex="\ell = -\bigl[y\ln\hat y + (1-y)\ln(1-\hat y)\bigr]"></div></p><p>If the model was confidently right, the logarithm is close to zero. If it was confidently wrong, the loss shoots up without limit.</p>
    </div>
    <div class="step-panel" data-on="x w z sg shp" data-focus="shp">
      <div class="step-kicker">Step 7 · what follows from this</div>
      <h4>The shape of the answer does not depend on the number of features</h4>
<p>However many columns the table has, a row times a column gives one cell, and the sigmoid does not change that. So the same line of code works for two features and for two hundred.</p>
<p>Checking shapes is the cheapest diagnostic: almost all errors in linear model code come down to mixed-up dimensions, and you can find them on paper in a minute.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<table class="shape-table">
  <tr><th>Symbol</th><th>What it is</th><th>Shape</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{x}"></span></td><td>features of one student</td><td><span class="math-inline" data-tex="1\times P"></span></td><td><span class="math-inline" data-tex="1 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>one weight per feature</td><td><span class="math-inline" data-tex="P\times 1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>bias</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="z = \mathbf{x}\mathbf{w} + b"></span></td><td>logit</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat y = \sigma(z)"></span></td><td>probability</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> the shape of the answer depends neither on the number of features nor on the sigmoid. A row times a column gives one cell, an elementwise function keeps it, so the same line of code works for two features and for two hundred.
</div>

---

## Part 6. The forward pass for a batch

<p>
  There is no need to process students one at a time: the same operation runs for all rows at once. The matrix <span class="math-inline" data-tex="X"></span> just stacks the objects on top of each other, the weights stay the same, and the output is a column of probabilities as tall as the batch.
</p>

<p>
  We will also take the chain to its end: compare the probabilities with the labels and reduce everything to one number. The loss is computed during the forward pass, there is no separate procedure for it.
</p>

<div class="callout-blue">
  <strong>Where the shapes do not match literally:</strong> there is one bias, but we add it to a column of shape <span class="math-inline" data-tex="N\times 1"></span>, in the example <span class="math-inline" data-tex="4\times 1"></span>. It is copied across all rows, and in numpy this is done by broadcasting. Remember this spot: on the backward pass the copying turns into summation, and that is the only non-obvious detail in the whole derivation.
</div>

<p>Let us see step by step how a batch turns into a loss.</p>

<div class="stage" id="stageFB" tabindex="0">
  <div class="stage-figure">
<svg id="fb" viewBox="0 0 960 500" role="img" aria-label="The forward pass for a batch, in shapes">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the same operation for all four students at once</text>
<g data-key="X">
<rect x="40" y="120" width="110" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="95" y1="120" x2="95" y2="260" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="155" x2="150" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="190" x2="150" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="40" y1="225" x2="150" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="35" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P"></div></foreignObject><foreignObject x="35" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject>
<foreignObject x="60" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
<foreignObject x="40.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="95.00" y="120.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="40.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="95.00" y="155.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="40.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="95.00" y="190.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="40.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="95.00" y="225.00" width="55.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="w">
<foreignObject x="138" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="188" y="155" width="46" height="70" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<line x1="188" y1="190" x2="234" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="151" y="112.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1"></div></foreignObject><foreignObject x="151" y="128.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject>
<foreignObject x="176" y="222.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
<foreignObject x="188.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{1}"></div></foreignObject><foreignObject x="188.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="w_{2}"></div></foreignObject></g>
<g data-key="bb">
<foreignObject x="226" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="276" y="173" width="46" height="34" rx="2" fill="#C29E08" opacity="0.85" stroke="#ffffff" stroke-width="1"/>
<foreignObject x="264" y="204.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
<foreignObject x="276.00" y="173.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject></g>
<g data-key="zc">
<foreignObject x="314" y="171.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="364" y="120" width="46" height="140" rx="2" fill="#73B222" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="364" y1="155" x2="410" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="190" x2="410" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="364" y1="225" x2="410" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="327" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="327" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="352" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\mathbf{z}"></div></foreignObject>
<foreignObject x="364.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{1}"></div></foreignObject><foreignObject x="364.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{2}"></div></foreignObject><foreignObject x="364.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{3}"></div></foreignObject><foreignObject x="364.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="z_{4}"></div></foreignObject></g>
<g data-key="sg">
<line x1="418" y1="190" x2="452" y2="190" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#fb-arw)"/>
<foreignObject x="405" y="147.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="464" y="120" width="46" height="140" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="464" y1="155" x2="510" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="464" y1="190" x2="510" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="464" y1="225" x2="510" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="427" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="427" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="452" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
<foreignObject x="464.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{1}"></div></foreignObject><foreignObject x="464.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{2}"></div></foreignObject><foreignObject x="464.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{3}"></div></foreignObject><foreignObject x="464.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="\hat y_{4}"></div></foreignObject></g>
<g data-key="y">
<rect x="556" y="120" width="46" height="140" rx="2" fill="#3576C0" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="556" y1="155" x2="602" y2="155" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="556" y1="190" x2="602" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="556" y1="225" x2="602" y2="225" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="519" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="519" y="93.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="544" y="257.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
<text x="579" y="308" class="cap" text-anchor="middle">zeros and ones</text>
<foreignObject x="556.00" y="120.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{1}"></div></foreignObject><foreignObject x="556.00" y="155.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{2}"></div></foreignObject><foreignObject x="556.00" y="190.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{3}"></div></foreignObject><foreignObject x="556.00" y="225.00" width="46.00" height="35.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="y_{4}"></div></foreignObject></g>
<g data-key="L">
<line x1="518" y1="190" x2="546" y2="190" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#fb-arw)"/>
<line x1="610" y1="190" x2="646" y2="190" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fb-arr)"/>
<rect x="660" y="150" width="250" height="80" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="750" y="155.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="L"></div></foreignObject>
<foreignObject x="575" y="185.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>mean <span data-tex="-\ln "></span> of the probability</span></div></foreignObject>
<text x="785" y="224" class="cap" text-anchor="middle">given to the truth</text>
</g>
<g data-key="row" data-only="1">
<rect x="40" y="155" width="110" height="35" fill="#C30B0A" opacity="0.12"/>
<rect x="40" y="155" width="110" height="35" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="188" y="155" width="46" height="70" fill="#C30B0A" opacity="0.12"/>
<rect x="188" y="155" width="46" height="70" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="364" y="155" width="46" height="35" fill="#C30B0A" opacity="0.14"/>
<rect x="364" y="155" width="46" height="35" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="464" y="155" width="46" height="35" fill="#C30B0A" opacity="0.14"/>
<rect x="464" y="155" width="46" height="35" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<foreignObject x="10" y="279.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>the second row of <span data-tex="X"></span> meets the same column <span data-tex="\mathbf{w}"></span></span></div></foreignObject>
</g>
<g data-key="note" data-only="1">
<rect x="60" y="330" width="840" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
<text x="78" y="356" class="cap" text-anchor="start">WHERE THE SHAPES DO NOT MATCH LITERALLY</text>
<foreignObject x="78" y="364.16" width="862" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="b"></span>: one number added to a <span data-tex="4 \times  1"></span> column, so it is copied across all rows</span></div></foreignObject>
<text x="78" y="414" class="val" text-anchor="start">on the backward pass this copying turns into summation</text>
</g>
<text x="40" y="480" class="legend" text-anchor="start">blue: data · dark yellow: trained numbers · green: logits and probabilities · red: loss</text>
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
      <h4>Students are stacked on top of each other</h4>
<p>There are as many rows as students and as many columns as features. The column order is the same as it was for one object.</p>
<p><div class="math-display" data-tex="X \in \mathbb{R}^{N\times P}\quad(4\times 2)"></div></p>
    </div>
    <div class="step-panel" data-on="X w mm1" data-focus="w">
      <div class="step-kicker">Step 2 · the weights are the same</div>
      <h4>One model for the whole batch</h4>
<p>The weights are not copied per row: there is exactly one column <span class="math-inline" data-tex="\mathbf{w}"></span>. That is why training on a batch looks for a common pattern instead of fitting each student separately.</p>
    </div>
    <div class="step-panel" data-on="X w zc row mm2" data-focus="row">
      <div class="step-kicker">Step 3 · row by row</div>
      <h4>Each row of <span class="math-inline" data-tex="X"></span> gives its own cell of <span class="math-inline" data-tex="\mathbf{z}"></span></h4>
<p>This is the same forward pass for one object, repeated four times. The inner dimensions <span class="math-inline" data-tex="P = 2"></span> match, so the result is a column of height <span class="math-inline" data-tex="N = 4"></span>.</p>
<p><div class="math-display" data-tex="[N\times P]\cdot[P\times 1] \rightarrow [N\times 1]\qquad [4\times 2]\cdot[2\times 1] \rightarrow [4\times 1]"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb zc note mm2" data-focus="bb note">
      <div class="step-kicker">Step 4 · the bias</div>
      <h4>One number is added to all rows</h4>
<p>Formally this is <span class="math-inline" data-tex="b\mathbf{1}_N"></span>, a column of <span class="math-inline" data-tex="N"></span> equal values. In code broadcasting does the same thing, and this is the only place in the whole forward pass where the shapes do not match literally.</p>
<p><div class="math-display" data-tex="\mathbf{z} = X\mathbf{w} + b\mathbf{1}_N"></div></p>
    </div>
    <div class="step-panel" data-on="zc sg mm3" data-focus="sg">
      <div class="step-kicker">Step 5 · the sigmoid, elementwise</div>
      <h4>The column of logits becomes a column of probabilities</h4>
<p>Cell by cell, independently of each other. The shape is kept: <span class="math-inline" data-tex="N \times  1"></span> in, <span class="math-inline" data-tex="N \times  1"></span> out, in the example <span class="math-inline" data-tex="4 \times  1"></span>.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} = \sigma(\mathbf{z}) \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p><p>The cells do not mix with each other. With softmax they do, and its backward pass is more complicated.</p>
    </div>
    <div class="step-panel" data-on="sg y mm3" data-focus="y">
      <div class="step-kicker">Step 6 · the labels</div>
      <h4>A column of zeros and ones</h4>
<p>The true outcomes form a column of the same height. There are no intermediate values: a student either passed or did not.</p>
<p>The shapes of <span class="math-inline" data-tex="\hat{\mathbf{y}}"></span> and <span class="math-inline" data-tex="\mathbf{y}"></span> match literally, so from here on they can be compared cell by cell.</p>
    </div>
    <div class="step-panel" data-on="sg y L mm4" data-focus="L">
      <div class="step-kicker">Step 7 · the loss</div>
      <h4>The column collapses into a scalar</h4>
<p>For each row we take the logarithm of the probability of the correct answer, put a minus in front and average over the batch. Dividing by <span class="math-inline" data-tex="N"></span> makes the loss comparable between batches of different sizes.</p>
<p><div class="math-display" data-tex="\begin{gathered}L = -\frac{1}{N}\sum_{n=1}^{N}\bigl[y_n\ln\hat y_n + (1-y_n)\ln(1-\hat y_n)\bigr]\\[4pt] [N\times 1] \rightarrow [1\times 1]\qquad [4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<table class="shape-table">
  <tr><th>Symbol</th><th>What it is</th><th>Shape</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="X"></span></td><td>features of the batch</td><td><span class="math-inline" data-tex="N \times  P"></span></td><td><span class="math-inline" data-tex="4 \times  2"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{w}"></span></td><td>weights, one per feature</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td>bias, copied across rows</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\mathbf{z}"></span></td><td>logits</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}},\  \mathbf{y}"></span></td><td>probabilities and labels</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="L"></span></td><td>loss</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> a batch adds no new operations. It only adds the object axis, which runs through the whole chain: <span class="math-inline" data-tex="N = 4"></span> rows in, <span class="math-inline" data-tex="N = 4"></span> probabilities out, and only the last step collapses them into a scalar. The feature axis <span class="math-inline" data-tex="P = 2"></span> disappears at the very first multiplication by <span class="math-inline" data-tex="\mathbf{w}"></span>.
</div>

---

## Part 7. Plugging in the numbers

<p>
  The diagram is the same as in Part 6, and so are the cells. One thing changes: the symbols are replaced by the numbers of our four students, and you can recompute every step on a calculator.
</p>

<pre><code>def forward(X, w, b, y):
    z    = X @ w + b                    # [4,2]·[2,1] → [4,1]
    yhat = 1 / (1 + np.exp(-z))         # elementwise
    L    = -np.mean(y * np.log(yhat) + (1 - y) * np.log(1 - yhat))
    return z, yhat, L</code></pre>

<p>Let us see step by step which numbers come out of the forward pass.</p>

<div class="stage" id="stageFX" tabindex="0">
  <div class="stage-figure">
<svg id="fx" viewBox="0 0 960 430" role="img" aria-label="The forward pass for a batch with the numbers plugged in">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm0" data-only="1"><rect x="33" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm1" data-only="1"><rect x="183" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm2" data-only="1"><rect x="333" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm4" data-only="1"><rect x="633" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">as in Part 6 · red frame: what we compute by hand</text>
<g data-key="X">
<rect x="44" y="104" width="120" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="104" y1="104" x2="104" y2="236" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="44" y1="137" x2="164" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="44" y1="170" x2="164" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="44" y1="203" x2="164" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="74" y="125.5" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<text x="134" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0.5</text>
<text x="74" y="158.5" text-anchor="middle" font-size="14" fill="#111111">4.0</text>
<text x="134" y="158.5" text-anchor="middle" font-size="14" fill="#111111">0.2</text>
<text x="74" y="191.5" text-anchor="middle" font-size="14" fill="#111111">3.0</text>
<text x="134" y="191.5" text-anchor="middle" font-size="14" fill="#111111">1.0</text>
<text x="74" y="224.5" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<text x="134" y="224.5" text-anchor="middle" font-size="14" fill="#111111">0.9</text>
<foreignObject x="44" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times P"></div></foreignObject><foreignObject x="44" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 2"></div></foreignObject>
<foreignObject x="69" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X"></div></foreignObject>
</g>
<g data-key="w">
<foreignObject x="158" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="210" y="126" width="62" height="88" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="210" y1="170" x2="272" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="241" y="153" text-anchor="middle" font-size="14" fill="#111111">0.8</text>
<text x="241" y="197" text-anchor="middle" font-size="14" fill="#111111">−1.0</text>
<foreignObject x="181" y="83.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1"></div></foreignObject><foreignObject x="181" y="99.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="2\times 1"></div></foreignObject>
<foreignObject x="206" y="211.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="bb">
<foreignObject x="264" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject>
<rect x="316" y="156" width="56" height="34" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<text x="344" y="178" text-anchor="middle" font-size="14" fill="#111111">−2.0</text>
<foreignObject x="309" y="187.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="b"></div></foreignObject>
</g>
<g data-key="zc">
<foreignObject x="366" y="151.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="418" y="104" width="62" height="132" rx="2" fill="#73B222" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="418" y1="137" x2="480" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="418" y1="170" x2="480" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="418" y1="203" x2="480" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="449" y="125.5" text-anchor="middle" font-size="14" fill="#111111">−0.9</text>
<text x="449" y="158.5" text-anchor="middle" font-size="14" fill="#111111">1.0</text>
<text x="449" y="191.5" text-anchor="middle" font-size="14" fill="#111111">−0.6</text>
<text x="449" y="224.5" text-anchor="middle" font-size="14" fill="#111111">−1.3</text>
<foreignObject x="389" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="389" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="414" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\mathbf{z}"></div></foreignObject>
</g>
<g data-key="sg">
<line x1="490" y1="170" x2="522" y2="170" stroke="#5E5850" stroke-width="1.6" fill="none" marker-end="url(#fx-arw)"/>
<foreignObject x="476" y="129.72" width="60" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\sigma"></div></foreignObject>
<rect x="534" y="104" width="84" height="132" rx="2" fill="#73B222" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="534" y1="137" x2="618" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="534" y1="170" x2="618" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="534" y1="203" x2="618" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="576" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0.2891</text>
<text x="576" y="158.5" text-anchor="middle" font-size="14" fill="#111111">0.7311</text>
<text x="576" y="191.5" text-anchor="middle" font-size="14" fill="#111111">0.3543</text>
<text x="576" y="224.5" text-anchor="middle" font-size="14" fill="#111111">0.2142</text>
<foreignObject x="516" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="516" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="541" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5F9420;font-weight:700" data-tex="\hat{\mathbf{y}}"></div></foreignObject>
</g>
<g data-key="y">
<rect x="646" y="104" width="46" height="132" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="646" y1="137" x2="692" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="646" y1="170" x2="692" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="646" y1="203" x2="692" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="669" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0</text>
<text x="669" y="158.5" text-anchor="middle" font-size="14" fill="#111111">1</text>
<text x="669" y="191.5" text-anchor="middle" font-size="14" fill="#111111">0</text>
<text x="669" y="224.5" text-anchor="middle" font-size="14" fill="#111111">1</text>
<foreignObject x="609" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="609" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="634" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="\mathbf{y}"></div></foreignObject>
</g>
<g data-key="li" data-only="1">
<rect x="724" y="104" width="84" height="132" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="724" y1="137" x2="808" y2="137" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="724" y1="170" x2="808" y2="170" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="724" y1="203" x2="808" y2="203" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="766" y="125.5" text-anchor="middle" font-size="14" fill="#111111">0.3412</text>
<text x="766" y="158.5" text-anchor="middle" font-size="14" fill="#111111">0.3133</text>
<text x="766" y="191.5" text-anchor="middle" font-size="14" fill="#111111">0.4375</text>
<text x="766" y="224.5" text-anchor="middle" font-size="14" fill="#111111">1.5410</text>
<foreignObject x="706" y="61.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1"></div></foreignObject><foreignObject x="706" y="77.32" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" data-tex="4\times 1"></div></foreignObject>
<foreignObject x="731" y="233.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\ell"></div></foreignObject>
<text x="870" y="150" class="cap" text-anchor="middle">cost</text>
<text x="870" y="168" class="cap" text-anchor="middle">of each</text>
<text x="870" y="186" class="cap" text-anchor="middle">student</text>
</g>
<g data-key="hl" data-only="1">
<rect x="44" y="104" width="120" height="33" fill="#C30B0A" opacity="0.12"/>
<rect x="44" y="104" width="120" height="33" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="210" y="126" width="62" height="88" fill="#C30B0A" opacity="0.12"/>
<rect x="210" y="126" width="62" height="88" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="418" y="104" width="62" height="33" fill="#C30B0A" opacity="0.14"/>
<rect x="418" y="104" width="62" height="33" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="L" data-only="1">
<line x1="600" y1="300" x2="648" y2="300" stroke="#C30B0A" stroke-width="2" fill="none" marker-end="url(#fx-arr)"/>
<rect x="662" y="270" width="248" height="62" rx="10" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.8"/>
<foreignObject x="701" y="274.48" width="170" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:700" data-tex="L = 0.6582"></div></foreignObject>
<text x="786" y="323" class="cap" text-anchor="middle">batch loss</text>
<text x="330" y="300" class="cap" text-anchor="middle">the sum of the four costs divided by four</text>
</g>
<text x="40" y="396" class="legend" text-anchor="start">all numbers come from these four students and are rounded to four decimal places</text>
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
      <div class="step-kicker">Step 1 · the data</div>
      <h4>Four students and two features</h4>
<p><b>Given.</b> Four students: 20 hours of study with 5 absences, 40 hours with 2 absences, 30 hours with 10 absences and 20 hours with 9 absences.</p>
<p><div class="math-display" data-tex="X = \begin{bmatrix}2.0 &amp; 0.5\\4.0 &amp; 0.2\\3.0 &amp; 1.0\\2.0 &amp; 0.9\end{bmatrix} \in \mathbb{R}^{4\times 2}"></div></p><p>The true outcomes: failed, passed, failed, passed.</p>
    </div>
    <div class="step-panel" data-on="X w bb mm1" data-focus="w bb">
      <div class="step-kicker">Step 2 · the weights</div>
      <h4>A reasonable guess, not a fitted one</h4>
<p><b>The current parameters.</b> For now this is just a reasonable guess: ten hours of study add 0.8 to the logit, ten absences subtract 1.0, and the base level is −2.0.</p>
<p><div class="math-display" data-tex="\mathbf{w} = (0.8;\ -1.0)^\top \in \mathbb{R}^{2\times 1}, \qquad b = -2.0"></div></p>
    </div>
    <div class="step-panel" data-on="X w hl mm2" data-focus="hl">
      <div class="step-kicker">Step 3 · row times column</div>
      <h4>Two products for the first student</h4>
<p><b>The first row.</b> Crimson marks exactly what takes part: the first row of <span class="math-inline" data-tex="X"></span>, the whole column <span class="math-inline" data-tex="\mathbf{w}"></span> and the cell where the result goes.</p>
<p><div class="math-display" data-tex="2.0\cdot 0.8 + 0.5\cdot(-1.0) = 1.6 - 0.5 = 1.1"></div></p>
    </div>
    <div class="step-panel" data-on="X w bb zc mm2" data-focus="zc">
      <div class="step-kicker">Step 4 · the bias and the logits</div>
      <h4>The logit of the first student is −0.9</h4>
<p><b>Plus the bias.</b> The same value −2.0 is added to all four rows.</p>
<p><div class="math-display" data-tex="z_1 = 1.1 - 2.0 = -0.9, \qquad \mathbf{z} = (-0.9;\ 1.0;\ -0.6;\ -1.3)^\top \in \mathbb{R}^{4\times 1}"></div></p><p>The sign of the logit already contains the model’s answer: positive means “more likely to pass”, negative means “more likely to fail”.</p>
    </div>
    <div class="step-panel" data-on="zc sg mm3" data-focus="sg">
      <div class="step-kicker">Step 5 · the sigmoid</div>
      <h4>The logits become probabilities</h4>
<p><b>Four independent applications of <span class="math-inline" data-tex="\sigma"></span>.</b> For example, for the first student.</p>
<p><div class="math-display" data-tex="\hat y_1 = \frac{1}{1 + e^{0.9}} = 0.2891"></div></p><p>The whole column: 0.2891; 0.7311; 0.3543 and 0.2142. All four numbers lie between zero and one: the sigmoid cannot produce anything else.</p>
    </div>
    <div class="step-panel" data-on="sg y li mm3 mm4" data-focus="y li">
      <div class="step-kicker">Step 6 · the cost of each student</div>
      <h4>We pay for the probability given to the truth</h4>
<p><b>Comparing with the labels.</b> For the first student <span class="math-inline" data-tex="y = 0"></span>, so the truth was given the probability 1 − 0.2891 = 0.7109, and the cost is <span class="math-inline" data-tex="-\ln 0.7109 = 0.3412"></span>. For the second one <span class="math-inline" data-tex="y = 1"></span> and the cost is <span class="math-inline" data-tex="-\ln 0.7311 = 0.3133"></span>.</p>
<p><div class="math-display" data-tex="\boldsymbol{\ell} = (0.3412;\ 0.3133;\ 0.4375;\ 1.5410)^\top \in \mathbb{R}^{4\times 1}"></div></p>
    </div>
    <div class="step-panel" data-on="li L mm4" data-focus="L">
      <div class="step-kicker">Step 7 · the loss</div>
      <h4>One number instead of four</h4>
<p><b>The batch loss.</b> The mean of the four costs.</p>
<p><div class="math-display" data-tex="L = \tfrac{1}{4}(0.3412 + 0.3133 + 0.4375 + 1.5410) = 0.6582"></div></p><p>A reference point: <span class="math-inline" data-tex="\ln 2 = 0.6931"></span> is the price of answering “I don’t know, 0.5” for every student. We are barely better than that.</p>
    </div>
    <div class="step-panel" data-on="li L mm4" data-focus="li">
      <div class="step-kicker">Step 8 · where the loss is concentrated</div>
      <h4>One student costs more than the other three combined</h4>
<p>The fourth student studied only 20 hours and missed 9 classes, but passed. The model gave them 0.2142, and that cost 1.5410 out of 2.6329, which is 58.5% of the whole batch loss.</p>
<p>This is how log loss works: three careful predictions do not make up for one confident error. On the backward pass this student will pull the weights harder than anyone else.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout-red">
  <strong>Be careful with “the model almost got it right”:</strong> a probability of 0.2142 for a student who actually passed does not look that bad, just “more likely to fail”. But in log loss it costs 1.5410, which is 3.5–4.9 times more than each of the other three students, and makes up 58.5% of the whole batch loss. You cannot judge a model by a single number such as the share of correct answers: three students are predicted correctly, yet the strongest signal on the backward pass will come from the fourth.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the forward pass contains no operation harder than multiplication, addition and the exponential. All four probabilities come from the same two weights and bias, and they differ only because the rows of <span class="math-inline" data-tex="X"></span> differ.
</div>

---

## Part 8. The backward pass on a graph: the chain rule

<p>
  The forward pass told us what the model predicts. The backward pass answers a different question: if we increase one of the three parameters by a tiny amount, will the loss go up or down, and how fast? The derivative gives the answer, and we compute it link by link.
</p>

<p>
  There are now three links instead of two: the sigmoid stands between the logit and the loss. Its derivative is convenient to express through the sigmoid itself. Write <span class="math-inline" data-tex="\sigma(z) = (1+e^{-z})^{-1}"></span> and differentiate it as a composite function:
</p>

<p><div class="math-display" data-tex="\sigma'(z) = \frac{e^{-z}}{(1+e^{-z})^2} = \frac{1}{1+e^{-z}}\cdot\frac{e^{-z}}{1+e^{-z}} = \sigma(z)\bigl(1-\sigma(z)\bigr)"></div></p>

<p>
  So to get the derivative you do not need to compute anything new: the probability from the forward pass is enough. For our four students <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> equals 0.2055; 0.1966; 0.2288 and 0.1683. All of them are below 0.25, and 0.25 is the maximum of the sigmoid’s derivative, reached at <span class="math-inline" data-tex="z = 0"></span>.
</p>

<div class="callout-blue">
  <strong>What a local derivative is:</strong> it depends only on the operation on its arrow and knows nothing about the rest of the graph. For addition the derivative is one, for multiplying a weight by <span class="math-inline" data-tex="x_1"></span> it is <span class="math-inline" data-tex="x_1"></span>, for the sigmoid it is <span class="math-inline" data-tex="\hat y(1-\hat y)"></span>. That is why the backward pass can be assembled from ready-made pieces without deriving everything again each time.
</div>

<p>Let us see step by step how the gradient travels from the loss to the weights.</p>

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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="w,\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<text x="480" y="62" class="cap" text-anchor="middle">forward computes numbers, backward computes derivatives</text>
<g data-key="fw"><line x1="128.1" y1="131.1" x2="320.1" y2="221.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><line x1="131.0" y1="235.0" x2="317.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="191.358" y="149.914" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_1"></div></foreignObject><foreignObject x="185" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\cdot\, w_2"></div></foreignObject><circle cx="100" cy="352" r="30" fill="#E9E1C2" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="70" y="322" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="b"></div></foreignObject><foreignObject x="40" y="386" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>bias</span></div></foreignObject><line x1="128.1" y1="338.9" x2="320.1" y2="249.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="211.782" y="294.992" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="+"></div></foreignObject><circle cx="100" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="40" y="152" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>hours</span></div></foreignObject><circle cx="100" cy="235" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="70" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="40" y="269" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>absences</span></div></foreignObject><circle cx="350" cy="235" r="30" fill="#F4F7EE" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="320" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="z"></div></foreignObject><foreignObject x="290" y="179" width="120" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>logit</span></div></foreignObject><line x1="381.0" y1="235.0" x2="537.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="420" y="207" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8F7406;font-weight:400" data-tex="\sigma(\cdot)"></div></foreignObject><circle cx="570" cy="235" r="30" fill="#F4F7EE" stroke="#73B222" stroke-width="2.2"/><foreignObject x="540" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\hat y"></div></foreignObject><foreignObject x="500" y="179" width="140" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>probability</span></div></foreignObject><line x1="601.0" y1="235.0" x2="757.0" y2="235.0" stroke="#5E5850" stroke-width="1.8" marker-end="url(#bg-arw)"/><foreignObject x="620" y="207" width="120" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#111111;font-weight:400" ><span>log loss</span></div></foreignObject><circle cx="790" cy="118" r="30" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.2"/><foreignObject x="760" y="88" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="y"></div></foreignObject><foreignObject x="830" y="108" width="130" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>true label</span></div></foreignObject><line x1="790.0" y1="149.0" x2="790.0" y2="202.0" stroke="#3576C0" stroke-width="1.8" marker-end="url(#bg-arb)"/><circle cx="790" cy="235" r="30" fill="#F4F7EE" stroke="#C30B0A" stroke-width="2.2"/><foreignObject x="760" y="205" width="60" height="60"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111;font-weight:400" data-tex="\ell"></div></foreignObject><foreignObject x="830" y="225" width="100" height="20"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>loss</span></div></foreignObject></g>
<g data-key="loc" data-only="1"><foreignObject x="82.3702" y="156.403" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_1"></div></foreignObject><foreignObject x="90" y="240" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="x_2"></div></foreignObject><foreignObject x="76.4359" y="274.917" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="1"></div></foreignObject><foreignObject x="375" y="252" width="170" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="\hat y(1-\hat y)"></div></foreignObject><foreignObject x="595" y="247" width="170" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#C30B0A;font-weight:400" data-tex="\dfrac{\hat y - y}{\hat y(1-\hat y)}"></div></foreignObject></g>
<g data-key="val" data-only="1"><foreignObject x="80" y="401" width="800" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850;font-weight:400" data-tex="\text{fourth student:}\quad x_1 = 2.0,\quad x_2 = 0.9,\quad \hat y = 0.2142,\quad y = 1"></div></foreignObject></g>
<g data-key="b1" data-only="1"><line x1="750.0" y1="246.0" x2="610.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="615" y="319" width="130" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="615" y="319" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="= -4.6693"></div></foreignObject></g>
<g data-key="b2" data-only="1"><line x1="530.0" y1="246.0" x2="390.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="375" y="319" width="170" height="30" rx="15" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".45"/><foreignObject x="375" y="319" width="170" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#9C0908;font-weight:400" data-tex="\hat y - y = -0.7858"></div></foreignObject></g>
<g data-key="canc" data-only="1"><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><text x="78" y="467" font-size="13" fill="#9C0908" font-weight="700" text-anchor="start">cancels</text><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\hat y - y}{\cancel{\hat y(1-\hat y)}}\cdot\cancel{\hat y(1-\hat y)} = \hat y - y"></div></foreignObject></g>
<g data-key="b3" data-only="1"><line x1="309.1" y1="228.0" x2="210.3" y2="181.8" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><line x1="310.0" y1="246.0" x2="215.0" y2="246.0" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = (\hat y - y)\,x_1 = -0.7858\cdot 2.0 = -1.5717"></div></foreignObject><rect x="60" y="492" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="484" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_2} = (\hat y - y)\,x_2 = -0.7858\cdot 0.9 = -0.7072"></div></foreignObject></g>
<g data-key="b4" data-only="1"><line x1="309.1" y1="242.0" x2="131.6" y2="325.1" stroke="#C30B0A" stroke-width="2.4" marker-end="url(#bg-arr)"/><rect x="60" y="546" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="538" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial b} = (\hat y - y)\cdot 1 = -0.7858"></div></foreignObject></g>
<g data-key="ch" data-only="1"><rect x="60" y="438" width="840" height="48" rx="12" fill="#FFF7F7" stroke="#C30B0A" stroke-opacity=".35"/><foreignObject x="210" y="430" width="680" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\dfrac{\partial\ell}{\partial w_1} = \dfrac{\partial\ell}{\partial\hat y}\cdot\dfrac{\partial\hat y}{\partial z}\cdot\dfrac{\partial z}{\partial w_1} = \dfrac{\hat y - y}{\hat y(1-\hat y)}\cdot\hat y(1-\hat y)\cdot x_1 = (\hat y - y)\,x_1"></div></foreignObject></g>
<text x="40" y="614" font-size="13" fill="#5E5850" font-weight="400" text-anchor="start">gray arrows: forward pass · red arrows and labels: backward pass, with the derivatives on them</text>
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
      <h4>First we write down what depends on what</h4>
<p>The circles on the left hold the features and the bias, and the weights are written on the arrows from the features. Each arrow is one operation: a feature is multiplied by its weight, everything adds up into the logit, the sigmoid turns the logit into a probability, and the probability together with the true label gives the loss.</p>
<p>The features and the label come from the data and are not trained. Three numbers are trained: <span class="math-inline" data-tex="w_1"></span> and <span class="math-inline" data-tex="w_2"></span> on the arrows and <span class="math-inline" data-tex="b"></span> in the circle, and these are the ones we need derivatives for.</p>
    </div>
    <div class="step-panel" data-on="fw" data-focus="fw">
      <div class="step-kicker">Step 2 · what we are asking</div>
      <h4>How sensitive the loss is to each weight</h4>
<p>The derivative <span class="math-inline" data-tex="\partial \ell/\partial w_1"></span> tells us: if we increase <span class="math-inline" data-tex="w_1"></span> slightly, does the loss go up or down, and how fast.</p>
<p>There is no need to differentiate the whole chain at once: we take it apart link by link.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial w_1} = \;?"></div></p>
    </div>
    <div class="step-panel" data-on="fw loc" data-focus="loc">
      <div class="step-kicker">Step 3 · local derivatives</div>
      <h4>The simple ones, the sigmoid and one bulky one</h4>
<p>A local derivative depends only on the operation on its arrow. Its values are written in red below the arrows. The derivatives of the linear part are the same as in linear regression, and the derivative of the sigmoid is expressed through the sigmoid itself.</p>
<p><div class="math-display" data-tex="\frac{\partial z}{\partial w_p} = x_p, \qquad \frac{\partial z}{\partial b} = 1, \qquad \frac{\partial \hat y}{\partial z} = \sigma(z)\bigl(1-\sigma(z)\bigr) = \hat y(1-\hat y)"></div></p>
<p>The derivative of log loss with respect to the probability is more complicated than the rest: its denominator is <span class="math-inline" data-tex="\hat y(1-\hat y)"></span>.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1" data-focus="b1">
      <div class="step-kicker">Step 4 · the flow starts</div>
      <h4>A fraction arrives from the loss into the probability</h4>
<p>The backward pass starts at the rightmost node and goes against the arrows. The first thing it carries is the derivative of the loss with respect to the probability.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial \hat y} = \frac{\hat y - y}{\hat y(1-\hat y)}"></div></p>
<p>For the fourth student <span class="math-inline" data-tex="\hat y = 0.2142"></span> while <span class="math-inline" data-tex="y = 1"></span>, and −4.6693 arrives here. The number is large because the model was confidently wrong.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 canc" data-focus="b2 canc">
      <div class="step-kicker">Step 5 · through the sigmoid</div>
      <h4>The denominator cancels exactly</h4>
<p>Next the flow passes the sigmoid arrow and is multiplied by its derivative. The factor <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> cancels with the denominator: this is the reason logistic regression is trained with log loss.</p>
<p><div class="math-display" data-tex="\frac{\partial \ell}{\partial z} = \frac{\hat y - y}{\hat y(1-\hat y)}\cdot \hat y(1-\hat y) = \hat y - y"></div></p>
<p>What remains is the simple difference “prediction minus truth”. For the fourth student it is −0.7858 instead of −4.6693.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3" data-focus="b3">
      <div class="step-kicker">Step 6 · into the weights</div>
      <h4>Multiply by the feature and arrive at <span class="math-inline" data-tex="w_1"></span> and <span class="math-inline" data-tex="w_2"></span></h4>
<p>Here the paths split. The signal reaches the hours weight multiplied by hours, and the absences weight multiplied by absences. They share the same factor <span class="math-inline" data-tex="\hat y - y"></span>.</p>
<p>This shows why it helps to bring features to the same scale: if one of them is thirty times larger, its gradient will be thirty times larger, even if it matters just as much.</p>
    </div>
    <div class="step-panel" data-on="fw loc val b1 b2 b3 b4" data-focus="b4">
      <div class="step-kicker">Step 7 · into the bias</div>
      <h4>The last factor is one</h4>
<p>The bias has no feature of its own: it enters the logit with coefficient 1. So its derivative is the error signal itself.</p>
    </div>
    <div class="step-panel" data-on="fw loc ch" data-focus="ch">
      <div class="step-kicker">Step 8 · the whole chain</div>
      <h4>Three factors along one path</h4>
<p>There is exactly one path from the loss to <span class="math-inline" data-tex="w_1"></span>, so there is one term. We multiply what stood on each arrow and get the final formula.</p>
<p>Compare it with linear regression, where this place held <span class="math-inline" data-tex="2(\hat y - y) \cdot  1 \cdot  x_1"></span>. The only difference is the factor in front of <span class="math-inline" data-tex="x_1"></span>: the two backward passes do not differ in anything else.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout">
  <strong>Key point of this part:</strong> the derivatives of log loss and the sigmoid simplify each other. The fraction <span class="math-inline" data-tex="(\hat y - y)/[\hat y(1-\hat y)]"></span> and the factor <span class="math-inline" data-tex="\hat y(1-\hat y)"></span> cancel completely, and all that remains of the backward pass is the difference “prediction minus truth”. The backward pass code needs neither the derivative of the sigmoid nor the logarithm.
</div>

---

## Part 9. The backward pass in matrix form

<p>
  The formulas in Part 8 are written for one student and one weight. There is no need to derive them again for a batch: we just collect the same derivatives into matrices and keep an eye on the shapes.
</p>

<p>
  The weight <span class="math-inline" data-tex="w_1"></span> affects all <span class="math-inline" data-tex="N"></span> predictions at once, so the contributions add up over the objects. This is the chain rule for a function of several variables:
</p>

<p><div class="math-display" data-tex="\frac{\partial L}{\partial w_p} = \sum_{n=1}^{N} \frac{\partial L}{\partial z_n}\cdot\frac{\partial z_n}{\partial w_p} = \sum_{n=1}^{N} \frac{1}{N}(\hat y_n - y_n)\,x_{np}"></div></p>

<p>
  A sum of products over the object index is exactly one cell of a matrix product in which the object axis is the inner one. This gives both final formulas:
</p>

<p><div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{1}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{P\times 1}\quad(2\times 1)\\[6pt] \frac{\partial L}{\partial b} = \frac{1}{N}\sum_{n=1}^{N} (\hat y_n - y_n) \in \mathbb{R}^{1\times 1}\end{gathered}"></div></p>

<p>
  Compare with linear regression: there it was <span class="math-inline" data-tex="\frac{2}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})"></span>. The only difference is the two that came from the square. The gradient formula is the same for both models, although it was derived from different losses. This is a property of the canonical link function in generalized linear models.
</p>

<div class="callout-blue">
  <strong>Where the sum in the bias gradient came from:</strong> on the forward pass <span class="math-inline" data-tex="b"></span> was copied across all rows of the batch. Each copy received its own derivative, and since the number itself is one, all the copies have to add up. The rule is general: copying on the way forward turns into summation on the way back, and in networks with broadcasting it shows up in every layer.
</div>

<p>Let us see step by step what this rule looks like on the matrices themselves.</p>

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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the same derivatives, collected into matrices</text>
<g data-key="r">
<rect x="60" y="100" width="60" height="120" rx="2" fill="#C30B0A" opacity="0.38" stroke="#ffffff" stroke-width="1"/>
<line x1="60" y1="130" x2="120" y2="130" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="160" x2="120" y2="160" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="190" x2="120" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="5" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="37.5" y="217.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="120" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="142.5" y="134.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{1}{N}"></div></foreignObject>
<foreignObject x="186" y="141.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<foreignObject x="60.00" y="100.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{1} - y_{1}"></div></foreignObject><foreignObject x="60.00" y="130.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{2} - y_{2}"></div></foreignObject><foreignObject x="60.00" y="160.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{3} - y_{3}"></div></foreignObject><foreignObject x="60.00" y="190.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.6px;color:#111111;font-weight:400" data-tex="\hat y_{4} - y_{4}"></div></foreignObject></g>
<g data-key="sig">
<rect x="240" y="100" width="60" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="240" y1="130" x2="300" y2="130" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="240" y1="160" x2="300" y2="160" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="240" y1="190" x2="300" y2="190" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="185" y="71.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="217.5" y="217.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
<foreignObject x="240.00" y="100.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{1}}"></div></foreignObject><foreignObject x="240.00" y="130.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{2}}"></div></foreignObject><foreignObject x="240.00" y="160.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{3}}"></div></foreignObject><foreignObject x="240.00" y="190.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{4}}"></div></foreignObject></g>
<g data-key="XT" transform="translate(40 0)">
<path d="M 230 252 C 235 285 267 300 302 300" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bm-arw)"/>

<rect x="60" y="288" width="180" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="105" y1="288" x2="105" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="150" y1="288" x2="150" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="195" y1="288" x2="195" y2="356" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="322" x2="240" y2="322" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="65" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="115" y="353.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
<foreignObject x="60.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,1}"></div></foreignObject><foreignObject x="105.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,1}"></div></foreignObject><foreignObject x="150.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,1}"></div></foreignObject><foreignObject x="195.00" y="288.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,1}"></div></foreignObject><foreignObject x="60.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{1,\,2}"></div></foreignObject><foreignObject x="105.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{2,\,2}"></div></foreignObject><foreignObject x="150.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{3,\,2}"></div></foreignObject><foreignObject x="195.00" y="322.00" width="45.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13.0px;color:#111111;font-weight:400" data-tex="x_{4,\,2}"></div></foreignObject></g>
<g data-key="sig2" transform="translate(40 0)">
<foreignObject x="236" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="292" y="262" width="60" height="120" rx="2" fill="#E88919" opacity="0.6" stroke="#ffffff" stroke-width="1"/>
<line x1="292" y1="292" x2="352" y2="292" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="322" x2="352" y2="322" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="292" y1="352" x2="352" y2="352" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="237" y="233.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="269.5" y="379.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
<foreignObject x="292.00" y="262.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{1}}"></div></foreignObject><foreignObject x="292.00" y="292.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{2}}"></div></foreignObject><foreignObject x="292.00" y="322.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{3}}"></div></foreignObject><foreignObject x="292.00" y="352.00" width="60.00" height="30.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial z_{4}}"></div></foreignObject></g>
<g data-key="nab" transform="translate(40 0)">
<foreignObject x="348" y="301.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="404" y="288" width="46" height="68" rx="2" fill="#D83BB9" opacity="0.55" stroke="#ffffff" stroke-width="1"/>
<line x1="404" y1="322" x2="450" y2="322" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<foreignObject x="342" y="259.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="387.5" y="353.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
<foreignObject x="404.00" y="288.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{1}}"></div></foreignObject><foreignObject x="404.00" y="322.00" width="46.00" height="34.00"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:10.5px;color:#111111;font-weight:400" data-tex="\dfrac{\partial L}{\partial w_{2}}"></div></foreignObject></g>
<g data-key="bias" data-only="1">
<rect x="520" y="262" width="400" height="120" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="538" y="288" class="cap" text-anchor="start">THE BIAS GRADIENT</text>
<foreignObject x="538" y="296.16" width="402" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" ><span><span data-tex="\partial L/\partial b"></span> = the sum of all cells of <span data-tex="\partial L/\partial \mathbf{z}"></span></span></div></foreignObject>
<text x="538" y="346" class="cap" text-anchor="start">copied forward, summed backward</text>
</g>
<g data-key="rule" data-only="1">
<rect x="520" y="100" width="400" height="120" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="538" y="126" class="cap" text-anchor="start">THE CHECKING RULE</text>
<foreignObject x="538" y="134.16" width="391" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\mathbf{w}:\ P\times 1=2\times 1\ \rightarrow\ \nabla_{\mathbf{w}}L:\ P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="538" y="162.16" width="417" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b:\ 1\times 1\ \rightarrow\ \partial L/\partial b:\ 1\times 1"></div></foreignObject>
<text x="538" y="208" class="cap" text-anchor="start">if the shapes disagree, the derivation is wrong</text>
</g>
<text x="40" y="436" class="legend" text-anchor="start">red: prediction minus truth · orange: error signal · crimson: gradients</text>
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
      <h4>All we need is the column <span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></h4>
<p>The forward pass has already computed the probabilities, and the labels are known. We no longer need the logits or the derivative of the sigmoid on their own: they canceled back in Part 8.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">Step 2 · the error signal</div>
      <h4>The derivative of the loss with respect to each logit</h4>
<p>Averaging over the batch gives the division by <span class="math-inline" data-tex="N"></span>. The shape does not change: there are as many derivatives as there were predictions.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \mathbf{z}} = \frac{1}{N}\,(\hat{\mathbf{y}} - \mathbf{y}) \in \mathbb{R}^{N\times 1}\quad(4\times 1)"></div></p><p>In linear regression this place held <span class="math-inline" data-tex="\frac{2}{N}(\hat{\mathbf{y}} - \mathbf{y})"></span>. The two came from the square, and we do not have it.</p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">Step 3 · where the transpose comes from</div>
      <h4>We need to collapse the object axis, not the feature axis</h4>
<p>The error signal has height <span class="math-inline" data-tex="N"></span>, the number of students. The weight gradient must have height <span class="math-inline" data-tex="P"></span>, the number of features. Only a matrix with <span class="math-inline" data-tex="N"></span> as its number of columns can collapse <span class="math-inline" data-tex="N"></span>, and that is <span class="math-inline" data-tex="X^\top"></span>.</p>
<p>A row of <span class="math-inline" data-tex="X^\top"></span> has a direct meaning: it is one feature for all students at once.</p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">Step 4 · the weight gradient</div>
      <h4>The shapes match and give a <span class="math-inline" data-tex="2 \times  1"></span> column</h4>
<p>Each cell of the result is a sum over all students: the feature times that student’s error signal. It is exactly what we got on the graph, only for the whole batch at once.</p>
<p><div class="math-display" data-tex="\begin{gathered}\nabla_{\mathbf{w}} L = \frac{1}{N}X^\top(\hat{\mathbf{y}} - \mathbf{y})\\[4pt] [P\times N]\cdot[N\times 1] \rightarrow [P\times 1]\qquad [2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">Step 5 · the bias gradient</div>
      <h4>The bias enters every row with coefficient one</h4>
<p>So there are no features to weight by, and what remains is just the sum of the error signals. On the forward pass <span class="math-inline" data-tex="b"></span> was copied across the rows, here the copying turned into summation, and this always happens.</p>
<p><div class="math-display" data-tex="\begin{gathered}\frac{\partial L}{\partial b} = \frac{1}{N}\sum_{n=1}^{N} (\hat y_n - y_n)\\[4pt] [1\times N]\cdot[N\times 1] \rightarrow [1\times 1]\qquad [1\times 4]\cdot[4\times 1] \rightarrow [1\times 1]\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="nab bias rule" data-focus="rule">
      <div class="step-kicker">Step 6 · how to check yourself</div>
      <h4>The gradient has the same shape as the parameter</h4>
<p>There are two checks. First: in every product the inner dimensions match. Second: the shape of the gradient equals the shape of the parameter, which is <span class="math-inline" data-tex="P \times  1"></span> <span class="math-inline" data-tex="(2 \times  1)"></span> for the weights and <span class="math-inline" data-tex="1 \times  1"></span> for the bias. If the weight gradient came out with shape <span class="math-inline" data-tex="N \times  1"></span> or <span class="math-inline" data-tex="1 \times  P"></span>, the derivative is wrong, and you will not be able to subtract such a gradient from <span class="math-inline" data-tex="\mathbf{w}"></span>.</p>
<p>The whole backward pass of logistic regression comes down to one subtraction, one multiplication of a matrix by a column, and one summation of that same column.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<table class="shape-table">
  <tr><th>Symbol</th><th>What it is</th><th>Shape</th><th>In the example</th></tr>
  <tr><td><span class="math-inline" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></span></td><td>probabilities minus labels</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial \mathbf{z}"></span></td><td>error signal, same shape</td><td><span class="math-inline" data-tex="N \times  1"></span></td><td><span class="math-inline" data-tex="4 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="X^\top"></span></td><td>features on their side</td><td><span class="math-inline" data-tex="P \times  N"></span></td><td><span class="math-inline" data-tex="2 \times  4"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}}L"></span></td><td>weight gradient</td><td><span class="math-inline" data-tex="P \times  1"></span></td><td><span class="math-inline" data-tex="2 \times  1"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\partial L/\partial b"></span></td><td>bias gradient</td><td><span class="math-inline" data-tex="1 \times  1"></span></td><td><span class="math-inline" data-tex="1 \times  1"></span></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> a gradient always has the shape of the thing we differentiated with respect to. <span class="math-inline" data-tex="\mathbf{w}"></span> has shape <span class="math-inline" data-tex="P\times 1"></span> (in the example <span class="math-inline" data-tex="2\times 1"></span>), and so does its gradient; <span class="math-inline" data-tex="b"></span> is one number, and its derivative is one number. If the shapes disagree, the error is in the derivation, not in the data.
</div>

---

## Part 10. Plugging the numbers into the backward pass

<p>
  All the quantities were already computed in Part 7. The probabilities are ready as a column, the labels are known, the feature matrix has not changed: the backward pass fully reuses the results of the forward pass.
</p>

<pre><code>def backward(X, y, yhat):
    g  = (yhat - y) / len(y)  # error signal, [4,1]
    dw = X.T @ g              # [2,4]·[4,1] → [2,1]
    db = g.sum()              # one number
    return dw, db</code></pre>

<p>Let us see step by step which numbers come out on the way back.</p>

<div class="stage" id="stageBX" tabindex="0">
  <div class="stage-figure">
<svg id="bx" viewBox="0 0 960 430" role="img" aria-label="The backward pass in numbers and a gradient check">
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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="\mathbf{z}"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat{\mathbf{y}}"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm3" data-only="1"><rect x="483" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<text x="480" y="62" class="cap" text-anchor="middle">the backward pass starts from the same column where the forward pass ended</text>
<g data-key="r">
<rect x="60" y="96" width="84" height="104" rx="2" fill="#C30B0A" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="60" y1="122" x2="144" y2="122" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="148" x2="144" y2="148" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="60" y1="174" x2="144" y2="174" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="102" y="114" text-anchor="middle" font-size="14" fill="#111111">0.2891</text>
<text x="102" y="140" text-anchor="middle" font-size="14" fill="#111111">−0.2689</text>
<text x="102" y="166" text-anchor="middle" font-size="14" fill="#111111">0.3543</text>
<text x="102" y="192" text-anchor="middle" font-size="14" fill="#111111">−0.7858</text>
<foreignObject x="17" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="49.5" y="197.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#9C0908;font-weight:700" data-tex="\hat{\mathbf{y}} - \mathbf{y}"></div></foreignObject>
<foreignObject x="156" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<foreignObject x="176.5" y="118.24" width="79" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\dfrac{1}{4}"></div></foreignObject>
<foreignObject x="220" y="125.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
</g>
<g data-key="sig">
<rect x="280" y="96" width="84" height="104" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="280" y1="122" x2="364" y2="122" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="148" x2="364" y2="148" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="280" y1="174" x2="364" y2="174" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="322" y="114" text-anchor="middle" font-size="14" fill="#111111">0.0723</text>
<text x="322" y="140" text-anchor="middle" font-size="14" fill="#111111">−0.0672</text>
<text x="322" y="166" text-anchor="middle" font-size="14" fill="#111111">0.0886</text>
<text x="322" y="192" text-anchor="middle" font-size="14" fill="#111111">−0.1965</text>
<foreignObject x="237" y="67.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="269.5" y="197.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
</g>
<g data-key="XT">
<path d="M 320 218 C 318 250 318 276 332 288" fill="none" stroke="#5E5850" stroke-width="1.6" stroke-dasharray="5 4" marker-end="url(#bx-arw)"/>
<text x="436" y="246" class="cap" text-anchor="start">the same column</text>
<rect x="70" y="280" width="200" height="68" rx="2" fill="#3576C0" opacity="0.3" stroke="#ffffff" stroke-width="1"/>
<line x1="120" y1="280" x2="120" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="170" y1="280" x2="170" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="220" y1="280" x2="220" y2="348" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="70" y1="314" x2="270" y2="314" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="95" y="302" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<text x="145" y="302" text-anchor="middle" font-size="14" fill="#111111">4.0</text>
<text x="195" y="302" text-anchor="middle" font-size="14" fill="#111111">3.0</text>
<text x="245" y="302" text-anchor="middle" font-size="14" fill="#111111">2.0</text>
<text x="95" y="336" text-anchor="middle" font-size="14" fill="#111111">0.5</text>
<text x="145" y="336" text-anchor="middle" font-size="14" fill="#111111">0.2</text>
<text x="195" y="336" text-anchor="middle" font-size="14" fill="#111111">1.0</text>
<text x="245" y="336" text-anchor="middle" font-size="14" fill="#111111">0.9</text>
<foreignObject x="85" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times N=2\times 4"></div></foreignObject>
<foreignObject x="135" y="345.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#2A5E9B;font-weight:700" data-tex="X^\top"></div></foreignObject>
</g>
<g data-key="sig2">
<foreignObject x="270" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\cdot"></div></foreignObject>
<rect x="336" y="258" width="84" height="112" rx="2" fill="#E88919" opacity="0.42" stroke="#ffffff" stroke-width="1"/>
<line x1="336" y1="286" x2="420" y2="286" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="314" x2="420" y2="314" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<line x1="336" y1="342" x2="420" y2="342" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="378" y="277" text-anchor="middle" font-size="14" fill="#111111">0.0723</text>
<text x="378" y="305" text-anchor="middle" font-size="14" fill="#111111">−0.0672</text>
<text x="378" y="333" text-anchor="middle" font-size="14" fill="#111111">0.0886</text>
<text x="378" y="361" text-anchor="middle" font-size="14" fill="#111111">−0.1965</text>
<foreignObject x="293" y="229.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="N\times 1=4\times 1"></div></foreignObject>
<foreignObject x="325.5" y="367.48" width="105" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#B76A11;font-weight:700" data-tex="\partial L/\partial \mathbf{z}"></div></foreignObject>
</g>
<g data-key="nab">
<foreignObject x="426" y="293.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="492" y="280" width="94" height="68" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="492" y1="314" x2="586" y2="314" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="539" y="302" text-anchor="middle" font-size="14" fill="#111111">−0.2516</text>
<text x="539" y="336" text-anchor="middle" font-size="14" fill="#111111">−0.0655</text>
<foreignObject x="454" y="251.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="499.5" y="345.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="hl" data-only="1">
<rect x="70" y="280" width="200" height="34" fill="#C30B0A" opacity="0.12"/>
<rect x="70" y="280" width="200" height="34" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="336" y="258" width="84" height="112" fill="#C30B0A" opacity="0.12"/>
<rect x="336" y="258" width="84" height="112" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
<rect x="492" y="280" width="94" height="34" fill="#C30B0A" opacity="0.14"/>
<rect x="492" y="280" width="94" height="34" fill="none" stroke="#C30B0A" stroke-width="2.4"/>
</g>
<g data-key="bias" data-only="1">
<rect x="646" y="258" width="274" height="112" rx="12" fill="#FFF2F2" stroke="#C30B0A" stroke-width="1.6"/>
<text x="664" y="284" class="cap" text-anchor="start">THE BIAS GRADIENT</text>
<foreignObject x="664" y="292.16" width="469" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="0.0723 - 0.0672 + 0.0886 - 0.1965"></div></foreignObject>
<foreignObject x="664" y="320.16" width="235" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:700" data-tex="\partial L/\partial b = -0.1028"></div></foreignObject>
</g>
<g data-key="chk" data-only="1">
<rect x="646" y="96" width="274" height="104" rx="12" fill="#F0FAF0" stroke="#73B222" stroke-width="1.6"/>
<text x="664" y="122" class="cap" text-anchor="start">NUMERICAL CHECK</text>
<foreignObject x="664" y="114.96" width="326" height="64"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="\dfrac{L(\mathbf{w}+\varepsilon) - L(\mathbf{w}-\varepsilon)}{2\varepsilon}"></div></foreignObject>
<text x="664" y="180" class="val" text-anchor="start">the same three numbers</text>
</g>
<text x="40" y="416" class="legend" text-anchor="start">crimson marks the row, the column and the cell they give · green: an independent check</text>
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
      <div class="step-kicker">Step 1 · prediction minus truth</div>
      <h4>Nothing has to be recomputed</h4>
<p><b>From the forward pass.</b> The probabilities were 0.2891; 0.7311; 0.3543 and 0.2142, the labels 0, 1, 0 and 1. We subtract cell by cell.</p>
<p><div class="math-display" data-tex="\hat{\mathbf{y}} - \mathbf{y} = (0.2891;\ -0.2689;\ 0.3543;\ -0.7858)^\top \in \mathbb{R}^{4\times 1}"></div></p><p>The sign is easy to read: plus means the model overestimated the chances, minus means it underestimated them.</p>
    </div>
    <div class="step-panel" data-on="r sig mm5" data-focus="sig">
      <div class="step-kicker">Step 2 · the error signal</div>
      <h4>Divide by the batch size</h4>
<p><b>The error signal.</b> We multiply by <span class="math-inline" data-tex="1/N = 1/4 = 0.25"></span>. Nothing else is done to this column: the derivative of the sigmoid has already canceled.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial \mathbf{z}} = 0.25\cdot(\hat{\mathbf{y}} - \mathbf{y}) = (0.0723;\ -0.0672;\ 0.0886;\ -0.1965)^\top"></div></p><p>The largest cell belongs to the fourth student, the one who passed against the forecast.</p>
    </div>
    <div class="step-panel" data-on="sig XT sig2 mm5" data-focus="XT">
      <div class="step-kicker">Step 3 · the transpose</div>
      <h4>The same matrix turned on its side</h4>
<p><b>The same table on its side.</b> The first row of <span class="math-inline" data-tex="X^\top"></span> holds the hours of all four students, the second their absences. No number has changed, only the order of the axes.</p>
<p><div class="math-display" data-tex="X^\top = \begin{bmatrix}2.0 &amp; 4.0 &amp; 3.0 &amp; 2.0\\0.5 &amp; 0.2 &amp; 1.0 &amp; 0.9\end{bmatrix} \in \mathbb{R}^{2\times 4}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab hl mm5" data-focus="hl">
      <div class="step-kicker">Step 4 · the hours weight</div>
      <h4>Four products and their sum</h4>
<p><b>The first cell of the gradient.</b> Crimson marks what produces it: the row of hours, the whole error signal column and the cell with the result.</p>
<p><div class="math-display" data-tex="\begin{gathered}[2\times 4]\cdot[4\times 1] \rightarrow [2\times 1]\\[4pt] 2.0\cdot 0.0723 + 4.0\cdot(-0.0672) + 3.0\cdot 0.0886 + 2.0\cdot(-0.1965) = -0.2516\end{gathered}"></div></p>
    </div>
    <div class="step-panel" data-on="XT sig2 nab mm5" data-focus="nab">
      <div class="step-kicker">Step 5 · the absences weight</div>
      <h4>The row of absences times the same column</h4>
<p><b>The second cell.</b> The same operation with the row of absences.</p>
<p><div class="math-display" data-tex="0.5\cdot 0.0723 + 0.2\cdot(-0.0672) + 1.0\cdot 0.0886 + 0.9\cdot(-0.1965) = -0.0655"></div></p><p>Both derivatives are negative, so the descent step will increase both weights. For the absences weight this means moving toward zero: the batch asks to weaken the penalty for skipping because of one student who skipped classes and passed anyway.</p>
    </div>
    <div class="step-panel" data-on="sig bias mm5" data-focus="bias">
      <div class="step-kicker">Step 6 · the bias</div>
      <h4>The sum of the error signals</h4>
<p><b>The bias gradient.</b> Just the sum of the same column: there is nothing to weight by.</p>
<p><div class="math-display" data-tex="\frac{\partial L}{\partial b} = 0.0723 - 0.0672 + 0.0886 - 0.1965 = -0.1028"></div></p><p>It is negative too: on average over this batch the model underestimates the chances of passing.</p>
    </div>
    <div class="step-panel" data-on="nab bias chk" data-focus="chk">
      <div class="step-kicker">Step 7 · the check</div>
      <h4>Move a weight and look at the loss</h4>
<p><b>A check without formulas.</b> A derivative can be estimated by brute force: change one parameter by <span class="math-inline" data-tex="10^{-6}"></span> in both directions, compute the loss twice and divide the difference by twice the increment. The formulas are not used at all.</p>
<p>All three numbers match the analytic ones. Run this check on any backward pass you derive by hand: it catches typos that the eye misses.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout-blue">
  <strong>How to read the signs:</strong> all three derivatives have a minus sign, so increasing any of the three numbers will reduce the loss, and the descent step will increase each of them. For the absences weight this is a move toward zero: the batch asks to weaken the penalty for skipping. In a small batch one atypical student turns a whole feature around, and the only cure is averaging over more objects.
</div>

<div class="callout-yellow">
  <strong>Where the numerical check stops working:</strong> it relies on the function being smooth. Logistic regression has no problem here: its loss is smooth everywhere. But once ReLU or an absolute value appears, the numerical derivative at the kink will be wrong if <span class="math-inline" data-tex="\varepsilon"></span> is too large, and if it is too small, machine precision will eat it up. A reasonable range is from <span class="math-inline" data-tex="10^{-6}"></span> to <span class="math-inline" data-tex="10^{-4}"></span>.
</div>

<div class="callout">
  <strong>Key point of this part:</strong> the backward pass of logistic regression comes down to one subtraction, one multiplication of <span class="math-inline" data-tex="X^\top"></span> by a column, and one summation of that same column. It is three lines of code, and all three are derived here from the definition of the derivative.
</div>

---

## Part 11. We have the gradient, now we build the descent

<p>
  We have three numbers: −0.2516, −0.0655 and −0.1028. The sign tells us in which direction the loss grows, so we have to move the opposite way. What is left is to decide how far.
</p>

<p>
  The derivative describes how the loss behaves only for an infinitely small shift. It does not know where the linear approximation stops working, so the gradient is multiplied by a small factor. It is called the learning rate, and it is the only number in the whole loop that you have to choose by hand.
</p>

<p><div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div></p>

<p>Let us see step by step what one step from our current point gives.</p>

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
<foreignObject x="-105" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>students → <span data-tex="X"></span></span></div></foreignObject>
<rect x="185" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="209" y="15.68" width="92" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" data-tex="\mathbf{w},\  b"></div></foreignObject>
<rect x="335" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="195" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>logit <span data-tex="z"></span></span></div></foreignObject>
<rect x="485" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="345" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>probability <span data-tex="\hat y"></span></span></div></foreignObject>
<rect x="635" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<foreignObject x="495" y="15.68" width="420" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12px;color:#5E5850;font-weight:400" ><span>loss <span data-tex="L"></span></span></div></foreignObject>
<rect x="785" y="18" width="140" height="26" rx="5" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/>
<text x="855" y="35" class="mm" text-anchor="middle">gradient and step</text>
<g data-key="mm5" data-only="1"><rect x="783" y="16" width="144" height="30" rx="6" fill="none" stroke="#C30B0A" stroke-width="2"/></g>
<foreignObject x="270" y="41.72" width="420" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850;font-weight:400" ><span>the gradient gives the direction, <span data-tex="\eta"></span> the step length</span></div></foreignObject>
<g data-key="w0">
<rect x="78" y="118" width="72" height="70" rx="2" fill="#C29E08" opacity="0.45" stroke="#ffffff" stroke-width="1"/>
<line x1="78" y1="153" x2="150" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="114" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0.8</text>
<text x="114" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−1.0</text>
<foreignObject x="29" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="79" y="185.48" width="70" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" data-tex="\mathbf{w}"></div></foreignObject>
</g>
<g data-key="gr">
<foreignObject x="156" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="-"></div></foreignObject>
<foreignObject x="180.5" y="137.04" width="79" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="\eta\,\cdot"></div></foreignObject>
<rect x="252" y="118" width="106" height="70" rx="2" fill="#D83BB9" opacity="0.4" stroke="#ffffff" stroke-width="1"/>
<line x1="252" y1="153" x2="358" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="305" y="140.5" text-anchor="middle" font-size="14" fill="#111111">−0.2516</text>
<text x="305" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0.0655</text>
<foreignObject x="220" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="265.5" y="185.48" width="79" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#A62E8E;font-weight:700" data-tex="\nabla_{\mathbf{w}}L"></div></foreignObject>
</g>
<g data-key="w1">
<foreignObject x="370" y="133.04" width="60" height="38.4"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111;font-weight:400" data-tex="="></div></foreignObject>
<rect x="434" y="118" width="100" height="70" rx="2" fill="#C29E08" opacity="0.5" stroke="#ffffff" stroke-width="1"/>
<line x1="434" y1="153" x2="534" y2="153" stroke="#ffffff" stroke-width="1.35" stroke-opacity="0.75"/>
<text x="484" y="140.5" text-anchor="middle" font-size="14" fill="#111111">0.9258</text>
<text x="484" y="175.5" text-anchor="middle" font-size="14" fill="#111111">−0.9672</text>
<foreignObject x="399" y="89.32" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#111111;font-weight:400" data-tex="P\times 1=2\times 1"></div></foreignObject>
<foreignObject x="274" y="185.48" width="420" height="40.8"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8F7406;font-weight:700" ><span><span data-tex="\mathbf{w}"></span> after the step</span></div></foreignObject>
</g>
<g data-key="bs" data-only="1">
<rect x="60" y="250" width="490" height="96" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/>
<text x="78" y="276" class="cap" text-anchor="start">THE BIAS IS UPDATED BY THE SAME RULE</text>
<foreignObject x="78" y="284.16" width="508" height="33.6"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:14px;color:#111111;font-weight:400" data-tex="b \leftarrow -2.0 - 0.5\cdot(-0.1028) = -1.9486"></div></foreignObject>
<foreignObject x="78" y="313.72" width="862" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" ><span>there is no separate formula for <span data-tex="b"></span>: it is a parameter like the others</span></div></foreignObject>
</g>
<g data-key="pl" data-only="1">
<rect x="586" y="96" width="340" height="266" rx="12" fill="#FFFFFF" stroke="#E4E1D7" stroke-width="1.3"/>
<text x="602" y="116" class="cap" text-anchor="start">batch loss after one step</text>
<line x1="620.0" y1="320.0" x2="902.0" y2="320.0" stroke="#8A847B" stroke-width="1.4"/>
<line x1="620.0" y1="130.0" x2="620.0" y2="320.0" stroke="#8A847B" stroke-width="1.4"/>
<polyline points="620.0,252.7 648.2,278.4 676.4,295.6 704.6,304.3 732.8,304.6 761.0,296.9 789.2,281.0 817.4,257.4 845.6,226.0 873.8,187.8 902.0,142.1" fill="none" stroke="#3576C0" stroke-width="2.4"/>
<line x1="620.0" y1="252.7" x2="902.0" y2="252.7" stroke="#5E5850" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="626" y="246.7" class="cap" text-anchor="start">was 0.6582</text>
<foreignObject x="620" y="317.72" width="105" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0"></div></foreignObject>
<foreignObject x="775" y="317.72" width="131" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="\eta = 1.5"></div></foreignObject>
<circle cx="714.0" cy="305.4" r="5" fill="#73B222"/>
<foreignObject x="735" y="295.72" width="248" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400" data-tex="\eta = 0.5 \rightarrow  0.6377"></div></foreignObject>
</g>
<g data-key="bad" data-only="1">
<circle cx="902.0" cy="142.1" r="6" fill="#C30B0A"/>
<foreignObject x="630" y="129.72" width="248" height="31.2"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:13px;color:#5E5850;font-weight:400;justify-content:flex-end" data-tex="\eta = 1.5 \rightarrow  0.7013"></div></foreignObject>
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
<p>After the backward pass we have two columns of shape <span class="math-inline" data-tex="P \times  1"></span>, in the example <span class="math-inline" data-tex="2 \times  1"></span>: the weights themselves and their derivatives. The rest is arithmetic.</p>
<p><div class="math-display" data-tex="[P\times 1] - \eta\,[P\times 1] = [P\times 1]\qquad [2\times 1] - \eta\,[2\times 1] = [2\times 1]"></div></p>
<p>If the gradient had shape <span class="math-inline" data-tex="1 \times  P"></span> <span class="math-inline" data-tex="(1 \times  2)"></span>, this line would simply fail. The transpose is in the gradient to make the shapes match.</p>
    </div>
    <div class="step-panel" data-on="w0 gr mm5" data-focus="gr">
      <div class="step-kicker">Step 2 · why the minus</div>
      <h4>The gradient points where the loss grows</h4>
<p>The derivative −0.2516 means that increasing <span class="math-inline" data-tex="w_1"></span> reduces the loss. So we have to move against the gradient, that is, subtract it.</p>
<p><div class="math-display" data-tex="\theta \leftarrow \theta - \eta\,\frac{\partial L}{\partial \theta}"></div></p>
    </div>
    <div class="step-panel" data-on="w0 gr w1 mm5" data-focus="w1">
      <div class="step-kicker">Step 3 · the new weights</div>
      <h4>Each cell changes independently</h4>
<p><div class="math-display" data-tex="0.8 - 0.5\cdot(-0.2516) = 0.9258, \qquad -1.0 - 0.5\cdot(-0.0655) = -0.9672"></div></p><p>The hours weight gained 0.126, while the absences weight moved by only 0.033: its gradient was four times smaller.</p>
    </div>
    <div class="step-panel" data-on="w1 bs mm5" data-focus="bs">
      <div class="step-kicker">Step 4 · the bias</div>
      <h4><span class="math-inline" data-tex="b"></span> is updated by the same line</h4>
<p>There is no special rule for the bias, and in code it is usually not even kept as a separate variable.</p>
<p>After the step the batch loss drops from 0.6582 to 0.6377.</p>
    </div>
    <div class="step-panel" data-on="w1 bs pl" data-focus="pl">
      <div class="step-kicker">Step 5 · how long the step should be</div>
      <h4>The loss after a step does not depend on <span class="math-inline" data-tex="\eta"></span> monotonically</h4>
<p>At <span class="math-inline" data-tex="\eta = 0.5"></span> the loss drops from 0.6582 to 0.6377. The best single step here is about 0.53, and it gives 0.6376: better by 0.0001 than at <span class="math-inline" data-tex="\eta = 0.5"></span>.</p>
<p>There is no point in chasing it: the next step will be taken from a different point anyway.</p>
    </div>
    <div class="step-panel" data-on="pl bad" data-focus="bad">
      <div class="step-kicker">Step 6 · when the step breaks everything</div>
      <h4>Beyond the threshold the loss starts to grow</h4>
<p>At <span class="math-inline" data-tex="\eta = 1.5"></span> the loss after the step is 0.7013, worse than before it. The direction was right, the length was not.</p>
<p>The threshold can be computed exactly: twice the reciprocal of the largest eigenvalue of the matrix of second derivatives. On this batch it is 1.0350, on the whole training set 0.7340: at <span class="math-inline" data-tex="\eta = 0.5"></span> the loss reaches 0.2709 after 3000 steps, while at <span class="math-inline" data-tex="\eta = 2"></span> it only gets to 0.2941, and accuracy drops to 0.8867.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout-red">
  <strong>Loss and accuracy can disagree.</strong> Take <span class="math-inline" data-tex="\eta = 1"></span> on this same batch: the loss becomes 0.6530, which is better than the starting 0.6582. But the share of correct answers drops from 0.75 to 0.50: the third student crosses the 0.5 threshold and is predicted to pass, although they failed. Descent optimizes the quantity it was given, and accuracy is not that quantity: its derivative is zero almost everywhere, so there is nothing to train on.
</div>

<p>
  Then the cycle repeats: a new forward pass, a new loss, a new gradient. On all 150 students at <span class="math-inline" data-tex="\eta = 0.5"></span> the loss drops from 0.3828 to 0.3627 after the first step, reaches 0.3223 by the thirtieth step, and 0.2709 by the three-thousandth. The parameters arrive at <span class="math-inline" data-tex="\mathbf{w} = (2.3049;\ -3.4718)^\top"></span> and <span class="math-inline" data-tex="b = -4.8372"></span>.
</p>

<p>
  Accuracy behaves differently: after the first step it drops from 0.90 to 0.86 even though the loss went down, and after ten steps it returns to 0.90.
</p>

<div class="callout">
  <strong>Key point of this part:</strong> the backward pass gives the direction, you choose the length. An error in the direction takes the model the wrong way, a step that is too long drives the loss up, and a step that is too short just costs time. None of this guarantees that accuracy will grow: descent reduces the loss, and accuracy only follows it.
</div>

---

## Part 12. From a table to code: three versions of the same thing

<p>
  Let us put all the math into code. In real projects data is read from CSV, exported from a database or received through an API. Here we keep a small dataset right in the code, so that you can follow the path from a table to a trained model at every step.
</p>

### Data: list → pandas → NumPy

<p>
  It is convenient to keep the data as a table in pandas and to convert to NumPy only the columns the model needs: the features <span class="math-inline" data-tex="X"></span> and the labels <span class="math-inline" data-tex="\mathbf{y}"></span>.
</p>

<pre><code>import numpy as np
import pandas as pd

# Step 1. Raw data, like an export from a grade sheet.
# Each student is a dictionary; in practice rows from a CSV file or a database would go here.
records = [
    {"name": "Aruzhan", "hours": 20, "missed": 5,  "passed": 0},
    {"name": "Daniyar", "hours": 40, "missed": 2,  "passed": 1},
    {"name": "Maria",   "hours": 30, "missed": 10, "passed": 0},
    {"name": "Timur",   "hours": 20, "missed": 9,  "passed": 1},
    # ... 150 rows in the training set in total
]

# Step 2. Load it into pandas: now it is a familiar table.
df = pd.DataFrame(records)
print(df.head())
print(df.groupby("passed")[["hours", "missed"]].mean())   # a look at how the classes differ

# Step 3. Take only the columns we need into NumPy: features X and labels y.
X = df[["hours", "missed"]].to_numpy(dtype=float)   # (n, 2)
y = df["passed"].to_numpy(dtype=float)              # (n,)</code></pre>

<div class="callout-blue">
  <strong>Why the features are divided by ten:</strong> hours are measured in tens, absences in units. Left as they are, one feature would have a gradient an order of magnitude larger just because of the units, and the largest allowed descent step would shrink almost a hundredfold: 0.0078 instead of 0.7340. Bringing features to the same scale is cheaper than other ways to improve stability.
</div>

<pre><code># Scaling: hours in tens of hours, absences in tens of classes.
# Exactly what the article writes as x1 and x2.
X = X / np.array([10.0, 10.0])

# A more general technique: standardization to mean 0 and spread 1:
# X = (X - X.mean(axis=0)) / X.std(axis=0)</code></pre>

### Version 1. Just functions in NumPy

<p>
  This is the bare math from Parts 6–11: the model is a matrix multiplication and a sigmoid, training is the loop forward → loss → backward → update. Every line here has already been derived by hand above.
</p>

<pre><code>def sigmoid(z):
    return 1 / (1 + np.exp(-z))

def forward(X, w, b):                  # FORWARD: ŷ = σ(X · w + b)
    return sigmoid(X @ w + b)          # [n,2]·[2,1] → [n,1]

def log_loss(yhat, y):                 # LOSS: mean −ln of the probability of the truth
    return -np.mean(y * np.log(yhat) + (1 - y) * np.log(1 - yhat))

def gradients(X, y, yhat):             # BACKWARD: derived in Part 9
    g = (yhat - y) / len(y)            # error signal, [n]
    return X.T @ g, g.sum()            # ∂L/∂w: [2], ∂L/∂b: a number

w = np.array([0.8, -1.0])              # the starting guess from Part 7
b = -2.0
eta = 0.5                              # learning rate, the step length

for step in range(3000):               # the same loop of four actions
    yhat = forward(X, w, b)
    dw, db = gradients(X, y, yhat)
    w -= eta * dw                      # UPDATE: θ ← θ − η · ∂L/∂θ
    b -= eta * db

print(np.round(w, 4), round(b, 4))     # [ 2.3049 -3.4718] -4.8372
print(round(log_loss(forward(X, w, b), y), 4))   # 0.2709</code></pre>

### Computing the loss stably from logits

<p>
  The naive formula with <code>np.log(sigmoid(z))</code> breaks when the logits are large in absolute value: at <span class="math-inline" data-tex="z \ge 37"></span> the sigmoid in float64 rounds to one, and <span class="math-inline" data-tex="\ln(1-\hat y)"></span> gives minus infinity, while at <span class="math-inline" data-tex="z \le -710"></span> the same happens to <span class="math-inline" data-tex="\ln\hat y"></span>. The fix is an identity that you can verify by substituting both values of <span class="math-inline" data-tex="y"></span>:
</p>

<p><div class="math-display" data-tex="\ell = \ln\bigl(1 + e^{z}\bigr) - y\,z"></div></p>

<pre><code>def log_loss_stable(z, y):             # z: logits, not probabilities
    return np.mean(np.logaddexp(0, z) - y * z)

# np.logaddexp(0, z) computes ln(1 + e^z) without overflow;
# BCEWithLogitsLoss in PyTorch and LogisticRegression in sklearn do the same.</code></pre>

### Checking the gradient without formulas

<p>
  Before you trust a backward pass derived by hand, compare it with the numerical derivative. The technique is universal and works for any model.
</p>

<pre><code>def numeric_grad(X, y, w, b, eps=1e-6):
    L = lambda w, b: log_loss(forward(X, w, b), y)
    g = np.zeros_like(w)
    for p in range(len(w)):
        e = np.zeros_like(w); e[p] = eps
        g[p] = (L(w + e, b) - L(w - e, b)) / (2 * eps)
    gb = (L(w, b + eps) - L(w, b - eps)) / (2 * eps)
    return g, gb
</code></pre>

### Why there is no formula here, as there is for least squares

<p>
  For linear regression the minimum is found in one line: <span class="math-inline" data-tex="\mathbf{w} = (X^\top X)^{-1}X^\top\mathbf{y}"></span>. That does not work here. Setting the gradient to zero, we get
</p>

<p><div class="math-display" data-tex="X^\top\bigl(\sigma(X\mathbf{w} + b) - \mathbf{y}\bigr) = \mathbf{0}"></div></p>

<p>
  and this equation is nonlinear in <span class="math-inline" data-tex="\mathbf{w}"></span>: the weights sit inside the sigmoid and cannot be pulled out. When a minimum exists, it can only be found iteratively: by gradient descent, as we do, or by Newton’s method, which statistics calls IRLS. Libraries also compute it iteratively: <code>sklearn</code> uses <span class="math-inline" data-tex="L"></span>-BFGS by default.
</p>

<pre><code>from sklearn.linear_model import LogisticRegression

# C=1e6 effectively turns regularization off, otherwise sklearn solves a different problem
clf = LogisticRegression(C=1e6, max_iter=1000).fit(X, y)
print(clf.coef_, clf.intercept_, clf.n_iter_)
# sklearn after 13 iterations: w = [2.3051, -3.4716], b = -4.8380
# our descent, 3000 steps:     w = [2.3049, -3.4718], b = -4.8372</code></pre>

<div class="callout-red">
  <strong>If a straight line separates the classes, there is no minimum.</strong> Take four objects that a line splits without errors and run descent: the loss will keep falling and the length of the weight vector will grow without stopping. In one such example <span class="math-inline" data-tex="\|\mathbf{w}\|"></span> is 2.27 after a hundred steps, 4.13 after a thousand, 6.59 after ten thousand and 9.21 after a hundred thousand, while the loss reaches 0.000194 and keeps decreasing. The model raises its confidence without limit because nothing penalizes it for that. This is why regularization is on by default in <code>sklearn</code>, and turning it off, as in the example above, makes sense only to compare two numerical methods.
</div>

<p>
  Our batch of four students cannot be separated by a line, so it does have a minimum: descent stops at a loss of 0.6278 with <span class="math-inline" data-tex="\mathbf{w} = (0.52;\ -1.46)^\top"></span> and <span class="math-inline" data-tex="b = -0.45"></span>. You can see the reason on the feature plane: the segment between students 2 and 4, who passed, crosses the segment between students 1 and 3, who failed. A line separating the classes would have to keep each segment entirely on its own side, and at the crossing point that is impossible.
</p>

### Version 2. The same code as a class

<p>
  The math does not change: the same forward, loss, gradients and step are packed into a class. This is a move toward how models are built in libraries.
</p>

<pre><code>class LogisticRegressionScratch:
    def __init__(self, n_features):
        self.w = np.zeros(n_features)      # feature weights
        self.b = 0.0                       # bias

    def forward(self, X):                  # FORWARD
        return sigmoid(X @ self.w + self.b)

    def loss(self, yhat, y):               # LOSS
        return -np.mean(y * np.log(yhat) + (1 - y) * np.log(1 - yhat))

    def backward(self, X, y, yhat):        # BACKWARD
        g = (yhat - y) / len(y)
        self.dw = X.T @ g
        self.db = g.sum()

    def step(self, eta):                   # UPDATE
        self.w -= eta * self.dw
        self.b -= eta * self.db

    def fit(self, X, y, eta=0.5, epochs=3000):
        for _ in range(epochs):
            yhat = self.forward(X)
            self.backward(X, y, yhat)
            self.step(eta)

    def predict(self, X, threshold=0.5):   # the decision appears only here
        return (self.forward(X) >= threshold).astype(int)

model = LogisticRegressionScratch(n_features=2)
model.fit(X, y)
print(np.round(model.w, 4), round(model.b, 4))</code></pre>

### Version 3. PyTorch and autograd

<p>
  The loop stays the same, but the gradients derived by hand are replaced by a call to <code>loss.backward()</code>. PyTorch builds a computation graph, as in Part 8, and walks through it in reverse order, multiplying the local derivatives. <code>BCEWithLogitsLoss</code> computes the loss directly from the logit, so this graph has no sigmoid node, but the derivative with respect to the logit comes out the same: <span class="math-inline" data-tex="\hat y - y"></span>.
</p>

<pre><code>import torch
import torch.nn as nn

Xt = torch.tensor(X, dtype=torch.float32)
yt = torch.tensor(y, dtype=torch.float32).unsqueeze(1)

model = nn.Linear(2, 1)                    # MODEL: logits = X·w + b
loss_fn = nn.BCEWithLogitsLoss()           # LOSS: sigmoid + log loss, stable
opt = torch.optim.SGD(model.parameters(), lr=0.5)   # UPDATE

for step in range(3000):
    logits = model(Xt)                     # FORWARD
    loss = loss_fn(logits, yt)             # LOSS
    opt.zero_grad()                        # reset the previous gradients
    loss.backward()                        # BACKWARD instead of our formulas
    opt.step()                             # UPDATE

probs = torch.sigmoid(model(Xt))           # probabilities, after training</code></pre>

<div class="callout-yellow">
  <strong>Do not put a sigmoid into the model if you use BCEWithLogitsLoss.</strong> This loss function expects logits and applies the sigmoid inside, in the stable way from the section above. If you feed it ready-made probabilities, the sigmoid is applied twice: training will not crash, but it will go noticeably worse, and a mistake like this is hard to find. The second classic mistake is forgetting <code>zero_grad</code>: PyTorch accumulates gradients instead of overwriting them.
</div>

### Summary map of one training step

<table class="shape-table">
  <tr><th>Action</th><th>Formula</th><th>NumPy</th><th>PyTorch</th></tr>
  <tr><td>forward</td><td><span class="math-inline" data-tex="\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)"></span></td><td><code>sigmoid(X @ w + b)</code></td><td><code>model(Xt)</code></td></tr>
  <tr><td>loss</td><td><span class="math-inline" data-tex="L = -\frac{1}{N}\sum[y\ln\hat y + (1-y)\ln(1-\hat y)]"></span></td><td><code>log_loss(yhat, y)</code></td><td><code>loss_fn(logits, yt)</code></td></tr>
  <tr><td>backward</td><td><span class="math-inline" data-tex="\nabla_{\mathbf{w}} L = \frac{1}{N}X^\top(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td><code>X.T @ g</code></td><td><code>loss.backward()</code></td></tr>
  <tr><td>update</td><td><span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span></td><td><code>w -= eta * dw</code></td><td><code>opt.step()</code></td></tr>
</table>

<div class="callout">
  <strong>Key point of this part:</strong> PyTorch uses the same formulas that we derived and computed by hand, only faster, with better protection against overflow, and without deriving the gradients again for every new model.
</div>

---

## Part 13. The anatomy of training: all models are built this way

<p>
  Everything covered above works beyond logistic regression too: this is how any model is trained with gradient descent. The contents of the blocks change, but not their order. Now that every link has been computed by hand, let us look at the whole diagram.
</p>

<p>Let us see step by step which blocks make up the training of any model.</p>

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
<text x="480" y="34" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">Task · Data · Model · Loss: one framework for all models</text>
<rect x="30" y="54" width="376" height="432" rx="14" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.6"/>
<text x="54" y="92" font-size="20" fill="#111111" font-weight="800" text-anchor="start">The anatomy of training</text>
<text x="54" y="124" font-size="15" fill="#111111" font-weight="400" text-anchor="start">Every model, from logistic regression</text>
<text x="54" y="146" font-size="15" fill="#111111" font-weight="400" text-anchor="start">to GPT, is trained in the same way.</text>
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
<text x="192" y="413" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">the loss measures error</text>
<foreignObject x="54" y="425" width="130" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit " style="font-size:15px;color:#111111;font-weight:400" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></div></foreignObject>
<text x="192" y="445" font-size="15" fill="#5E5850" font-weight="400" text-anchor="start">the model is updated</text>
<g data-key="task"><rect x="620" y="54" width="240" height="62" rx="14" fill="#FFFFFF" stroke="#3576C0" stroke-width="1.6"/><text x="740" y="80" font-size="17" fill="#3576C0" font-weight="700" text-anchor="middle">Task</text><text x="740" y="102" font-size="13" fill="#5E5850" font-weight="400" text-anchor="middle">sets the kind of loss</text><line x1="740" y1="118" x2="740" y2="146" stroke="#5E5850" stroke-width="1.6" marker-end="url(#cy-arw)"/></g>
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
      <h4>A framework that does not change</h4>
<p>Every machine learning task has a Task, Data, a Model and a Loss. Everything else is an implementation detail: which model is inside and how the gradient is computed.</p>
<p>This part comes at the end because each of the four words now has concrete content that you have computed by hand.</p>
    </div>
    <div class="step-panel" data-on="task" data-focus="task">
      <div class="step-kicker">Step 2 · Task</div>
      <h4>The task determines everything else</h4>
<p>We predict a class: pass or fail. The choice of loss function follows from this: log loss for binary classification, cross-entropy with softmax for several classes, squared error for regression.</p>
<p>Task is the only block you do not choose: it comes from outside, together with the problem.</p>
    </div>
    <div class="step-panel" data-on="data" data-focus="data">
      <div class="step-kicker">Step 3 · Data</div>
      <h4>Pairs of an input and the correct answer</h4>
<p>For us this is 150 students: a matrix <span class="math-inline" data-tex="X"></span> and a column of labels made of zeros and ones. The data does not change during training and fully determines what the model is able to learn.</p>
<p>Part 1 showed that this limit is real: hours alone gave a loss of 0.3517, two features gave 0.2709.</p>
    </div>
    <div class="step-panel" data-on="model" data-focus="model">
      <div class="step-kicker">Step 4 · Model</div>
      <h4>What we train</h4>
<p>Here it is three numbers and the rule <span class="math-inline" data-tex="\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)"></span>. Linear regression has no sigmoid, a neural network has several layers, and a transformer has billions of weights.</p>
<p>The model takes <span class="math-inline" data-tex="x"></span> and returns <span class="math-inline" data-tex="\hat y"></span>. Nothing else is required of it.</p>
    </div>
    <div class="step-panel" data-on="loss" data-focus="loss">
      <div class="step-kicker">Step 5 · Loss</div>
      <h4>One number that can be reduced</h4>
<p>Loss compares <span class="math-inline" data-tex="\hat y"></span> with the true answer and returns a scalar. It has to be a scalar: a column of probabilities cannot tell you which model is better, a single number can.</p>
<p>This number has a derivative with respect to every parameter, and the step is made using it. Accuracy does not give such a number: its derivative is zero almost everywhere.</p>
    </div>
    <div class="step-panel" data-on="task loss data model cycle" data-focus="cycle">
      <div class="step-kicker">Step 6 · the loop</div>
      <h4>Prediction forward, gradients backward</h4>
<p>The model passes <span class="math-inline" data-tex="\hat y"></span> to Loss, Loss returns gradients to Model, and the parameters move one step against the gradient. One turn is one training step, and there are thousands of such turns.</p>
<p>We went around this circle part by part: forward in Parts 6 and 7, the loss there too, backward in Parts 8–10, the step in Part 11. Nothing beyond this happens in training, neither in logistic regression nor in a language model.</p>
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
  <tr><td>Loss</td><td>MSE</td><td>log loss</td><td>cross-entropy or MSE</td></tr>
  <tr><td>Error signal</td><td><span class="math-inline" data-tex="\frac{2}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td><span class="math-inline" data-tex="\frac{1}{N}(\hat{\mathbf{y}}-\mathbf{y})"></span></td><td>the same, then through the layers</td></tr>
  <tr><td>Weight gradient</td><td><span class="math-inline" data-tex="X^\top\cdot\text{signal}"></span></td><td><span class="math-inline" data-tex="X^\top\cdot\text{signal}"></span></td><td><span class="math-inline" data-tex="A^\top\cdot\text{signal}"></span> in every layer</td></tr>
  <tr><td>Step</td><td colspan="3"><span class="math-inline" data-tex="\theta\leftarrow\theta-\eta\nabla_\theta L"></span>: the same everywhere</td></tr>
</table>

<p>
  Compare the two middle rows. In both regressions the error signal is built from the difference “prediction minus truth”, although it was derived from completely different loss functions. And the weight gradient row is the same for all three: the transposed input matrix times the error signal works for any linear layer, wherever the signal came from.
</p>

<p>The whole training loop in numpy fits into six lines, and each one has already been covered:</p>

<pre><code>for step in range(3000):
    z    = X @ w + b          # logits, Part 5
    yhat = 1 / (1 + np.exp(-z))   # sigmoid, Part 5
    g    = (yhat - y) / len(y)    # error signal, Part 9
    w   -= eta * (X.T @ g)        # weight gradient, Part 9
    b   -= eta * g.sum()          # bias gradient, Part 9
</code></pre>

<p>
  In PyTorch the line with <code>g</code> is replaced by <code>loss.backward()</code> and the last two by <code>opt.step()</code>, but the computation is the same: the library builds a graph, as in Part 8, and walks through it in reverse order, multiplying the local derivatives.
</p>

### What you should be able to reproduce from memory

<div class="end-list">
  <ol>
    <li>The data: a matrix <span class="math-inline" data-tex="X\in\mathbb{R}^{N\times P}"></span> and a column of labels <span class="math-inline" data-tex="\mathbf{y}\in\{0,1\}^{N\times 1}"></span>. A row is an object, a column is a feature.</li>
    <li>The model is defined by <span class="math-inline" data-tex="P+1"></span> numbers: <span class="math-inline" data-tex="\hat{\mathbf{y}} = \sigma(X\mathbf{w} + b)"></span>. The linear part gives the logit, the sigmoid turns it into a probability.</li>
    <li>The logit equals the logarithm of the odds, so a weight reads as a multiplier of the odds: <span class="math-inline" data-tex="e^{w_p}"></span> per unit of the feature.</li>
    <li>The loss: <span class="math-inline" data-tex="L = -\frac{1}{N}\sum[y\ln\hat y + (1-y)\ln(1-\hat y)]"></span>, derived from the likelihood. A reference point: <span class="math-inline" data-tex="\ln 2 = 0.6931"></span>, the price of the answer “I don’t know”.</li>
    <li>The local derivatives: <span class="math-inline" data-tex="\partial\ell/\partial\hat y = (\hat y - y)/[\hat y(1-\hat y)]"></span> and <span class="math-inline" data-tex="\partial\hat y/\partial z = \hat y(1-\hat y)"></span>.</li>
    <li>They cancel completely: <span class="math-inline" data-tex="\partial\ell/\partial z = \hat y - y"></span>. This is the main formula of the article.</li>
    <li>Hence <span class="math-inline" data-tex="\nabla_{\mathbf{w}}L = \frac{1}{N}X^\top(\hat{\mathbf{y}}-\mathbf{y})"></span> and <span class="math-inline" data-tex="\partial L/\partial b = \frac{1}{N}\sum_n(\hat y_n - y_n)"></span>, as in linear regression, only without the two.</li>
    <li><span class="math-inline" data-tex="X^\top"></span> is there to collapse the object axis and keep the feature axis; the shape of the gradient always equals the shape of the parameter.</li>
    <li>The analytic gradient is checked numerically: <span class="math-inline" data-tex="(L(\theta+\varepsilon)-L(\theta-\varepsilon))/2\varepsilon"></span> with <span class="math-inline" data-tex="\varepsilon=10^{-6}"></span>.</li>
    <li>The step: <span class="math-inline" data-tex="\theta \leftarrow \theta - \eta\nabla_\theta L"></span>. There is no closed-form solution, and on separable data there is no minimum either: the weights go to infinity.</li>
  </ol>
</div>

<p>
  Modern models are trained by the same scheme as logistic regression. The architectures, loss functions and optimizers change. The training loop stays the same: forward, loss, backward, step, millions of times.
</p>

